# Testing and Verification

> **Audience** · developers, reviewers
> **Answers** · test strategy, CI gates and what each check proves
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

The platform makes strong claims — bit-identical engines, reproducible trials, clinically
plausible output, an LLM outage that cannot destroy a run. Each claim has a designated test or
script, and the mapping is kept in three places so it cannot quietly rot:

| Index | Contents |
| --- | --- |
| `docs/ARCHITECTURE.md` §13 | Claim → test index for the components described in that document |
| `docs/SPEC_COMPLIANCE.md` | Requirement → implementation → proof → defect fixed |
| `README.md` "What is actually verified" | The ten headline claims a reviewer checks first |

This page explains how that evidence is produced, what each CI gate protects, and how to
reproduce every gate locally with `make`.

---

## 1. How many tests there are, and how that number was obtained

The counts below were produced from this working tree by collection only:

```bash
.venv/bin/python -m pytest --collect-only -q
```

| Measurement | Command | Result |
| --- | --- | --- |
| All tests | `pytest --collect-only` | **231 tests collected** |
| Without the Spark marker (`make test`, the default gate) | `pytest --collect-only -m "not spark"` | 229 collected, 2 deselected |
| Spark engine equivalence (`make test-spark`) | `pytest --collect-only -m spark` | 2 collected, 229 deselected |
| Slow end-to-end tests | `pytest --collect-only -m slow` | 11 collected, 220 deselected |

The suite was also executed on Python 3.12.3 (`pytest 9.1.1`) at revision `b07bbae`:
`pytest -q -m "not spark"` passed with exit code 0 — **229 tests**. That is a local
observation, not a CI claim; the authoritative green/red signal is the CI matrix in section 6.

> **Numbering caveat.** The README badge and `CHANGELOG.md` record **206** tests and the README
> technology table says **220**; those are older snapshots of this list. Counting the tree as it
> stands gives 231. Treat the collection commands above as the source of truth and treat any
> prose count elsewhere as historical.

Markers are declared in `pyproject.toml` under `--strict-markers`, so a typo in a marker fails
collection instead of silently deselecting a test: `spark` (JVM + PySpark), `slow`
(long-running end-to-end simulations) and `network` (outbound network or cloud credentials —
no shipped test needs it).

---

## 2. Test inventory by area

Counts are per file from the collection above.

