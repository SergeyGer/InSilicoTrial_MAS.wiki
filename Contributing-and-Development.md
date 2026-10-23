# Contributing and Development

> **Audience** · contributors
> **Answers** · local setup, conventions and the pull-request process
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

This page is the practical guide to working on InSilicoTrial MAS: how to bootstrap, how the
repository is laid out, the standards a patch is held to, the evidence a scientific change
must carry, the release process, and how to regenerate the artefacts that are checked into the
tree.

The normative documents are
[CONTRIBUTING.md](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/CONTRIBUTING.md),
the [Makefile](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/Makefile) and
[docs/REPOSITORY_SETTINGS.md](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/docs/REPOSITORY_SETTINGS.md);
this page summarises them and links the evidence.

By participating you agree to the
[Code of Conduct](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/CODE_OF_CONDUCT.md).
Report vulnerabilities privately as described in [Security](Security) — never in a public issue.

---

## 1. Read this first

| Document | Why you need it |
| --- | --- |
| `docs/ARCHITECTURE.md` | The module map: agents, engines, determinism strategy, storage, tracing, and a test index for every claim |
| `docs/DATA_MODEL.md` | The Bronze/Silver/Gold contract and the meaning of every Silver column |
| `docs/ETHICS_AND_LIMITATIONS.md` | Synthetic-data guarantee, illustrative priors, the LLM safety filter, and what the model does not capture — read it before changing anything that can move a number |
| `docs/UI.md` | Dashboard and Studio design record and extension points |
| `docs/SPEC_COMPLIANCE.md` | Where the implementation deliberately departs from the original specification draft |
| `docs/RUNBOOK_DATABRICKS_AWS.md` | Sizing, cost control and the failure playbook for the cloud path |
| `terraform/README.md` | Unity Catalog and AWS storage module usage |
| [Testing-and-Verification](Testing-and-Verification) | How the gates are built and what each one protects |

---

## 2. Prerequisites and bootstrap

| Requirement | Needed for | Notes |
| --- | --- | --- |
| Python 3.10 or newer | Everything | `pyproject.toml` declares `requires-python = ">=3.10"`; CI runs 3.10, 3.11 and 3.12 |
| `git` | Everything | — |
| JVM (Java 17) | The Spark engine only | `make jre` downloads a portable Temurin JRE into `.toolchain/jre17`, so no root and no system JDK are needed |
| Docker | The container targets only | Optional; see [Docker-and-Compose](Docker-and-Compose) |
| Cloud account or API keys | Nothing on the core path | The default LLM provider is the deterministic `offline` one; CI, a laptop and Databricks Community Edition all run credential-free |

```bash
git clone https://github.com/SergeyGer/InSilicoTrial_MAS.git
cd InSilicoTrial_MAS
bash scripts/bootstrap.sh        # .venv + pip install -e '.[dev,llm,tracking]' + env-check
source .venv/bin/activate
make test                        # the fast suite, no JVM required
```

Useful variants:

```bash
bash scripts/bootstrap.sh --spark   # adds PySpark + Delta and the portable JRE
bash scripts/bootstrap.sh --all     # everything, including the scikit-learn/xgboost extras
make help                           # every target with a one-line description
insilico-trial demo --patients 200 --epochs 3   # offline end-to-end run into artifacts/demo/
```

`make jre` downloads the JRE on demand; `make test-spark` and `make simulate-spark` set
`JAVA_HOME` and `PATH` for you. A full local gate list is in
[Testing-and-Verification](Testing-and-Verification) section 8.

---

## 3. Repository layout

```text
src/insilico_trial_mas/
  agents/           protocol · patient (persona) · biostatistician
  ml/               pk_pd · physiology (mechanistic + ridge) · training · registry
  llm/              prompts · parsing · cache · rate_limit · resilient · offline · langchain
  engine/           sequential · local (multiprocessing) · spark · checklist · runtime · partition
  storage/          local versioned Parquet · Delta Lake · memory
  governance/       Unity Catalog namespace · lineage
  mlflow_tracking/  tracker · tracing (spans)
  reporting/        report builder · CDISC-inspired exports · Jinja templates
  stats/            SciPy-free estimators
  cohort/           population priors · generator · serialisation
  ui/               charts (SVG) · data · dashboard · studio · theme
  pipeline.py       the single definition of "a simulation run"
  cli.py            command line interface
conf/  notebooks/  terraform/  resources/  scripts/  tests/  docs/  .github/  .vscode/
Dockerfile  docker-compose.yml  .dockerignore
```

