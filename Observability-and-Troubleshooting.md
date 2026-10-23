# Observability and Troubleshooting

> **Audience** · operators
> **Answers** · logs, metrics, failure signatures and their fixes
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

The platform produces four observability surfaces, each aimed at a different question:

| Surface | Question it answers | Where |
| --- | --- | --- |
| Structured logs | What happened, in order, in machine-parseable form | stderr, one JSON object per line by default |
| Environment checklist | What can this runtime actually do? | `insilico-trial env-check` |
| Run manifest | What exactly produced this readout? | `<output_dir>/<RUN-ID>/run_manifest.json` |
| Traces and MLflow | How much did the personas cost, and which model answered? | `insilico-trial traces`, MLflow run |

This page documents each one, then lists the failure modes the project has actually
recorded, with the action for each.

Sources: `src/insilico_trial_mas/logging_utils.py`,
`src/insilico_trial_mas/engine/checklist.py`, `src/insilico_trial_mas/mlflow_tracking/`,
`src/insilico_trial_mas/ui/`, `docs/RUNBOOK_DATABRICKS_AWS.md`, `docs/DOCKER.md`,
`CHANGELOG.md`.

---

## 1. Structured logging

`logging_utils.py` never relies on the root logger. Every module obtains a namespaced
logger through `get_logger(name)`, which configures logging on first use:

```python
from insilico_trial_mas.logging_utils import get_logger
logger = get_logger("pipeline")           # -> insilico_trial_mas.pipeline
```

| Element | Behaviour |
| --- | --- |
| `configure_logging(level=None, *, json_logs=None)` | Idempotent; installs one `StreamHandler` on the `insilico_trial_mas` logger and sets `propagate = False`. |
| Level | `INSILICO_LOG_LEVEL` or `INFO`. |
| Format | `_JsonFormatter` by default — one JSON object per line with `ts`, `level`, `logger`, `message`, plus `exception` and any `extra_fields`. Set `json_logs=False` for `%(asctime)s %(levelname)-7s [%(name)s] %(message)s`. |
| Structured fields | `log_extra(**fields)` builds the `extra` payload the JSON formatter understands. Example in `pipeline.run()`: the engine plan is logged as `{"requested": ..., "resolved": ...}`. |
| Third-party noise | `py4j`, `botocore`, `urllib3`, `mlflow` and `langchain` are pinned to `WARNING`. |
| Studio access log | `StudioRequestHandler.log_message` routes through the platform logger at `DEBUG` instead of writing to stderr directly. |

### The error vocabulary

Two functions in the same module exist for a security reason rather than a stylistic one.
Provider SDK messages are not careful about what they echo back: a request payload, the
prompt or an API key can appear in the text (CodeQL rule
`py/clear-text-logging-sensitive-data`).

| Function | Use |
| --- | --- |
| `error_kind(exc)` | Maps an exception to a constant label: `timeout`, `connection`, `permission`, `not-found`, `io-error`, `missing-field`, `invalid-value`, `invalid-type`, `arithmetic-error`, or `unexpected-error`. Safe in a log line, in a Silver column and in a pasted issue. |
| `anonymised_ref(value, length=8)` | sha256 digest of an identifier. A patient identifier is private health information, so failures are logged against a digest that stays correlatable with a manifest without writing patient-level data into the log stream. |
| `debug_error_text(exc)` | The full `Type: message` text, for exception chaining only — never for a log call or a store write. |

`PatientPersonaAgent._narrate()` is the worked example: on failure it logs
`LLM narration failed for patient <digest> at epoch <n>: <kind>` and stores the same
`kind` in the `llm_error` Silver column.

---

## 2. The environment checklist

```bash
insilico-trial env-check --config conf/simulation_cluster.yaml
insilico-trial env-check --json | jq '.recommended_backend'
```

`engine/checklist.py::inspect_environment(config)` returns an `EnvironmentReport` and
`EnvironmentReport.render()` prints it:

```text
InSilicoTrial MAS - environment checklist
  python            : 3.12.3 (Linux 6.8.0)
  cpu / memory      : 8 cores / 31.3 GB
  java              : yes /usr/bin/java
  pyspark           : yes 3.5.3
  databricks        : False (community edition: False)
  spark master      : not started (0 executors)
  packages          : delta=1, jinja2=1, langchain_core=0, mlflow=1, numpy=1, pandas=1, ...
  credentials       : aws-bedrock=no, bedrock_region=yes, databricks=no, mlflow=no, openai=no
                      (presence only - values are never read or logged)
  => engine         : local (workers=8)
  note              : no LLM credentials detected: the deterministic offline persona
                      provider is used (identical JSON contract, no network, fully reproducible)
```

