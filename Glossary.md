# Glossary

> **Audience** · everyone
> **Answers** · the vocabulary used across the code and the docs
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

Definitions written for a mixed audience — clinical, statistical, data-platform and
engineering — with a note on how each term is used *in this project*. Where a term has a
specific implementation here, the module or table is named so the definition can be checked
against the code. Deeper explanations are linked at the end of each section.

---

## Clinical trials

**Protocol** — The pre-specified document that defines who may enter a trial, how they are
allocated, what they receive, what is measured and when the study must stop. Here it is
`TrialProtocol` in `schemas.py`, loaded from YAML (`conf/trial_protocol_demo.yaml`), validated
on load and reduced to a 16-character digest that makes later edits detectable.

**Arm** — One treatment group in a trial. In this project an `ArmSpec` carries `arm_id`, a
label, `dose_mg`, an `allocation_weight` and an optional titration schedule. The demo protocol
has three arms: placebo, 50 mg and 150 mg twice daily.

**Control arm** — The comparator arm, which the schema requires to be placebo
(`is_control: true`, `dose_mg: 0`). Every treatment comparison in the readout is made against it.

**Randomisation** — Assignment of participants to arms by chance. Here it is deterministic
stratified permuted-block randomisation (`ProtocolAgent.randomize`), stratified over the
`randomization.strata` fields, and it produces an auditable allocation table with per-arm
counts written to the run manifest.

**Blinding** — Keeping participants, investigators and analysts unaware of the assignment. In
this platform blinding is structural rather than declarative: a Patient Persona Agent receives
only its own history and a `DoseDirective`, never cohort-level results or another patient's arm,
and the Biostatistician Agent analyses the cohort without participating in running it.

**Epoch** — This project's discrete dosing interval (12 hours in the demo protocol). Epoch 0 is
the untreated baseline; epochs 1..N are dosing epochs, and one Silver row is written per patient
per epoch.

**Endpoint** — A quantity the trial is designed to measure, declared as an `EndpointSpec` with a
Silver column, a kind (`continuous`, `binary`, `count`), a direction, and optionally an MCID, a
response threshold and an evaluation epoch. The first endpoint with `is_primary: true` is the
primary endpoint.

**MCID (minimal clinically important difference)** — The smallest change in an endpoint that
would matter clinically. It is declared per endpoint; `meets_mcid` in the comparison table asks
whether the observed effect clears it in the declared direction.

**Responder** — A participant who meets a binary endpoint definition at the evaluation epoch.
The demo endpoint counts a responder when the change in systolic blood pressure is
`<= -10 mmHg` (the `direction: decrease` side of `response_threshold: -10.0`); the responder
rate is reported per arm with a Wilson confidence interval.

**ITT (intention-to-treat)** — Analysing participants as randomised, including those who
discontinued. The analysis frame here is one row per enrolled patient at that patient's last
simulated epoch, so discontinuations stay in the analysis, and the CDISC-inspired `ADSL` dataset
sets `ITTFL = "Y"` for every subject.

**Adherence** — Whether a participant actually takes the scheduled doses. This project records an
`adherence_intent` per observation and stops dosing after a discontinuation trigger; partial
adherence (missed doses, interruptions, re-starts) is a documented gap and a roadmap item.

**Discontinuation** — Permanent withdrawal from study treatment, recorded as a protocol deviation
with a reason. In the shipped logic a CTCAE grade 4 event triggers discontinuation, after which
`dose_mg` is 0.

**AE (adverse event)** — Any untoward medical occurrence, here sampled from per-term logistic
models with a CTCAE grade distribution. Whether an event is model-generated, LLM-reported or
escalated by the LLM is preserved in the `source` field (`model`, `llm`, `hybrid`).

**SAE (serious adverse event)** — An adverse event meeting seriousness criteria; declared per
term with `serious: true`. The readout reports `sae_rate` as the proportion of patients in the
arm with at least one serious event.

**CTCAE** — The Common Terminology Criteria for Adverse Events severity scale, grades 1–5. The
platform uses CTCAE-style grades: each AE model declares a grade distribution, the schema
normalises it, and grade 5 events are counted as deaths in `mortality_rate`.

**MedDRA** — The medical dictionary used to code adverse events into preferred terms and system
organ classes. This project uses MedDRA-*style* terms and system organ class strings supplied in
the protocol's `ae_models`; no licensed MedDRA dictionary is bundled.