| Area | File | Tests | What it protects |
| --- | --- | --- | --- |
| Agents | `tests/test_agents.py` | 12 | Patient-agent timeline completeness and determinism; LLM telemetry in Silver; narration merged with modelled events; grade-4 discontinuation; Biostatistician aggregates, end-of-treatment frame, AE extraction; per-epoch stopping-rule evaluation; two regression guards (adherence intent reaches the Silver row, responder counting uses the declared side) |
| Engines | `tests/test_engines.py` | 10 | Sequential ≡ local multiprocessing; the Spark partition entry point ≡ the driver engine; empty partitions return the canonical Silver schema; dtypes enforced on the way back; batch-splitting modes; backend selection and rejection of an unknown backend; environment report serialisability; the two Spark legs |
| Statistics | `tests/test_stats.py` | 13 | Every estimator against closed forms or published reference values: incomplete beta, inverse normal quantiles, Student-t two-sided p, Wilson interval properties, Newcombe interval containment, mean CI, Welch t, two-proportion z, Fisher exact, Mann-Whitney shift detection, Benjamini-Hochberg monotonicity and bounds, deterministic bootstrap, Cohen's d sign and magnitude |
| Calibration | `tests/test_calibration.py` | 8 | Clinical plausibility bands (section 4); all marked `slow` |
| PK/PD and physiology | `tests/test_pk_pd_and_physiology.py` | 16 | Seed derivation stability and order independence; PK parameter scaling with physiology; CYP2D6 poor metabolisers have higher exposure; AUC identity against the closed form; the accumulation-inflation regression guard; superposition; time-to-peak against a numeric maximum; Emax monotone and bounded; epoch 0 has no exposure; sensitivity stability; mechanistic determinism; dose monotonicity; declared AE grade mass respected (no fatal headaches); deterministic AE sampling; ridge-head round trip; feature-vector shape and finiteness |
| LLM resilience | `tests/test_llm.py` | 24 | Prompt contract and schema; JSON parsing (plain, fenced, trailing commas, single quotes, bare array, extra prose); the medical-advice rejection; typed parse errors on empty/unparseable output; grade clamping and term caps; offline provider JSON validity; cache round trip and disable; token-bucket throttling; capped exponential backoff; transient/permanent classification; retry-then-succeed; cache hit; offline fallback; raise-without-fallback; timeout; provider factory behaviour including the missing-optional-dependency error |
| Storage | `tests/test_storage.py` | 12 | Write/read/history, time travel to a historical version, per-run reads, missing tables read empty, overwrite history, partitioned writes, nested-value JSON encoding, Parquet sanitisation of scalars, vacuum, table listing, memory store parity with the local store, backend factory |
| Cohort and protocol | `tests/test_cohort.py`, `tests/test_protocol_and_config.py` | 14 + 19 | Deterministic cohort generation and seed sensitivity; prior-faithful markers; comorbidity/medication consistency; serialisation round trips; eligibility enforcement; balanced deterministic randomisation and an auditable allocation table; titration-aware directives; protocol validation rules (control arm, titration, endpoints, stopping rules, AE normalisation, digest changes); the Silver contract self-consistency check; config defaults, environment overrides, unknown-key and invalid-value rejection, repository profile validity |
| Pipeline | `tests/test_pipeline.py` | 14 | Every artefact produced; Gold tables written; repeated runs bit-identical; seed change changes the trial; CSV export; manifest records the LLM policy; ineligible cohort rejected; config-file pipeline; missing protocol reported; empty-frame analysis; all report formats; derived Silver tables on every backend; lineage covers derived tables; LLM traces reach Bronze |
| Governance, lineage, tracking | `tests/test_governance_and_tracking.py` | 13 | Three-part Unity Catalog names; unknown-layer rejection; DDL and grant completeness; declared tables match the storage layer; external paths require a root URI; lineage navigation; hierarchical trace spans; cleanly disabled tracing; missing trace files; tracking-URI resolution; null tracker; MLflow degradation (tracking can never fail a simulation) |
| CLI | `tests/test_cli.py` | 17 | Every documented command runs with a sane exit status: `--version`, help, `env-check` (human + JSON), `validate-protocol` (valid and broken file), `generate-cohort` (Parquet + CSV), `simulate`/`time-travel`/`lineage`/`report`, missing-table and missing-run errors, `train-physiology`, `traces` without data, `demo` end to end, usage error on an unknown option, `dashboard` build and missing-run error |
| UI dashboard | `tests/test_ui_dashboard.py` | 18 | SVG chart primitives with valid markup and NaN/empty handling; forest plot, line-with-band, heatmap, stacked bars, histogram, threshold monitor, patient timeline, sparkline; payload derivation from a run directory including graceful degradation when optional files are missing; every screen present; strict self-containment (no `http://`, no `https://`, no `cdn.`); disclaimer and provenance; accessible titles; safe embedding of patient JSON; file written where expected; run-directory resolution |
| UI Studio | `tests/test_ui_studio.py` | 16 | A real `ThreadingHTTPServer` behaves like a browser expects: index control panel and disclaimer, `/api/config` documentation of protocols/defaults/options, runs newest-first, rejection of unknown engine/LLM mode/protocol and malformed bodies, clamping of out-of-range inputs, `202` while a run has no report, fallback to the trial report, whitelisted artefact serving with traversal blocked, JSON `404`, `405` on the wrong method, and a full run reaching `done` |
| Packaging | `tests/test_packaging.py` | 9 | The two packaging defects the container build exposed: every non-Python asset is declared in `package-data`; both Jinja templates are where the report builder expects them; asset roots include the container layout; `conf/*.yaml` resolves from an unrelated working directory; repository-relative profiles; `demo` from another CWD; a profile's own `protocol_path`; the bundled demo protocol; model persistence falling back when the path is not writable |
| Credentials and hardening | `tests/test_credentials.py` | 16 | Presence-only detection across AWS variants, Databricks, MLflow and OpenAI; incomplete keys are not enough; detection never returns values; provider helpers; `.env.example` completeness; `env-check` output without values; the credential-free path; the warning before constructing a credentialed provider; the two hardening patterns (`error_kind`, `anonymised_ref`) and that the patient agent never logs provider text |

---

## 3. The Spark equivalence test: bit-identical engines

This is the architectural claim the platform rests on: the *same* agent code must produce the
*same* trial sequentially, in a process pool and inside Spark.

