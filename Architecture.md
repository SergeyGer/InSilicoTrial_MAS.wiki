# Architecture

> **Audience** · developers, architects
> **Answers** · components, engines, storage and deployment shape
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

This page describes the layering of InSilicoTrial MAS end to end at package version
`1.0.0` (`src/insilico_trial_mas/version.py`): entry points, orchestration, the agent
layer, the execution engines, storage, governance and reporting. Every class, module and
constant named here exists in the repository; the closing section indexes the tests that
demonstrate the claims. The system simulates a randomised clinical trial over a fully
synthetic cohort — a trial-design decision-support tool, not a source of clinical
evidence ([Ethics-and-Limitations](Ethics-and-Limitations)).

---

## 1. Component diagram

Layers are drawn in dependency order. The engine boundary is the only place where the
execution strategy changes.

```mermaid
flowchart TB
    subgraph Edge["Entry points"]
        CLI["cli.py: 12 subcommands"]
        JOB["Databricks job: databricks.yml, resources/jobs.yml"]
        NB["notebooks/insilico_trial_demo.ipynb"]
        STUDIO["ui/studio.py: stdlib HTTP server"]
    end

    subgraph Config["Configuration"]
        CFG["config.py SimulationConfig + YAML/env"]
        PROTO["schemas.py TrialProtocol"]
    end

    subgraph Agents["Agent layer"]
        PA["ProtocolAgent"] --> PPA["PatientPersonaAgent"]
        PPA --> BA["BiostatisticianAgent"]
    end

    subgraph Core["Simulation core"]
        COH["cohort/generator.py"] --> PA
        ML["ml/* PK/PD, physiology, registry"] --> PPA
        LLM["llm/* ResilientLLMClient"] --> PPA
        REP["reproducibility.py rng_for"] --> PPA
        PPA --> ENG["engine/* sequential | local | spark"]
    end

    subgraph Gov["Persistence, governance, tracking"]
        ENG --> ST["storage/* local | delta | memory"]
        LIN["governance/* namespace, lineage"]
        TRK["mlflow_tracking/* tracker + TraceStore"]
    end

    subgraph Out["Orchestration and deliverables"]
        PIPE["pipeline.py TrialSimulationPipeline"]
        RPT["reporting/* report, cdisc"]
        DASH["ui/dashboard.py dashboard.html"]
    end

    CLI --> PIPE
    JOB --> PIPE
    NB --> PIPE
    STUDIO --> PIPE
    PIPE --> CFG
    PIPE --> PROTO
    PIPE --> COH
    ST --> BA
    BA --> RPT
    PIPE --> LIN
    PIPE --> TRK
    PIPE --> DASH
```

---

## 2. The ten layers

`docs/ARCHITECTURE.md` declares the stack; this table is the same list with the module
paths a reader needs in order to navigate the source.

| # | Layer | Modules | Responsibility |
| --- | --- | --- | --- |
| 1 | Schemas | `schemas.py`, `version.py`, `errors.py` | Pydantic boundary models (`TrialProtocol`, `DrugSpec`, `AEProbabilityModel`), `slots` dataclasses on the hot path, and the Silver column contract `SILVER_COLUMNS` (50 columns). |
| 2 | ML | `ml/pk_pd.py`, `ml/physiology.py`, `ml/training.py`, `ml/registry.py` | One-compartment PK with first-order absorption and closed-form repeated-dose superposition, Emax PD, logistic adverse-event models, ridge residual head, model resolution. |
| 3 | LLM | `llm/base.py`, `prompts.py`, `offline.py`, `langchain_provider.py`, `cache.py`, `rate_limit.py`, `resilient.py`, `factory.py` | Provider abstraction, persona prompt and JSON parsing, offline deterministic provider, resilience stack. |
| 4 | Agents | `agents/base.py`, `protocol_agent.py`, `patient_agent.py`, `biostatistician_agent.py` | The three roles plus the immutable `AgentContext`. |
| 5 | Engine | `engine/base.py`, `partition.py`, `sequential_runner.py`, `local_runner.py`, `spark_runner.py`, `factory.py`, `context.py`, `runtime.py`, `checklist.py` | Backend selection, batch/partition entry points, per-worker runtime caching. |
| 6 | Storage | `storage/base.py`, `local_store.py`, `delta_store.py`, `factory.py` | `BaseStore` interface, versioned Parquet, Delta Lake, in-memory store. |
| 7 | Governance and tracking | `governance/namespace.py`, `governance/lineage.py`, `mlflow_tracking/tracker.py`, `mlflow_tracking/tracing.py` | Unity Catalog naming and grants, agent-level lineage graph, MLflow tracking, span-level LLM traces. |
| 8 | Reporting | `reporting/report.py`, `reporting/cdisc.py`, `templates/report.md.j2`, `templates/report.html.j2` | Jinja2 Markdown/HTML/JSON report with an embedded disclaimer, plus a CDISC-inspired SDTM/ADaM subset export. |
| 9 | Pipeline | `pipeline.py` | The single definition of one simulation run. |
| 10 | CLI | `cli.py` | Twelve subcommands driving the same code path as the job and the notebook. |