| Path | Change it when |
| --- | --- |
| `src/insilico_trial_mas/pipeline.py` | The definition of a run changes (new stage, new artefact, manifest fields) |
| `src/insilico_trial_mas/schemas.py` | A protocol, cohort or Silver contract changes — the Silver contract has one source of truth |
| `src/insilico_trial_mas/engine/` | Execution strategy, batching or backend selection changes |
| `src/insilico_trial_mas/agents/` | A decision changes: screening, randomisation, dosing, discontinuation, analysis |
| `src/insilico_trial_mas/ml/` | The science changes: PK/PD, physiology, adverse events, the learned head |
| `src/insilico_trial_mas/resources/genomic_priors.yaml` | Population priors change (illustrative today — see [Ethics-and-Limitations](Ethics-and-Limitations)) |
| `src/insilico_trial_mas/ui/` | The dashboard, the Studio or the SVG chart library changes |
| `conf/` | A profile or the demo protocol changes |
| `tests/` | Always, in the same branch as the change |
| `terraform/`, `resources/`, `databricks.yml` | Infrastructure or the deployed job changes |
| `docs/`, `README.md`, `CHANGELOG.md` | Any user-visible change |

---

## 4. Coding standards

### Language and style

- All code, comments, docstrings, commit messages and documentation are in English.
- Every module starts with `from __future__ import annotations` and a docstring that says what
  the module is for and, where relevant, which specification defect it fixes.
- Type hints on public functions, methods and dataclass fields. The hot path uses
  `@dataclass(slots=True)` (`schemas.py`) rather than Pydantic models — keep it that way.
- Ruff is configured in `pyproject.toml`: `line-length = 110`, `target-version = "py310"`, rule
  families `E, F, W, I, N, UP, B, C4, SIM, RUF`. `E501` is in the ignore list, so wrapping at
  110 columns is a review expectation rather than a lint error — respect it anyway.
  Per-file ignores exist only for test naming (`N806`, `N803`) and PySpark's `types` alias
  (`N812` in `engine/spark_runner.py`).
- `mypy` runs over the installed package (`packages = ["insilico_trial_mas"]`,
  `python_version = "3.10"`, `ignore_missing_imports = true`,
  `warn_unused_ignores = true`). Do not silence a real type error with `# type: ignore`; fix the
  annotation or narrow the type.

### Logging and output

| Rule | Detail |
| --- | --- |
| Library code never uses `print` | Use `from insilico_trial_mas.logging_utils import get_logger`; `print` is reserved for CLI user-facing output, including the `--json` payloads CI parses |
| Structured context over prose | `log_extra(...)` for values that matter operationally (run id, table, engine, patient id) |
| Never log provider exception text | `error_kind(exc)` returns a constant from a closed vocabulary; `debug_error_text` is for `raise … from` only |
| Never log identifiers | `anonymised_ref(identifier)` returns a stable 8-character digest |
| Log levels stay useful | `WARNING` is the default in CI (`INSILICO_LOG_LEVEL`); the JSON formatter is the default so worker logs stay machine-parseable |

The two "never log" rules are security controls with tests behind them; see [Security](Security).

### Errors

Raise the typed exceptions in `errors.py` — `SimulationError`, `ProtocolValidationError`,
`ConfigurationError`, `LLMProviderError`. The CLI maps them to exit codes, so a new failure mode
should not arrive as a bare `RuntimeError`.

### Dependencies

