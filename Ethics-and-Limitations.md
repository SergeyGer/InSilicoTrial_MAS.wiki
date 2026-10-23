# Ethics and Limitations

> **Audience** · everyone
> **Answers** · responsible use, synthetic data and what the results may not be used for
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

InSilicoTrial MAS is a **trial-design decision-support simulator**. It builds a synthetic
cohort, runs a protocol against it and returns an auditable readout — dose selection, sample
size, endpoint and stopping-rule trade-offs. It is not clinical evidence, not a medical
device, not a submission package and not medical advice.

This page states the boundary precisely, because a tool that produces realistic-looking
clinical output has an obligation to say where that realism ends. The authoritative document is
`docs/ETHICS_AND_LIMITATIONS.md`; [SECURITY.md](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/SECURITY.md)
adds the data-protection angle, and the README carries the same disclaimer on its front page.

---

## 1. What a simulation can and cannot claim

| Claim | Status | Reason |
| --- | --- | --- |
| "Under these model assumptions, this dose produces this exposure distribution and this endpoint effect" | Supported | The PK/PD, physiology and statistics are deterministic functions of the inputs, and the readout records its provenance |
| "This design needs roughly N patients to detect an effect of size X" | Supported as a design calculation | It is a property of the assumed effect size and variance, both of which come from the configured model |
| "This protocol would have triggered the DSMB rule at epoch k" | Supported | Stopping rules are evaluated each epoch on accumulating data, and the evaluations are written to Gold |
| "This drug works in this indication" | Not supported | The drug parameters are illustrative unless the user supplies validated estimates; nothing is fitted to real trial outcomes |
| "This trial would have succeeded" | Not supported | Unmeasured confounding, unmodelled biology, site effects, missing-data mechanisms and real execution errors are absent by construction (section 5) |
| "This is evidence for a regulator" | Not supported | No IQ/OQ/PQ, no 21 CFR Part 11 audit trail, no controlled terminology validation, no Define-XML (section 7) |

The honest one-line version, as the README puts it: a decision-support tool for trial design —
not clinical evidence, not a regulatory submission, not medical advice.

---

## 2. The synthetic-data-only boundary

| Claim | How the code enforces it |
| --- | --- |
| No protected health information | No module reads an external patient dataset. The only inputs are YAML: protocol definitions such as `conf/trial_protocol_demo.yaml`, simulation configs under `conf/`, and population-level frequencies in `src/insilico_trial_mas/resources/genomic_priors.yaml` |
| Patients are generated, not sampled | `cohort/generator.py::CohortGenerator` synthesises every `PatientProfile` from the priors with `rng_for(seed, protocol_id, "cohort")`; `patient_id` is the uppercased 10-character `stable_hash(seed, protocol_id, index)` |
| No re-identification path | There is no join key to any real record; the strongest identifiers are a synthetic patient id and a randomisation stratum |
| Outputs are labelled synthetic | The report and JSON payload carry `reporting/report.py::DISCLAIMER`, stating the document is produced from fully synthetic patient data and must not be used as clinical evidence, a regulatory submission or medical advice. CDISC-inspired exports use `STUDY_ID = "INSILICO-001"` and a `define.json` whose `standard` field reads "structural contract only, simulated data" |
| The dashboard repeats the statement | The readout HTML asserts "Synthetic data" and "not clinical evidence" and prints the protocol digest and master seed (`tests/test_ui_dashboard.py::test_dashboard_states_the_disclaimer_and_provenance`) |

Two residual concerns remain even with synthetic data:

- The genomic markers are fictional **frequencies**, but they carry real population labels
  (`EUR`, `AFR`, `EAS`, `SAS`, `AMR`). Output broken down by ancestry can be read as a claim
  about real populations; review any such table before publishing it.
- `PatientProfile.persona_text()` and the LLM prompt include ancestry and genotype notes.
  They are synthetic attributes, but the text is realistic enough that it should be handled as
  sensitive-looking material in demos, screenshots and shared dashboards. The security posture
  for those artefacts is in [Security](Security).

---

## 3. Population priors and drug parameters are illustrative

Nothing in the model is a validated epidemiological or pharmacological source. The priors file
states this in its own header: the values are order-of-magnitude consistent with published
literature but are **not** a validated epidemiological source and **must** be replaced with a
licensed reference dataset (for example gnomAD, UK Biobank or NHANES) before any use in a
regulatory submission.