Outside that stack but part of the package: `cohort/` (generation and the cohort
serialisation contract), `async_utils.py` (`run_sync`, `gather_bounded`), `config.py`,
`credentials.py`, `logging_utils.py`, `ui/` and `templates/`. Dependencies point downward,
with one documented exception: `engine/runtime.py` builds the protocol agent and the LLM
client for a worker process so that a worker can be initialised from a JSON payload alone.

---

## 3. Entry points

Four surfaces reach the same orchestration object. They differ only in how they pass
configuration and how they report progress.

| Entry point | File | How it starts a run | Progress reporting |
| --- | --- | --- | --- |
| CLI | `src/insilico_trial_mas/cli.py` (entry point `insilico-trial = insilico_trial_mas.cli:main`) | `insilico-trial simulate` / `demo`, building a `SimulationConfig` from YAML plus flags | Line-oriented summary; `--json` prints the run summary |
| Databricks job | `databricks.yml`, `resources/jobs.yml` | Three tasks: `validate_protocol`, `simulate_trial`, `train_physiology_model` | Cluster logs and the MLflow run |
| Notebook | `notebooks/insilico_trial_demo.ipynb` | `TrialSimulationPipeline(config, protocol).run()` in cell 3 | In-cell `print`/`display` |
| Studio | `src/insilico_trial_mas/ui/studio.py` | `StudioState.submit()` → daemon thread → `TrialSimulationPipeline.run(progress=...)` | `progress(phase, fraction)` callback, polled by the browser every 1500 ms |

The twelve subcommands are `env-check`, `validate-protocol`, `generate-cohort`,
`simulate`, `report`, `time-travel`, `lineage`, `traces`, `train-physiology`, `dashboard`,
`studio` and `demo`, and every one accepts `--json`. `simulate` additionally accepts
`--engine {auto,sequential,local,spark}`, `--llm-mode {off,sample,triggered,all}`,
`--llm-provider {offline,mock,bedrock,openai,langchain}`, `--storage {local,delta,memory}`,
`--run-id` and `--offline`, which forces the deterministic provider regardless of profile.

---

## 4. `pipeline.py` — the single definition of a run

`TrialSimulationPipeline.run(*, run_id=None, force_offline=False, progress=None)`
performs every side effect of a run, in order, because the audit trail depends on that
order. The module docstring numbers the steps 1–9: **(1)** load and validate the protocol
(Protocol Agent), **(2)** generate the synthetic screening population, **(3)** screen and
randomise (Protocol Agent) into Bronze, **(4)** resolve the physiology model and build the
run context, **(5)** execute the agents on the selected engine into Silver, **(6)** analyse
(Biostatistician Agent) into Gold plus report artefacts, **(7)** export the CDISC-inspired
datasets, **(8)** log parameters, metrics, artefacts and the trace summary to MLflow, and
**(9)** write the run manifest that makes the run replayable.

For an operational view, those nine steps group into six stages. The grouping is a
presentation of the numbered steps above; the phase names are the exact strings passed
to the progress callback.

