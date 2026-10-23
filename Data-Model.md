# Data Model

> **Audience** · data engineers
> **Answers** · medallion tables, contracts, lineage and time travel
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

This page is the table-level contract of InSilicoTrial MAS: the medallion layers, every table and
column the code actually writes, the JSON payload columns and why they exist, the versioning and
time-travel semantics of both storage backends, and the export formats. Column lists come from the
source of truth in the package — `schemas.SILVER_COLUMNS`, `cohort.serialization.COHORT_COLUMNS`,
`governance.namespace.LAYER_TABLES`, `governance.lineage.LINEAGE_COLUMNS` and
`agents.biostatistician_agent.AE_COLUMNS` — not from an external specification. All data is
synthetic; no real patient records exist anywhere in this model.

## Medallion layers

```mermaid
flowchart LR
    A["Protocol YAML"] --> B["bronze/protocol_definitions"]
    C["CohortGenerator"] --> R["ProtocolAgent<br/>screen + randomize"] --> D["bronze/synthetic_cohort"]
    D --> E["Engine: Patient agents"] --> F["silver/patient_states"]
    F --> G["silver/adverse_events · protocol_deviations · screen_failures"]
    F --> H["BiostatisticianAgent.analyze"] --> I["gold/* tables"]
    H --> J["report/ · cdisc/"]
```

| Layer | Logical key | Purpose | Written by |
| --- | --- | --- | --- |
| Bronze | `bronze/<table>` | Raw, immutable inputs: the screened/randomised synthetic cohort, the protocol definition used, and (when tracing is on) raw LLM spans | `pipeline.TrialSimulationPipeline._write_bronze()`, `_write_llm_raw_traces()` |
| Silver | `silver/<table>` | Cleaned per-epoch patient states plus derived event tables; one row per patient per epoch | `_write_silver()`, `_write_derived_silver()` |
| Gold | `gold/<table>` | Biostatistician aggregates, safety analytics, run manifest and lineage graph | `_write_gold()` |

Location resolution is two-step. `UnityCatalogNamespace.logical(layer, name)` returns
`"<schema>/<name>"` using the configured `bronze_schema` / `silver_schema` / `gold_schema`; the store
then maps that key to a physical location:

| Backend | Physical location |
| --- | --- |
| `local` (`LocalVersionedStore`) | `<storage.local_root>/<schema>/<name>/_version=NNNNNN/…` (default root `artifacts/lake`) |
| `delta` (`DeltaStore`) | `catalog.schema.name`, or `<storage.root_uri>/<schema>/<name>` when `root_uri` is set |
| `memory` (`MemoryStore`) | `memory://<schema>/<name>` — process-local, for tests and dry runs |

## Table inventory

| Table | Declared in `LAYER_TABLES` | Written when |
| --- | --- | --- |
| `bronze/synthetic_cohort` | yes | Every run; also copied to `<run_dir>/cohort.parquet` |
| `bronze/protocol_definitions` | yes | Every run; one row with the full protocol JSON plus `sim_run_id` |
| `bronze/llm_raw_traces` | yes | When tracking is enabled, `tracking.trace_path` is set and the run produced persona spans |
| `silver/patient_states` | yes | Every run |
| `silver/adverse_events` | yes | When the cohort produced at least one adverse event; on every backend |
| `silver/protocol_deviations` | yes | When at least one patient discontinued |
| `silver/screen_failures` | yes | When the eligibility criteria excluded at least one patient |
| `gold/arm_summaries` | yes | Every run |
| `gold/endpoint_comparisons` | yes | Every run |
| `gold/safety_summary` | yes | Every run |
| `gold/stopping_rule_evaluations` | yes | Every run |
| `gold/run_manifest` | yes | Every run |
| `gold/lineage_edges` | yes | Every run |

Every Gold write adds `sim_run_id` to the frame before writing, and Gold writes use `mode="append"`,
so a lake directory accumulates runs and reads must be scoped by `run_id` when a single trial is
meant.

## `silver/patient_states` — the 50-column contract

