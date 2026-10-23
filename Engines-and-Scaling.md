# Engines and Scaling

> **Audience** · developers, operators
> **Answers** · sequential, process-pool and Spark engines, and why they agree
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

InSilicoTrial MAS ships three interchangeable execution engines behind one interface.
The design constraint is unusual and worth stating plainly: the same agent code must
produce the same numbers in a single process, in a process pool and on a Spark cluster,
because an in-silico trial whose result depends on the cluster shape is not auditable.

This page covers the engine interface, the partitioning and batching model, the
degradation paths when a JVM or a process pool is unavailable, the evidence that results
are bit-identical across engines, and the sizing and cost guidance from the operational
runbook.

Sources: `src/insilico_trial_mas/engine/*`, `tests/test_engines.py`,
`docs/RUNBOOK_DATABRICKS_AWS.md`.

---

## 1. The interface

`engine/base.py` defines the whole contract.

| Element | Definition |
| --- | --- |
| `BaseEngine.run(cohort_frame, *, run_id=None) -> EngineResult` | Abstract; simulate the cohort and return the Silver observations. |
| `BaseEngine.backend` | `"sequential"`, `"local"` or `"spark"`. |
| `BaseEngine.close()` | Release engine resources. Spark sessions are left to the caller. |
| `BaseEngine.describe()` | `{"backend": ..., "epochs": ...}`. |
| `EngineResult` | `backend`, `n_patients`, `n_rows`, `rows` (materialised list of Silver row dicts, for sequential/local), `dataframe` (a lazily evaluated Spark DataFrame), `stats`, `runtime_info`, `duration_seconds`. |
| `EngineResult.is_materialised()` | True when `rows is not None`. |

Two representations exist on purpose. A laptop run materialises rows; a cluster run
returns a DataFrame so that the Silver write, the row count and the Gold aggregation
share one lineage instead of pulling millions of rows onto the driver.

---

## 2. The three engines

| Backend | Class | Strategy | When it is the right choice |
| --- | --- | --- | --- |
| `sequential` | `SequentialEngine` (`engine/sequential_runner.py`) | One process, one thread. Profiles are processed in `engine.batch_size` slices with `simulate_batch(..., concurrency=1)`. | Reference implementation: tests, calibration, debugging with a breakpoint inside a Patient agent, tiny cohorts. |
| `local` | `LocalEngine` (`engine/local_runner.py`) | `split_batches()` produces picklable `_BatchTask`s; a `ProcessPoolExecutor` with the `spawn` start method fans them out; each worker runs one asyncio event loop with bounded LLM concurrency. | Laptop and CI; Databricks Community Edition (single-node driver). |
| `spark` | `SparkEngine` (`engine/spark_runner.py`) | `groupBy("partition_key").applyInPandas(...)` in `cohort` mode, or `repartition(n, "patient_id").mapInPandas(...)` in `balanced` mode. The result is `.cache()`d. | Production cohorts from thousands to millions of patient-epochs. |

`SparkEngine` is importable lazily: `engine/__init__.py` exposes it through a module
`__getattr__`, so `pyspark` remains an optional dependency and `import
insilico_trial_mas` never requires a JVM.

All three sort or compare rows by `(cohort_id, patient_id, epoch)`: the sequential
engine uses `_row_sort_key`, the local engine sorts inline, and the Spark engine keeps
partition order — which is exactly why cross-engine comparisons go through
`comparable_rows()` (see section 6).

---

## 3. The partitioning model

Two partition modes are supported, and both are configuration, never code changes.

| Mode | Configuration | Mechanism | Trade-off |
| --- | --- | --- | --- |
| `cohort` | `engine.partition_mode: cohort` (default) | `SparkEngine._partition_keys()` assigns cohorts to buckets of `cohorts_per_partition` and emits a `partition_key` column (`P00000`, `P00001`, ...); Spark runs `groupBy("partition_key").applyInPandas(...)`. | Natural key — patients inside a cohort share site and enrolment wave. Vulnerable to the one-giant-cohort straggler. |
| `balanced` | `engine.partition_mode: balanced` | `spark_frame.repartition(n, "patient_id").mapInPandas(...)` over Arrow batches sized by `spark.sql.execution.arrow.maxRecordsPerBatch`. | Removes skew at the cost of splitting a cohort across tasks. Recommended above roughly 200 cohorts. |