| Parameter family | Where it lives | What it is today | What must replace it for regulated use |
| --- | --- | --- | --- |
| Ancestry mixture | `resources/genomic_priors.yaml` → `ancestries` (`EUR 0.45`, `AFR 0.20`, `EAS 0.15`, `SAS 0.12`, `AMR 0.08`) | Illustrative global mixture | A recruitment-plan-specific mixture with a documented source |
| Pharmacogenomic frequencies | `cyp2d6_by_ancestry`, `cyp3a4_by_ancestry`, `marker_frequencies` (HLA-B\*57:01, HLA-DQ2.2, ADRB1, ACE, SLCO1B1) | Illustrative carrier rates | Licensed allele-frequency reference data, plus a plan for unmeasured genotypes |
| Physiology priors | `physiology` (height, weight, BP, HR, ALT, AST, creatinine, eGFR), `comorbidities` (base rate + age/BMI/smoking multipliers), smoking distribution (0.55/0.28/0.17), site list | Illustrative | Real baseline characteristics from the indication, with covariate correlations modelled rather than assumed independent |
| Drug PK/PD | `TrialProtocol.drug`: `half_life_h`, `clearance_ml_min_per_kg`, `volume_of_distribution_l_per_kg`, `ka_per_h`, `ec50_mg_l`, `hill`, `bioavailability`, `renal_fraction`, `hepatic_fraction`, `emax` profile | Defaults in `schemas.py` (t½ 12 h, CL 1.20 mL/min/kg, V 0.60 L/kg, ka 1.0/h, EC50 1.0 mg/L, Hill 1.0) unless overridden | Population PK/PD estimates from phase I/II studies, with between-subject variability and covariate effects instead of point values |
| Adverse-event models | `drug.ae_models[]`: `intercept`, `coefficients`, `exposure_slope`, `grade_distribution`, `serious` | Logistic approximations with monotone exposure effects, fitted to declared cumulative-incidence targets (`scripts/fit_ae_parameters.py`) | Incidences from the reference safety database or class labelling, with time-varying and idiosyncratic risk |
| Measurement noise | `ml/physiology.py::MEASUREMENT_NOISE` (SBP 2.4, DBP 1.5, HR 2.0, QTc 5.0, ALT 8%) | Illustrative device plus biological variation | Device-specific and assay-specific error models |
| Placebo / progression | `TrialProtocol.placebo_effect`, hard-coded progression terms (`0.20 * epoch` SBP, `0.10 * epoch` DBP) | Illustrative | Historical control data for the indication |

**Provenance is recorded, so an illustrative number is always attributable.** The run manifest
stores `physiology_model_version`, `physiology_model_digest`, `physiology_backend`,
`llm_provider`, `llm_model`, `llm_temperature`, `llm_mode`, `seed` and `git_revision`, and
`run_manifest.json` embeds the full protocol and configuration. A reviewer can therefore always
see *which* illustrative configuration produced a number — see [Reproducibility](Reproducibility)
and [Data-Model](Data-Model).

---

## 4. The LLM is a narrator, never an adviser

The persona layer adds qualitative colour; it cannot move a quantitative result. The
constraints are enforced in code, not only in the prompt.

| Constraint | Implementation |
| --- | --- |
| Not a clinician | `llm/prompts.py::PATIENT_PERSONA_SYSTEM_PROMPT`: "You are NOT a physician and you never give medical advice … Answer with a single JSON object and nothing else" |
| Grounded in the simulated physiology | `PATIENT_PERSONA_TEMPLATE` supplies model-predicted vitals and the highest-risk AE probability, and instructs: "Never invent a symptom that contradicts the physiological data above" |
| Output contract | `SYMPTOM_JSON_SCHEMA`, 0–3 symptoms, CTCAE grade definitions, "Output JSON only, no markdown, no commentary" |
| Medical-advice filter | `FORBIDDEN_MEDICAL_ADVICE = ("you should take", "i recommend", "diagnosis is", "prescribe", "stop taking your")`; a response containing any marker is rejected wholesale with `parse_error = "response contained medical advice and was rejected by the safety filter"` and zero symptoms extracted |
| Bounded, non-fatal parsing | `parse_symptom_response` never raises: it repairs common JSON mistakes, clamps grades to 1–5, truncates terms/verbatims and caps the list at 5; failures become typed `parse_error`/`llm_error` values |
| Blast radius | The LLM cannot change mechanistic output. It may escalate the CTCAE grade of an existing term (up to `source = "hybrid"`) or add terms with `source = "llm"` and `soc = "Reported by patient (LLM)"`; both are retained for audit rather than silently dropped |
| Cost ceiling | `MAX_LLM_CALLS_PER_PATIENT = 6`; epoch 0 is never narrated |
| Replayability | Prompts are hashed (`prompt_hash`), responses are cached in append-only JSONL, and spans are written to the trace store |