**DSMB (Data Safety Monitoring Board)** — The independent body that reviews accumulating safety
data and can recommend modification or stopping. In this platform a `StoppingRuleSpec` is the
DSMB rule: metric, threshold, comparator, action (`review`, `pause`, `stop`), an optional
`min_epoch` and an optional arm list, evaluated per epoch and written to
`gold/stopping_rule_evaluations`.

**Interim analysis** — Analysis of accumulating data before the end of the trial. Because the
Biostatistician Agent evaluates stopping rules at each epoch on the data available at that
epoch, the readout contains a genuine interim sequence rather than a single final analysis.

**CONSORT** — The reporting standard for the flow of participants through a trial (screened,
excluded with reasons, randomised, analysed). The platform records screen-failure reasons and
emits a CONSORT-style disposition for the dashboard.

**CDISC / SDTM / ADaM** — The Clinical Data Interchange Standards Consortium study data
tabulation (SDTM) and analysis data (ADaM) models. The exports here are CDISC-*inspired* subsets
(DM, EX, VS, AE, ADSL, ADVS, ADAE) with a `define.json`; they are not conformance-validated and
there is no Define-XML.

**Phase I / II / III** — The conventional stages of clinical development: safety and dose finding
(I), exploratory efficacy and dose selection (II), confirmatory efficacy (III). The demo protocol
is a Phase II dose-finding study (`phase: PHASE_II`); adaptive Phase I escalation (CRM/BOIN) is a
roadmap item.

Deeper: [Pharmacology-and-Models](Pharmacology-and-Models), [Statistics-and-Readouts](Statistics-and-Readouts),
[Ethics-and-Limitations](Ethics-and-Limitations).

---

## Pharmacology and modelling

**PK (pharmacokinetics)** — What the body does to a drug: absorption, distribution, metabolism
and elimination, expressed as concentration over time. Here: a one-compartment oral model with
first-order absorption and closed-form repeated-dose superposition (`ml/pk_pd.py`).

**PD (pharmacodynamics)** — What the drug does to the body. Here: a sigmoid Emax effect on the
average steady-state concentration (peak concentration for QTc and hepatotoxicity), plus placebo
effect, disease progression, comorbidity burden, per-patient sensitivity and measurement noise.

**Cmax** — Peak plasma concentration after a dose. The platform records the full exposure vector
per epoch and uses peak concentration for the toxicity links where peak matters.

**AUC (area under the concentration–time curve)** — Total exposure over a period. Here:
`auc_epoch_mg_h_l` for one dosing interval, plus `cumulative_exposure`; a regression guard exists
because an earlier version extrapolated AUC beyond one interval and inflated adverse-event rates.

**Clearance (CL)** — The volume of plasma cleared of drug per unit time. Derived per patient from
body weight, age, sex, eGFR and CYP2D6 phenotype, from the protocol's
`clearance_ml_min_per_kg` baseline.

**Volume of distribution (V)** — The apparent volume into which the drug distributes, scaling the
concentration for a given dose. Taken from `volume_of_distribution_l_per_kg` and adjusted by body
weight and body composition.

**Half-life (t½)** — The time for the concentration to halve; the elimination rate constant is
`ke = ln2 / t½`. `t_half` is a protocol parameter, overridable per drug.

**Emax** — The maximum effect a drug can produce in an Emax model. Declared as an `emax` profile
in the protocol; the PD link is monotone and bounded, which the tests assert.

**EC50** — The concentration producing half of the maximum effect; with the Hill coefficient it
sets the steepness of the concentration–effect curve.

**Exposure–response** — The relationship between how much drug a patient is exposed to and how
much effect (or toxicity) follows. The readout reports an `exposure_ratio`, a dose-response table
and exposure-driven AE risk, which is why the calibration bands check dose monotonicity.

**Covariate** — A patient characteristic that modifies a model's prediction, such as age, sex,
BMI, eGFR, comorbidity count or a pharmacogenomic marker. AE models declare their coefficients
per covariate (`age_z`, `egfr_z`, `hla_b_57_01`, …), and the fitting script accounts for the mean
covariate contribution of the actual cohort.

**Mechanistic model** — A model whose structure encodes the assumed causal mechanism rather than
being fitted end to end. `MechanisticPhysiology` (`version = "mechanistic-v1"`) is the auditable
backbone; it runs without any trained artefact.

**Residual head** — The learned component that corrects the mechanistic backbone: a NumPy ridge
regression trained on synthetic historical cohorts, saved as a versioned, digest-hashed artefact
and optionally registered in the MLflow Model Registry. If no artefact is present the pipeline
falls back to the mechanistic model rather than failing.