(The values above are illustrative of the format; the fields and their order are exactly
those of `EnvironmentReport.render()`.)

| Field group | Fields | Why it matters |
| --- | --- | --- |
| Runtime | `python_version`, `platform`, `cpu_count`, `memory_gb` | Reproducing a run and sizing a cluster |
| Spark | `pyspark_available`, `spark_version`, `java_available`, `java_path`, `master`, `executors` | Whether `spark` can run at all, and on what |
| Databricks | `databricks`, `databricks_community` | Community Edition means a single-node driver, so the local multiprocessing path is the right one |
| Recommendation | `recommended_backend`, `recommended_workers` | The resolved `auto` decision, with `engine_plan()` recording requested vs resolved in the manifest |
| Packages | `numpy`, `pandas`, `pyarrow`, `pydantic`, `yaml`, `jinja2`, `pyspark`, `delta`, `mlflow`, `langchain_core` | Optional capabilities: Delta extensions, MLflow tracking, Bedrock/OpenAI providers |
| Credentials | `aws-bedrock`, `openai`, `databricks`, `mlflow`, `bedrock_region` | Presence only — booleans, never values (see [LLM-Integration](LLM-Integration)) |
| Notes | Free-text observations | Every constraint the decision inspected, so it is auditable rather than implicit |

Notes are emitted for concrete situations: Spark requested but PySpark or the JVM missing;
Databricks Community Edition detected; no JVM found; a large cohort on the local engine
(above 200,000 patients); `llm.provider=bedrock` without an AWS chain;
`llm.provider=openai` without `OPENAI_API_KEY`; and no LLM credentials at all, in which
case the offline provider is named explicitly.

`java_available()` checks `JAVA_HOME`, then `java` on `PATH`, then the workspace-local
`.toolchain/jre17/bin/java` and `.toolchain/jdk/bin/java`. `--json` emits
`EnvironmentReport.as_dict()`, which is the same payload the pipeline stores in the
manifest under `environment`.

---

## 3. The run manifest as the first stop for support

Before asking anything else, read `<output_dir>/<RUN-ID>/run_manifest.json`. It contains
everything needed to explain a run without cluster access:

| Question | Key |
| --- | --- |
| Which code and which package produced this? | `package_version`, `git_revision`, `silver_schema_version` |
| Which protocol, exactly? | `protocol` (full JSON) and `provenance.protocol_digest` |
| Which seed? | `provenance.seed`, and `replay.seed` with `replay.command` |
| Which model produced the physiology? | `provenance.physiology_model_version`, `physiology_model_digest`, `physiology_backend`, and `notes` with the resolution source (`artifact`, `mechanistic`, `mechanistic-fallback`, `trained-on-demand`) |
| Which engine ran, was it the one requested, and did it degrade? | `engine.plan` (`requested`, `resolved`, `available`, `recommended`, `notes`) and `engine.stats` (including `fallback_reason` when the local engine could not create a process pool) |
| Where did the data land? | `storage.silver` (location, rows, version, backend), `storage.gold`, `storage.bronze` |
| What was the runtime capable of? | `environment` (the full environment report, credential booleans included) |
| How much did the personas cost? | `traces` (spans, LLM calls, cache-hit rate, error rate, token totals and percentiles, latency percentiles) and `provenance.total_llm_calls`, `llm_cache_hits`, `total_tokens_in`, `total_tokens_out` |
| What was expected before the run? | `estimate` (planned rows, LLM calls, Spark partitions, epochs) |
| Which agent produced which table? | `lineage`, `lineage_graph`, `lineage_mermaid` |
| Did the protocol itself raise concerns? | `protocol_warnings` |

```bash
jq '{run_id, engine: .engine.plan, fallback: .engine.stats.fallback_reason,
     seed: .provenance.seed, model: .provenance.physiology_model_version,
     tokens: {in: .provenance.total_tokens_in, out: .provenance.total_tokens_out},
     traces: .traces}' artifacts/<RUN-ID>/run_manifest.json

insilico-trial lineage --run artifacts/<RUN-ID> --format mermaid
```

