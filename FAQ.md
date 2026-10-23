# FAQ

> **Audience** · everyone
> **Answers** · short answers to the questions that come up most
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

Short, direct answers. Every claim here is checkable in the repository; the page that goes
deeper is linked at the end of each answer.

---

## Scope and scientific claims

### 1. Is the data real?

No. Every patient is generated from population priors and the run seed — no module reads an
external patient dataset. The only inputs are YAML files (`conf/*.yaml` and
`src/insilico_trial_mas/resources/genomic_priors.yaml`), and `patient_id` is a hash of the
seed, the protocol id and the index. The priors are illustrative: order-of-magnitude
consistent with published literature, but explicitly not a validated source.

Deeper: [Ethics-and-Limitations](Ethics-and-Limitations).

### 2. Can it be used for a regulatory submission?

No. The project claims no submission readiness: the CDISC export is SDTM/ADaM-*inspired*
structure written as `define.json` (not Define-XML), there is no controlled-terminology
validation, no conformance run, and no IQ/OQ/PQ, audit trail or e-signature. It is positioned as
trial-design decision support — dose selection, sample size, endpoint and stopping-rule
trade-offs. Moving it towards a regulated workflow is a long-term roadmap item.

Deeper: [Ethics-and-Limitations](Ethics-and-Limitations) section 7, [Roadmap](Roadmap).

### 3. Why agents instead of one simulation loop?

Because a trial is three actors with different information and different decisions, not one
equation: the protocol layer screens, randomises, doses and titrates; each participant's next
step depends on their own accumulated history; the statistician watches accumulating data
against stopping rules. Modelling them as agents makes blinding an interface rather than a
convention, allows interim analyses on partial data, and isolates an LLM failure to a single
observation. The PK/PD, the learned head and the statistics are deliberately ordinary
deterministic functions, not agents.

Deeper: [Why-Agents](Why-Agents), [Agents](Agents).

### 4. Does the LLM decide anything?

No. The persona model is a narrator with a validated JSON contract. It cannot change
mechanistic output; it may escalate the CTCAE grade of an existing adverse-event term (recorded
as `source = "hybrid"`) or add terms (recorded as `source = "llm"` with
`soc = "Reported by patient (LLM)"`), and both remain separable in Silver. A response
containing medical-advice markers is rejected wholesale with a recorded `parse_error`, and the
per-patient call cap is six.

Deeper: [LLM-Integration](LLM-Integration), [Ethics-and-Limitations](Ethics-and-Limitations) section 4.

### 5. Why no SciPy?

The statistical estimators are implemented in-house — Wilson and Newcombe intervals, mean CIs,
Welch t, two-proportion z, Fisher exact, Mann-Whitney U, Benjamini-Hochberg, bootstrap and
Cohen's d — and each is tested against closed forms or reference values. Keeping the numerical
path to NumPy means a readout is bit-reproducible across environments instead of depending on
the BLAS/LAPACK build a SciPy wheel happened to link against. It also keeps the dependency
footprint small enough for any Databricks runtime.

Deeper: [Statistics-and-Readouts](Statistics-and-Readouts), [Testing-and-Verification](Testing-and-Verification) section 2.

### 6. Why is the offline LLM the default?

So that a full trial — cohort, agents, Silver, Gold, report, dashboard — runs with no
credentials, no network and no cost, and so that CI and the test suite are hermetic and
deterministic. The offline provider implements the same JSON contract as the real providers, so
switching to Bedrock or OpenAI changes the narrative text, not the pipeline. Every run manifest
records which provider, model, temperature and mode actually produced the readout.

Deeper: [Configuration-and-Credentials](Configuration-and-Credentials), [LLM-Integration](LLM-Integration).

---

## Running it

### 7. Do I need Databricks or AWS?

No. The same code runs end to end on a laptop, in Docker, on Databricks Community Edition and
on a Databricks/AWS workspace. Databricks adds Spark distribution, Delta Lake, Unity Catalog and
MLflow; the local Parquet store implements the same versioned medians so nothing in the pipeline
changes.

