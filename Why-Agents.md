# Why Agents

> **Audience** · product, science
> **Answers** · why three agents instead of one pipeline
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

This page is the architectural argument for the agent boundary in InSilicoTrial MAS: which
requirements force three separate decision-making actors, where agents are deliberately **not**
used, and what would break if the boundary were collapsed into a single simulation loop.

It is a design rationale, not a tutorial. For the roles themselves see [Agents](Agents); for the
surrounding stack see [Architecture](Architecture); for the science see
[Pharmacology-and-Models](Pharmacology-and-Models) and
[Statistics-and-Readouts](Statistics-and-Readouts).

## The question

Every system that calls itself multi-agent should answer one question first: *would a plain
simulation loop not do the same job?*

For a closed-form simulator the answer is usually yes — integrate a trajectory, sample noise,
repeat. For a randomised controlled trial the answer is no, because a trial is not one equation.
It is several actors with **different information**, **different objectives** and **their own
state**:

- a sponsor layer that screens, randomises, doses and titrates,
- participants whose next-epoch behaviour depends on their own accumulated history,
- a statistician who watches accumulating data and can stop the study.

Those are concurrent, stateful, message-passing decision-makers. Modelling them as agents is what
makes information barriers, sequential decisions and fault isolation *expressible*.

## The five requirements the agent boundary carries

### 1. State-dependent decisions across epochs

A participant's behaviour at epoch *n* depends on their own history: exposure so far, adverse
events suffered, adherence, whether they withdrew consent. Titration depends on the *observed*
value, not a planned one.

A closed-form simulator computes a trajectory; it cannot express "hold the dose because this
individual's ALT rose at epoch 3". The patient agent owns that history and emits exactly one
observation per epoch — `PatientStateObservation`, which is also the Silver row contract.

| Requirement | Where the state lives | Consequence if collapsed |
| --- | --- | --- |
| Titration on observed values | `ProtocolAgent.directive()` reads `protocol.dose_for_epoch(arm, epoch)` per epoch | Doses become a column, not a decision |
| Adherence and discontinuation | `PatientPersonaAgent.run()` sets `discontinue_from` and stops dosing from the next epoch | Becomes post-hoc filtering of a trajectory table |
| Cumulative exposure | `PatientPersonaAgent.cumulative_auc`, passed back into `exposure_for_epoch` | No exposure-response relationship over time |

### 2. Information barriers that must be enforced, not remembered

Blinding is a *structural* property of a trial, and the code shapes it:

- The patient agent's constructor takes `(profile, context, runtime)` — one phenotype, one shared
  context, one worker runtime. It never receives another patient's profile, the cohort frame, the
  engine result or the analysis.
- The dose it acts on arrives as a typed `DoseDirective` built by the protocol agent for that
  patient and that epoch.
- The biostatistician consumes the Silver frame *after* simulation; it does not run the trial, so
  unblinding and analysis are separated by an interface.
- The protocol agent knows allocations but not outcomes: `randomize()` writes `arm_by_patient`
  before any observation exists, and what comes back to it during the run is a deviation *reason*
  string when a patient discontinues — no measured values.

The boundary is an **API**, not a convention: passing forbidden information requires writing new
code, not forgetting a rule. One caveat belongs on the record — `AgentContext` carries the run-wide
`arm_by_patient` map, because a patient agent needs its own arm (`context.arm_of(patient_id)`).
The barrier is therefore an interface and code-review discipline, not a capability sandbox. That is
sufficient for the failure mode it targets (accidental look-ahead inside one loop), and it is
stated here rather than implied.

### 3. Interim decisions on partial data

DSMB rules are evaluated on the cohort *as it accumulates*:
`BiostatisticianAgent.evaluate_stopping_rules()` loops `epoch in range(rule.min_epoch, max_epoch+1)`
and recomputes each metric cumulatively up to that epoch, emitting one `StoppingRuleEvaluation` per
rule × arm × epoch.

Stopping, dose modification and adaptive escalation are sequential decision problems: the action at
epoch *n* is a function of the data available at epoch *n*. Monte Carlo sampling over final
readouts cannot represent them — you need actors that act at each step under the information they
actually have.