Two limits an ethics reviewer should note:

1. The filter is a small marker list on the persona **output**. It is not a general
   content-safety classifier and it does not inspect the prompt, the provider's hidden
   reasoning, or the verbatim text stored in `symptoms_json` and re-emitted into reports.
2. Real providers are non-deterministic even at `temperature = 0`, so a narrative regenerated
   with a newer model version may differ from the cached one — which is precisely why the cache
   and the prompt hash exist. Treat the narrative as qualitative evidence, never as a
   measurement. [LLM-Integration](LLM-Integration) covers the mechanics.

---

## 5. What the model does not capture

This is the list to attach to any memo that cites a simulated number. The report template
already states five limitations; this is the expanded version with the code evidence.

| Not modelled | Consequence | Code evidence |
| --- | --- | --- |
| **Unmeasured confounding** | The simulated treatment effect is the structural effect; no adjustment problem exists in-silico, so the pipeline cannot tell you whether a real analysis would be biased | `ml/physiology.py` has no latent-confounder term; `pipeline.run()` writes no randomisation-bias diagnostics |
| **Idiosyncratic / immune-mediated toxicity** | Toxicity is exposure-driven through logistic models; the only immune-flavoured modifiers are HLA flags on ALT/AST, so rare severe events can be under- or over-represented | `MechanisticPhysiology.ae_logit`, `sample_adverse_events` |
| **Adherence behaviour beyond discontinuation** | Patients take every scheduled dose until a discontinuation rule fires; missed doses, partial adherence and re-starts are not simulated | `PatientPersonaAgent.run()` sets `dose_mg = 0` from the epoch after `discontinue_from`; `adherence_intent` reaches Silver but partial adherence is not modelled |
| **Site and country effects** | `site_id` is sampled, recorded and usable as a stratification variable, but no site random effect, practice pattern or standard-of-care difference is modelled | `CohortGenerator._make_profile` picks a site; no site term appears in any prediction |
| **Drug–drug interactions** | Concomitant medications are recorded as text tokens only | `concomitant_meds_json` in `bronze/synthetic_cohort`; no interaction term in `ml/pk_pd.py` |
| **Missing data and dropout mechanism** | Every scheduled epoch produces a complete row; there is no MAR/MNAR mechanism, so missing-data methods are never exercised | `PatientPersonaAgent.run()` appends one observation per epoch |
| **Long-term and cumulative safety** | The horizon is `epochs × epoch_duration_hours` (warned about beyond one year); no carcinogenicity, teratogenicity, tolerance or rebound | Protocol guard-rail warning in `agents/protocol_agent.py` |
| **Real protocol execution errors** | The only deviations recorded are discontinuations; no visit-window, wrong-dose or kit-allocation errors | `ProtocolAgent.protocol_deviation` is called only from the discontinuation branch |
| **Reporting behaviour and nocebo** | AE reporting is a Bernoulli draw from the model probability; the LLM can add terms, but there is no reporting-rate-by-site or nocebo model | `sample_adverse_events`, `_apply_narration` |
| **Exposure non-linearity and formulation** | One-compartment PK with first-order absorption and identical repeated doses; no saturable clearance, food effect or formulation change | `ml/pk_pd.py`; identical `dose_mg` per epoch unless titration is configured |
| **Competing risks and estimands** | Mortality is a CTCAE grade-5 event count; there is no competing-risk or intercurrent-event framework | `ArmSummary.mortality_rate` in `biostatistician_agent.py` |
| **Statistical realism of the readout** | The analysis is unadjusted; multiplicity is controlled (Benjamini-Hochberg) only across secondary endpoints; no group-sequential alpha spending, no covariate adjustment, no pre-registered SAP | `BiostatisticianAgent._comparisons` |

Several of these gaps are roadmap items with named entry points — sparse PK sampling, ANCOVA,
missing-data mechanisms and Kaplan-Meier in the near term, partial adherence and time-to-event
endpoints in the mid term. [Roadmap](Roadmap) states what each would unlock.

---

## 6. Bias and equity in synthetic populations

A synthetic cohort is not neutral: it inherits every number in the prior table. These are the
places bias enters and what can be done about it today.