Deeper: [Getting-Started](Getting-Started), [Engines-and-Scaling](Engines-and-Scaling).

### 8. Does it need a GPU?

No GPU code exists anywhere in the package, and none is required: the models are NumPy ridge
regression and closed-form PK/PD, and Spark runs on CPU. GPU inference for the learned head is
listed as a long-term roadmap item aimed at million-agent cohorts, not as a current requirement.

Deeper: [Roadmap](Roadmap), [Pharmacology-and-Models](Pharmacology-and-Models).

### 9. How big a cohort runs on a laptop?

Comfortably in the thousands of patients, bounded by memory for the Silver frame (one row per
patient-epoch). For calibration on the machine used to write this page — 8 vCPU, 15.2 GB RAM,
Python 3.12.3, `local` engine, offline provider — `insilico-trial demo --patients 2000 --epochs
8` enrolled 1,639 patients, produced 14,751 Silver rows and finished the pipeline in 15.9
seconds. The shipped local profile defaults to 1,000 patients and `make simulate` to 2,000;
the runbook sizes 1,000,000 patients on 32+ workers.

Deeper: [Engines-and-Scaling](Engines-and-Scaling), [Deployment-Databricks-AWS](Deployment-Databricks-AWS).

### 10. How long does a run take?

It scales with patient-epochs and with the number of LLM calls, not with wall-clock surprises.
The measured laptop figures above work out at roughly 1 ms of pipeline time per Silver row for the
larger run and about 2 ms for the smaller one, where interpreter start-up and fixed overheads are a
bigger share (both with `llm_mode: triggered` and the offline provider). The runbook publishes
indicative cluster numbers — under a minute for 1,000 patients × 8 epochs on three nodes, 3–8 minutes for 10,000,
20–45 minutes for 100,000, and hours for a million. Narration is the variable part: `llm_mode:
triggered` with `llm_sample_rate: 0.03` and `llm_trigger_grade: 3` is the shipped cluster
policy for exactly that reason.

Deeper: [Deployment-Databricks-AWS](Deployment-Databricks-AWS), [LLM-Integration](LLM-Integration).

### 11. What does a run cost on Databricks?

No price is published in the repository, and cost is measured rather than estimated: LLM
narration dominates, and every run records `total_llm_calls`, `total_tokens_in`,
`total_tokens_out` and `duration_seconds` in `gold/run_manifest`. The controls are
`llm_mode`/`llm_sample_rate`/`llm_trigger_grade` (how many epochs are narrated), the response
cache on shared storage so re-runs issue no provider calls, spot workers with fallback, a
cluster-policy DBU/hour cap, and `tracking.log_artifacts: false` for large sweeps. Multiply the
recorded tokens by your provider's price sheet.

Deeper: [Deployment-Databricks-AWS](Deployment-Databricks-AWS), [Observability-and-Troubleshooting](Observability-and-Troubleshooting).

### 12. Which Python versions are supported?

Python 3.10, 3.11 and 3.12. `pyproject.toml` declares `requires-python = ">=3.10"` and CI runs
the suite on all three versions with `fail-fast: false`, so a version-specific regression fails
one leg instead of hiding behind the others.

Deeper: [Getting-Started](Getting-Started), [Testing-and-Verification](Testing-and-Verification) section 7.

### 13. Does it work on Windows?

There is no Windows CI leg, so it is not a supported target. The package is pure Python and the
local engine uses a spawn-based process pool, which is Windows-compatible; the friction is
tooling — `scripts/bootstrap.sh` and the `Makefile` assume a POSIX shell, so use WSL or Git Bash
for those, or run the CLI directly. Docker Desktop covers the container path without any shell
question.

Deeper: [Docker-and-Compose](Docker-and-Compose), [Getting-Started](Getting-Started).

### 14. Is there a user interface?

Two, both dependency-free. Every run writes a single self-contained `report/dashboard.html` with
inline SVG charts — Overview, Efficacy, Safety, Patients, Reproducibility, Lineage & traces — and
`insilico-trial studio` serves a live launcher that runs the real pipeline over a standard-library
HTTP server on loopback. No CDN, no build step.