**Mechanism.** Every stochastic draw is derived from
`sha256(seed, run, patient, epoch, purpose)` through
`reproducibility.rng_for(...)`/`stable_hash(...)`, so the number a patient receives does not
depend on which partition, worker or ordering produced it. Comparison runs through
`engine/partition.py::comparable_rows`, which sorts rows into an order-independent projection
and drops exactly the columns in `NON_DETERMINISTIC_COLUMNS`:

```python
NON_DETERMINISTIC_COLUMNS: tuple[str, ...] = ("observation_ts", "llm_latency_ms")
```

Those two wall-clock fields are the only tolerated run-to-run variation; the contributing
guide requires a documented reason before anything is added to that tuple.

**The two Spark-marked tests** (`tests/test_engines.py`):

| Test | Assertion |
| --- | --- |
| `test_spark_engine_matches_sequential` | Runs the reference `SequentialEngine`, then the `SparkEngine` in `partition_mode: cohort`, and asserts the sorted `(patient_id, epoch, round(sbp, 6))` tuples are equal and the row count matches — "Spark must reproduce the sequential engine exactly" |
| `test_spark_balanced_partitioning_matches_cohort_partitioning` | Runs both Spark partition modes (`cohort` with default partitioning, `balanced` with `spark_shuffle_partitions = 3`) and asserts identical patient order and identical `sbp` values to six decimals |

Both skip with a clear message when PySpark or a JVM is unavailable, rather than passing
vacuously: `java_available()` and `available_backends()["spark"]` are checked first, so a
missing JVM produces `skipped`, not `passed`. The non-Spark companion
`test_partition_function_matches_engine` calls the shared `simulate_frame` partition function
directly, which means the Spark entry point is covered on machines without a JVM.

**How CI runs it:** the `spark-engine` job installs Temurin Java 17, installs
`.[dev,spark]` and runs `pytest -q -m spark`. Locally, `make jre` downloads a portable JRE
into `.toolchain/jre17` (so no root and no system JDK are needed), and `make test-spark` sets
`JAVA_HOME`/`PATH` before running the same marker. [Engines-and-Scaling](Engines-and-Scaling)
describes the three backends themselves.

---

## 4. Clinical plausibility bands, and how they were fitted

The platform is only useful if simulated trials look like real ones. `tests/test_calibration.py`
runs a fast mechanistic pass (1,500 patients, 4 cohorts, 8 epochs, `llm_mode: off`, mechanistic
backend, in-memory storage — no LLM, no JVM) and asserts recognisable bands. The module
docstring states the intent plainly: the bands are wide on purpose, to catch modelling
regressions rather than Monte Carlo noise.

| Assertion | Band | Why this band |
| --- | --- | --- |
| `test_exposure_is_in_a_therapeutic_range` | high-dose mean concentration `0.05 < C < 20.0` mg/L; `0 < low < high`; placebo mean ≈ 0.0 | Catches an exposure formula that inflates or collapses concentration; dose proportionality must hold |
| `test_efficacy_is_clinically_plausible` | control mean SBP change in `(-12.0, 2.0)` mmHg; high dose beats control by more than 4 mmHg; individual SD in `(2.0, 15.0)`; responder rate in `[0, 1]` and above control | A placebo arm in a hypertension trial improves by a few mmHg, not by 20; variability must exist |
| `test_safety_profile_is_not_catastrophic` | control AE rate `< 0.45`; high-dose AE rate `< 0.85` and `>` control; grade ≥ 3 `< 0.25`; SAE `< 0.15`; control grade ≥ 3 `< 0.10`; mortality `<= 0.02` | A phase II dose must not harm nearly every patient, and background risk must stay plausible |
| `test_no_implausible_fatal_events_for_benign_terms` | no CTCAE grade 5 for `headache`, `cough`, `dizziness`, `fatigue`, `nausea`, `diarrhoea` | Directly encodes the "no fatal headaches" defect found during development |
| `test_dose_response_is_monotone` | mean SBP change is non-increasing as dose rises | A regression that breaks the Emax link shows up as a non-monotone curve |
| `test_predicted_probabilities_calibrate_with_observed_rates` | observed/predicted cumulative incidence ratio for `cough`, `headache`, `dizziness` in `[0.4, 2.5]` | The AE hazard must actually predict the incidence it produces; the ratio is computed from per-epoch hazards over the highest-exposure arm, with the model re-run directly (no simulation) |
| `test_adverse_event_probability_increases_with_dose` | mean predicted probability, high dose > control | The risk the model assigns must order with dose |
| `test_print_calibration_summary` | prints the per-arm table | A failing band is diagnosable from CI logs alone |