Partition count:

* `cohort` mode: `n_partitions = distinct(partition_key).count()`. When
  `engine.spark_shuffle_partitions` is not set, the engine sets
  `spark.sql.shuffle.partitions = max(4, min(200, n_partitions * 4))` so a local
  session does not schedule 200 mostly-empty tasks for a handful of cohorts.
* `balanced` mode: `_balanced_partitions()` returns `engine.spark_shuffle_partitions`
  when set; otherwise `min(max(defaultParallelism * 4, 1), max(n_patients //
  batch_size, 1))` — roughly four batches per core, so a slow batch cannot stall the
  stage.

For the local engine, `split_batches(frame, batch_size, partition_mode,
cohorts_per_partition)` mirrors the same semantics in-process: `cohort` mode keeps
whole cohorts together and chunks them by `batch_size`; `balanced` mode ignores cohort
boundaries entirely.

---

## 4. Batching and concurrency

| Level | Knob | Default | Effect |
| --- | --- | --- | --- |
| Batch size | `engine.batch_size` | `256` | Patients per unit of work. Small batches add scheduling overhead; large batches raise peak worker memory (each patient holds its own PK state and prompt context). |
| Local workers | `engine.max_workers` | `0` → `os.cpu_count()` | Process-pool width. Capped at the number of batches; when the result is 1 the engine skips the pool. |
| LLM concurrency | `llm.max_concurrency` | `32` | Hard ceiling on in-flight persona calls per worker, enforced by `async_utils.gather_bounded(limit=...)`. |
| Arrow batch | `engine.spark_max_records_per_batch` | `2048` | `spark.sql.execution.arrow.maxRecordsPerBatch` for `mapInPandas`. |
| Shuffle | `engine.spark_shuffle_partitions` | `0` → derived | See section 3. |
| Failures | `engine.fail_fast` | `false` | When false, a patient failure becomes a `BatchOutcome.failures` entry and the run continues; when true, `simulate_batch_async` raises `SimulationError` naming the patient. |

The concurrency ceiling matters: awaiting every row in a partition at once would open
thousands of sockets and trip provider rate limits. `gather_bounded` keeps at most
`limit` requests in flight while preserving input order.

Worker initialisation is amortised, not repeated per row. `engine/runtime.py` holds a
`WorkerRuntime` (context, physiology model, LLM client, `LLMCallStats`, protocol agent,
trace recorder) in a module-level cache keyed by
`runtime_cache_key(context, force_offline)` — a `stable_hash` of run id, model
path/version, LLM provider/model/temperature and the offline flag. The cache is guarded
by a lock with double-checked locking; `reset_runtimes()` clears it for tests and
long-lived notebooks.

---

## 5. Degradation paths

The engines are designed to fail down rather than to fail. Each degradation is recorded
rather than silent.

| Situation | Behaviour | Where it is recorded |
| --- | --- | --- |
| Backend `spark` requested but PySpark or a JVM is missing | With `strict_engines: true` (the default), `create_engine` raises `SimulationError` with the message *"engine backend 'spark' was requested but PySpark or a JVM is unavailable (set JAVA_HOME or install the [spark] extra)"*. With `strict_engines: false` it logs a warning and falls back to `local`. | Exception, or a warning plus the `engine.plan` record in the manifest |
| A process pool cannot be created, or `pool.map` fails | `LocalEngine` catches the exception, records `fallback_reason = "<Type>: <message>"`, logs a warning and re-runs the same tasks in-process. | `engine.stats.fallback_reason` in the run manifest |
| Only one worker, or one batch | The pool is skipped entirely and tasks run in-process. | `engine.stats.workers`, `engine.stats.batches` |
| `databricks-connect` shadows local PySpark | `detect_databricks_connect_shadowing()` raises an actionable `SimulationError` unless `DATABRICKS_RUNTIME_VERSION` is set or `DATABRICKS_HOST` + token/client id are configured. | Exception text |
| Executor Python cannot import pandas | `ensure_worker_python()` compares `spark.pyspark.python` with `sys.executable` and logs the mismatch at start-up; `get_spark_session` pins `PYSPARK_PYTHON`/`PYSPARK_DRIVER_PYTHON` to `sys.executable` by default. | Warning log, `runtime_info` |
| `storage.backend: delta` but `delta-spark` is absent | The Spark session starts without Delta extensions and logs a warning. | Warning log |
| No JVM at all | `java_available()` checks `JAVA_HOME`, then `java` on `PATH`, then the workspace-local `.toolchain/jre17/bin/java` and `.toolchain/jdk/bin/java`. If none exists, Spark is unavailable and the recommendation falls to `local`. | `env-check` notes, `engine.plan.notes` |
| `auto` resolution | `inspect_environment()` resolves `auto` as: Spark when PySpark and a JVM are present **and** (Databricks or `engine.single_node` or a live Spark session); otherwise `local` when `cpu_count > 1`; otherwise `sequential`. | `engine.plan` |