| Stage | Pipeline steps | Progress phase (fraction) | Principal outputs |
| --- | --- | --- | --- |
| 1. Protocol and cohort | 1–2 | `protocol` (0.02), `cohort` (0.05) | Validated `TrialProtocol`, synthetic screening population, protocol warnings |
| 2. Screening and randomisation | 3 | `screening` (0.10) | `bronze/synthetic_cohort`, `bronze/protocol_definitions`, allocation table |
| 3. Model resolution and context | 4 | — | `AgentContext` (JSON-serialisable), `engine_plan` record |
| 4. Agent execution | 5 | `simulate` (0.15), `silver-write` (0.75) | `silver/patient_states`, `silver/adverse_events`, `silver/protocol_deviations`, `silver/screen_failures` |
| 5. Analysis and reporting | 6 | `analysis` (0.82), `report` (0.88) | Gold tables, `report/trial_report.{md,html,json}`, dashboard payload |
| 6. Exports, tracking, manifest | 7–9 | `gold` (0.92), `tracking` (0.95), `dashboard` (0.97), `done` (1.0) | `cdisc/`, MLflow run, `run_manifest.json`, `silver_observations.parquet`, `report/dashboard.html` |

Details that matter operationally:

* The run id defaults to `RUN-<UTC timestamp>-<6 hex chars>` where the suffix is
  `stable_hash(protocol_id, seed, timestamp, length=6)`; an explicit `--run-id` makes a
  re-run addressable, which is what a reproducibility check needs.
* `config.epochs` overrides the protocol's epoch count when non-zero. A run with zero
  eligible patients raises `SimulationError` before any engine work; a run that produces
  no observations raises after the Silver write.
* Derived Silver tables are written on every storage backend, not only Delta, so a laptop
  run and a cluster run expose the same contract. The dashboard is generated after the
  manifest and recorded back into it; a dashboard failure only logs a warning.

---

## 5. Sequence of one run

```mermaid
sequenceDiagram
    autonumber
    participant U as CLI / job / notebook / Studio
    participant P as TrialSimulationPipeline
    participant PR as ProtocolAgent
    participant ST as BaseStore
    participant EN as Engine
    participant PP as PatientPersonaAgent
    participant BS as BiostatisticianAgent

    U->>P: run(run_id, force_offline, progress)
    P->>P: load_protocol + output_dir + inspect_environment
    P->>PR: validate() -> warnings (hard errors raise)
    P->>PR: plan(cohort) = generate + screen + randomize
    PR-->>P: ScreeningOutcome + AllocationOutcome
    P->>ST: write bronze/synthetic_cohort + protocol_definitions
    P->>P: load_physiology_model + RunSpec.to_context() + engine_plan()
    P->>EN: create_engine(context), then run(cohort_frame, run_id)
    EN->>PP: simulate_batch_async over partitions/batches
    PP->>PP: exposure, physiology, AE sampling, optional narration
    PP-->>EN: Silver rows per patient-epoch
    EN-->>P: EngineResult(rows | dataframe, stats)
    P->>ST: write silver/patient_states (append, versioned)
    P->>ST: write silver/adverse_events, protocol_deviations, screen_failures
    P->>P: _materialise() -> pandas Silver frame
    P->>BS: analyze(observations, screening, allocation, quality)
    BS-->>P: AnalysisResult (arms, comparisons, safety, stopping rules)
    P->>ST: write report/trial_report.* and gold/* + run_manifest
    P->>P: export_cdisc(), MLflow logging, run_manifest.json, dashboard
    P-->>U: RunResult
```

---

## 6. The agent layer

All three agents derive from `BaseAgent` (`agents/base.py`) and share one immutable
`AgentContext` (`run_id`, `protocol`, `config`, `arm_by_patient`, `seed`, `model_path`,
`model_digest`, `model_version`, `total_epochs`, `created_at`, `extra`).
`AgentContext.arm_of()` falls back to the first arm when a patient has no allocation,
which keeps a partially specified cohort frame runnable.