**How the parameters were fitted, not hand-tuned.** `scripts/fit_ae_parameters.py` inverts the
relationship between per-epoch hazards and cumulative incidence. A constant per-epoch hazard
`h` over `N` epochs gives `1 - (1 - h)^N`, which is why hand-picked logistic intercepts gave
98% of patients an adverse event; the script solves for the intercept and exposure slope from
the incidence a clinical team expects:

| Step | Implementation |
| --- | --- |
| Target | `DEFAULT_TARGETS` declares placebo/low/high cumulative incidence per term (for example `headache` 0.060 / 0.090 / 0.130, `hepatotoxicity` 0.002 / 0.005 / 0.014) plus the grade distribution and the `serious` flag |
| Hazard inversion | `hazard_from_cumulative(cumulative, epochs)` returns the per-epoch hazard that yields the target over the treatment period |
| Covariate adjustment | `mean_covariate_shift(term, cohort)` averages the declared covariate contribution over the *actual* synthetic cohort, so the fitted values are right for the population being simulated rather than for a hypothetical average patient |
| Tolerance term | The simulator adds a decaying `0.25 * exp(-epoch/2)` term; the fit averages it over the epochs so the fitted curve matches the simulator |
| Fit | Three `(log1p(exposure_ratio), logit(hazard))` points are fitted by least squares to produce `intercept` and `exposure_slope`; the script prints a YAML fragment to paste back into the protocol |
| Verification | The fitted coefficients are checked by the bands above and by `test_predicted_probabilities_calibrate_with_observed_rates` |

The corresponding values are visible in `conf/trial_protocol_demo.yaml` (`cough` intercept
`-5.815`, slope `1.481`; `headache` intercept `-5.12`, slope `0.719`; and so on), so protocol
parameters and calibration targets can be reviewed side by side.

**Harness vs test.** `scripts/calibrate_protocol.py` prints the human-readable calibration
table (exposure, efficacy, safety, top adverse events by arm and term) and takes
`--patients` (default 4000; `make calibrate` uses 3000). The tests assert the same quantities
with bands, so a manual sweep and the gate agree by construction.

---

## 5. Reproducibility verification

`scripts/verify_reproducibility.py` proves that the platform still reproduces a known trial:

| Aspect | Behaviour |
| --- | --- |
| Method | Two independent pipeline runs with run id `REPRO-CHECK`, memory storage, tracking off, LLM cache off, compared through `comparable_rows` |
| Arguments | `--config` (default `conf/simulation_local.yaml`), `--protocol`, `--patients` (default 500), `--epochs` (default 4), `--json` |
| Output | `rows`, `identical`, `run_id`, `protocol_id`, `seed`, `epochs`; on failure `differing_rows` plus up to three example row pairs for triage |
| Exit code | `0` when the two runs matched, `1` when the platform is no longer deterministic |

The in-suite counterpart is `tests/test_pipeline.py::test_repeated_runs_are_bit_identical`,
which does the same comparison across independent stores, and
`test_different_seed_changes_the_trial`, which proves the check is not vacuous.

```bash
make verify-repro     # python scripts/verify_reproducibility.py --patients 400 --epochs 4 --json
```

CI runs exactly that command in the `science-validation` job, so reproducibility is a merge
gate, not a release-time hope. The deeper mechanism is documented in
[Reproducibility](Reproducibility).

---

## 6. Notebook execution check

`notebooks/insilico_trial_demo.ipynb` is the runbook a Databricks user follows, which makes it
a liability if it drifts. `scripts/run_notebook.py` turns it into a CI artefact:

1. Loads the notebook JSON and keeps the `code` cells, dropping `%`/`!` magic lines the runner
   cannot execute.
2. Rewrites the Databricks widget lookups to read the runner's defaults
   (`widget_defaults = {"config": …, "n_patients": …}`) and injects `--epochs`, so the same
   cells run outside Databricks with a small offline profile.
3. Compiles and executes each cell in one shared namespace, reports `[cell N] ok` / `FAILED`
   with the traceback, and prints `cells executed: N, failures: M`.
4. Exits non-zero if any cell failed.

```bash
make notebook     # python scripts/run_notebook.py --patients 200 --epochs 3
```