**Calibration (in this project)** — Checking that simulated trials land in clinically recognisable
bands (therapeutic exposure, plausible effect size, non-catastrophic AE profile, monotone dose
response) and fitting AE parameters to declared cumulative-incidence targets instead of
hand-tuning logistic intercepts. Bands are internal plausibility checks, not external validation.

**Placebo effect / disease progression** — The improvement seen on placebo and the worsening of
the underlying condition over time; both are modelled explicitly so a treatment effect is not
credited with the whole change from baseline.

Deeper: [Pharmacology-and-Models](Pharmacology-and-Models), [Testing-and-Verification](Testing-and-Verification) section 4.

---

## Statistics

**Confidence interval (CI)** — A range that would contain the true value in a stated proportion
of repeated studies. Every arm-level proportion and mean in the readout carries one, and the
dashboard renders them as error bars and forest plots.

**Wilson interval** — A score-based confidence interval for a binomial proportion; preferred to
the normal approximation for small counts or extreme proportions, both of which occur in
per-term adverse-event rates. Implemented and tested in `stats/estimators.py`.

**Newcombe interval** — A confidence interval for the *difference* between two independent
proportions, built from the two Wilson intervals. Used for responder-rate and AE-rate risk
differences; the implementation uses `math.hypot` (a CodeQL fix).

**Welch t-test** — A two-sample t-test that does not assume equal variances, used for continuous
endpoints between an arm and control. It returns the statistic and a two-sided p-value.

**Fisher exact test** — An exact test of association in a 2×2 table, used where counts are small
enough that an asymptotic test would be unreliable. Checked against known reference values.

**Mann-Whitney U** — A rank-based test for a shift between two distributions, used as a
non-parametric companion to the t-test; it does not assume normality.

**Benjamini-Hochberg (BH)** — A procedure that controls the false discovery rate across many
tests by comparing ranked p-values against `(i/m)·α` and returning q-values. Used to control
multiplicity across the secondary endpoint and safety comparisons, which is why the comparison
tables carry both `p` and `q`.

**Multiplicity** — The inflation of false-positive risk when many hypotheses are tested at once.
Here it is controlled with BH across secondary endpoints; the primary analysis is unadjusted, and
there is no group-sequential alpha spending.

**Forest plot** — A chart that displays each endpoint's effect estimate with its confidence
interval on a common axis, so direction and precision can be compared at a glance. The dashboard's
Overview screen renders one for every endpoint.

**Bootstrap** — Resampling with replacement to estimate the sampling distribution of a statistic
without a closed form. This implementation is seeded, so a bootstrap interval is deterministic
and reproducible; it is tested by asserting it brackets the point estimate.

**Power** — The probability of detecting a real effect of a given size at a given sample size and
variance. The platform does not ship an analytic power calculator; design trade-offs (sample
size, effect size, endpoint choice, stopping rules) are explored by running cohorts at different
sizes and comparing the resulting intervals.

Deeper: [Statistics-and-Readouts](Statistics-and-Readouts), [Testing-and-Verification](Testing-and-Verification) section 2.

---

## Computing

**In silico** — Latin for "in silicon": an experiment performed by simulation on a computer, as
opposed to *in vivo* (in a living organism) or *in vitro* (in a test tube).

**Multi-agent system (MAS)** — A system in which the work is performed by several autonomous,
stateful actors that communicate through messages. Here the actors are the Protocol Agent, the
Patient Persona Agents and the Biostatistician Agent, and the messages are typed objects such as
`DoseDirective`, `PatientStateObservation` and `StoppingRuleEvaluation`.

**Agent** — An autonomous component that owns its state and decision loop, reacts to inputs and
pursues a goal. The patient agent's goal is to model one participant's response; the protocol
agent's is to allocate and dose; the biostatistician's is to analyse and monitor. The platform's
agents are mechanistic and seeded — not LLM-driven — so their behaviour is reproducible.

**Digital twin** — A per-patient simulated counterpart: phenotype, medical history,
pharmacogenomic markers and a per-epoch physiological trajectory. In this project each digital
twin is exactly one Patient Persona Agent, and its trajectory is the set of Silver rows sharing
its `patient_id`.

**Determinism** — The property that the same inputs and seed produce the same outputs. The
platform guarantees it by deriving every stochastic draw from `sha256(seed, run, patient, epoch,
purpose)`, so execution order and partitioning cannot change a number.

**Seeding** — Choosing the deterministic starting point for pseudo-random draws. Here a draw is a
pure function of the seed tuple rather than a position in a shared stream, which is what makes
order-independent reproducibility possible; `stable_hash` plays the same role for identifiers and
digests.