A useful convention: the manifest is written before the dashboard and rewritten once to
add `dashboard`, so a support bundle consisting of the manifest, the report directory and
`silver_observations.parquet` is sufficient to reproduce and re-analyse a run.

---

## 4. LLM traces and the trace tree

`mlflow_tracking/tracing.py` writes one JSON line per span to `tracking.trace_path`
(default `artifacts/traces/llm_traces.jsonl`). A span has `trace_id`, `span_id`,
`parent_id`, `name`, `kind` (`RUN | AGENT | LLM | TOOL | CHAIN`), timings, tokens,
cache-hit flag, provider, model, status and attributes. `TraceRecorder.record_llm_call()`
writes one `LLM` span per persona call and lazily emits its parent `patient_agent[...]`
span once, so the file reconstructs a tree.

```bash
# Summary: spans, LLM calls, cache-hit rate, error rate, token percentiles, latency percentiles
insilico-trial traces --path artifacts/local/traces/llm_traces.jsonl
insilico-trial traces --path <file> --run-id RUN-20260101T120000-ABCDEF --json

# The span hierarchy of one trace
insilico-trial traces --path <file> --tree first
insilico-trial traces --path <file> --tree <trace-id> --json
```

`--tree first` prints a readable hierarchy:

```text
- patient_agent[PT-000123] [AGENT] 412 ms
  - llm_call [LLM] 388 ms tokens in/out 214/63
```

`TraceStore.summary(run_id=...)` always returns a complete key set — `spans`, `llm_calls`,
`traces`, `cache_hit_rate`, `error_rate`, `tokens_in_total`, `tokens_in_p50`,
`tokens_in_p95`, `latency_ms_p50`, `latency_ms_p95` — so a report template can read any
field even when a run produced no persona calls. That summary is attached to the report,
embedded in the MLflow run and stored in the manifest under `traces`; the raw spans of a
run are also copied into `bronze/llm_raw_traces` by the pipeline.

On a cluster, `tracking.trace_path` must be a shared path (DBFS or a Unity Catalog
volume). If it is not, each executor writes to its own disk and only driver spans reach the
report — a common cause of "the trace table is empty on Spark".

---

## 5. Data-quality audit in the dashboard

`BiostatisticianAgent._data_quality()` produces the audit shown on the dashboard's
*Reproducibility* screen and in the report:

| Field | Meaning |
| --- | --- |
| `rows`, `patients`, `epochs` | Shape of the Silver frame the analysis consumed |
| `llm_narrated_rows`, `llm_narrated_pct` | How much of the run carries persona narration |
| `llm_error_rows`, `llm_error_pct` | How many rows carry a non-empty `llm_error` |
| `columns_with_nulls` | Per-column null counts, so a missing join or a broken field is visible |
| `physiology_backends`, `model_versions` | Which model actually produced the rows — should be one value per run |
| `storage_backend`, `silver_location`, `engine_stats` | Passed in as `extra_quality`, tying the audit to the write and the engine |

The dashboard adds the trace KPIs (LLM calls, cache hit rate, prompt and completion
tokens, narration error rate) and, on the *Lineage & traces* screen, prompt-token and
latency histograms derived from the Silver columns — so cost telemetry is available even
when `tracking` is disabled.

Related SQL, from the runbook:

```sql
SELECT sim_run_id, protocol_id, engine_backend, n_patients, n_epochs, duration_seconds
FROM trial_simulations_prod.gold.run_manifest
ORDER BY started_at DESC LIMIT 20;

SELECT arm_id, term, rate, risk_difference, q_value
FROM trial_simulations_prod.gold.safety_summary
WHERE q_value < 0.10 ORDER BY risk_difference DESC;
```

---

## 6. MLflow tracking and the registry

`mlflow_tracking/tracker.py` wraps the MLflow client so that an unreachable or absent
server degrades instead of aborting a run.

| Element | Behaviour |
| --- | --- |
| `resolve_tracking_uri(config)` | `tracking.tracking_uri` if set; otherwise `databricks` when both `DATABRICKS_HOST` and `DATABRICKS_TOKEN` are present; otherwise `file://<output_dir>/mlruns`. |
| `MlflowTracker.available` | False when `tracking.enabled` is false or `mlflow` cannot be imported. `degraded_reason` records the import or run failure. |
| Failure policy | With `tracking.strict = false` (the default) every failure is a warning logged once and the run continues. With `strict: true`, tracking failures raise. |
| `NullTracker` | A no-op double used by tests. |