| Source of bias | Where it enters | Mitigation available today |
| --- | --- | --- |
| Population priors | `resources/genomic_priors.yaml` fixes the ancestry mixture, allele frequencies, comorbidity prevalence and smoking distribution. A wrong mixture biases exposure (CYP2D6/CYP3A4) and toxicity (HLA, SLCO1B1) for every arm | Replace the priors resource and re-run; `cohort_summary()` reports the realised ancestry distribution and marker fractions so a mismatch is visible in the manifest |
| Ancestry as a proxy | Ancestry selects genotype distributions; it is a coarse proxy that can create apparent group differences which are artefacts of the prior table | Use `ancestry` as a stratification variable (`randomization.strata`) or remove it; interpret any by-ancestry output with the prior caveat attached |
| eGFR equation | `CohortGenerator._egfr` uses a CKD-EPI-2021-style formula with illustrative constants and no race coefficient — a deliberate choice, but the constants are not validated for the simulated population | Recalibrate against a licensed reference dataset |
| Compounding prevalence multipliers | Comorbidity odds multiply per year of age and per BMI unit above 25, then clip at 0.95; small changes have multiplicative effects in older or heavier subgroups | Sensitivity analysis across prior variants |
| Fixed lifestyle distributions | Smoking (0.55/0.28/0.17) and alcohol priors are global, not subgroup-specific, so they cannot create or remove a real health-equity signal | Supply setting-specific priors |
| LLM persona stereotyping | The prompt includes age, sex, BMI, ancestry, comorbidity history and genotype notes; a provider may generate stereotyped narratives that then appear in reports | Run with `--llm-mode off` or `--offline` for primary analyses; review qualitative text before circulating it; keep `source = llm` terms separable (the pipeline already labels them) |
| Offline fallback skew | `heuristic_symptom_response` has a fixed vocabulary and a 0.15 probability threshold, so offline narratives over-represent the terms it knows | Treat offline mode as a reproducibility fixture, not as a data source for qualitative conclusions |
| Small strata / small arms | Stratified block randomisation can leave sparse strata; comparisons are unadjusted | Inspect `allocation_table` and per-arm `n_treatment`/`n_control` in `gold/endpoint_comparisons` |
| Endpoint and MCID choice | `meets_mcid` depends entirely on the configured `mcid`, `direction` and `response_threshold`; a favourable result can be manufactured by loosening them | Pre-specify endpoints and MCID before running; the protocol digest makes later edits detectable |

---

## 7. Regulatory positioning

| Aspect | Position |
| --- | --- |
| Role of outputs | Decision support for trial design (dose selection, sample size, endpoint and stopping-rule trade-offs). Not evidence of efficacy or safety |
| Inspirations vs claims | The design follows ICH E9-style principles (stratified randomisation, an auditable allocation table, pre-specified endpoints, a DSMB stopping-rule loop) and CTCAE-style grading. These are inspirations; the platform does **not** claim compliance with ICH E9, ICH E6(R3) GCP, or any health-authority guidance |
| Submission readiness | None claimed. The CDISC export mimics SDTM/ADaM structure but ships `define.json`, not Define-XML; there is no controlled-terminology validation, no SDTM/ADaM conformance run and no eCTD packaging |
| Software lifecycle | No IQ/OQ/PQ pack, no 21 CFR Part 11 audit trail or electronic signature, no change-control board, and no formal verification of the statistical routines beyond the unit tests (including `tests/test_stats.py`, which checks the estimators against reference values) |
| Model governance | The physiology model is versioned, digest-hashed and optionally registered in the MLflow Model Registry — that is the *mechanism* for governance, but a governed use still needs an approved model-risk process |
| LLM position | A qualitative narrator. It is not used to compute endpoints, and any downstream use must document provider, model, temperature and cache state |
| Data protection | Because no real patient data enters the system, GDPR/HIPAA data-subject mechanics are not triggered by the simulation itself. Logs, traces and reports may still contain realistic-looking synthetic personas and should be handled accordingly |
| Medical-device classification | Not determined by this repository. Whether an intended use makes the tool a medical device or SaMD is a regulatory-affairs question for the adopter |

---

## 8. Cost and energy

Responsible use includes not spending tokens on questions the offline provider can answer.

- Volume: one row per patient per epoch (`include_baseline_epoch` adds epoch 0), and at most
  `MAX_LLM_CALLS_PER_PATIENT = 6` LLM calls per patient regardless of mode.
- Modes: `off` = zero calls (used by the calibration tests); `sample` = `llm_sample_rate` of
  rows; `triggered` = rows with `worst_ctcae_grade >= llm_trigger_grade` plus the seeded sample;
  `all` = every non-baseline epoch.
- Pre-run estimate: `cohort_size_estimate(protocol, config)` returns `rows`,
  `llm_calls_estimate`, `spark_partitions` and `epochs`, stored in the manifest under
  `estimate`. The shipped cluster profile sets `llm_mode: triggered`,
  `llm_sample_rate: 0.03`, `llm_trigger_grade: 3` specifically to avoid narrating every epoch.