| Rule | Detail |
| --- | --- |
| Small core footprint | `numpy`, `pandas`, `pyarrow`, `pydantic`, `PyYAML`, `Jinja2` |
| No new runtime dependency without justification | In the pull request: what it replaces, why the standard library or NumPy is insufficient, its licence (MIT-compatible), and whether it is available on Databricks runtimes |
| Optional stacks stay optional | `spark`, `llm`, `tracking`, `ml` extras, imported lazily so `pyspark`, `mlflow` and `langchain` remain optional |
| Test-only tooling | Goes in the `dev` extra; Dependabot proposes bumps, a human reviews them |

### Determinism and data contracts

- Never use a global or unseeded RNG. Every stochastic draw comes from
  `reproducibility.rng_for(seed, run_id, patient_id, epoch, purpose)` or `stable_hash(...)`, so
  partition layout cannot change a number.
- `engine/partition.py::NON_DETERMINISTIC_COLUMNS` (`observation_ts`, `llm_latency_ms`) is the
  only tolerated source of run-to-run variation. Do not add to it without a documented reason.
- The Silver contract has one source of truth: adding, renaming or retyping a column means
  updating `SILVER_COLUMNS`, the pandas dtypes and `silver_struct_type()` together **and**
  bumping `SILVER_SCHEMA_VERSION` in `version.py`, because Delta time-travel reads must stay
  interpretable.
- Keep the LLM out of the quantitative path: the persona may add `source = "llm"` symptom terms,
  but it must never compute an endpoint, a dose or a safety signal.

---

## 5. The scientific-change policy

A **scientific change** is anything that can move a published number:

| Path | What moves |
| --- | --- |
| `ml/pk_pd.py` | Clearance, volume, absorption, superposition, the Emax link, exposure metrics |
| `ml/physiology.py` | The mechanistic backbone, the AE logit and sampling, measurement noise, the learned residual head and its feature contract |
| `resources/genomic_priors.yaml` | Ancestry mixture, allele frequencies, physiology priors, comorbidity multipliers |
| `agents/` | Screening, randomisation, dose directives, aggregation, the statistical readout |
| `conf/*.yaml` drug blocks | PK parameters, `ec50_mg_l`, `hill`, `ae_models`, stopping rules, endpoints |

Such a pull request must include:

1. **Calibration evidence.** `make calibrate` and the assertions in `tests/test_calibration.py`
   must still pass, and the description must show before/after values for the affected bands —
   exposure range, effect size, AE rates, dose-response monotonicity.
2. **Reproducibility evidence.** `make verify-repro` must pass and the cross-engine equivalence
   tests must not be weakened. A change that makes two same-seed runs differ, or that makes the
   engines disagree, is rejected regardless of the numbers it produces.
3. **A stated rationale and source.** Why the new parameters are better, and where they come
   from. If you replace illustrative values with licensed reference data, record source, version
   and licence — do not paste restricted data into the repository.
4. **An honest limitations note.** If the change removes or narrows a documented limitation,
   update `docs/ETHICS_AND_LIMITATIONS.md` in the same pull request.

The medical-advice filter in `llm/prompts.py` is a safety control: do not relax it without a test
that documents why. The bands themselves, and how the shipped AE parameters were fitted, are
explained in [Testing-and-Verification](Testing-and-Verification) section 4 and
[Pharmacology-and-Models](Pharmacology-and-Models).

---

## 6. Proposing a protocol rather than code

Protocols are YAML files under `conf/`, validated by the Pydantic models in `schemas.py`
(`TrialProtocol`, `DrugModel`, `EligibilityCriteria`, endpoints, `StoppingRuleSpec`).

1. Copy an existing profile — for example `conf/trial_protocol_demo.yaml` — and adapt the arms,
   titration, eligibility criteria, endpoints and DSMB rules.
2. Validate it and read the review warnings:
   `insilico-trial validate-protocol --protocol conf/your_protocol.yaml`.
3. Prove it runs end to end:

   ```bash
   insilico-trial simulate --config conf/simulation_local.yaml \
     --protocol conf/your_protocol.yaml --patients 500 --epochs 4 --engine local \
     --output-dir artifacts/your-protocol
   ```

   then check `artifacts/your-protocol/<RUN-ID>/report/dashboard.html`.
4. Open a pull request that states which parameters are illustrative and which come from a
   citable source.