What a run logs:

| Kind | Content |
| --- | --- |
| Tags | `protocol_id`, `engine`, `git_revision`, `run_id` |
| Params | protocol id and digest, seed, patient and epoch counts, engine, LLM provider/model/mode, physiology backend/version/source, storage backend |
| Metrics | `analysis.overview` (per-arm SBP change, responder rates, grade-3+ rates, primary effect and p-value) plus `n_rows`, `duration_seconds`, `n_adverse_events`, `n_safety_alerts`, `stopping_rules_triggered` |
| Artefacts | `report_payload.json`, the Markdown/HTML/JSON report |
| Model registry | When `tracking.register_model` is true and a model artifact exists: `register_model(loaded.path, ml.mlflow_model_name)`; resolution order at load time is artifact → registry (`ml.use_mlflow_registry`, `ml.mlflow_stage`) → train-on-demand → mechanistic fallback |

The `physiology_model_source` param is the fastest way to see whether a run used a
registered model, a local artifact or the mechanistic fallback.

---

## 7. Troubleshooting the failure modes seen in practice

| Symptom | Cause | Action |
| --- | --- | --- |
| `JAVA_HOME is not set` / `Unable to locate a Java Runtime` | No JVM on the driver | Install a system JDK, or `bash scripts/bootstrap.sh --spark` to place a portable JRE under `.toolchain/` (also honoured by `java_available()`). Confirm with `insilico-trial env-check`. |
| `engine backend 'spark' was requested but PySpark or a JVM is unavailable` | `strict_engines: true` (the default) refusing to silently downgrade | Install the `[spark]` extra and a JVM, or set `engine.backend: local` / `strict_engines: false` deliberately. `env-check` shows the resolved recommendation. |
| `ProcessPoolExecutor` fails with `Permission denied` (restricted container or sandbox) | Process creation is forbidden | The local engine logs a warning, records `fallback_reason` in `engine.stats` and continues in-process. Use `engine.backend: sequential` when full determinism in such an environment matters. Check `jq '.engine.stats.fallback_reason' run_manifest.json`. |
| `Only remote Spark sessions using Databricks Connect are supported` | `pip install databricks-connect` replaced local PySpark with a remote-only client | `pip uninstall databricks-connect && pip install "pyspark==3.5.3"` for local runs, or set `DATABRICKS_HOST` + `DATABRICKS_TOKEN` and point the Spark engine at the remote cluster. `detect_databricks_connect_shadowing()` raises this diagnosis instead of the raw error. |
| `ModuleNotFoundError: No module named 'pandas'` inside a Spark task | Executors use a `PYSPARK_PYTHON` interpreter without the package | `ensure_worker_python()` logs the mismatch at start-up; install the wheel on the cluster (the bundle does this) or pin `spark.pyspark.python` to an interpreter that has pandas/pyarrow/`insilico-trial-mas`. |
| `cannot write the physiology model to <path> ... falling back to <output_dir>/models/...` | The configured `ml.model_path` is not writable — typically a `/dbfs/...` path used outside a workspace, or a container | Expected and non-fatal: `persist_model()` falls back to `<output_dir>/models/<name>` and warns with both paths. Point `ml.model_path` at a writable location, or accept the run-scoped artifact. |
| Job fails with `ThrottlingException` | Provider rate limit exceeded | Lower `llm.requests_per_second`, raise `llm.max_retries`, or reduce `llm_sample_rate`. The fallback provider keeps the run alive and flags affected rows in `llm_error`. |
| Provider outage: all rows have `llm_error` and `llm_used = false` | Missing or expired credentials, a bad model id, or a provider incident | Run `insilico-trial simulate --offline` to confirm the pipeline itself is healthy, then fix the credential chain (secret scope `insilico-llm`) or the model id. `env-check` reports credential presence; the response cache replays previously successful answers even when the provider is down. |
| `TemplateNotFound: report.md.j2` | A wheel built before the templates were declared in `package-data` | Rebuild the wheel; `tests/test_packaging.py` guards this regression. (Recorded in `docs/DOCKER.md`.) |
| Simulation results change between runs with the same seed | A code or dependency change, or an unseeded random source | `python scripts/verify_reproducibility.py`; compare `git_revision` and `physiology_model_digest` in `gold/run_manifest`. See [Reproducibility](Reproducibility). |
| `no patient passed eligibility screening; check the protocol criteria` | Eligibility criteria exclude the whole generated cohort | Run `insilico-trial validate-protocol` for warnings, then relax the criteria or regenerate the cohort with a different seed. The manifest records the screening summary with reason counts. |
| Report shows no adverse events | `drug.ae_models` is empty or the probabilities are very low | `validate-protocol` warns about missing AE models; re-fit parameters with `scripts/fit_ae_parameters.py`. |
| The trace table is empty on Spark | `tracking.trace_path` points at executor-local storage | Move it to DBFS or a Unity Catalog volume so all executors append to one file. |
| Delta write fails with `ConcurrentAppendException` | Two runs writing the same partition concurrently | Expected with `delta_partition_by: [arm_id]`. Serialise runs, or partition by `sim_run_id` in high-concurrency setups. Reads are already run-scoped via `store.read(table, run_id=...)`. |
| Run takes far longer than expected | Skewed cohort partitioning, or per-epoch LLM calls dominating | Switch to `partition_mode: balanced`, set `engine.spark_shuffle_partitions`, check the Spark UI stage timeline, and inspect `llm_mean_latency_ms`. |
| Studio unreachable on a mapped port | The image defaults to loopback inside the container | Pass `--host 0.0.0.0` and confirm the port mapping with `docker compose ps`. See [Docker-and-Compose](Docker-and-Compose). |
| `Permission denied` writing to a bind-mounted `./artifacts` | The container user (uid 10001) does not own the host directory | Add `--user "$(id -u):$(id -g)"` or use the named volume. |