`SILVER_COLUMNS` is a tuple of `(name, type)` pairs; `SILVER_COLUMN_NAMES` is derived from it and
`PatientStateObservation.as_row()` returns a dict in exactly that order. The pandas writer
(`engine/partition.py::rows_to_frame`, dtypes from `PANDAS_DTYPES`), the Spark `StructType`
(`engine/spark_runner.py::silver_struct_type`, types from `DTYPE_MAP`) and the Delta writer all derive
from it, which is what keeps a laptop run and a cluster run on one schema.

Type mapping used by the writers: `string` → pandas `object` (NaN → `""`) / Spark `StringType`;
`double` → `float64` / `DoubleType`; `int` → `int64` / `IntegerType`; `long` → `int64` / `LongType`;
`bool` → `bool` / `BooleanType`.

| # | Column | Type | Meaning |
| --- | --- | --- | --- |
| 1 | `observation_id` | string | `f"{patient_id}:{epoch:03d}"` — stable row key |
| 2 | `sim_run_id` | string | `RUN-<UTC stamp>-<hash6>` or a caller-supplied id |
| 3 | `protocol_id` | string | `TrialProtocol.protocol_id` |
| 4 | `protocol_version` | string | Defaults to `PROTOCOL_SCHEMA_VERSION = "1.0.0"` |
| 5 | `patient_id` | string | Synthetic id, `PT-<hash10>` |
| 6 | `cohort_id` | string | `COHORT-001` … assigned round-robin |
| 7 | `site_id` | string | Site sampled from the population priors |
| 8 | `arm_id` | string | Randomised arm |
| 9 | `arm_label` | string | Human label from `ArmSpec.label` |
| 10 | `epoch` | int | 0 = untreated baseline, 1..N = dosing epochs |
| 11 | `time_hours` | double | `epoch * epoch_duration_hours` |
| 12 | `dose_mg` | double | Dose actually administered (0 for control or a hold) |
| 13 | `plasma_conc_mg_l` | double | `ExposureMetrics.c_avg_mg_l`, 6 dp |
| 14 | `auc_epoch_mg_h_l` | double | `F * dose / CL` for the epoch, 6 dp |
| 15 | `cumulative_exposure` | double | Running sum of `auc_epoch_mg_h_l` |
| 16 | `sbp` | double | Predicted systolic BP (mmHg), placebo + progression + noise included |
| 17 | `dbp` | double | Predicted diastolic BP (mmHg) |
| 18 | `hr` | double | Predicted heart rate (bpm) |
| 19 | `qtc_ms` | double | Predicted QTc (ms) |
| 20 | `alt_u_l` | double | Predicted ALT (U/L) |
| 21 | `ast_u_l` | double | Predicted AST (U/L) |
| 22 | `creatinine_mg_dl` | double | Predicted creatinine, scaled by the eGFR ratio |
| 23 | `egfr` | double | Predicted eGFR, floored at 5.0 |
| 24 | `sbp_change` | double | `sbp - profile.baseline_sbp`, 2 dp |
| 25 | `dbp_change` | double | `dbp - profile.baseline_dbp` |
| 26 | `hr_change` | double | `hr - profile.baseline_hr` |
| 27 | `biomarker_composite` | double | Weighted composite (BP, HR, QTc, ALT ratio); higher is better |
| 28 | `responder` | bool | Set only at the responder endpoint's epoch; false elsewhere |
| 29 | `worst_ctcae_grade` | int | Max CTCAE grade in the row's events (0 if none) |
| 30 | `n_adverse_events` | int | Length of the decoded `adverse_events_json` after LLM merging |
| 31 | `adverse_events_json` | string | JSON array of event objects |
| 32 | `symptoms_json` | string | JSON array of parsed `SymptomReport` objects |
| 33 | `symptom_summary` | string | `term (G<n>)` joined by `;`, sorted by descending grade, 480-char cap |
| 34 | `discontinued` | bool | True from the epoch a discontinuation rule fires, and later |
| 35 | `discontinuation_reason` | string | `CTCAE grade <n> adverse event` or the withdrawal reason |
| 36 | `adherence_intent` | string | `continue` / `unsure` / `discontinue` from the persona answer |
| 37 | `llm_used` | bool | True when a persona response was merged into this row |
| 38 | `llm_provider` | string | Provider name from `LLMResponse.provider` |
| 39 | `llm_model` | string | Model id from `LLMResponse.model` |
| 40 | `llm_latency_ms` | double | Provider latency (one of the two non-deterministic columns) |
| 41 | `llm_tokens_in` | int | Prompt tokens |
| 42 | `llm_tokens_out` | int | Completion tokens |
| 43 | `llm_cache_hit` | bool | True when served from `LLMResponseCache` |
| 44 | `llm_attempts` | int | Attempt count reported by `ResilientLLMClient` |
| 45 | `llm_error` | string | Typed error label; empty on success |
| 46 | `prompt_hash` | string | `stable_hash(system, user, length=16)` of the exact prompt |
| 47 | `physiology_model_version` | string | e.g. `mechanistic-v1`, `ridge-residual-v1-<digest8>` |
| 48 | `physiology_backend` | string | `mechanistic` or `ridge` |
| 49 | `rng_seed` | long | Master seed; per-draw seeds are derived, never stored individually |
| 50 | `observation_ts` | string | ISO-8601 UTC timestamp captured once per agent (the second non-deterministic column) |