Do not commit patient-level data, a sponsor's confidential protocol text, or anything you do not
have the right to publish. A design (dose levels, endpoint definitions) is usually fine; the
document it came from often is not. If you would rather discuss a design than submit code, open
a GitHub Discussion with the dose levels, endpoints and stopping rules you have in mind.

---

## 7. Commits, pull requests and review

**Commit messages** are Conventional Commits, imperative mood, English, with a scope naming the
module:

```text
feat(engine): reject empty spark partitions with the canonical silver schema
fix(llm): keep the offline fallback when the provider raises a permanent error
docs(ethics): document the exposure-driven toxicity limitation
chore(deps): bump pandas to 2.2
```

Keep the subject under ~72 characters, explain the *why* in the body, reference the issue
(`Refs #123`, `Closes #123`), and put no emoji in commit messages.

### Pull requests

- One logical change per pull request; split refactors from behaviour changes.
- Branch from `main` with a descriptive name (`git switch -c fix/spark-empty-partition-schema`).
- Fill in `.github/PULL_REQUEST_TEMPLATE.md`. The last checkbox — that all patient data in the
  change is synthetic — is mandatory.
- CI must pass. If a job is flaky, say so in the thread rather than re-running until it is
  green; flakes are bugs.
- Merging keeps linear history: squash or rebase, and the merged commit message should read as a
  conventional commit because `CHANGELOG.md` is maintained from them.
- Update `CHANGELOG.md` under `## [Unreleased]` for user-visible changes, using the
  [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) categories: Added, Changed,
  Deprecated, Removed, Fixed, Security.

**Reviewer checklist** (mirrors the template plus `CODEOWNERS` expectations)

| Check | Why |
| --- | --- |
| `make check` passes locally (Ruff + mypy + fast suite) | The minimum gate for every change |
| The relevant engine backends were exercised | `make test-spark` or `make simulate-spark` for anything touching engines, models, agents or the Silver contract; a missing JVM is acceptable if stated |
| Determinism preserved (`make verify-repro`) | A new stochastic draw must use `rng_for`/`stable_hash` |
| Calibration bands hold (`make calibrate`) | Required for PK/PD, physiology, AE or priors changes; before/after values in the description |
| UI previews regenerated if a dashboard, chart, Studio page or report template changed | `python scripts/render_ui_previews.py`; CI runs the same scripts with `--check` |
| Docs updated for user-visible changes | `README.md`, `docs/ARCHITECTURE.md`, `docs/UI.md`, `docs/DATA_MODEL.md`, `CHANGELOG.md` |
| No new runtime dependency without justification; extras stay lazy | Keeps the core footprint and Databricks compatibility intact |
| The synthetic-data confirmation is ticked | The project's central ethical constraint |

`CODEOWNERS` gives the maintainer review ownership of `ml/`, `agents/`, `terraform/`,
`.github/workflows/`, `docs/ETHICS_AND_LIMITATIONS.md` and `SECURITY.md`. Repository settings
recommend requiring Code Owner review once a second maintainer joins; today the check names and
branch-protection payload are in `docs/REPOSITORY_SETTINGS.md` §6 and are applied by
`scripts/github_repo_setup.py --protect-main`.

---

## 8. The release process

Releases are cut from tags, never from a branch.

```bash
git tag -a v1.0.0 -m "InSilicoTrial MAS 1.0.0"
git push origin v1.0.0
```

`.github/workflows/release.yml` then runs three jobs:

| Job | Steps | Purpose |
| --- | --- | --- |
| `Build and verify distribution` | `python -m build` → install `dist/*.whl` into a clean venv → `insilico-trial --version`, `env-check --json` → smoke-test `demo --patients 120 --epochs 3` asserting the dashboard and the "Executive summary" report section → `render_architecture.py --check`, `render_social_preview.py --check`, `render_ui_previews.py --check` → upload `dist/*` | Proves the *wheel* works, not just the checkout, and that committed generated artefacts are current |
| `Publish container images` (`needs: build`) | Log in to GHCR → build `--target runtime --build-arg VERSION=<tag>` and push `:<version>` and `:latest` → build `--target spark` and push `:<version>-spark` and `:spark` → `docker run … demo --patients 100 --epochs 3` | Ships one image for CLI, Studio and Spark, smoke-tested after publication |
| `Publish GitHub Release` (`needs: build`) | Download the `distribution` artefact → extract the changelog section for the tag with a regex over `CHANGELOG.md` (`^## \[<tag>\]` up to the next `## [`) → `gh release create "$TAG" --notes-file release-notes.md dist/*` | Release notes are the changelog, by construction; if the section is missing the body falls back to "See CHANGELOG.md for details." |