```mermaid
sequenceDiagram
    autonumber
    participant PR as Protocol Agent
    participant PT as Patient agents (cohort)
    participant BS as Biostatistician Agent
    Note over PR,BS: epoch 0 - baseline, no drug
    PR->>PT: DoseDirective(patient, epoch, dose_mg, time_hours)
    PT->>PT: PK/PD -> events -> adherence rule
    PT-->>BS: one PatientStateObservation per patient-epoch
    BS->>BS: cumulative metric up to this epoch, per rule and arm
    alt threshold crossed
        BS->>BS: StoppingRuleEvaluation(triggered=True, action=review|pause|stop)
    end
    Note over PR,BS: epoch n+1 repeats with the updated state
```

### 4. Fault isolation and cost control at cohort scale

Runs of 10^4 to 10^6 agent-epochs go against an external LLM provider when narration is enabled.
Something will throttle, time out or return malformed JSON. Because each persona is an agent, a
failure degrades **one observation**:

1. `ResilientLLMClient` retries transient failures with exponential backoff (max 3 attempts by
   default), then calls the offline provider and returns
   `error = "fallback after <Type>: <msg>"` with `attempts = 3`.
2. If the call still raises, `PatientPersonaAgent._narrate()` catches it, classifies it with
   `error_kind(exc)` into a fixed label (`timeout`, `connection`, `io-error`, `invalid-value`, …)
   and records it in the `llm_error` Silver column.
3. The epoch row is still emitted; the timeline stays complete.

`tests/test_agents.py::test_llm_failure_is_recorded_not_fatal` asserts that a deliberately broken
client leaves every dosing row with a non-empty `llm_error` **and** a full timeline. In a
single-process pipeline an unhandled provider error is a failed simulation.

The per-patient call cap (`MAX_LLM_CALLS_PER_PATIENT = 6`) plus `llm_mode` (`off`, `sample`,
`triggered`, `all`) is what keeps cost bounded: the narration decision is made by the agent, per
epoch, from a seeded draw (`rng_for(seed, run_id, patient_id, epoch, "llm-sample")`).

### 5. The same unit of work everywhere

The agent's per-patient step is the unit of parallelism. The identical agent code runs in a single
process, in a process pool and inside Spark (`applyInPandas` / `mapInPandas`) through the shared
entry points in `engine/partition.py`.

Every draw comes from an explicit seed tuple rather than a shared stream:

```python
rng_for(seed, protocol_id, "cohort")                       # cohort demographics
rng_for(seed, protocol_id, "randomisation", stratum)       # allocation
rng_for(seed, "drug-sensitivity", patient_id)              # per-patient sensitivity
rng_for(seed, "measurement", patient_id, epoch)            # measurement noise
rng_for(seed, run_id, patient_id, epoch, term)             # adverse-event draw
rng_for(seed, run_id, patient_id, epoch, "llm-sample")     # narration decision
```

Partitioning therefore cannot change a number. Without a clean agent boundary, engine portability
would mean three implementations of the science instead of one; the cross-engine equivalence tests
are listed in [Engines-and-Scaling](Engines-and-Scaling) and
[Testing-and-Verification](Testing-and-Verification).

## Where agents are *not* needed (and are not used)

The claim is deliberately narrow: agents are the **orchestration and decision layer**, not the
numerics. Roughly 15.7k lines of Python live under `src/insilico_trial_mas/`
(`find src -name "*.py" | xargs wc -l`), of which the three agent classes account for about 1.4k.

| Layer | Implementation | Why it is not an agent |
| --- | --- | --- |
| PK/PD | `ml/pk_pd.py` — one-compartment kinetics with closed-form repeated-dose superposition, O(1) per epoch | A formula, not a decision-maker |
| Learned biomarker head | `ml/physiology.py` (`RidgeResidualHead`) + `ml/training.py` — one ridge artefact, trained offline, applied as a pure function | Deterministic function application |
| Statistics | `stats/estimators.py` — Wilson, Newcombe, Welch, Fisher exact, Mann-Whitney, Benjamini-Hochberg | Deterministic estimators with no autonomy |
| Storage and governance | `storage/*`, `governance/*` — Delta Lake or versioned Parquet, Unity Catalog naming | Infrastructure, not actors |
| The LLM | A **component inside** the persona agent (narration of symptoms), not its controller | Medical decisions come from the mechanistic model; the LLM adds qualitative text under a validated JSON contract |