| Agent | Class | Role string | Methods |
| --- | --- | --- | --- |
| Protocol Agent | `ProtocolAgent` (`agents/protocol_agent.py`) | `protocol` | `validate()` returns warnings and raises `ProtocolValidationError` on hard errors; `screen()` applies `EligibilityCriteria` and records a reason token per screen failure; `randomize()` allocates deterministically by stratified permuted block and emits an allocation table; `directive()` issues one `DoseDirective` per patient-epoch with `time_hours = epoch * epoch_duration_hours`; `protocol_deviation()` records dose holds and discontinuations; `plan()` = validate + screen + randomize. |
| Synthetic Patient Persona Agent | `PatientPersonaAgent` (`agents/patient_agent.py`) | `patient` | Per patient and epoch: fetch the directive, compute exposure, predict physiology through `runtime.model`, sample graded adverse events, optionally narrate through the LLM, apply adherence rules, emit one `PatientStateObservation`. `run()` returns a `PatientRunOutcome`. |
| Biostatistician Agent | `BiostatisticianAgent` (`agents/biostatistician_agent.py`) | `biostatistician` | `analyze()` returns an `AnalysisResult`: per-arm summaries, treatment-versus-control comparisons, CTCAE safety tabulation, DSMB stopping-rule evaluations, safety alerts, demographics, dose-response, CONSORT-style cohort flow and a data-quality audit. |

The statistics primitives live in `stats/estimators.py` and are implemented in-house (no
SciPy dependency), so a readout is identical everywhere ([Agents](Agents), [Statistics-and-Readouts](Statistics-and-Readouts)).

---

## 7. The engine layer — the one real seam

`BaseEngine` (`engine/base.py`) is the interface: `run(cohort_frame, *, run_id=None) ->
EngineResult`, plus `close()` and `describe()`. `EngineResult` carries `backend`,
`n_patients`, `n_rows`, either `rows` (a materialised list of Silver row dicts) or
`dataframe` (a lazily evaluated Spark DataFrame), plus `stats`, `runtime_info` and
`duration_seconds`; `is_materialised()` reports which representation is set.

Every backend enters the agent code through the same functions in `engine/partition.py`
(`simulate_batch_async`, `simulate_batch`, `simulate_frame`, `make_map_batch_fn`,
`make_cohort_batch_fn`); keeping that boundary thin is what makes the cross-engine
determinism test meaningful. Worker initialisation happens once per process in
`engine/runtime.py` (`WorkerRuntime.create`, `get_runtime` under a locked cache), and the
driver-to-worker contract is the JSON payload from `engine/context.py` (`CONTEXT_SCHEMA_VERSION`).

Backend selection is centralised in `engine/factory.py` (`resolve_backend`,
`available_backends`, `create_engine`, `engine_plan`). With `strict_engines: true` — the
default — a requested but unavailable backend raises `SimulationError` rather than
degrading silently. See [Engines-and-Scaling](Engines-and-Scaling).

---

## 8. Storage and the medallion contract

`storage/base.py` defines `BaseStore` (`table_location`, `write`, `read(version=...,
run_id=...)`, `history`, `exists`, `latest_version`) and `WriteResult`, with three
implementations:

| Backend | Class | Version semantics |
| --- | --- | --- |
| `local` | `LocalVersionedStore` (`storage/local_store.py`) | `<root>/<schema>/<table>/_version=NNNNNN/` plus `_manifest.json`; every write appends an immutable version; `read(version=n)` is a point-in-time read, `history()` mirrors `DESCRIBE HISTORY`, `vacuum(table, keep=2)` prunes. |
| `delta` | `DeltaStore` (`storage/delta_store.py`) | Real Delta tables with `versionAsOf`, `DESCRIBE HISTORY`, `OPTIMIZE`/`ZORDER BY`, three-part Unity Catalog names or `<root_uri>/<schema>/<name>` in path mode. |
| `memory` | `MemoryStore` (`storage/factory.py`) | Versioned in-memory store with the same interface; used by tests and by the reproducibility script. |

The Medallion flow produced by one run is:

```mermaid
flowchart LR
    A["Protocol YAML"] --> B["bronze/protocol_definitions"]
    A --> C["CohortGenerator"] --> D["ProtocolAgent screen + randomize"]
    D --> E["bronze/synthetic_cohort"]
    M["ml.registry.load_physiology_model"] --> F
    E --> F["Engine: Patient Persona agents"]
    F --> P["bronze/llm_raw_traces"]
    F --> G["silver/patient_states"]
    G --> H["silver/adverse_events, protocol_deviations, screen_failures"]
    G --> I["BiostatisticianAgent.analyze"]
    I --> J["gold/*: arm_summaries, endpoint_comparisons, safety_summary, stopping_rule_evaluations, run_manifest, lineage_edges"]
    I --> K["report/trial_report.md | .html | .json, cdisc/*.csv"]
```

The naming for those logical keys is owned by `governance/namespace.py`
(`UnityCatalogNamespace.from_storage_config`, `LAYER_TABLES`, `ddl_statements`,
`grants_summary`); not every declared table is written by every run ([Data-Model](Data-Model)).

---

## 9. Governance and lineage

`LineageTracker(run_id, created_at=...)` records nodes of kind `table | artifact | agent |
model | report` and directed edges. The pipeline records, among others,
`agents.protocol -> bronze.synthetic_cohort (produces)`,
`bronze.synthetic_cohort -> silver.patient_states (derives_from)`,
`model:<version> -> silver.patient_states (predicts)` and
`silver.patient_states -> report.trial_report (summarised_by)`. `upstream()`/`downstream()`
traverse cycle-safely, `to_frame()` produces the `LINEAGE_COLUMNS` table, `to_mermaid()`
renders a `flowchart LR`, and `summary()` counts nodes, edges, kinds and agents. The CLI
exposes it as `insilico-trial lineage --run <dir> --format {summary,mermaid,json,edges}`.

Unity Catalog privileges are expressed per agent role — a Protocol Agent principal on
Bronze, a Patient Agent principal on Silver, a Biostatistician principal on Gold, and a
read-only `simulation_readers` principal on Gold — mirroring `terraform/unity_catalog.tf`.
See [Security](Security).

---

## 10. Reporting and deliverables

Under `<output_dir>/<RUN-ID>/`, a completed run produces:

| Artefact | Written by | Notes |
| --- | --- | --- |
| `run_manifest.json` | `pipeline.run()` | The replay contract: provenance, protocol, config, cohort, screening, allocation, cost estimate, engine plan and stats, storage, environment, traces, analysis overview, report, CDISC, lineage, protocol warnings, replay command. |
| `report/trial_report.md`, `.html`, `.json` | `ReportBuilder.write()` | Formats driven by `config.report_formats`; the payload includes the disclaimer, lineage, traces and engine info. |
| `report/dashboard.html` | `ui/dashboard.write_dashboard()` | Self-contained single file, generated when `export_dashboard` is true. |
| `silver_observations.parquet`, `cohort.parquet` | `pipeline.run()`, `pipeline._write_bronze()` | The frame the analysis consumed, and the enrolled cohort frame. |
| `cdisc/*.csv`, `cdisc/define.json` | `reporting/cdisc.export_cdisc()` | When `export_cdisc` is true. |

---

## 11. Where the seams are, and why

| Seam | Interface | Why it exists |
| --- | --- | --- |
| Agent execution | `BaseEngine` + `engine/partition.py` | Lets the same agent code run single-threaded, in a process pool or on Spark, and makes "identical numbers on every backend" a testable property rather than a hope. |
| Driver to worker | `engine/context.py` JSON payload, `CONTEXT_SCHEMA_VERSION` | A Spark executor has no access to driver objects; a JSON literal survives serialisation, is inspectable in a log and is rejected loudly on a version mismatch. |
| Model resolution | `ml/registry.load_physiology_model` | Artifact, MLflow registry, train-on-demand and mechanistic fallback are one call site, so every run records which model actually produced the rows. |
| Provider | `llm/base.py` `BaseLLMClient` | A Bedrock/OpenAI outage, a missing credential or an air-gapped laptop all resolve to the same interface, and the offline provider implements the identical JSON contract. |
| Persistence | `storage/base.py` `BaseStore` | Delta on a cluster and versioned Parquet on a laptop expose the same version/time-travel semantics. |
| Table naming | `governance/namespace.py` | Logical `layer/name` keys keep the pipeline independent of the catalog, schema and root URI, and unknown configuration keys are rejected rather than ignored. |