`detect_databricks_connect_shadowing()` is worth its own note: `pip install
databricks-connect` replaces local PySpark with a remote-only client, and the resulting
failure (*"Only remote Spark sessions using Databricks Connect are supported"*) says
nothing about the cause. The engine turns that into an instruction: uninstall
`databricks-connect` and install `pyspark==3.5.3` for local runs, or configure a remote
session.

---

## 6. Why the engines agree — and how it is proven

Every stochastic draw is derived from an explicit tuple through
`reproducibility.rng_for`, never from a shared stream. Partition layout therefore
cannot move a number. The mechanism is described in [Reproducibility](Reproducibility);
what belongs here is the evidence.

`engine/partition.py` declares

```python
NON_DETERMINISTIC_COLUMNS = ("observation_ts", "llm_latency_ms")
```

and `comparable_rows(rows)` drops exactly those columns and sorts, producing an
order-independent fingerprint. Wall-clock measurements legitimately differ between two
runs of the same seed; nothing else may.

| Property | Test |
| --- | --- |
| Local multiprocessing reproduces the sequential engine bit for bit | `tests/test_engines.py::test_sequential_matches_local_multiprocessing` |
| The Spark partition body produces the same rows as the driver engine | `tests/test_engines.py::test_partition_function_matches_engine` |
| The Spark engine reproduces the sequential engine | `tests/test_engines.py::test_spark_engine_matches_sequential` |
| `cohort` and `balanced` partitioning agree | `tests/test_engines.py::test_spark_balanced_partitioning_matches_cohort_partitioning` |
| An empty partition still returns the canonical Silver schema | `tests/test_engines.py::test_empty_partition_returns_the_silver_schema` |
| The Silver frame is built with the declared dtypes | `tests/test_engines.py::test_rows_to_frame_enforces_types` |
| Both batch-splitting modes cover the frame exactly once | `tests/test_engines.py::test_batch_splitting_modes` |
| A repeated run with the same seed is identical | `tests/test_pipeline.py::test_repeated_runs_are_bit_identical` |
| Two independent runs with the same seed agree | `scripts/verify_reproducibility.py` (also `make verify-repro`) |

In CI the cross-engine tests run in a dedicated job (`Spark engine (local[*] driver)`,
`pytest -q -m spark`) after a JVM is provisioned; the fast suite runs everything else.

The Spark contract has two extra failure modes that the code documents because they are
expensive to discover on a large run:

* `mapInPandas`/`applyInPandas` functions must be importable and must not close over
  live objects — hence the `context_json` string parameter, a JSON literal rather than a
  pickled driver object.
* The output frame must be built in exact `SILVER_COLUMNS` order with exact dtypes from
  `PANDAS_DTYPES`/`silver_struct_type()`, otherwise Spark fails at schema-merge time. An
  empty partition must still return an empty frame *with the right columns*, or Spark
  raises `RuntimeError: Result vector from pandas_udf was not the required length`.

---

## 7. Sizing guidance

From `docs/RUNBOOK_DATABRICKS_AWS.md`, reproduced with the configuration knobs that
back it. Wall-clock figures are indicative and depend on the cluster, the LLM policy and
the physiology model backend.