CI calls it with `--patients 150 --epochs 3` inside the plausibility job.

---

## 7. The CI matrix, and what each gate protects

`.github/workflows/ci.yml` defines six jobs; the test job fans out over three Python versions,
so a pull request shows eight checks from CI, and CodeQL adds `Analyze Python` as a ninth. The
required-check list for `main` is in `docs/REPOSITORY_SETTINGS.md` §6.

| Job (`name:`) | Runs on | Steps | What it protects |
| --- | --- | --- | --- |
| `Lint and type-check` | Ubuntu, Python 3.11 | `pip install -e '.[dev]'` → `ruff check src tests scripts` → `mypy` | Style rules (`line-length = 110`, families `E, F, W, I, N, UP, B, C4, SIM, RUF`) and the typed public surface; catches the class of mistake tests do not reach |
| `Tests (Python 3.10 / 3.11 / 3.12)` | Ubuntu, one job per version, `fail-fast: false` | `pip install -e '.[dev,llm,tracking]'` → `pytest -q -m "not spark" --cov=insilico_trial_mas --cov-report=xml`; coverage uploaded on 3.11 | The declared support window (`requires-python = ">=3.10"`): a 3.10-only syntax or typing regression fails the oldest leg, and one failing version does not mask the others |
| `Simulation plausibility and reproducibility` | Ubuntu, Python 3.11 | `pytest -q tests/test_calibration.py` → `verify_reproducibility.py --patients 400 --epochs 4 --json` → `run_notebook.py --patients 150 --epochs 3` → UI tests → an end-to-end `demo` whose report and dashboard are parsed and asserted → dashboard uploaded as a build artefact | The scientific and product claims: plausibility bands, determinism, the user-facing notebook, the readout, and a real artefact a reviewer can download. The demo assertions require four report sections (`Executive summary`, `Safety`, `Data quality`, `Limitations`) and six dashboard panels (`overview`, `efficacy`, `safety`, `patients`, `reproducibility`, `lineage`), and forbid `https://` in the HTML |
| `Spark engine (local[*] driver)` | Ubuntu, Python 3.11, Temurin Java 17 | `pip install -e '.[dev,spark]'` → `pytest -q -m spark` | The distributed engine: any change to `engine/`, `ml/`, `agents/` or the Silver contract must still reproduce the sequential reference exactly |
| `Docker image and compose stack` | Ubuntu | Build `--target runtime`; run a demo in the container and parse its JSON; assert `id -u` is `10001`; assert the Jinja templates resolve inside the wheel; `docker compose config --quiet`, build and start the Studio, poll `http://127.0.0.1:8765/api/config`; build `--target test` (pytest + ruff + mypy during the build) | That the shipped artefact — not just the checkout — works: packaging, the unprivileged user, the compose stack, the health endpoint, and a build-time quality gate |
| `Terraform and bundle validation` | Ubuntu, Terraform 1.9.8 | `terraform fmt -recursive -check` → `init -backend=false` → `validate`; `render_architecture.py --check`, `render_social_preview.py --check`, `render_ui_previews.py --check`; a bundle schema check asserting `bundle.name == "insilico-trial-mas"`, targets `{dev, prod}` and the three task keys `validate_protocol`, `simulate_trial`, `train_physiology_model` | That infrastructure is valid and that generated artefacts (diagrams, previews, social card) match the code — a stale diagram fails CI instead of shipping |

CodeQL (`Analyze Python`) runs on every push and pull request to `main` plus a weekly schedule
over the `security-and-quality` query pack; see [Security](Security) for what it found and how
it was triaged. The `docker` job is defined in `ci.yml` but is not in the required-check list
in `docs/REPOSITORY_SETTINGS.md`; the other seven CI checks plus `Analyze Python` are required.

### The release gate

`.github/workflows/release.yml` runs on `v*` tags (or manually with an existing tag) and does
what CI cannot: builds the sdist and wheel, installs the wheel into a clean virtual
environment, asserts `insilico-trial --version` and a JSON `env-check`, smoke-tests
`insilico-trial demo --patients 120 --epochs 3` from the installed wheel (dashboard and report
must exist), re-verifies the committed diagrams and previews with `--check`, publishes the
GHCR images (`:1.0.0`, `:latest`, `:1.0.0-spark`, `:spark`), smoke-tests the published image,
and creates the GitHub Release using the matching `CHANGELOG.md` section as its notes. The
release procedure is described in [Contributing-and-Development](Contributing-and-Development).