Deeper: [User-Interface](User-Interface).

### 15. Why is there no authentication on the Studio?

It is a loopback developer and demo tool by design: `ui/studio.py` binds to `127.0.0.1`
(`DEFAULT_HOST`). Binding it to a non-loopback interface with `--host` is an explicit deployment
decision, and `SECURITY.md` lists it as out of scope while a code-level bypass of the loopback
default is in scope. For shared access, put the Databricks job and Unity Catalog permissions in
front of the artefacts instead.

Deeper: [Security](Security), [User-Interface](User-Interface).

---

## Reproducibility

### 16. How is determinism guaranteed across engines?

Every stochastic draw comes from `sha256(seed, run, patient, epoch, purpose)` through
`reproducibility.rng_for`/`stable_hash`, so partition layout and ordering cannot change a number.
Cross-engine comparison goes through `comparable_rows`, which drops exactly two wall-clock
columns (`observation_ts`, `llm_latency_ms`) and sorts the rest; the Spark tests then assert
equality with the sequential reference, and both Spark partition modes against each other. If a
new code path bypasses the seeded RNG, `make verify-repro` and the cross-engine tests fail.

Deeper: [Reproducibility](Reproducibility), [Testing-and-Verification](Testing-and-Verification) section 3.

### 17. How do I replay a run exactly?

Every run directory contains `run_manifest.json`, which records the seed, the protocol digest,
the model version and digest, the engine, the full configuration and a ready-to-use replay
command (`insilico-trial simulate --config <config.yaml> --seed <seed> --run-id <RUN-ID>`). The
same provenance also lands in `gold/run_manifest` for querying, and the storage layer keeps
version history so an earlier Silver table can be read with `VERSION AS OF`.

Deeper: [Reproducibility](Reproducibility), [Data-Model](Data-Model).

### 18. How many tests are there?

231 collected from this tree: 229 run without a JVM (`make test`) and 2 prove Spark equivalence
(`make test-spark`). Note that the README badge and `CHANGELOG.md` still say 206 and the README
technology table says 220 — those are older snapshots; the collection commands in
[Testing-and-Verification](Testing-and-Verification) section 1 are the source of truth.

Deeper: [Testing-and-Verification](Testing-and-Verification).

---

## Extending it

### 19. Can I plug in my own protocol?

Yes. Protocols are YAML files validated by the Pydantic models in `schemas.py`: arms, titration,
eligibility criteria, endpoints (with MCID and responder thresholds), DSMB stopping rules and the
drug's PK/AE block. Copy `conf/trial_protocol_demo.yaml`, run
`insilico-trial validate-protocol --protocol conf/your_protocol.yaml` to see the review warnings,
then prove it end to end with `insilico-trial simulate`. A protocol is designed to be contributed
without touching Python.

Deeper: [Contributing-and-Development](Contributing-and-Development) section 6, [Pharmacology-and-Models](Pharmacology-and-Models).

### 20. How do I add a new endpoint or a new agent?

A new endpoint is a protocol change (`EndpointSpec` in the YAML) plus, if you want a new chart or
table, a reporting/UI addition. A new agent is a class with its own state and typed messages
wired into the pipeline and the engine's per-patient step — the existing three share one
immutable `AgentContext`, and the engine boundary means the agent code runs unchanged in all
three backends. Scientific changes also need calibration evidence and must not reduce
reproducibility.

Deeper: [Agents](Agents), [Contributing-and-Development](Contributing-and-Development) section 5.

### 21. Where do the parameters come from?

The population priors come from `resources/genomic_priors.yaml`; drug PK/PD from the protocol's
`drug` block, with defaults in `schemas.py`; adverse-event logistic parameters are **fitted** to
declared cumulative-incidence targets by `scripts/fit_ae_parameters.py` rather than hand-tuned,
because per-epoch hazards compound over epochs. All of it is illustrative and must be replaced
with licensed reference data and validated PK/PD estimates before any regulated use; the run
manifest records which configuration produced a number.