- Re-runs are cheap when nothing changed: the response cache keys on provider + model +
  temperature + prompt, so a repeated run with a warm cache issues no provider calls, and cache
  hits are reported in `llm_cache_hit`, the trace summary (`cache_hit_rate`) and the manifest.
- Consumption is measured, not guessed: `LLMCallStats` and `TraceStore.summary()` report
  `tokens_in_total` / `tokens_out_total`, and the manifest stores `total_tokens_in` /
  `total_tokens_out`. Multiply those by the provider's price sheet instead of trusting an
  estimate.
- The `offline` provider is free and network-free; `echo` is a test double. Use `--offline` for
  CI, demos and any run where the qualitative narrative is not the question.
- Practical guidance: run a small `demo` or an `--llm-mode off` sweep to tune dose and
  endpoints, then spend tokens only on the shortlist; keep `max_concurrency`,
  `requests_per_second` and `burst` below the provider quota so the retry path is not exercised
  at scale.

---

## 9. Checklist before a real go/no-go decision

Do not present a simulation as support for a go/no-go decision until every applicable box is
ticked.

1. **Replace the priors.** Swap `resources/genomic_priors.yaml` for licensed reference data;
   document the source, version and the ancestry mixture you intend to recruit.
2. **Qualify the drug parameters.** Replace the default PK/PD values and AE models with
   estimates from real studies, including between-subject variability and covariate effects.
3. **Validate the learned component.** Retrain the residual head
   (`insilico-trial train-physiology`) on defensible data, record its metrics, and confirm that
   `physiology_model_version`/`digest` in the manifest is the model you approved.
4. **Pre-specify the analysis.** Fix the primary endpoint, MCID, responder threshold, stopping
   rules and multiplicity plan before looking at results; treat the protocol digest as the
   version of record.
5. **Calibrate against reality.** Compare simulated control-arm event rates and endpoint
   distributions with historical trial data; the calibration tests only check internal
   plausibility bands.
6. **Quantify uncertainty.** Run multiple seeds, vary priors and model parameters, and report
   the spread rather than a single point result.
7. **Decide the LLM's status.** For a regulated readout, run `--llm-mode off` or pin and
   document provider, model, temperature and cache; review the qualitative text for medical
   advice and stereotyping before it leaves the team.
8. **Independently review the statistics.** Have a statistician review `stats/estimators.py`
   usage, the missing-data assumptions and the decision rules.
9. **Confirm reproducibility.** Re-run with the same config and seed and verify identical
   Silver rows (`comparable_rows` ignores only `observation_ts` and `llm_latency_ms`); archive
   the manifest, the Silver Parquet and the version history.
10. **Fix the governance path.** Confirm storage, access control (`governance/namespace.py`
    grants, `terraform/unity_catalog.tf`), model registry and retention
    (`storage.time_travel_versions_kept`) match your SOPs.
11. **Answer the classification question.** Determine with regulatory affairs whether the
    intended use makes the tool a medical device / SaMD or an internal design aid.
12. **State the limitations in the output.** Keep the `DISCLAIMER` in the report and add the
    indication-specific gaps from section 5 to any slide or memo that cites the numbers.

---

## 10. If real patient data is ever added

There is no code path for it today. If a future release adds FHIR/OMOP ingestion to calibrate
priors (a long-term roadmap item), the following would have to change first:

- a lawful basis and a data-protection impact assessment for the ingestion path;
- pseudonymisation or access control **before** a dashboard export leaves the workspace — the
  dismiss-rationale in `docs/SECURITY_NOTES.md` is explicitly conditional on synthetic-only
  data and must be revisited;
- retention and deletion mechanics, not just `storage.time_travel_versions_kept`;
- an audit trail that satisfies the applicable regime, which is the same gap as section 7.

Until then, the strongest statement the project can make is the one it does make: no real
patient data is present, and the artefacts still look sensitive enough to deserve handling
rules.

---

## 11. Related pages

| Page | Why read it |
| --- | --- |
| [Security](Security) | The dismissed CodeQL alert, the conditions under which it must be revisited, and the data-minimisation controls |
| [Roadmap](Roadmap) | Which of the limitations above have a named initiative and entry point |
| [Why-Agents](Why-Agents) | Where the agent boundary is load-bearing and where it deliberately is not |
| [Pharmacology-and-Models](Pharmacology-and-Models) | The PK/PD and physiology assumptions the plausibility bands calibrate against |
| [Statistics-and-Readouts](Statistics-and-Readouts) | What the readout does and does not adjust for |
| [Reproducibility](Reproducibility) | How an illustrative configuration is recorded and replayed |
