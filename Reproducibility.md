# Reproducibility

> **Audience** · scientists, auditors
> **Answers** · seeding, digests, replay and bit-identical runs
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

In this platform reproducibility is a structural property, not a convention. No agent
consumes a shared random stream; every stochastic draw is derived from an explicit tuple
of identifiers through one hash function. That is what allows the sequential engine, the
local process pool and the Spark engine to produce identical numbers, and what makes a
re-run a verifiable claim rather than an expectation.

This page covers the seeding scheme, the exact columns that may differ between runs, the
digests and the run manifest that form the replay contract, point-in-time reads, and the
commands that verify a re-run.

Sources: `src/insilico_trial_mas/reproducibility.py`, `src/insilico_trial_mas/storage/`,
`src/insilico_trial_mas/engine/partition.py`, `src/insilico_trial_mas/pipeline.py`,
`scripts/verify_reproducibility.py`, `docs/ARCHITECTURE.md`.

---

## 1. The three primitives

`reproducibility.py` is 33 lines and contains the whole scheme.

| Function | Behaviour |
| --- | --- |
| `stable_seed(*parts, bits=63)` | `int.from_bytes(sha256(sep.join(str(part) for part in parts)).digest()[:8], "big") % (2**bits)`, where `sep = "\|"`. A deterministic non-negative integer seed from arbitrary parts. |
| `rng_for(*parts, bits=63)` | `numpy.random.default_rng(stable_seed(*parts, bits=bits))`. |
| `stable_hash(*parts, length=16)` | The short hex digest used for ids, prompt hashes and cache keys. |

Two properties follow from deriving every generator this way:

* **Order independence.** Because the seed is a pure function of its parts, the value an
  agent draws does not depend on how many draws happened before it, on which batch it
  landed in, or on which executor ran it.
* **Layout independence.** Repartitioning the cohort, changing `engine.batch_size` or
  switching from `cohort` to `balanced` partitioning cannot change a simulated value.

---

## 2. Every random draw and its tuple

| Draw | Seed tuple | Source |
| --- | --- | --- |
| Cohort demographics, comorbidities, genomics | `rng_for(seed, protocol_id, "cohort")` | `cohort/generator.py` |
| Stratified permuted-block randomisation | `rng_for(seed, protocol_id, "randomisation", stratum)` | `agents/protocol_agent.py` |
| Per-patient drug sensitivity | `rng_for(seed, "drug-sensitivity", patient_id)`, log-normal, clipped to `SENSITIVITY_BOUNDS = (0.35, 2.50)` | `ml/physiology.py` |
| Measurement noise on observed biomarkers | `rng_for(seed, "measurement", patient_id, epoch)` | `ml/physiology.py` |
| Adverse-event sampling | one generator per `(seed, run_id, patient_id, epoch, term)` | `ml/physiology.py` |
| LLM narration sampling decision | `rng_for(seed, run_id, patient_id, epoch, "llm-sample")` | `agents/patient_agent.py` |
| Training split and synthetic history | `rng_for(seed, "training", drug_id, protocol_id)`, `rng_for(seed, "historical-cohort")` | `ml/training.py` |

Note that adverse-event sampling and the LLM sampling decision include `run_id`: they are
scoped to a run as well as to a patient-epoch. Every Silver row therefore carries the
master seed in the `rng_seed` column, so a single row can be traced back to the run that
produced it without opening the manifest.

---

## 3. What is allowed to differ: `NON_DETERMINISTIC_COLUMNS`

Two of the fifty Silver columns are wall-clock measurements rather than simulated state:

```python
# engine/partition.py
NON_DETERMINISTIC_COLUMNS: tuple[str, ...] = ("observation_ts", "llm_latency_ms")
```

`observation_ts` is when the row was produced; `llm_latency_ms` is how long a provider
call took. Both legitimately differ between two runs of the same seed.