Two reading notes that follow from the implementation:

- `adherence_intent` is only populated on narrated rows. Non-narrated epochs keep the default
  `"continue"`, so the column must not be read as "the patient agreed to continue" outside narrated
  rows. `tests/test_agents.py::test_persona_adherence_intent_reaches_the_silver_row` covers the
  populated case.
- `observation_ts` is per-agent, not per-epoch: `PatientPersonaAgent.__init__` captures it once and
  every epoch row of that patient carries the same value. Both non-deterministic columns are dropped
  by `engine/partition.py::comparable_rows` before cross-engine comparison.

## JSON-encoded payload columns and why

Parquet and Delta store scalars; dicts, lists and tuples in an object column break the writers on some
engines. `storage/base.py::sanitise_for_parquet()` therefore serialises any nested value in an object
column deterministically (`json.dumps(value, sort_keys=True, default=str)`) before every write, on
every backend. The value survives a round trip through `json.loads`.

| Column | Shape |
| --- | --- |
| `silver.patient_states.adverse_events_json` | Array of `{ae_id, patient_id, arm_id, epoch, term, soc, ctcae_grade, serious, relatedness, predicted_probability, reported_verbatim, source}` |
| `silver.patient_states.symptoms_json` | Array of `{term, ctcae_grade, verbatim, source}` (max 5 per row after parsing) |
| `gold.arm_summaries.extra` | `{is_control, responder_ci_low, responder_ci_high, grade3_plus_ci_low, grade3_plus_ci_high}` — scalar CIs only, because a nested CI object would not survive the writer |
| `gold.safety_summary.grade_distribution` | `{"1": n, "2": n, …}` grade counts for the arm × term |
| `gold.lineage_edges.details_json` | Edge metadata, e.g. protocol or model digests |
| `bronze.protocol_definitions` | The protocol document; its nested blocks (`drug`, `emax`, `ae_models`, `endpoints`) are JSON-encoded by the same helper |

`sanitise_for_parquet` leaves scalar columns untouched; `tests/test_storage.py::test_nested_values_are_json_encoded` and `::test_sanitise_for_parquet_leaves_scalars_alone` pin both halves of that behaviour.

## Other Silver tables

| Table | Columns |
| --- | --- |
| `silver/adverse_events` | The exploded long table (`AE_COLUMNS`, 12): `ae_id`, `patient_id`, `arm_id`, `epoch`, `term`, `soc`, `ctcae_grade`, `serious`, `relatedness`, `predicted_probability`, `source`, `reported_verbatim`, plus `sim_run_id` |
| `silver/protocol_deviations` | `patient_id`, `cohort_id`, `arm_id`, `epoch`, `discontinuation_reason`, `reason`, `sim_run_id` — one row per discontinued patient |
| `silver/screen_failures` | `patient_id`, `cohort_id`, `reason`, `age`, `egfr`, `alt_u_l`, `comorbidities`, `sim_run_id` — one row per screened-out patient |