---

## 12. How to extend each layer

| Goal | Where to change |
| --- | --- |
| Add a trial-design field (endpoint, eligibility rule, stopping rule) | `schemas.py` (`TrialProtocol` and its sub-models), then the consuming agent; `extra="forbid"` makes the change explicit. |
| Add a biomarker to the physiology model | `ml/pk_pd.py` / `ml/physiology.py`, then the `SILVER_COLUMNS` contract in `schemas.py` and bump `SILVER_SCHEMA_VERSION`. |
| Add an execution backend | Implement `BaseEngine` in `engine/`, register it in `engine/factory.py` (`BACKENDS`, `available_backends`, `create_engine`) and route its partitions through `engine/partition.py`. |
| Add an LLM provider | Subclass `BaseLLMClient` in `llm/`, wire it in `llm/factory.create_llm_client`, extend the `LLMProviderName` literal in `config.py`, and add the credential source to `credentials.py` if it needs one. |
| Change where a run's artefacts land | `SimulationConfig.output_dir`, `storage.local_root` or `storage.root_uri`; the pipeline derives everything else from those. |
| Add a pipeline step | `pipeline.run()` in the documented order, and record the corresponding lineage edge so the audit trail stays complete. |
| Add a report section | `templates/report.md.j2` and `templates/report.html.j2` plus `ReportBuilder.payload()`. |
| Add a governance table | `governance/namespace.LAYER_TABLES` and the write site in `pipeline.py`. |

---

## 13. Verification index

| Claim | Test |
| --- | --- |
| Sequential, local multiprocessing and the partition function agree | `tests/test_engines.py::test_sequential_matches_local_multiprocessing`, `::test_partition_function_matches_engine` |
| Spark agrees with sequential, and both partition modes agree | `tests/test_engines.py::test_spark_engine_matches_sequential`, `::test_spark_balanced_partitioning_matches_cohort_partitioning` |
| A full run produces every artefact, every Gold table and the derived Silver tables | `tests/test_pipeline.py::test_pipeline_produces_every_artefact`, `::test_gold_tables_are_written`, `::test_derived_silver_tables_are_written_on_every_backend` |
| Re-running the same seed reproduces the same comparable rows | `tests/test_pipeline.py::test_repeated_runs_are_bit_identical` |
| The manifest records the LLM policy; lineage covers the derived tables | `tests/test_pipeline.py::test_run_manifest_records_llm_policy`, `::test_lineage_covers_the_derived_tables` |
| Time travel, overwrite history, partitioning and vacuum | `tests/test_storage.py::test_time_travel_reads_a_historical_version`, `::test_overwrite_still_keeps_history`, `::test_partitioned_write_preserves_partition_columns`, `::test_vacuum_removes_old_versions` |
| Unity Catalog naming, DDL, grants, table registry; Silver contract | `tests/test_governance_and_tracking.py::test_namespace_builds_three_part_names`, `::test_namespace_ddl_and_grants_are_complete`, `tests/test_protocol_and_config.py::test_silver_contract_is_self_consistent` |

---

## Related pages

[Getting-Started](Getting-Started) · [Why-Agents](Why-Agents) · [Agents](Agents) · [Pharmacology-and-Models](Pharmacology-and-Models) · [Statistics-and-Readouts](Statistics-and-Readouts) · [Engines-and-Scaling](Engines-and-Scaling) · [Reproducibility](Reproducibility) · [LLM-Integration](LLM-Integration) · [Data-Model](Data-Model) · [Observability-and-Troubleshooting](Observability-and-Troubleshooting) · [User-Interface](User-Interface) · [Testing-and-Verification](Testing-and-Verification) · [Deployment-Databricks-AWS](Deployment-Databricks-AWS) · [Security](Security) · [Ethics-and-Limitations](Ethics-and-Limitations) · [Glossary](Glossary)