**Medallion architecture** — A layered lakehouse pattern in which data quality increases layer by
layer. Here: **bronze** holds inputs (`synthetic_cohort`, `protocol_definitions`,
`llm_raw_traces`), **silver** holds the per-patient-epoch observation contract and derived tables
(`patient_states`, `adverse_events`, `protocol_deviations`, `screen_failures`), and **gold** holds
aggregates (`arm_summaries`, `endpoint_comparisons`, `safety_summary`,
`stopping_rule_evaluations`, `run_manifest`, `lineage_edges`).

**Delta Lake** — The open table format that adds ACID transactions, schema enforcement and time
travel to Parquet files on object storage. Used as the storage backend on Databricks; the local
store implements the same version semantics so the pipeline is backend-agnostic.

**Time travel** — Reading a table as of an earlier version. Exposed as `VERSION AS OF` on Delta,
`versionAsOf` in the API, and `insilico-trial time-travel --table silver/patient_states
--version 1`; the local store keeps `time_travel_versions_kept` (32 in the shipped profile)
version directories.

**Unity Catalog** — Databricks' governance layer for catalogs, schemas, volumes, grants and
lineage. The platform uses three-part names, per-agent service principals (protocol → bronze,
patient → silver, biostatistician → gold) and an additional application-level lineage graph that
Unity Catalog cannot see.

**MLflow** — The experiment-tracking, model-registry and tracing layer. Runs log parameters,
metrics and artefacts; the physiology residual head can be registered as a model version;
LLM spans feed the Lineage & traces screen. Tracking is failure-tolerant: it can never fail a
simulation.

**Spark (PySpark)** — The distributed compute engine. Here it executes the same agent code
through `applyInPandas` (cohort mode) or `mapInPandas` (balanced mode), and is verified to produce
bit-identical rows to the sequential reference implementation.

**Arrow** — The columnar in-memory format Spark uses to move data between the JVM and Python
(and between pandas and Parquet). It is the reason the per-partition boundary is cheap, and the
reason batch splitting is expressed in Arrow batches.

**Parquet** — The columnar file format used for the local lake and under Delta. One row per
patient-epoch makes the Silver table naturally columnar-friendly: analysis reads a few columns
across many rows.

**Delta Live Tables / Lakeflow** — Databricks' declarative pipeline framework with built-in data
quality expectations and lineage. Bringing the medallion flow under it is a long-term roadmap
item; today the flow is defined imperatively in `pipeline.py`.

**LLM (large language model)** — The persona narrator. It is a component inside the patient
agent, not the agent's controller: it produces qualitative symptom text under a validated JSON
contract, may add or escalate adverse-event terms, and can never compute an endpoint, a dose or a
safety signal.

**Prompt** — The instruction text sent to the model. Here it is built from a fixed system prompt
plus a per-observation template that includes the model-predicted vitals and adverse-event
probabilities; the prompt's hash is stored so a response can be correlated with the exact request
that produced it.

**Token** — The unit of text a language model bills and limits by. Token counts
(`llm_tokens_in`, `llm_tokens_out`, and totals in the manifest) are recorded per observation, which
is what makes cost measurable rather than estimated.

**RAG (retrieval-augmented generation) — deliberately not used.** There is no vector store, no
document corpus and no retrieval step anywhere in the LLM path. Narration is grounded in the
observation itself: the prompt carries that patient-epoch's model-predicted vitals and AE
probabilities, which is a stronger and cheaper grounding than retrieving reference text. A
retrieval layer would also add an unversioned dependency — an index that changes independently of
the code — into a pipeline whose value proposition is bit-reproducibility. What is used instead:
a fixed prompt template, a versioned JSON contract, prompt hashes, a response cache and a
deterministic offline provider.

Deeper: [Architecture](Architecture), [Data-Model](Data-Model), [LLM-Integration](LLM-Integration),
[Reproducibility](Reproducibility).

---

## Project-specific terms

**Run manifest** — The provenance record of a run, in two forms: the queryable single-row
`gold/run_manifest` (protocol id and digest, package version, git revision, engine, Spark
version, seed, cohort sizes, model version and digest, LLM provider/model/temperature/mode, call
and token totals, storage backend, timings) and the full `<run_dir>/run_manifest.json` replay
document, which additionally embeds the whole protocol, the whole configuration, cohort summary,
screening and allocation, the pre-run estimate, engine plan and stats, storage locations,
environment report, trace summary, analysis overview, report paths, CDISC export paths, lineage
graph and Mermaid source, protocol warnings, and the suggested replay command.