`extract_adverse_events()` tolerates malformed payloads: unparseable JSON and non-dict entries are
skipped, `ctcae_grade` falls back to 1, `serious` to `False` and `predicted_probability` to `0.0`, so
one bad row cannot fail an analysis.

## Bronze: the cohort contract

`bronze/synthetic_cohort` is the screening population with `sim_run_id` added. `COHORT_COLUMNS` has
**30 columns**: `patient_id`, `cohort_id`, `site_id`, `arm_id` (empty until randomisation), `enrolled`, `age`, `sex`, `weight_kg`, `height_cm`, `bmi`, `baseline_sbp`, `baseline_dbp`, `baseline_hr`, `egfr`, `alt_u_l`, `ast_u_l`, `creatinine_mg_dl`, `comorbidities_json`, `concomitant_meds_json`, `medical_history`, `smoking`, `alcohol_units_week`, `ancestry`, `cyp2d6`, `cyp3a4`, `hla_b_57_01`, `hla_dq2_2`, `adrb1_arg389gly`, `ace_dd`, `slco1b1_decreased`.

Notes:

- The comorbidity and medication lists are JSON arrays in `*_json` columns, for the same reason as above.
- `SparkEngine._to_spark()` appends a transient `partition_key` column so `applyInPandas` can group cohorts; it is not part of the persisted Bronze contract.
- `frame_to_profiles` / `profiles_to_frame` implement the round trip with tolerant parsing and documented defaults for missing values (age 55, weight 75 kg, eGFR 90, ALT 25 U/L, …), covered by `tests/test_cohort.py::test_serialisation_round_trip`.

`bronze/protocol_definitions` holds one row per run: `TrialProtocol.model_dump(mode="json")` plus
`sim_run_id`. `bronze/llm_raw_traces` holds the persona spans of the run
(`TraceStore.as_rows(run_id=…)`) and is empty when tracking is disabled or nothing was narrated.

## Gold tables

### `gold/arm_summaries`

One row per arm from `ArmSummary`, plus `sim_run_id`: `arm_id`, `label`, `n_patients`,
`n_observations`, `dose_mg`, `mean_sbp_change`, `sd_sbp_change`, `mean_dbp_change`,
`mean_hr_change`, `responder_rate`, `ae_rate`, `grade3_plus_rate`, `sae_rate`, `mortality_rate`,
`mean_alt_ratio`, `discontinuations` and the JSON `extra` column with Wilson intervals.

### `gold/endpoint_comparisons`

One row per treatment arm × endpoint from `ComparisonResult`, plus `sim_run_id`: `endpoint`,
`arm_id`, `control_arm_id`, `metric`, `effect_estimate`, `ci_low`, `ci_high`, `p_value`, `test`,
`n_treatment`, `n_control`, `mcid`, `meets_mcid`, `q_value` (null for the primary endpoint). The
statistics behind each field are in [Statistics-and-Readouts](Statistics-and-Readouts).

### `gold/safety_summary`

One row per arm × term, sorted by descending rate then term: incidence (`rate`, `control_rate`,
`risk_difference`), the Newcombe interval (`rd_ci_low`, `rd_ci_high`), `p_value` (Fisher exact),
`q_value` (Benjamini-Hochberg across terms), severity counts (`grade3_plus`, `grade5`, `serious`),
`llm_reported_patients`, `mean_predicted_probability`, the JSON `grade_distribution` and `sim_run_id`.

### `gold/stopping_rule_evaluations`

One row per stopping rule × arm × epoch from `StoppingRuleEvaluation` plus `sim_run_id`: `rule_id`,
`epoch`, `arm_id`, `metric`, `observed`, `threshold`, `comparator`, `triggered`, `action`,
`n_at_risk`. Metrics are cumulative up to and including `epoch`.

### `gold/run_manifest`

A single-row frame built from `SimulationProvenance.as_dict()` plus `sim_run_id`. Its fields group as:

| Group | Fields |
| --- | --- |
| Identity | `sim_run_id`, `protocol_id`, `protocol_digest`, `protocol_version`, `package_version`, `git_revision` |
| Engine | `engine_backend`, `spark_version`, `master_url`, `seed`, `n_patients`, `n_cohorts`, `n_epochs` |
| Model | `physiology_model_version`, `physiology_model_digest`, `physiology_backend` |
| LLM | `llm_provider`, `llm_model`, `llm_temperature`, `llm_mode`, `total_llm_calls`, `llm_cache_hits`, `total_tokens_in`, `total_tokens_out` |
| Storage | `storage_backend`, `silver_location` |
| Timing | `started_at`, `finished_at`, `duration_seconds`, `notes` |