---

## 8. Running every gate locally

All targets come from the `Makefile`; `make help` prints them with one-line descriptions.

| Command | What it runs | Use it when |
| --- | --- | --- |
| `make test` | `pytest -q -m "not spark"` — 229 of the 231 tests | Every change |
| `make check` | `ruff check src tests scripts` + `mypy` + `make test` | The minimum before pushing |
| `make lint` / `make format` / `make types` | Ruff check / Ruff autofix / mypy | Style or typing only |
| `make test-spark` | The 2 Spark tests with `JAVA_HOME` pointed at `.toolchain/jre17` | Any change to engines, models, agents or the Silver contract |
| `make test-all` | The full suite including Spark | Before a release |
| `make coverage` | Tests with `--cov`, terminal report and `coverage.xml` | Large additions |
| `make verify-repro` | Two same-seed runs, `--patients 400 --epochs 4 --json` | Anything that can move a stochastic draw |
| `make calibrate` | `scripts/calibrate_protocol.py --patients 3000` | PK/PD, physiology, AE or priors changes |
| `make notebook` | Notebook cells headlessly, `--patients 200 --epochs 3` | Changes to `notebooks/` or the public API they use |
| `make verify-ui` | `tests/test_ui_dashboard.py` + `tests/test_ui_studio.py` | UI or report-template changes |
| `make iac-validate` | `terraform fmt -check`, `init -backend=false`, `validate` | `terraform/` changes |
| `make bundle-validate` | `databricks bundle validate -t dev` (needs the Databricks CLI and a profile) | `databricks.yml` or `resources/` changes |
| `make docker-test` | Builds the `test` target, so pytest + Ruff + mypy run during the build | Verifying the packaged artefact |
| `make docker-demo` | One containerised demo into `artifacts/docker` | Checking the image end to end |
| `make architecture` | Regenerates the architecture SVG, the social preview and the UI previews | After changing the system diagram, UI or positioning |

Prerequisites are only Python 3.10+ for the fast path; Spark gates additionally need a JVM,
which `make jre` installs into the repository-local `.toolchain/`. `bash scripts/bootstrap.sh
--spark` sets up the venv and the JRE in one command. See [Getting-Started](Getting-Started).

---

## 9. What this evidence does *not* prove

Being precise about the boundary is part of the evidence strategy.

| Not proven | Why |
| --- | --- |
| External clinical validity | The plausibility bands are internal consistency checks against the model's own assumptions; no real trial data is fitted or compared (`tests/test_calibration.py` docstring: "the bands are wide on purpose") |
| Statistical software qualification | `stats/estimators.py` is tested against closed forms and reference values, but there is no validated-software qualification package (IQ/OQ/PQ) |
| Spark 4.x | `pyproject.toml` constrains `pyspark>=3.5,<4.0`; a CI leg against 4.x is a roadmap item precisely because a metadata-only widening would ship an untested combination — see [Roadmap](Roadmap) |
| Determinism of the LLM narrative | Provider output is non-deterministic even at `temperature = 0`; the cache and `prompt_hash` make a run replayable, they do not make a new model version reproduce an old narrative |
| Engine equivalence for new code paths | The Spark tests cover the shipped partition entry points; a new code path that bypasses `rng_for` is caught only if the reproducibility gates run — which is why they are merge gates |
| Correctness of the *science* | Tests pin the implementation against its documented model; whether the model matches human pharmacology is a calibration and data-sourcing question, covered in [Ethics-and-Limitations](Ethics-and-Limitations) and [Pharmacology-and-Models](Pharmacology-and-Models) |

---

## 10. Related pages

| Page | Why read it |
| --- | --- |
| [Reproducibility](Reproducibility) | Seeding scheme, digests, manifests and time travel behind the reproducibility gates |
| [Engines-and-Scaling](Engines-and-Scaling) | The three backends the equivalence tests compare |
| [Statistics-and-Readouts](Statistics-and-Readouts) | What the tested estimators are used for in a readout |
| [Security](Security) | The CodeQL workflow, the triage record and the hardening tests |
| [Contributing-and-Development](Contributing-and-Development) | Which gates a pull request must run, and the scientific-change policy |
| [Observability-and-Troubleshooting](Observability-and-Troubleshooting) | Reading the traces, manifests and logs the tests assert on |