Deeper: [Pharmacology-and-Models](Pharmacology-and-Models), [Ethics-and-Limitations](Ethics-and-Limitations) section 3.

### 22. What happens if the LLM provider fails mid-run?

The run continues. The resilience stack is cache → token-bucket rate limit → timeout →
exponential-backoff retry with transient/permanent classification → deterministic offline
fallback, and the observation records a classified `llm_error` label instead of provider text.
A failed narration therefore degrades one qualitative field, not the simulation — and it cannot
leak prompt or key material into a log line.

Deeper: [LLM-Integration](LLM-Integration), [Security](Security) sections 4–5.

---

## Security and data protection

### 23. Can I use real patient data?

No — there is no code path that reads an external patient dataset, and adding one would change
the legal and ethical position of the whole system. It would require at minimum a lawful basis
and data-protection impact assessment, pseudonymisation or access control before any dashboard
export leaves the workspace, retention and deletion mechanics, and an audit trail for the
applicable regime. The dismissal of one CodeQL alert in `docs/SECURITY_NOTES.md` is explicitly
conditional on synthetic-only data and would have to be revisited first.

Deeper: [Ethics-and-Limitations](Ethics-and-Limitations) section 10, [Security](Security) section 3.

### 24. Do I need API keys or a `.env` file?

No. The default profile uses the credential-free offline provider, and `.env` is git-ignored
(there is only a `.env.example` template). When you do use a real provider, the platform reads
each SDK's standard chain — instance profile or IAM role first, then `AWS_PROFILE`/`AWS_ROLE_ARN`,
`OPENAI_API_KEY`, `DATABRICKS_HOST` plus a token or OAuth — and `insilico-trial env-check`
reports only *whether* a chain is configured, never a value. Terraform can provision an AWS
Secrets Manager-backed scope when a team must hold keys.

Deeper: [Configuration-and-Credentials](Configuration-and-Credentials), [Security](Security) section 8.

### 25. Can I share the dashboard?

Treat it as confidential study material, exactly like any other patient-level listing. The
content is synthetic, but it contains realistic personas and per-patient narration; the payload
is deliberately reduced to what the UI renders (`DASHBOARD_ENVIRONMENT_FIELDS`, at most 150
detailed patients) and the file references no external asset, so it cannot leak content to a
third party by being opened. The run manifest is the provenance record to share alongside it.

Deeper: [Security](Security) section 6, [User-Interface](User-Interface).

---

## Project

### 26. How do I cite it?

Use `CITATION.cff` on the repository home page ("Cite this repository"), or the BibTeX block in
the README:

```bibtex
@software{insilicotrial_mas,
  title   = {InSilicoTrial MAS: multi-agent in-silico clinical trial simulation},
  author  = {Gerasimov, Sergey},
  year    = {2026},
  version = {1.0.0},
  license = {MIT},
  url     = {https://github.com/SergeyGer/InSilicoTrial_MAS}
}
```

Deeper: [Home](Home).

### 27. What licence applies, and can I use it commercially?

MIT — see `LICENSE`. The bundled population priors and drug parameters are illustrative and carry
no clinical warranty, so commercial use of the *software* is permitted while any clinical claim
built on the shipped parameters would be unsupported. If you replace the priors with licensed
data, record the source, version and licence as the contributing guide requires.

Deeper: [Contributing-and-Development](Contributing-and-Development) section 4,
[Ethics-and-Limitations](Ethics-and-Limitations).

### 28. How do I report a bug or a vulnerability?

Bugs and feature requests go through the issue forms, which ask for the engine backend, Python
version and `insilico-trial env-check` output — that is what makes a report actionable. Security
problems must **not** be opened publicly: use GitHub's private vulnerability reporting, as
described in `SECURITY.md`, with acknowledgement targeted within three business days.

Deeper: [Security](Security) section 11, [Observability-and-Troubleshooting](Observability-and-Troubleshooting).