**Digest** — A short, stable hash that identifies a version of something without storing it. The
protocol digest is the first 16 hex characters of the SHA-256 of the canonical protocol payload;
the physiology model digest hashes the model's canonical JSON; the prompt hash hashes the system
prompt plus the user prompt. Digests are what make "the protocol was edited after the readout"
detectable and what tie a model artefact to a manifest.

**Engine** — The execution backend behind one `BaseEngine` interface: `sequential` (the reference
implementation), `local` (a process pool with per-worker asyncio and bounded LLM concurrency) and
`spark` (`applyInPandas` in cohort mode, `mapInPandas` in balanced mode). `auto` resolves the best
available backend and `strict_engines` refuses a requested-but-unavailable backend instead of
silently degrading.

**Cohort partition** — A unit of parallel work. Patients are assigned round-robin to `n_cohorts`
cohorts (`cohort_id` = `COHORT-{index % n_cohorts + 1}`); `partition_mode: cohort` keeps a cohort
together in one Spark partition and `cohorts_per_partition` amortises worker start-up, while
`partition_mode: balanced` splits work into equal Arrow batches to remove the large-cohort
straggler. Because every draw is seeded per patient and epoch, the partition layout cannot change
a number.

**Directive** — A `DoseDirective`: the Protocol Agent's instruction to one patient agent for one
epoch, carrying a directive id, patient id, arm id, epoch, `dose_mg`, `time_hours` and a
human-readable `instruction` (for example "administer 150 mg ORAL", or "withhold study drug
(placebo arm)"). Titration is applied when the directive is built.

**Observation** — One `PatientStateObservation`, i.e. one row of `silver/patient_states`: the
50-column contract holding identity, arm, dose and exposure, vitals, biomarker composite, responder
flag, adverse-event summary, discontinuation and adherence fields, LLM telemetry and timestamps.
It is the unit of both the analysis and the cross-engine equivalence tests.

**Narration** — The qualitative text an LLM persona produces for a patient-epoch: up to three
symptoms with CTCAE grades, a summary and verbatim quotes, validated against a JSON contract and
filtered for medical advice. Narration reaches Silver through `symptoms_json`,
`symptom_summary` and the `llm_*` telemetry columns, and it is always separable from modelled
events by the `source` field.

**DSMB rule (as implemented)** — A `StoppingRuleSpec` plus its evaluation: at each epoch the
Biostatistician Agent computes the declared metric (`grade3_plus_rate`, `sae_rate`,
`mortality_rate` or `alt_elevation_rate`) per arm, compares it to the threshold with the declared
comparator, respects `min_epoch` and `applies_to_arms`, and records a triggered/not-triggered row
with the action (`review`, `pause`, `stop`) and the number at risk in
`gold/stopping_rule_evaluations`. The dashboard shows these as threshold monitors and safety
alerts.

**Screen failure** — A candidate who does not meet the eligibility criteria. Failures are counted
with their reasons in `silver/screen_failures` and summarised in the CONSORT-style disposition, so
the gap between "generated" and "enrolled" is always explainable — which is why, in the measured
FAQ examples, 2,000 generated patients become 1,639 enrolled.

**Titration** — A protocol rule that changes the dose during the study (for example, starting at a
lower dose from a given epoch and stepping up to a maximum). Modelled in `TitrationSpec` and
applied by `dose_for_epoch`, so the directive for an epoch already reflects it.

**Safety alert** — A derived signal in the readout: an arm whose observed event rate differs from
control beyond a configured margin, or a threshold monitor approaching its stopping rule. Alerts
are advisory labels, not decisions.

**Provenance** — The typed record (`SimulationProvenance`) of everything needed to reproduce a
run: identity, engine, model, LLM policy, storage, timings and token totals. It is what the run
manifest, the dashboard's Reproducibility screen and the lineage edges are all built from.

Deeper: [Data-Model](Data-Model), [Reproducibility](Reproducibility), [Agents](Agents),
[User-Interface](User-Interface).

---

## Related pages

| Page | Why read it |
| --- | --- |
| [Architecture](Architecture) | How the terms above fit together as a system |
| [Data-Model](Data-Model) | The Bronze/Silver/Gold tables and every column contract |
| [Pharmacology-and-Models](Pharmacology-and-Models) | PK/PD and the hybrid physiology model in detail |
| [Statistics-and-Readouts](Statistics-and-Readouts) | How the estimators become a readout |
| [Testing-and-Verification](Testing-and-Verification) | Which claim is proven by which test |
| [Ethics-and-Limitations](Ethics-and-Limitations) | The boundary of what any of these terms can claim here |