`comparable_rows(rows)` is the projection used for comparisons: it drops exactly those
two keys, sorts the remaining key/value pairs within a row and sorts the rows, producing
an **order-independent, metadata-free fingerprint**. Everything else must match exactly.

```python
from insilico_trial_mas.engine.partition import comparable_rows

fingerprint = comparable_rows(frame.to_dict(orient="records"))
```

Note also that the sequential and local engines sort their rows by
`(cohort_id, patient_id, epoch)` before returning, while the Spark engine keeps partition
order. Cross-engine comparison therefore goes through `comparable_rows`, never through a
row-by-row zip of two differently ordered frames.

---

## 4. Digests and versions

Four identifiers make a run addressable.

| Field | Definition | Recorded in |
| --- | --- | --- |
| Protocol digest | `TrialProtocol.digest()` — sha256 over the canonical sorted JSON dump of the protocol, first 16 hex characters | `SimulationProvenance.protocol_digest`, the manifest, the dashboard, MLflow params |
| Model digest | Content digest of the physiology model artifact (`loaded.digest`), or empty for the mechanistic fallback | `SimulationProvenance.physiology_model_digest`, the lineage edge `model:<version> -> silver.patient_states` |
| Model version | `mechanistic-v1`, or `<head.version>-<digest[:8]>` for the hybrid ridge head | `physiology_model_version` on every Silver row and in the manifest |
| Code revision | `version.git_revision()` — `INSILICO_GIT_SHA`, `GIT_COMMIT` or `DATABRICKS_GIT_COMMIT` if set, otherwise `git rev-parse --short HEAD`, otherwise `"unknown"` | `SimulationProvenance.git_revision` and the manifest |

Two schema versions guard interpretability: `SILVER_SCHEMA_VERSION = "1.0.0"` (bumped
whenever a Silver column is added or renamed, so a time-travel read stays readable) and
`CONTEXT_SCHEMA_VERSION = "1.0.0"` in `engine/context.py` (a worker rejects a payload it
does not understand rather than misinterpreting it).

---

## 5. The run manifest as the replay contract

Every run writes `<output_dir>/<RUN-ID>/run_manifest.json`. It is the artefact to read
first in any investigation, because it is self-describing and self-sufficient.

| Top-level key | Content |
| --- | --- |
| `run_id`, `created_at`, `package_version`, `git_revision`, `silver_schema_version` | Identity of the run |
| `provenance` | The full `SimulationProvenance`: protocol id/digest/version, engine backend, Spark version and master URL, seed, patient/cohort/epoch counts, model version/digest/backend, LLM provider/model/temperature/mode, timings, LLM calls and cache hits, token totals, storage backend, Silver location |
| `protocol`, `config` | The complete protocol JSON and the effective configuration (`config.to_dict()`), so no external file is needed to replay |
| `cohort`, `screening`, `allocation` | Cohort summary, screening outcome with failure reasons, arm counts |
| `estimate` | `cohort_size_estimate()`: planned rows, LLM calls, Spark partitions, epochs |
| `engine` | `plan` (requested, resolved, availability, recommendation, notes), `stats` (including `fallback_reason`), `backend` |
| `storage` | Backend, Silver write result with version, Gold table locations, Bronze write result |
| `environment` | The full `EnvironmentReport.as_dict()`: Python, platform, CPU, memory, JVM path, PySpark, Databricks detection, packages, credential presence, notes |
| `traces` | `TraceStore.summary(run_id=...)`: spans, LLM calls, cache-hit rate, error rate, token totals and percentiles, latency percentiles |
| `analysis_overview`, `report`, `cdisc` | Headline analysis metrics, report artefact paths, CDISC export paths |
| `lineage`, `lineage_graph`, `lineage_mermaid` | Lineage summary, full graph and a renderable Mermaid `flowchart LR` |
| `protocol_warnings` | The Protocol Agent's validation warnings |
| `replay` | `{"command": "insilico-trial simulate --config <config.yaml> --seed <seed> --run-id <run_id>", "seed": ..., "protocol_digest": ...}` |
| `dashboard` | Path of the generated dashboard, added after the manifest is first written |