Two supporting scripts keep the repository state reproducible rather than hand-edited:

| Script | What it does |
| --- | --- |
| `scripts/publish_github.sh` (`make publish`) | Commits and pushes the working tree, but refuses unless the quality gates pass (`ruff check src tests scripts`, `mypy`, `pytest -q -m "not spark"`) — `--skip-checks` is the explicit override. Authentication prefers `GITHUB_TOKEN`/`GH_TOKEN`, then SSH, then `gh auth` |
| `scripts/github_repo_setup.py` (`make github-setup`, `make github-show`) | Holds the intended About box, topics and `REQUIRED_CHECKS` as constants, compares them with the live repository and applies the difference; `--protect-main` applies the branch-protection payload, and `--dry-run` calls nothing |

---

## 9. Regenerating the generated artefacts

Some files in the tree are generated. Never hand-edit them; regenerate and commit the result,
because CI and the release workflow verify them with `--check`.

| Artefact | Regenerate with | Checks |
| --- | --- | --- |
| `docs/architecture.svg` | `python scripts/render_architecture.py` (also via `make architecture`) | `--check` in the `infrastructure` CI job and in the Release workflow |
| `.github/social-preview.png` (1280×640) | `python scripts/render_social_preview.py` | `--check` in CI; the file itself must be uploaded manually in **Settings → Social preview**, since GitHub exposes no API for it (`docs/REPOSITORY_SETTINGS.md` §3) |
| `docs/studio-preview.html` | `python scripts/render_ui_previews.py` | `--check` in CI |
| `docs/dashboard-preview.html` | `python scripts/render_ui_previews.py` (renders the newest run under `artifacts/`, or `--run <dir>`) | `--check` in CI |
| Per-run readout `report/dashboard.html` | Written automatically by every run; rebuild with `insilico-trial dashboard --run <dir>` or `make dashboard` | `tests/test_ui_dashboard.py`; the CI plausibility job uploads a dashboard artefact |
| Per-run report in Markdown/HTML/JSON | `insilico-trial report --run <dir>` | `tests/test_pipeline.py::test_report_builder_renders_all_formats`; the CI demo asserts four report sections |
| Notebook verification | `make notebook` (`scripts/run_notebook.py`) | The plausibility CI job executes every code cell |

The `make architecture` target runs all three renderers in one command:

```bash
make architecture     # architecture.svg + social-preview.png + UI previews
```

Diagram geometry is produced by a small helper API rather than hand-tuned coordinates, so the
diagram stays in sync with the architecture; the SVG deliberately avoids filters and external
fonts so GitHub's image sanitiser renders it reliably.

---

## 10. Where to ask

| Kind of question | Route |
| --- | --- |
| "How do I …", protocol design, design debate | GitHub Discussions (linked from the issue chooser) |
| Bug or feature request | The issue forms; blank issues are disabled so a report arrives with the engine backend, Python version, `insilico-trial env-check` output and the synthetic-data confirmation |
| Security problem | Private GitHub Security Advisory only — see [Security](Security) |

---

## 11. Related pages

| Page | Why read it |
| --- | --- |
| [Testing-and-Verification](Testing-and-Verification) | Every gate named here, with what it protects and how to run it |
| [Ethics-and-Limitations](Ethics-and-Limitations) | The limitations a scientific change must respect and update |
| [Roadmap](Roadmap) | Where the project is going, and how to propose an item |
| [Security](Security) | The logging and credential rules reviewers enforce |
| [Getting-Started](Getting-Started) | The shortest path from clone to first readout |