### `gold/lineage_edges`

`LineageTracker.to_frame()` produces exactly `LINEAGE_COLUMNS` — `source`, `target`, `relation`,
`agent`, `run_id`, `details_json`, `created_at` — plus `sim_run_id` added by the pipeline. Node ids
look like `agents.protocol`, `bronze.synthetic_cohort`, `silver.patient_states`, `model:<version>`,
`report.trial_report`; relations include `produces`, `parameterises`, `derives_from`, `predicts` and
`summarised_by`. `LineageTracker.to_mermaid()` renders the same graph as a Mermaid `flowchart LR`
source, which is embedded in the report and shown on the dashboard.

## The run manifest file

Alongside the Gold table there is a second artefact: `<output_dir>/<run_id>/run_manifest.json`,
written at the end of `TrialSimulationPipeline.run()`. It is the full replay document:

| Key | Content |
| --- | --- |
| `run_id`, `silver_schema_version`, `package_version`, `git_revision`, `created_at` | Build identity |
| `provenance` | The `SimulationProvenance` dict above |
| `protocol`, `config` | Full protocol JSON and full `SimulationConfig` (engine, llm, ml, storage, tracking) |
| `cohort` | `cohort_summary(enrolled)`: means, ancestry distribution, PM/HLA fractions, digest |
| `screening`, `allocation` | Screen-failure summary and per-arm counts |
| `estimate` | `cohort_size_estimate()`: rows, LLM calls, Spark partitions, epochs |
| `engine` | Resolved plan, engine stats, backend |
| `storage` | Backend, Silver `WriteResult`, Gold table locations, Bronze result |
| `environment` | `EnvironmentReport.as_dict()` |
| `traces` | `TraceStore.summary(run_id=…)` |
| `analysis_overview`, `report` | Headline metrics and report artefact paths |
| `cdisc` | Export directory, dataset paths, define path, row counts |
| `lineage`, `lineage_graph`, `lineage_mermaid` | Lineage summary, graph and Mermaid source |
| `protocol_warnings` | Output of `ProtocolAgent.validate()` |
| `replay` | Suggested command, seed and protocol digest |

The run directory also contains `cohort.parquet`, `silver_observations.parquet`,
`report/trial_report.{md,html,json}` and, when `export_cdisc` is true, `cdisc/*.csv` plus
`cdisc/define.json`.

## Versioning and `_manifest.json`

`LocalVersionedStore` gives Delta-style time travel without a JVM. Layout:

```text
<local_root>/<schema>/<table>/_manifest.json
<local_root>/<schema>/<table>/_version=000001/part-00000.parquet
<local_root>/<schema>/<table>/_version=000002/arm_id=placebo/part-00000.parquet   # when partitioned
```

Every write creates a new immutable `_version=NNNNNN` directory and appends one entry to
`_manifest.json`:

| Manifest key | Meaning |
| --- | --- |
| `version` | 1-based, monotonically increasing per table |
| `timestamp` | UTC ISO-8601 write time |
| `run_id` | Run that produced the version |
| `mode` | `append` or `overwrite` |
| `rows`, `columns` | Row count and column list of the version |
| `partition_by` | Hive partition columns used for this write |
| `path` | Version directory |
| `operation` | `APPEND` or `WRITE` |
| `replaces_versions` | Present on an `overwrite`: the versions it shadows |

An `overwrite` does **not** delete history: it writes a new version and records what it replaces,
while `read()` without arguments returns the *effective* state (every version after the last
overwrite). `tests/test_storage.py::test_overwrite_still_keeps_history` asserts both halves.

Retention is bounded by `storage.time_travel_versions_kept` (default 32; `0` disables trimming) and
can be reclaimed explicitly with `vacuum(table, keep=2)`, which deletes older version directories and
rewrites the manifest.