The LLM point is the one that matters most for a regulated audience. The persona prompt is a
patient-voice narrator: `PATIENT_PERSONA_SYSTEM_PROMPT` states that the persona is not a physician
and never gives medical advice, and `parse_symptom_response()` rejects any answer containing a
forbidden medical-advice marker. Physiology, exposure and adverse-event probabilities are computed
before the model is consulted; the narration is merged afterwards (see [LLM-Integration](LLM-Integration)).

With `llm.provider: offline` — the default — the entire platform produces identical results with
no model in the loop, because the offline provider emits the same JSON contract from a documented
deterministic heuristic.

## What would actually break without them

1. **Causality.** Adherence, discontinuation and titration would collapse into post-hoc filtering
   of a trajectory table, losing the chain event → decision → next observation.
2. **Blinding.** It would become a documentation promise instead of an interface: any contributor
   could read cohort aggregates from inside the per-patient loop.
3. **Interim analyses.** They could not exist, so no DSMB simulation and no adaptive design — the
   stopping rules would become a post-hoc summary of rates.
4. **Resilience.** One provider outage would end a 10,000-patient run instead of degrading a
   handful of narration rows.
5. **Extensibility.** Adding a role (site/PI agent, regulator agent, market-access agent) would
   mean editing the core loop instead of implementing an interface against `BaseAgent` and the
   typed message contracts.

## Classical MAS definition versus an LLM-driven swarm

This is a multi-agent system in the textbook sense, not in the marketing sense.

| Property | How it is realised | Evidence in code |
| --- | --- | --- |
| Autonomous | Each agent owns its state and its loop | `PatientPersonaAgent.run()` iterates its own epochs; `ProtocolAgent` owns screening/allocation state |
| Reactive | Agents respond to directives and observations | `directive()` → exposure → prediction → AE sampling → adherence rule, rebuilt every epoch |
| Proactive | Agents pursue a goal | Patient agent models one participant's response; protocol agent titrates arms; statistician monitors safety |
| Social | Agents communicate through typed messages | `DoseDirective`, `PatientStateObservation`, `StoppingRuleEvaluation`, `AdverseEventRecord`, `SymptomReport` |
| Heterogeneous roles | Three roles, one context, one base class | `role = "protocol" / "patient" / "biostatistician"`, all deriving from `BaseAgent` |

What it is **not**: an LLM-driven autonomous swarm. There is no free-running agent loop, no
tool-calling planner and no emergent behaviour. Policies are mechanistic, seeded and reproducible;
the language model occupies one narrow, validated slot. That distinction is what makes the system
auditable, and it is visible in the ordering: exposure and physiology are computed *before* the
persona is consulted, so changing the provider can change the narrative columns (`symptoms_json`,
`symptom_summary`, verbatim quotes) and — through a reported adherence intent — the dosing path, but
never the PK/PD arithmetic. With `llm.provider: offline` (the default) the whole pipeline runs with
no model in the loop at all.

## The one-paragraph version for a review

> The trial has three actors with different information and different decisions: the protocol layer
> that screens, randomises, doses and titrates; the participants, whose next-epoch behaviour depends
> on their own accumulated history; and the statistician, who evaluates interim data against
> stopping rules. Those are concurrent, stateful, message-passing decision-makers — agents. Making
> them separate agents gives enforced blinding (a patient cannot see the cohort), interim analyses
> on accumulating data, per-agent fault isolation when an LLM call fails, and one unit of work that
> runs unchanged in a process pool or inside Spark with bit-identical output. The PK/PD, the ML head
> and the statistics are ordinary deterministic functions — agents were required for the
> orchestration and the decision boundaries, not for the arithmetic.

## Where to go next

| Question | Page |
| --- | --- |
| What exactly does each agent do? | [Agents](Agents) |
| How do the layers fit together? | [Architecture](Architecture) |
| How is determinism achieved and checked? | [Reproducibility](Reproducibility) |
| Why is the LLM not in charge? | [LLM-Integration](LLM-Integration) |
| What is the model allowed to be used for? | [Ethics-and-Limitations](Ethics-and-Limitations) |