An upgrade checklist that uses these surfaces, from the runbook: `git pull && make test &&
make verify-repro` (a reproducibility failure is a release blocker), then deploy, then
re-run a historical `sim_run_id` and compare `gold.arm_summaries` against the stored
version. Differences are acceptable only when the model or the protocol changed, and the
manifest shows which.

---

## 8. Verification index

| Claim | Test or command |
| --- | --- |
| The environment report is serialisable and renders its header | `tests/test_engines.py::test_environment_report_is_serialisable` |
| The engine decision and its notes are recorded | `tests/test_engines.py::test_engine_factory_and_plan` |
| The manifest records the LLM policy and the run's artefacts | `tests/test_pipeline.py::test_run_manifest_records_llm_policy`, `::test_pipeline_produces_every_artefact` |
| Per-call spans form a hierarchy | `tests/test_governance_and_tracking.py::test_trace_recorder_writes_hierarchical_spans` |
| Lineage graph navigation and Mermaid rendering | `tests/test_governance_and_tracking.py::test_lineage_graph_navigation` |
| MLflow degrades without the client and is a no-op when disabled | `tests/test_governance_and_tracking.py::test_mlflow_tracker_degrades_without_mlflow`, `::test_mlflow_tracker_disabled_is_a_no_op` |
| The data-quality audit is produced by every analysis | `tests/test_agents.py::test_biostatistician_produces_coherent_analytics` (asserts `analysis.data_quality["rows"]`) |
| The dashboard renders the audit and the six screens | `tests/test_ui_dashboard.py::test_dashboard_contains_every_screen`, `::test_dashboard_states_the_disclaimer_and_provenance` |
| An unwritable model path falls back to `<output_dir>/models` | `tests/test_packaging.py::test_model_persistence_falls_back_when_the_path_is_not_writable` |
| Report templates are packaged where the builder expects them | `tests/test_packaging.py::test_report_templates_exist_where_the_builder_expects_them` |
| Manual checks | `insilico-trial env-check`, `insilico-trial traces --tree first`, `make verify-repro` |

---

## Related pages

[Architecture](Architecture) · [Engines-and-Scaling](Engines-and-Scaling) ·
[Reproducibility](Reproducibility) · [LLM-Integration](LLM-Integration) ·
[Configuration-and-Credentials](Configuration-and-Credentials) ·
[Deployment-Databricks-AWS](Deployment-Databricks-AWS) · [Docker-and-Compose](Docker-and-Compose) ·
[Testing-and-Verification](Testing-and-Verification) · [Security](Security) ·
[FAQ](FAQ) · [Glossary](Glossary)