The manifest is the reason a bug report can be triaged without access to the cluster: the
environment block, the engine decision, the model identity and the exact configuration
are all in one JSON file.

---

## 6. Time travel and point-in-time reads

Both storage backends implement the same version concept, so "rewind the simulation" works
on a laptop and on a cluster.

### Local versioned Parquet

Layout:

```text
<root>/<schema>/<table>/_version=000001/part-00000.parquet
<root>/<schema>/<table>/_version=000002/<partition>=<value>/part-00000.parquet
<root>/<schema>/<table>/_manifest.json
```

Every write appends one immutable version directory and one manifest entry (`version`,
`timestamp`, `run_id`, `mode`, `rows`, `columns`, `partition_by`, `path`, `operation`).
An `overwrite` records `replaces_versions`, and `_effective_versions()` makes subsequent
plain reads see only versions after the last overwrite — older versions stay readable,
which is the point of history. Retention is bounded by `storage.time_travel_versions_kept`
(default 32).

| Operation | API |
| --- | --- |
| Point-in-time read | `read(table, version=n)` / `read_as_of(table, n)` |
| Run-scoped read | `read(table, run_id="RUN-...")` |
| History | `history(table, limit=50)` |
| Prune | `vacuum(table, keep=2)` |

### Delta Lake

`DeltaStore.read(table, version=n)` maps to Delta's `versionAsOf`;
`history()` runs `DESCRIBE HISTORY <table> LIMIT n`; `read_spark()` avoids collecting to
the driver; `optimize(table, zorder_by=[...])` runs `OPTIMIZE`/`ZORDER BY` best-effort.

### From the CLI

```bash
# Version history of the Silver table
insilico-trial time-travel --config conf/simulation_local.yaml \
  --table silver/patient_states --history

# Rewind to a specific version and filter
insilico-trial time-travel --table silver/patient_states --version 1 \
  --where "sbp > 140" --columns arm_id,sbp,epoch --limit 20

# Only the versions written by one run
insilico-trial time-travel --table silver/patient_states --run-id RUN-20260101T120000-ABCDEF
```

The pipeline itself reads Silver back through `store.read(table, run_id=run_id)`, so an
analysis never mixes rows from two simulations that share a table.

---

## 7. Verifying a re-run

Two independent runs with the same seed must agree on every comparable column.

```bash
# The script: two runs, one comparison, exit code 0 when identical
python scripts/verify_reproducibility.py \
  --config conf/simulation_local.yaml --patients 500 --epochs 4 --json

# The Make target used in CI and in the upgrade checklist
make verify-repro
#  -> python scripts/verify_reproducibility.py --patients 400 --epochs 4 --json
```

`scripts/verify_reproducibility.py` forces `storage.backend: memory`, disables MLflow
tracking and disables the LLM cache, runs the pipeline twice under the run id
`REPRO-CHECK`, then compares `comparable_rows(frame.to_dict(orient="records"))` from both
runs. On a mismatch it prints up to three differing rows, counts the differing rows and
exits non-zero. On success it prints:

```text
reproducibility check for INS-HTN-201 (2000 rows)
  identical: True
```

The same check runs in CI (`.github/workflows/ci.yml`, job *Simulation plausibility and
reproducibility*, step *Two runs with the same seed must be identical*), and the runbook
treats a reproducibility failure as a release blocker.

To verify a historical run rather than a synthetic check, compare against the artefacts
that run left behind:

```bash
# 1. The manifest of the original run: seed, protocol digest, model digest, git revision
jq '{run_id, provenance: {seed: .provenance.seed,
                          protocol_digest: .provenance.protocol_digest,
                          model: .provenance.physiology_model_digest,
                          git: .provenance.git_revision}}' \
  artifacts/<RUN-ID>/run_manifest.json

# 2. Re-run with the recorded seed and the recorded run id
insilico-trial simulate --config conf/simulation_local.yaml \
  --seed <seed> --run-id <RUN-ID>

# 3. Compare the comparable rows of the two Silver frames
python -c "
import pandas as pd
from insilico_trial_mas.engine.partition import comparable_rows
a = pd.read_parquet('artifacts/<RUN-ID>/silver_observations.parquet')
b = pd.read_parquet('artifacts/<NEW-RUN>/silver_observations.parquet')
print(comparable_rows(a.to_dict('records')) == comparable_rows(b.to_dict('records')))
"
```

---

## 8. What can legitimately differ, and what cannot

| Observable | Same seed, same code | Why |
| --- | --- | --- |
| `observation_ts`, `llm_latency_ms` | May differ | Wall-clock measurements; excluded by `NON_DETERMINISTIC_COLUMNS`. |
| All other Silver columns | Must be identical | Derived from `rng_for(...)` tuples or from deterministic arithmetic. |
| Row order | May differ between engines | The Spark engine keeps partition order; comparisons use `comparable_rows`. |
| LLM narration text | May differ with a real provider | A language model is not deterministic even at `temperature=0` (provider-side batching, model updates). This is why `llm/cache.py` exists: the response cache is keyed on provider, model, temperature, system and prompt, so a re-run with the same cache replays the exact text. `_store()` skips responses that carry an `error`, so a fallback answer never poisons the cache. |
| `llm_cache_hit`, `llm_attempts`, `llm_error` | May differ | Plumbing telemetry, not simulated state. |
| Dashboards, reports, manifests | Contain timestamps and durations | Presentation artefacts. |

The platform's own position, stated in `docs/CONFIGURATION.md`, is that deployments which
must be byte-for-byte reproducible should keep `llm.provider: offline` and treat
credentialed providers as a qualitative add-on. The structured PK/PD, ML and
adverse-event layers are seeded and local, so credentials change *who narrates*, never
what the simulation computes.

---

## 9. Verification index

| Claim | Test or command |
| --- | --- |
| Seeded draws are stable and order-independent | `tests/test_pk_pd_and_physiology.py::test_seed_derivation_is_stable_and_order_independent` |
| A Patient agent is deterministic and produces a full timeline | `tests/test_agents.py::test_patient_agent_is_deterministic`, `::test_patient_agent_produces_full_timeline` |
| Two full runs are bit-identical | `tests/test_pipeline.py::test_repeated_runs_are_bit_identical` |
| A different seed changes the trial | `tests/test_pipeline.py::test_different_seed_changes_the_trial` |
| Sequential, local and Spark agree | `tests/test_engines.py` (see [Engines-and-Scaling](Engines-and-Scaling)) |
| Time travel, overwrite history and vacuum | `tests/test_storage.py::test_time_travel_reads_a_historical_version`, `::test_overwrite_still_keeps_history`, `::test_vacuum_removes_old_versions` |
| The Silver contract is self-consistent | `tests/test_protocol_and_config.py::test_silver_contract_is_self_consistent` |
| Two runs of the real pipeline agree | `make verify-repro` |
| CI enforces the property | `.github/workflows/ci.yml` job *Simulation plausibility and reproducibility* |

---

## Related pages

[Architecture](Architecture) · [Engines-and-Scaling](Engines-and-Scaling) ·
[Data-Model](Data-Model) · [Statistics-and-Readouts](Statistics-and-Readouts) ·
[LLM-Integration](LLM-Integration) · [Configuration-and-Credentials](Configuration-and-Credentials) ·
[Testing-and-Verification](Testing-and-Verification) ·
[Observability-and-Troubleshooting](Observability-and-Troubleshooting) · [Glossary](Glossary)