The manifest is a JSON list; a corrupt or non-list manifest raises `StorageError` with the path instead of being silently ignored.

## Time-travel semantics

| Call | Local (`LocalVersionedStore`) | Delta (`DeltaStore`) |
| --- | --- | --- |
| `read(table)` | Latest effective state | Current table state |
| `read(table, version=n)` / `read_as_of(table, n)` | Exact point-in-time read; raises `StorageError` if the version is unknown | Delta reader option `versionAsOf` |
| `read(table, run_id=…)` | Concatenates only versions written by that run; raises if none match | Client-side filter on `sim_run_id` |
| `history(table, limit=…)` | Newest-first manifest entries (the `DESCRIBE HISTORY` equivalent) | `DESCRIBE HISTORY <table> LIMIT n`, normalised |
| `list_tables()` | Globs `*/_manifest.json` | Spark catalog / path |
| `read_spark(table)` | n/a | Lazy DataFrame, for tables too large to collect |
| `optimize(table, zorder_by=[…])` | n/a | `OPTIMIZE … ZORDER BY (…)`, best effort |

Partitioned writes are read back as a dataset rather than file by file, because Hive-style
partitioning stores `arm_id` in the directory names and a per-file read would silently lose the
column (`tests/test_storage.py::test_partitioned_write_preserves_partition_columns`).

From the CLI:

```bash
insilico-trial time-travel --table silver/patient_states --history
insilico-trial time-travel --table silver/patient_states --version 1 --where "sbp > 140" --limit 20
insilico-trial time-travel --table silver/patient_states --run-id RUN-20260101T000000-ABCDEF
insilico-trial time-travel --table gold/arm_summaries --history --json
insilico-trial report --run artifacts/<RUN-ID> --format markdown --format html
```

### Schema versions

| Constant | Value | Where it matters |
| --- | --- | --- |
| `SILVER_SCHEMA_VERSION` | `1.0.0` | Embedded in `run_manifest.json` so a historical read stays interpretable after a column change |
| `PROTOCOL_SCHEMA_VERSION` | `1.0.0` | Checked by the Protocol Agent; a mismatch is a warning, not a failure |
| `CONTEXT_SCHEMA_VERSION` | `1.0.0` | `engine/context.py` rejects a worker payload from a different version rather than guessing |

## Export formats

| Format | Artefact | Written by |
| --- | --- | --- |
| Parquet / Delta | `bronze/*`, `silver/*`, `gold/*` tables | `storage/*` via the pipeline |
| Parquet files | `cohort.parquet`, `silver_observations.parquet` | `pipeline._write_bronze()`, run directory |
| JSON | `run_manifest.json`, `report_payload.json` | Pipeline end, MLflow artefact upload |
| Markdown / HTML / JSON report | `report/trial_report.{md,html,json}` | `ReportBuilder.write()` |
| CSV + JSON data definition | `cdisc/{dm,ex,vs,ae,adsl,advs,adae}.csv`, `cdisc/define.json` | `reporting/cdisc.py::export_cdisc()` when `export_cdisc` is true |
| JSONL | LLM trace spans (`tracking.trace_path`) and the LLM response cache (`llm.cache_path`) | `mlflow_tracking/tracing.py`, `llm/cache.py` |
| JSON | Physiology model artifact (`ml.model_path`) | `RidgeResidualHead.save()` / `train-physiology` |

The CDISC-inspired datasets are documented variable by variable in
[Statistics-and-Readouts](Statistics-and-Readouts); the module is explicit that this is the structure
of a submission package, not a substitute for one.

## Read this before querying a lake

- Silver and Gold accumulate across runs by design; filter `sim_run_id = '<run id>'` (or read with `run_id=…`) unless the question is explicitly cross-run.
- `mode="append"` is the shipped default (`storage.write_mode`); an `overwrite` run still leaves older versions readable.
- Partitioning defaults to `arm_id` (`storage.delta_partition_by`); changing it between runs produces a mixed-layout table, remedied by `OPTIMIZE` on Delta or a rewrite.
- Two columns legitimately differ between two same-seed runs: `observation_ts` and `llm_latency_ms`. Everything else is reproducible — see [Reproducibility](Reproducibility).
