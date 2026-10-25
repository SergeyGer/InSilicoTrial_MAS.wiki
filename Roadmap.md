# Roadmap

> **Audience** · maintainers, users
> **Answers** · what is planned next and why
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

The roadmap is written as three horizons — near, mid and long term — and every item states
**what it unlocks for a user**, not only what it is. Each row also names the entry point in the
code, because the platform is deliberately layered so that most work can be done without
touching the rest:

| Kind of change | Where it goes |
| --- | --- |
| New science (PK/PD, physiology, adverse events) | `ml/` and `resources/genomic_priors.yaml` |
| New decisions or roles | `agents/` |
| New scale | `engine/` |
| New artefacts and views | `reporting/`, `ui/` |
| New statistics | `stats/` |
| New governance | `governance/`, `terraform/` |

Every near- and mid-term item below is tracked as a GitHub issue, so the wiki keeps the
rationale and the issue tracker keeps the acceptance criteria:

| Horizon | Issues |
| --- | --- |
| Near term | [#28](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/28) Spark 4.x, [#29](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/29) sparse PK sampling, [#30](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/30) ANCOVA, [#31](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/31) dropout and missing data, [#32](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/32) subgroup filters, [#33](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/33) Kaplan-Meier (good first issue) |
| Mid term | [#34](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/34) two-compartment and TMDD, [#35](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/35) Bayesian escalation, [#36](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/36) partial adherence, [#37](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/37) time-to-event endpoints, [#38](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/38) external control arms, [#39](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/39) LLM evaluation harness |
| Long term | [#40](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/40) one tracker for the seven lakehouse and regulated-workflow items |
| Beyond the roadmap | [#41](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/41) design-space explorer, [#42](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/42) reproduce a published trial, [#43](https://github.com/SergeyGer/InSilicoTrial_MAS/issues/43) parameter sensitivity analysis |

The authoritative source for the tables below is the roadmap section of
[README.md](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/README.md); this page adds
the rationale, the sequencing and the user-facing value. Items marked **good first issue** are
scoped for a new contributor — see [Contributing-and-Development](Contributing-and-Development).

---

## 1. What already exists (the baseline these horizons build on)

| Capability | Where it lives today | Why it matters for the roadmap |
| --- | --- | --- |
| Three interchangeable engines with bit-identical output | `engine/sequential_runner.py`, `local_runner.py`, `spark_runner.py`; verified by `tests/test_engines.py` | Any new science automatically inherits laptop, process-pool and cluster execution |
| Seeded, order-independent stochasticity | `reproducibility.py::rng_for` / `stable_hash` | New draws can be added without breaking reproducibility, provided they use the same scheme |
| Medallion storage with time travel | `storage/local_store.py`, `storage/delta_store.py` | New tables and monitoring have a versioned home on every backend |
| Unity Catalog governance and lineage | `governance/namespace.py`, `governance/lineage.py`, `terraform/unity_catalog.tf` | Privilege separation and lineage extend to new agents and datasets |
| Model versioning, digests and an optional registry | `ml/training.py`, `ml/registry.py`, `mlflow_tracking/tracker.py` | Model governance builds on an existing artefact and digest contract |
| A model protocol for physiology backends | `ml/physiology.py::PhysiologyModel` | Alternative PK structures plug in behind the same interface |
| Calibration and fitting harnesses | `scripts/calibrate_protocol.py`, `scripts/fit_ae_parameters.py` | New AE terms and priors can be fitted, not hand-tuned |
| Twelve CLI subcommands, every one `--json` | `cli.py` | New analyses become scriptable and CI-checkable |
| A run manifest that records everything needed to replay a run | `pipeline.py`, `gold/run_manifest` | Signed manifests and audit trails extend an existing artefact |

---

## 2. Near term

| Initiative | What it unlocks for a user | Entry point | Rationale |
| --- | --- | --- | --- |
| Validate and adopt **Spark 4.x**, then widen the bound to `pyspark>=3.5,<5.0` | The cluster you are given next year (Databricks runtimes move forward) runs the engine you tested, not an untested combination | `.github/workflows/ci.yml`, `pyproject.toml` | The constraint stays `<4.0` until a CI leg actually runs `pytest -m spark` against 4.x. A metadata-only widening would ship an untested claim — the opposite of the project's evidence standard |
| **Sparse PK sampling** per patient | A design question you can actually ask: "if each patient gives 3–5 samples instead of a full curve, can I still estimate exposure-response?" | `ml/pk_pd.py` | Models real trials and feeds exposure-response analysis; today the full exposure vector is recorded every epoch |
| Baseline-adjusted (**ANCOVA**) endpoint analysis | More power from the same cohort, and the analysis modern protocols actually pre-specify | `agents/biostatistician_agent.py` | Change-from-baseline is the current comparison; ANCOVA is the standard primary analysis and typically yields a narrower confidence interval |
| Dropout and **missing-data mechanisms** (MCAR/MAR) with sensitivity analysis | Stops a completers-only result from flattering a dose, and shows how much of the effect survives a pessimistic assumption | `agents/patient_agent.py` | Every epoch currently produces a complete row, so missing-data methods are never exercised — a documented limitation |
| **Subgroup filters** in the dashboard (age band, ancestry, comorbidity) | Answers "does this dose work in the elderly?" from a finished run instead of a new one | `ui/data.py`, `ui/dashboard.py` | The payload already carries demographics; the readout cannot slice them yet |
| **good first issue:** Kaplan-Meier plot for time-to-first-event | The safety readout clinicians expect next to the CTCAE table | `stats/estimators.py`, `reporting/` | Self-contained, testable against known values, and it establishes the pattern for time-to-event work in the mid term |

---

## 3. Mid term

| Initiative | What it unlocks for a user | Entry point | Rationale |
| --- | --- | --- | --- |
| Alternative PK structures: **two-compartment** and **target-mediated drug disposition** | Simulate biologics and drugs with a distribution phase instead of forcing every compound into a one-compartment model | `ml/physiology.py` (implement `PhysiologyModel`) | The model interface already exists; the work is a new implementation plus calibration evidence, not a rewrite |
| **Bayesian dose escalation (CRM / BOIN)** driven by the Protocol Agent | Adaptive phase I designs, where the next cohort's dose depends on the toxicity seen so far, instead of a fixed escalation ladder | `agents/protocol_agent.py` | The Protocol Agent already owns dose directives and titration; adaptive escalation is the same decision loop with a different policy |
| **Partial adherence**: missed doses, interruptions, re-starts | Adherence becomes a modelled behaviour, so a dose's real-world effect is not the same as its per-protocol effect | `agents/patient_agent.py` | Today adherence is effectively binary: `adherence_intent` is recorded and discontinuation stops dosing |
| **Time-to-event and recurrent-event endpoints** (Cox, negative binomial) | Oncology and chronic-disease readouts: hazard ratios and recurrent-event rates, not only mean changes | `stats/`, `agents/biostatistician_agent.py` | The estimator layer is SciPy-free by design and already tested against reference values; new estimators follow the same pattern |
| **External / virtual control arms** with propensity weighting | Shrink a control group using historical trials — fewer patients randomised to placebo, without pretending the borrowing is free | new `cohort/borrowing.py` | Requires the bias and prior work above to be credible; the prior tables and covariate structure it needs already exist |
| **LLM evaluation harness**: prompt A/B, structured tool calling, cost governor | The persona layer stops being a demo feature and becomes a governed component: you can show which prompt version produces which narratives, at what cost | `llm/`, `tests/` | The resilience stack, cache, prompt hashes and token statistics are already in place; what is missing is a comparison methodology |

---

## 4. Long term

| Initiative | What it unlocks for a user | Entry point | Rationale |
| --- | --- | --- | --- |
| **Delta Live Tables / Lakeflow** pipeline for the medallion flow | Declarative quality expectations and lineage on every layer, so a broken prior or an upstream schema change fails at the layer that caused it | `pipeline.py`, `databricks.yml` | The medallion contract is already explicit in `SILVER_COLUMNS`; DLT turns those contracts into enforced expectations |
| **Photon, Spark Connect and serverless jobs**; GPU inference for the ML head | Million-agent cohorts at a lower cost per simulated patient-epoch, and a job that does not wait for a cluster to start | `engine/spark_runner.py` | The engine abstraction means a new execution backend is one implementation of `BaseEngine`, not a fork of the science |
| **Lakehouse Monitoring** on Silver (drift, freshness, completeness) | Catches a broken prior, a drifting model or a stale table *before* someone reads a dashboard and makes a decision | `terraform/`, notebooks | Builds on the versioned Silver contract and the existing data-quality audit |
| **Signed run manifests** (Sigstore/cosign) and a WORM audit export | Tamper-evident reproducibility evidence you can hand to an auditor: proof that the manifest behind a readout is the one that was produced | `pipeline.py`, `governance/` | The manifest already records the protocol digest, model digest, seed, git revision and replay command; what is missing is integrity and immutability |
| **21 CFR Part 11-style audit trail**, e-signature, full **CDISC SDTM/ADaM** + `define.xml`, IQ/OQ/PQ pack | Moves the platform from decision support towards a regulated workflow: a submission-shaped export and a lifecycle record a quality function can accept | `reporting/cdisc.py`, `docs/` | Today's export is structural (`define.json`, seven datasets) with no controlled terminology validation; the gap is documented rather than glossed over |
| **Model governance**: retraining triggers, prior drift detection, model cards | Keeps the learned residual head trustworthy release over release, instead of silently changing what a readout means | `ml/training.py`, `ml/registry.py` | Versioning, digests and the MLflow registry exist; what is missing is the policy layer around them |
| **Interoperability**: FHIR/OMOP ingestion to calibrate priors, site-level data exchange | Replaces the illustrative priors with a customer's own real-world data, which is the single biggest step from demo to decision-grade | `cohort/generator.py`, `resources/` | This is the item that would also trigger the data-protection work described in [Ethics-and-Limitations](Ethics-and-Limitations) §10 and force the dismissed CodeQL alert in [Security](Security) to be revisited |

---

## 5. Sequencing and dependencies

The horizons are not independent; three chains explain most of the ordering.

| Chain | Why the order matters |
| --- | --- |
| Spark 4.x before any engine expansion | Every later scaling item (Photon, serverless, GPU) assumes the engine CI leg is trustworthy; an untested runtime version undermines the bit-identical claim those items rest on |
| Missing-data mechanisms before external control arms | Borrowing historical controls multiplies the cost of an unmodelled dropout or confounding structure, so the sensitivity-analysis machinery should exist first |
| Time-to-event statistics before recurrent-event endpoints | Kaplan-Meier is the smallest verifiable time-to-event estimator and establishes the reference-value testing pattern; Cox and negative binomial then follow it |
| Signed manifests before 21 CFR Part 11 | An audit trail without tamper-evident artefacts documents an intent, not a fact |
| FHIR/OMOP ingestion last among the data items | It changes the legal and ethical position of the whole system, so it needs the governance, monitoring and retention work to be in place first |

A useful rule when proposing an item: name the limitation it removes in
`docs/ETHICS_AND_LIMITATIONS.md` section 4 or the metric it improves in the calibration bands.
If it does neither, it is probably a feature rather than a roadmap item.

---

## 6. How to move an item forward

| Route | Steps |
| --- | --- |
| Code | Open an issue or a GitHub Discussion, branch from `main`, keep tests and docs in the same pull request, and run the gates that apply — `make check` is the minimum; scientific changes additionally need `make calibrate` and `make verify-repro` evidence |
| A new protocol (not code) | Protocols are YAML validated by the Pydantic models in `schemas.py`. Copy `conf/trial_protocol_demo.yaml`, adapt arms, titration, eligibility, endpoints and DSMB rules, validate with `insilico-trial validate-protocol --protocol conf/your_protocol.yaml`, prove it runs end to end with `insilico-trial simulate`, then open a pull request that states which parameters are illustrative and which are citable |
| A design discussion | GitHub Discussions, with the dose levels, endpoints and stopping rules you have in mind |
| A **good first issue** | Currently the Kaplan-Meier plot; the maintained label list and the review expectations are in `docs/REPOSITORY_SETTINGS.md` §7 |

Every scientific pull request must carry calibration evidence, must not reduce reproducibility,
must state the source of any new parameter, and must update
`docs/ETHICS_AND_LIMITATIONS.md` if it removes or narrows a documented limitation. The full
policy is in [Contributing-and-Development](Contributing-and-Development).

---

## 7. How the roadmap is tracked

The tables above are the intent; the repository is where the state lives.

| Mechanism | Where it is defined | What it means in practice |
| --- | --- | --- |
| Labels | `docs/REPOSITORY_SETTINGS.md` §7 | `science: calibration` marks work that needs calibration evidence; `engine: spark` covers the Spark engine and Delta storage; `reproducibility` covers determinism, seeds and run manifests; `documentation` covers docs, runbooks and ethics text; `security` covers hardening that is not a private advisory; `dependencies` is applied by Dependabot |
| Milestones | `docs/REPOSITORY_SETTINGS.md` §7 | `v1.0.0` (closed once tagged) and `v1.1.0` for the next group of changes |
| `good first issue` | Label plus the roadmap marking | Scoped, well-specified work for a new contributor — currently the Kaplan-Meier plot |
| Issues and Discussions | `.github/ISSUE_TEMPLATE/`, Discussions | Defects go to the issue forms; design debate and protocol proposals (doses, endpoints, stopping rules) go to Discussions, so a scientific idea can be reviewed before anyone writes code |
| `CHANGELOG.md` | `## [Unreleased]`, Keep a Changelog categories | An item leaves the roadmap by shipping: the release workflow extracts the matching changelog section as the release notes |

An item is **done** when the gate that protects it is green and documented: calibration evidence
for anything that moves a number, `make verify-repro` for anything stochastic, an updated
`docs/ETHICS_AND_LIMITATIONS.md` if a documented limitation was removed, a `CHANGELOG.md` entry
under `## [Unreleased]`, and a test that would fail if the behaviour regressed. The review
checklist in [Contributing-and-Development](Contributing-and-Development) section 7 is the same
list from the reviewer's side.

---

## 8. Shipped but unreleased

`CHANGELOG.md` currently lists two items under `## [Unreleased]`, both engineering-quality
rather than scientific:

| Item | What a user gets |
| --- | --- |
| Docker support: a multi-stage `Dockerfile` with four targets (`runtime`, `spark`, `dev`, `test`), a `docker-compose.yml` stack, `.dockerignore`, eight `make docker-*` targets and `docs/DOCKER.md` | One image for CLI, Studio and Spark; a container that runs as uid 10001, defaults to the offline persona provider and publishes to GHCR on tagged releases. Details in [Docker-and-Compose](Docker-and-Compose) |
| Terraform: AWS provider raised from `~> 5.50` to `~> 6.0` and the module migrated (verified against 6.67.0, pinned in `terraform/.terraform.lock.hcl`) | Provisioning keeps working on current AWS providers; the only breaking change affecting the module was the `aws_batch_compute_environment` argument rename |

The released baseline is `1.0.0` (tagged 2026-10-02): agents, engines, storage and governance,
the LLM layer, analysis and reporting, the UI, Terraform and the Asset Bundle, and the
206-test suite as recorded at that time. Current counts are higher — see
[Testing-and-Verification](Testing-and-Verification) section 1.

---

## 9. Related pages

| Page | Why read it |
| --- | --- |
| [Ethics-and-Limitations](Ethics-and-Limitations) | The limitations each initiative is meant to remove |
| [Contributing-and-Development](Contributing-and-Development) | How to propose code or a protocol, and the evidence a scientific change needs |
| [Engines-and-Scaling](Engines-and-Scaling) | The engine abstraction the scaling initiatives extend |
| [Pharmacology-and-Models](Pharmacology-and-Models) | Where alternative PK structures plug in |
| [Statistics-and-Readouts](Statistics-and-Readouts) | The estimator layer the time-to-event work extends |
| [FAQ](FAQ) | Short answers to "when will X exist" questions |