| Cohort | Epochs | Rows | Recommended cluster | Wall clock (indicative) |
| --- | --- | --- | --- | --- |
| 1,000 | 8 | 9,000 | 1 driver + 2 workers (m5.xlarge) | under 1 min |
| 10,000 | 8 | 90,000 | 4–8 workers (m5.2xlarge) | 3–8 min |
| 100,000 | 8 | 900,000 | 16–32 workers (m5.2xlarge), autoscale | 20–45 min |
| 1,000,000 | 8 | 9,000,000 | 32+ workers, `partition_mode: balanced` | hours |

Rules of thumb stated in the runbook:

* Keep `engine.batch_size` between 256 and 1024.
* `engine.cohorts_per_partition: 1..4` amortises worker start-up; higher values increase
  skew when cohorts differ in size.
* Above roughly 200 cohorts, switch to `partition_mode: balanced` and set
  `engine.spark_shuffle_partitions` explicitly.
* `llm_mode: triggered` with `llm_trigger_grade: 2..3` and `llm_sample_rate: 0.02..0.05`
  keeps persona cost bounded. `llm_mode: all` on a million rows means millions of API
  calls.
* `cohort_size_estimate(protocol, config)` computes rows, an LLM-call estimate, the
  Spark partition count and the epoch count *before* the run starts; the pipeline writes
  it into the manifest under `estimate` and the dashboard shows it as the pre-run cost
  estimate. For `llm_mode: triggered` the estimator assumes
  `max(llm_sample_rate, 0.02)`.

```bash
insilico-trial env-check --json | jq '.recommended_backend'
insilico-trial simulate --config conf/simulation_cluster.yaml --patients 100000 --engine spark
```

---

## 8. Cost notes

| Lever | Where | Effect |
| --- | --- | --- |
| `llm_mode`, `llm_sample_rate`, `llm_trigger_grade` | simulation config | Dominant cost driver; LLM calls scale with narrated epochs. `MAX_LLM_CALLS_PER_PATIENT = 6` caps per-patient narration in `agents/patient_agent.py`. |
| `llm.cache_enabled` + `llm.cache_path` | simulation config | Re-runs and sweeps reuse identical prompts. Put the cache on shared storage (DBFS or a Unity Catalog volume) so executors hit it. |
| `engine.batch_size` | simulation config | Fewer, larger tasks reduce scheduling overhead but raise peak worker memory. |
| Spot instances with fallback | `resources/jobs.yml` (`availability: SPOT_WITH_FALLBACK`) | Cheaper workers; the run is retry-safe because it is deterministic. |
| Cluster policy DBU/hour cap | `terraform/warehouses.tf` | Blocks runaway autoscaling. |
| `tracking.log_artifacts` | simulation config | Set `false` for large sweeps. |
| Delta `OPTIMIZE`/`ZORDER` | `DeltaStore.optimize` | Run periodically, not per simulation. |

Per-run spend is observable: every run records `duration_seconds`, LLM tokens and the
engine in MLflow and in `gold/run_manifest`.

---

## 9. Verification index

| Claim | Test or command |
| --- | --- |
| Backend selection and the plan record | `tests/test_engines.py::test_engine_factory_and_plan` |
| An unknown backend is rejected | `tests/test_engines.py::test_unknown_backend_is_rejected` |
| The environment report is serialisable and renders | `tests/test_engines.py::test_environment_report_is_serialisable` |
| Cross-engine equality (three tests, Spark ones marked `slow`) | see section 6 |
| Reproducibility across two full runs | `make verify-repro` → `python scripts/verify_reproducibility.py --patients 400 --epochs 4 --json` |
| Spark engine equivalence in CI | `.github/workflows/ci.yml`, job *Spark engine (local[*] driver)*, `pytest -q -m spark` |

---

## Related pages

[Architecture](Architecture) · [Reproducibility](Reproducibility) ·
[Deployment-Databricks-AWS](Deployment-Databricks-AWS) · [Docker-and-Compose](Docker-and-Compose) ·
[Configuration-and-Credentials](Configuration-and-Credentials) ·
[Observability-and-Troubleshooting](Observability-and-Troubleshooting) ·
[Testing-and-Verification](Testing-and-Verification) · [Data-Model](Data-Model) · [Glossary](Glossary)
