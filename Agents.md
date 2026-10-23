# Agents

> **Audience** · developers, science
> **Answers** · what each agent owns, and the contracts between them
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

InSilicoTrial MAS has three agent roles. They share one immutable `AgentContext`, derive from
`BaseAgent` (`agents/base.py`) and exchange typed messages. This page documents each role, the
message contracts and the life of one patient across the epochs of a trial.

For the reasoning behind the boundary see [Why-Agents](Why-Agents); for the numerics the agents
call, see [Pharmacology-and-Models](Pharmacology-and-Models) and
[Statistics-and-Readouts](Statistics-and-Readouts).

## Shared context and base class

`AgentContext` is a `slots` dataclass carried by every agent of one run. It is serialised to JSON
for worker processes (`engine/context.py`, `CONTEXT_SCHEMA_VERSION = "1.0.0"`), so a Spark executor
rebuilds an identical view of the trial without shipping live objects.

| Field | Meaning |
| --- | --- |
| `run_id` | Run identifier, `RUN-<UTC stamp>-<hash6>` or a caller-supplied `--run-id` |
| `protocol` | Validated `TrialProtocol` |
| `config` | `SimulationConfig` (engine, llm, ml, storage, tracking) |
| `arm_by_patient` | Randomised allocation; the protocol agent fills it during `randomize()` |
| `seed` | Master seed; every draw derives from it, never from a shared stream |
| `model_path`, `model_digest`, `model_version` | Which physiology model produced the numbers |
| `total_epochs` | Protocol length used for progress and cost estimates |
| `created_at`, `extra` | Timestamp and free-form run metadata |

`AgentContext.arm_of(patient_id)` returns the allocation, defaulting to the first arm if a patient
has no entry — a defensive default, not a silent randomisation. `BaseAgent` adds structured logging
(`agents.<role>`) and the `role` string used in lineage records.

| Agent | Module / class | `role` | Owns |
| --- | --- | --- | --- |
| Protocol Agent | `agents/protocol_agent.py` → `ProtocolAgent` | `protocol` | Validation, screening, randomisation, dosing directives, deviations |
| Patient Persona Agent | `agents/patient_agent.py` → `PatientPersonaAgent` | `patient` | One patient's exposure, physiology, adverse events, narration, adherence |
| Biostatistician Agent | `agents/biostatistician_agent.py` → `BiostatisticianAgent` | `biostatistician` | Aggregation, inference, multiplicity, safety analytics, DSMB rules |

```mermaid
flowchart LR
    P["Protocol YAML"] --> PA["ProtocolAgent<br/>validate · screen · randomize · directive"]
    C["CohortGenerator<br/>synthetic profiles"] --> PA
    PA -->|allocated profiles| ENG["Engine<br/>sequential | local | spark"]
    ENG -->|one agent per patient| PT["PatientPersonaAgent × N"]
    PA -->|"DoseDirective (per patient-epoch)"| PT
    PT -->|"PatientStateObservation (per patient-epoch)"| S["silver.patient_states"]
    S --> BS["BiostatisticianAgent<br/>analyze · evaluate_stopping_rules"]
    BS --> G["gold.* tables + report payload"]
```

## Protocol Agent

`ProtocolAgent` is the trial organiser. It has no per-epoch state of its own beyond the protocol and
the allocation it produced.

| Method | Behaviour |
| --- | --- |
| `validate()` | Returns warnings; raises `ProtocolValidationError` on hard errors (non-positive treatment dose, titration `max_dose_mg` below the starting dose). Warns on: protocol version mismatch, a drug with no AE models, a placebo effect larger than the maximal drug effect, a duration above one year, and missing stopping rules |
| `screen(profiles)` | Applies `EligibilityCriteria` and returns `ScreeningOutcome` with every failure recorded |
| `randomize(enrolled)` | Deterministic stratified permuted-block allocation; returns `AllocationOutcome` with an auditable `allocation_table` |
| `directive(profile, epoch, arm_id=…)` | Builds one `DoseDirective` for a patient-epoch |
| `protocol_deviation(profile, epoch, reason)` | Returns a deviation record for the audit trail |
| `plan(profiles)` | `validate()` + `screen()` + `randomize()` in one call, used by the pipeline |

### Screening with a CONSORT failure log

`_screen_failure_reason()` returns the first failing criterion as a stable token — no free text:

| Token | Criterion |
| --- | --- |
| `age_out_of_range` | `min_age <= age <= max_age` |
| `renal_impairment` | `egfr >= min_egfr` |
| `hepatic_impairment` | `alt_u_l <= max_alt_u_l` |
| `comorbidity_burden` | `comorbidity_count <= max_comorbidities` |
| `excluded_condition` | Intersection with `exclude_conditions` |
| `required_condition_absent` | `require_conditions_any` declared and not matched |
| `excluded_genotype_<marker>` | e.g. `excluded_genotype_hla_b_57_01` |

Each failure row carries `patient_id`, `cohort_id`, `reason`, `age`, `egfr`, `alt_u_l` and the
comorbidity count; `ScreeningOutcome.summary()` returns `screened`, `enrolled`, `screen_failures`,
`screen_failure_rate` and a `failure_reasons` histogram. Those rows become `silver.screen_failures`
and the CONSORT flow block of the report and dashboard.

### Stratified permuted-block randomisation

1. Patients are grouped into strata by the configured fields (the demo protocol uses
   `strata: [sex, age_band]`); a stratum with no fields is the single key `ALL`.
2. Within a stratum, members are sorted by `patient_id` and cut into blocks of
   `max(len(arms), randomization.block_size)`, rounded up to a multiple of the arm count so every
   block is balanceable.
3. Each block is filled by largest-remainder allocation of the arm `allocation_weight`s, then
   permuted by `rng_for(seed, protocol_id, "randomisation", stratum)`.
4. Every assignment is written to `allocation_table` with `patient_id`, `stratum`, `block_index`,
   `arm_id`, `site_id` and `cohort_id` — the audit trail ICH E9 expects.

Because the RNG is derived from the stratum name, adding patients to a stratum cannot reshuffle
another stratum, and the result is identical in every engine.

### Per-epoch dose directives and titration

`directive()` computes the dose through `TrialProtocol.dose_for_epoch(arm_id, epoch)`:

```text
epoch 0                     -> 0 mg (untreated baseline)
no titration                -> arm.dose_mg
epoch >= titration.start    -> min(arm.dose_mg + step_mg * (epoch - start_epoch + 1), max_dose_mg)
```

For the shipped demo protocol (`conf/trial_protocol_demo.yaml`, arm `high_dose`, 150 mg, titration
`start_epoch: 3`, `step_mg: 25`, `max_dose_mg: 200`) the directive series is:

| Epoch | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `dose_mg` | 0 | 150 | 150 | 175 | 200 | 200 | 200 | 200 | 200 |

The control arm receives `dose_mg: 0` with the instruction `withhold study drug (placebo arm)`.
`DoseDirective.time_hours = epoch * epoch_duration_hours`.

## Patient Persona Agent

One `PatientPersonaAgent` instance is one digital patient for the whole run. It holds the profile,
its PK parameters, the cumulative AUC and its own RNG-free state; randomness is always requested
through `rng_for(...)` with an explicit tuple.

### The per-epoch loop

`run()` iterates `epoch in range(start_epoch, epochs + 1)`, where `epochs = config.epochs or protocol.epochs`
and `start_epoch` is 0 when `include_baseline_epoch` is set (the default). Each iteration performs six
steps:

1. **Directive** — `protocol_agent.directive(profile, epoch, arm_id=self.arm_id)`. After a
   discontinuation, `dose_mg` is forced to 0 for all later epochs.
2. **Exposure** — `exposure_for_epoch(pk, drug, dose_mg, epoch, tau_h, cumulative_auc)` returns
   trough, `Cmax`, per-epoch AUC, cumulative AUC and `exposure_ratio = c_avg / ec50`.
3. **Physiology** — `runtime.model.predict(...)` returns `PhysiologyPrediction`: SBP, DBP, HR, QTc,
   ALT, AST, creatinine, eGFR, a biomarker composite and the per-term AE probabilities.
4. **Adverse events** — `sample_adverse_events(...)` realises events from those probabilities and
   their CTCAE grade distributions.
5. **Narration (optional)** — an LLM persona call whose parsed symptoms are merged into the row.
6. **Observation and adherence** — one `PatientStateObservation` is built, the discontinuation rule
   is applied and the row is appended to `PatientRunOutcome.observations`.

### Narration policy (cost control)

`_should_consult_llm(epoch, worst_grade)` returns False for epoch 0 and for `llm_mode: off`, and
False once `MAX_LLM_CALLS_PER_PATIENT = 6` calls have been made. Otherwise:

| `llm_mode` | Behaviour |
| --- | --- |
| `off` | Never narrates — used by the test suite, the calibration harness and `--llm-mode off` |
| `all` | Narrates every dosing epoch (still capped at 6 per patient) |
| `triggered` | Narrates when `worst_ctcae_grade >= llm_trigger_grade` (default 2), or on a seeded draw below `llm_sample_rate` (default 0.05) |
| `sample` | Narrates only on the seeded draw |

The answer is parsed by `parse_symptom_response()` against `SYMPTOM_JSON_SCHEMA`; at most 5 symptom
objects are kept per response and `MAX_LLM_SYMPTOMS = 5` are merged into the row. Merge rules:

- a term already present from the model may be **escalated** in grade and is relabelled
  `source: "hybrid"`;
- an unknown term is appended with `soc: "Reported by patient (LLM)"` and `source: "llm"`;
- the merged `symptom_summary` is built from the reported terms sorted by descending grade and
  truncated to 480 characters;
- `adherence_intent` (`continue` / `unsure` / `discontinue`) is copied onto the row.

A response containing medical advice is rejected outright by the safety filter and counted as a
parse error — it never becomes a symptom.

### Adherence and discontinuation

`_discontinuation_reason(observation)` fires on either of two conditions:

| Condition | Recorded reason |
| --- | --- |
| `worst_ctcae_grade >= 4` | `CTCAE grade <n> adverse event` |
| `llm_used` and `adherence_intent == "discontinue"` | `patient withdrew consent after reported symptoms` |

The epoch at which the rule fires is marked `discontinued`, dosing stops from `epoch + 1`, and the
protocol agent is asked to record a deviation. Later epochs keep `dose_mg = 0.0` and
`discontinued = true`, so the intention-to-treat timeline stays complete.

## Message contracts

All three contracts are defined in `src/insilico_trial_mas/schemas.py`.

### `DoseDirective` — protocol → patient, one per epoch

| Field | Type | Meaning |
| --- | --- | --- |
| `directive_id` | string | `f"{patient_id}-E{epoch:03d}"` |
| `patient_id` | string | Recipient |
| `arm_id` | string | Randomised arm |
| `epoch` | int | Dosing epoch |
| `dose_mg` | float | Dose to administer (0 for control or a hold) |
| `time_hours` | float | `epoch * epoch_duration_hours` |
| `instruction` | string | Human-readable instruction, e.g. `administer 150 mg ORAL` |

### `PatientStateObservation` — patient → Silver, one per patient-epoch

A `slots` dataclass, not a pydantic model: a 10,000-patient, 9-epoch run creates 90,000 of these, so
pydantic validation overhead on the hot path was rejected in favour of the plain-dataclass
`SILVER_COLUMNS` contract. The 50 columns group as:

| Group | Columns |
| --- | --- |
| Identity | `observation_id`, `sim_run_id`, `protocol_id`, `protocol_version`, `patient_id`, `cohort_id`, `site_id`, `arm_id`, `arm_label` |
| Time and dose | `epoch`, `time_hours`, `dose_mg` |
| Exposure | `plasma_conc_mg_l`, `auc_epoch_mg_h_l`, `cumulative_exposure` |
| Physiology | `sbp`, `dbp`, `hr`, `qtc_ms`, `alt_u_l`, `ast_u_l`, `creatinine_mg_dl`, `egfr` |
| Derived outcome | `sbp_change`, `dbp_change`, `hr_change`, `biomarker_composite`, `responder`, `worst_ctcae_grade`, `n_adverse_events` |
| Event payloads | `adverse_events_json`, `symptoms_json`, `symptom_summary` |
| Adherence | `discontinued`, `discontinuation_reason`, `adherence_intent` |
| LLM telemetry | `llm_used`, `llm_provider`, `llm_model`, `llm_latency_ms`, `llm_tokens_in`, `llm_tokens_out`, `llm_cache_hit`, `llm_attempts`, `llm_error`, `prompt_hash` |
| Provenance | `physiology_model_version`, `physiology_backend`, `rng_seed`, `observation_ts` |

`as_row()` returns a dict in exactly `SILVER_COLUMNS` order; `adverse_events()` and `symptoms()`
decode the JSON payload columns. The full column table is in [Data-Model](Data-Model).

### `StoppingRuleEvaluation` — biostatistician → Gold, one per rule × arm × epoch

| Field | Type | Meaning |
| --- | --- | --- |
| `rule_id` | string | Rule identifier from the protocol |
| `epoch` | int | Epoch the cumulative metric was computed at |
| `arm_id` | string | Evaluated arm |
| `metric` | string | `grade3_plus_rate`, `sae_rate`, `mortality_rate` or `alt_elevation_rate` |
| `observed` | float | Cumulative value up to and including `epoch` |
| `threshold`, `comparator` | float, string | Rule definition (`greater_than` or `greater_or_equal`) |
| `triggered` | bool | Comparison result |
| `action` | string | `review`, `pause` or `stop` |
| `n_at_risk` | int | Patients in the arm at that epoch (the metric denominator) |

## Biostatistician Agent

`analyze(frame, screening_summary=…, allocation=…, extra_quality=…)` turns the Silver frame into an
`AnalysisResult` in one pass:

| Step | Method | Output |
| --- | --- | --- |
| Frames | `extract_adverse_events`, `end_of_treatment_frame` | Long AE table (12 columns) and one row per patient at their last epoch |
| Descriptives | `_arm_summaries` | `ArmSummary` per arm with Wilson intervals for responder and grade ≥ 3 rates |
| Inference | `_comparisons` | `ComparisonResult` per treatment arm × endpoint, Benjamini-Hochberg across the secondary family |
| Safety | `_safety_summary`, `_safety_alerts` | Rate per arm × term with Newcombe risk-difference intervals, Fisher p-values, BH q-values, threshold monitors |
| DSMB | `evaluate_stopping_rules` | `StoppingRuleEvaluation` per rule × arm × epoch |
| Context | `_demographics`, `_dose_response`, `_cohort_flow`, `_data_quality`, `_overview` | Analysis tables and the headline metrics embedded in the report |

The agent is configured with `bootstrap_resamples=2000` for continuous-endpoint confidence
intervals, seeded from `context.seed` so the CI is reproducible. The endpoint logic, multiplicity
handling and stopping-rule definitions are documented in
[Statistics-and-Readouts](Statistics-and-Readouts).

## Life of one patient across epochs

Patient `PT-…` randomised to `high_dose` in the demo protocol, with `llm_mode: triggered`:

| Epoch | What happens | Notable row contents |
| --- | --- | --- |
| 0 | Baseline; directive returns 0 mg; narration is never invoked at baseline | `dose_mg = 0`, `plasma_conc_mg_l = 0`, `responder = false` |
| 1 | First 150 mg dose; exposure and physiology computed; AE draw per term | `auc_epoch_mg_h_l = F*dose/CL`, `cumulative_exposure` starts accumulating |
| 2 | Steady-state approach; measurement noise applied to observed vitals | `llm_mode: triggered` narrates only if grade ≥ 2 or the seeded draw fires |
| 3 | Titration starts: 175 mg | `dose_mg` reflects the directive, not the arm's nominal dose |
| 4–8 | 200 mg (capped by `max_dose_mg`) | If a grade ≥ 4 event occurs at epoch *k*, later rows have `dose_mg = 0`, `discontinued = true` and the reason string |
| 8 | Responder flag is evaluated at the responder endpoint's epoch | `responder = true` when the SBP change meets the threshold on the declared side |

`PatientRunOutcome` accumulates `observations`, the exploded `adverse_events`, the parsed
`symptoms`, LLM counters (`llm_calls`, `llm_errors`, `llm_cache_hits`, tokens) and the
discontinuation state — everything the pipeline needs to write Silver and to audit LLM usage
without re-reading the rows.

## What each agent can see

| Agent | Sees | Does not see |
| --- | --- | --- |
| Protocol | Protocol, full screening population, allocation | Any measured observation; it learns only that a patient discontinued and the reason string |
| Patient | Its own profile, its own history, its own `DoseDirective` | Other patients, cohort aggregates, analysis results |
| Biostatistician | The complete Silver frame after simulation | Nothing is withheld — it is the analysis layer |

The patient agent holds the run-wide `arm_by_patient` map inside `AgentContext` (it needs its own
arm), so the barrier is an interface discipline rather than a capability sandbox; the reasoning is
in [Why-Agents](Why-Agents).

## Evidence index

| Claim | Test |
| --- | --- |
| A patient agent produces a full, ordered timeline and is deterministic | `tests/test_agents.py::test_patient_agent_produces_full_timeline`, `::test_patient_agent_is_deterministic` |
| `llm_mode: off` never calls the provider | `tests/test_agents.py::test_llm_is_not_called_when_mode_is_off` |
| A provider failure is recorded, not fatal | `tests/test_agents.py::test_llm_failure_is_recorded_not_fatal` |
| Persona terms merge with modelled events | `tests/test_agents.py::test_llm_symptoms_are_merged_with_modelled_events` |
| Grade 4 events stop dosing in later epochs | `tests/test_agents.py::test_grade_four_event_discontinues_dosing` |
| `adherence_intent` reaches the Silver row | `tests/test_agents.py::test_persona_adherence_intent_reaches_the_silver_row` |
| Responder comparisons count the declared side | `tests/test_agents.py::test_responder_comparison_counts_the_declared_side` |
| Stopping rules are evaluated per epoch and per arm | `tests/test_agents.py::test_stopping_rules_are_evaluated_per_epoch` |
| Titration, screening and allocation contracts | `tests/test_cohort.py`, `tests/test_protocol_and_config.py::test_dose_for_epoch_applies_titration` |
| Silver contract self-consistency (50 columns) | `tests/test_protocol_and_config.py::test_silver_contract_is_self_consistent` |

See [Testing-and-Verification](Testing-and-Verification) for how to run these and
[Reproducibility](Reproducibility) for the seeding scheme they rely on.
