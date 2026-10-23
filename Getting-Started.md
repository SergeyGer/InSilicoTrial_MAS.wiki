# Getting Started

> **Audience** · new users, reviewers
> **Answers** · install, run the first trial, read the output
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

InSilicoTrial MAS runs a complete in-silico clinical trial end to end: a synthetic
cohort, one Patient Persona Agent per participant, a Protocol Agent that screens,
randomises and titrates, and a Biostatistician Agent that produces the readout.
The same code path runs in a container, on a laptop with no cloud account, and on
AWS Databricks.

This page covers the three supported ways to get a first result, what that result
looks like on disk, and how to prove the installation is healthy. Everything here
is verifiable in the repository:
[README.md](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/README.md),
[scripts/bootstrap.sh](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/scripts/bootstrap.sh),
[docker-compose.yml](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/docker-compose.yml),
[docs/DOCKER.md](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/docs/DOCKER.md).

> **Synthetic data only.** The shipped population priors and drug parameters are
> illustrative. The platform is a trial-design decision-support tool, not clinical
> evidence. See [Ethics and Limitations](Ethics-and-Limitations).

---

![Studio after a first run](images/studio-launcher.png)

<sub>The Studio once the installation is healthy: a completed run, its duration and the result summary.</sub>

## 1. The three paths at a glance

| Path | One-line start | You need | Best for |
| --- | --- | --- | --- |
| **A. Docker with Compose** | `docker compose up -d studio` | Docker Engine or Docker Desktop with the Compose v2 CLI | First contact, demos, a reproducible environment for a reviewer |
| **B. Laptop, Python 3.10–3.12** | `bash scripts/bootstrap.sh` | Python 3.10–3.12, `git`, `bash` | Development, tests, linters, editing the science |
| **C. WSL on Windows** | Path A or Path B inside the distro | Windows 10/11, WSL 2, Docker Desktop with WSL integration *or* Python in the distro | Windows workstations that must stay inside the Linux toolchain |

All three paths use the deterministic **offline** persona provider by default.
No credentials, no API keys and no network access are required for a first run.

```mermaid
flowchart LR
    A["Path A<br/>docker compose up -d studio"] --> R["Run artefacts<br/>RUN-ID/report, cdisc, manifest"]
    B["Path B<br/>bootstrap.sh + insilico-trial demo"] --> R
    C["Path C<br/>WSL: A or B"] --> R
    R --> V["Verify:<br/>env-check, demo, make check"]
    V --> D["Databricks and AWS<br/>see Deployment page"]
```

---

## 2. Prerequisites

| Requirement | Path A (Docker) | Path B (laptop) | Path C (WSL) |
| --- | --- | --- | --- |
| Operating system | Linux, macOS, or Windows with Docker Desktop | Linux or macOS | Windows 10/11 with WSL 2 |
| Python | not required on the host | **3.10, 3.11 or 3.12** (`requires-python = ">=3.10"` with 3.10–3.12 classifiers in `pyproject.toml`) | same as Path B when not using Docker |
| `python -m venv` | not required | required for the interpreter you select | required |
| Docker | Engine or Desktop with the `docker compose` v2 CLI; the buildx plugin is optional | not required | Docker Desktop with the WSL 2 backend if you take the container route |
| Git | to clone the repository | to clone the repository | to clone the repository |
| Java 17 | only for the `spark` image target (it ships its own headless JRE) | only for the Spark engine; `bootstrap.sh --spark` downloads a portable JRE 17 into `.toolchain/jre17` | same as Path B |
| Credentials | none for the default offline provider | none | none |
| Disk | image sizes are 647 MB (`runtime`), 904 MB (`dev`/`test`), 1.63 GB (`spark`) | virtual environment plus `artifacts/` | same as A or B |

Clone once, then pick a path:

```bash
git clone https://github.com/SergeyGer/InSilicoTrial_MAS.git
cd InSilicoTrial_MAS
```

---

## 3. Path A — Docker with Compose

Nothing but Docker is needed. The image defaults to the offline persona provider,
runs as unprivileged uid 10001, and declares `/data` as its volume.

```bash
# 1. Studio UI on http://localhost:8765 (healthchecked, restarts unless stopped)
docker compose up -d studio

# 2. One complete trial into the named `artifacts` volume
docker compose run --rm demo

# 3. Take the results out of the volume
docker compose cp studio:/data/artifacts ./artifacts
```

Useful variations:

| Command | What it does |
| --- | --- |
| `docker compose up` | Starts the Studio **and** completes one demo trial: `demo` is a one-shot service that exits when the report is written |
| `docker compose logs -f studio` | Follows the Studio log |
| `docker compose --profile spark run --rm spark` | Runs 2,000 patients with the Spark engine on `local[*]` |
| `docker compose --profile tools run --rm dev` | Interactive shell with the dev extras, tests and linters |
| `docker compose --profile ci build test` | Builds the `test` target: pytest, ruff and mypy run **during the build** |
| `docker compose down` | Stops the stack (`-v` also removes the results volume) |
| `INSILICO_DEMO_PATIENTS=1000 docker compose run --rm demo` | Overrides the demo cohort size (Compose default: 400 patients, 6 epochs) |
| `INSILICO_STUDIO_PORT=9000 docker compose up -d studio` | Publishes the Studio on another host port |

The container starts at `/data`, so `--config /app/conf/simulation_local.yaml`
resolves inside the image and `insilico-trial demo` works from any working
directory. Volumes, ownership and the full target matrix are on
[Docker and Compose](Docker-and-Compose).

---

## 4. Path B — a laptop with Python 3.10–3.12

```bash
bash scripts/bootstrap.sh          # venv + package + environment checklist
source .venv/bin/activate

insilico-trial demo --patients 400 --epochs 6
```

`bootstrap.sh` is deliberately small and does exactly four things:

| Step | Detail |
| --- | --- |
| Interpreter check | Prints `python3 --version`; set `PYTHON_BIN` to pick a specific interpreter |
| Virtual environment | Creates `.venv` if it does not exist |
| Install | `pip install -e ".[dev,llm,tracking]"`; the pip cache is kept inside the repository at `.toolchain/pip-cache` so a read-only `~/.cache` cannot break a wheel build |
| Checklist | Runs `insilico-trial env-check` and prints the next commands |

Options: `--spark` adds the `spark` extra (PySpark + Delta) and, when no JVM is
found, downloads a portable Temurin JRE 17 into `.toolchain/jre17`; `--ml` adds
the gradient-boosting head; `--all` installs everything.

```bash
bash scripts/bootstrap.sh --spark     # PySpark + Delta + portable JRE 17
make simulate-spark PATIENTS=2000     # Databricks-equivalent engine on the driver
make test-spark                       # proves Spark == sequential engine
```

Common follow-up targets (all from the `Makefile`):

| Command | Effect |
| --- | --- |
| `make demo` | 300 patients, 6 epochs, offline LLM, output in `artifacts/demo` |
| `make simulate PATIENTS=10000 ENGINE=local` | Local profile into `artifacts/local` |
| `make check` | Ruff + mypy + the fast test suite (no JVM needed) |
| `make studio` | Live Studio UI on `http://127.0.0.1:8765` |
| `make dashboard` | Rebuilds the dashboard for the newest run under `artifacts/` |

---

## 5. Path C — WSL on Windows

A WSL 2 distribution is a Linux environment, so both container and native routes
work without a Windows-specific code path. Two options, in order of preference:

**C1 — Docker Desktop with WSL integration (recommended).** Enable
*Settings → Resources → WSL integration* for your distribution, then run Path A
verbatim from a WSL shell. Docker Desktop holds the daemon; the repository, the
named volume and the build cache stay inside the distro.

**C2 — Native Python inside the distro.** Run Path B verbatim. Keep the checkout
inside the Linux filesystem, for example `~/src/InSilicoTrial_MAS`:

```bash
cd ~
git clone https://github.com/SergeyGer/InSilicoTrial_MAS.git
cd InSilicoTrial_MAS
bash scripts/bootstrap.sh
source .venv/bin/activate
insilico-trial demo --patients 400 --epochs 6
```

WSL notes that matter in practice:

| Topic | Detail |
| --- | --- |
| Working directory | A checkout under `/mnt/c/...` is reachable but sits on the Windows filesystem; the Linux home directory avoids permission and I/O friction with `.venv` |
| Line endings | `.gitattributes` sets `* text=auto eol=lf`, so Python, YAML and shell files are LF in the repository and on checkout — a file edited with a Windows tool is normalised rather than silently breaking `bash` |
| Editor | VS Code with the WSL extension runs the interpreter, tests and tasks inside the distro, which is where `.venv` lives |
| Spark | The portable JRE that `bootstrap.sh --spark` downloads is the `linux/x64` Temurin build, which is what a WSL 2 distro on x86-64 executes |
| Ports | A service bound to `127.0.0.1` inside the distro is reachable from Windows at `localhost` through WSL 2 localhost forwarding |

---

## 6. The first run: what lands on disk

A run writes two things: a **run directory** under `output_dir`, and the
**medallion lake** at `storage.local_root` (default `artifacts/lake`).

```text
artifacts/demo/
  llm_cache.jsonl                      # prompt cache, reused by later runs
  traces/llm_traces.jsonl              # one JSON line per LLM span
  RUN-<UTC timestamp>-<suffix>/
    run_manifest.json                  # provenance, digests, config, replay command
    cohort.parquet                     # the screened, randomised cohort
    silver_observations.parquet        # one row per patient-epoch (Silver contract)
    report/
      trial_report.md                  # narrative readout
      trial_report.html                # same report, printable
      trial_report.json                # machine-readable payload
      dashboard.html                   # single-file interactive dashboard
    cdisc/
      dm.csv ex.csv vs.csv ae.csv      # CDISC-inspired exports
      adsl.csv advs.csv adae.csv
      define.json                      # dataset/variable definitions

artifacts/lake/
  bronze/  synthetic_cohort, protocol_definitions, llm_raw_traces
  silver/  patient_states, adverse_events, protocol_deviations, screen_failures
  gold/    arm_summaries, endpoint_comparisons, safety_summary,
           stopping_rule_evaluations, run_manifest, lineage_edges
```

| Artefact | What a reader does with it |
| --- | --- |
| `report/dashboard.html` | Opens it from a file path, a UC volume or an e-mail attachment — it is self-contained, with inline SVG and no external assets |
| `report/trial_report.md` | Executive summary, efficacy, safety, data quality and limitations sections |
| `cdisc/*.csv` | Hands the dataset to a statistical reviewer in a familiar shape |
| `run_manifest.json` | Reproducibility evidence: seed, engine, provider, digests, `duration_seconds`, replay command |
| `artifacts/lake/silver/patient_states` | The versioned per-epoch table behind the readout, queryable point-in-time |

Each lake table keeps numbered versions next to a `_manifest.json`, so a readout
can be replayed or rewound without a cluster. Column contracts are on
[Data Model](Data-Model); the screens are described on [User Interface](User-Interface).

---

## 7. Verify the installation

Three commands are enough for a clean bill of health.

```bash
insilico-trial env-check      # 1. what this machine can do
insilico-trial demo --patients 400 --epochs 6    # 2. a real end-to-end run
make check                    # 3. lint, types and the fast test suite
```

`env-check` is presence-only and never prints a credential value:

```text
InSilicoTrial MAS - environment checklist
  python            : <version> (<platform> <release>)
  cpu / memory      : <cores> cores / <memory> GB
  java              : <yes|no> <java path>
  pyspark           : <no | yes <spark version>>
  databricks        : <True|False> (community edition: <True|False>)
  spark master      : <master | not started> (<n> executors)
  packages          : numpy=<0|1>, pandas=<0|1>, pyarrow=<0|1>, pydantic=<0|1>, yaml=<0|1>,
                      jinja2=<0|1>, pyspark=<0|1>, delta=<0|1>, mlflow=<0|1>, langchain_core=<0|1>
  credentials       : aws-bedrock=<yes|no>, bedrock_region=<yes|no>, databricks=<yes|no>,
                      mlflow=<yes|no>, openai=<yes|no>
                      (presence only - values are never read or logged)
  => engine         : <sequential|local|spark> (workers=<n>)
  note              : <one line per detected constraint, e.g. no JVM, no LLM credentials>
```

The field labels follow `EnvironmentReport.render()` in
`src/insilico_trial_mas/engine/checklist.py`; every value is machine-specific, so
the block above shows the shape rather than a captured run. `--json` emits the same
map for scripting, and the release job asserts `recommended_backend` is one of
`sequential`, `local`, `spark` before publishing.

| Gate | Command | What it proves |
| --- | --- | --- |
| Environment | `insilico-trial env-check` | Which engine is viable and which credential chains are visible |
| End-to-end | `insilico-trial demo --patients 400 --epochs 6` | Cohort, agents, lake, report, dashboard and CDISC exports all work offline |
| Quality | `make check` | Ruff, mypy and the pytest suite excluding Spark markers |
| Reproducibility | `make verify-repro` | Two runs with the same seed produce identical rows |
| Engines | `make test-spark` | The Spark engine reproduces the sequential engine bit for bit |
| UI | `make verify-ui` | Dashboard payload, HTML and the Studio endpoints |
| Science | `make calibrate` | Exposure, effect size and AE rates stay inside plausibility bands |
| Container | `make docker-test` | pytest + ruff + mypy inside the image, as a build gate |
| Infrastructure | `make iac-validate` | `terraform fmt` and `terraform validate` for the IaC module |

The same gates run in GitHub Actions on every push and pull request across Python
3.10, 3.11 and 3.12, plus CodeQL and Dependabot. See
[Testing and Verification](Testing-and-Verification).

---

## 8. Expected runtime

The repository publishes exactly one timing table, and it labels itself
*indicative*: the Databricks sizing table in
[docs/RUNBOOK_DATABRICKS_AWS.md](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/docs/RUNBOOK_DATABRICKS_AWS.md).

| Path | First-time cost | Compute cost |
| --- | --- | --- |
| A. Docker | Base image pull plus wheel install; the dependency layer is cached until `pyproject.toml` changes | The Compose demo is 400 patients x 6 epochs on the local engine |
| B. Laptop | Virtual environment creation and the `dev,llm,tracking` extras | `make demo` is 300 patients x 6 epochs; `make simulate PATIENTS=10000` scales with cores |
| C. WSL | Same as A or B inside the distro | Same as the chosen path |
| Cluster (reference) | Cluster start-up | 1,000 patients / 8 epochs on 1 driver + 2 m5.xlarge workers: under a minute; 10,000 / 8 on 4–8 m5.2xlarge: 3–8 minutes; 100,000 / 8 on 16–32 workers: 20–45 minutes; 1,000,000 / 8: hours, with `partition_mode: balanced` |

Rather than trusting a table, read the number your own run produced:

```bash
jq '.provenance | {duration_seconds, n_patients, n_epochs, engine_backend, llm_provider}' \
  artifacts/demo/RUN-*/run_manifest.json
```

`duration_seconds`, the engine, the LLM provider and the model digests are written
into every manifest — which is what makes a sizing discussion an evidence
discussion. See [Engines and Scaling](Engines-and-Scaling) and
[Reproducibility](Reproducibility).

---

## 9. Common first-run issues

| Symptom | Cause and fix |
| --- | --- |
| `ModuleNotFoundError: insilico_trial_mas` | The virtual environment is not active: `source .venv/bin/activate` |
| `error: n_patients must be >= 1` or "unknown configuration keys" | A typo in a profile or an `INSILICO_*` variable; unknown keys are rejected rather than ignored |
| Spark requested but no engine starts | No JVM: run `bash scripts/bootstrap.sh --spark`, or `make jre`, then `make simulate-spark` (the Makefile sets `JAVA_HOME` for you) |
| `Permission denied` writing `./artifacts` from a container | Bind-mount ownership: add `--user "$(id -u):$(id -g)"` or use the named volume |
| Studio unreachable on `localhost:8765` | The image binds loopback unless `--host 0.0.0.0` is passed; Compose already does, and `${INSILICO_STUDIO_PORT:-8765}` selects the host port |
| Everything succeeds but every row has `llm_used = false` | Expected offline: the deterministic provider answered. Credentialed providers are opt-in |

The full symptom-to-cause matrix for containers is on
[Docker and Compose](Docker-and-Compose); runtime and log diagnostics are on
[Observability and Troubleshooting](Observability-and-Troubleshooting).

---

## 10. What to read next

| If you want to… | Read |
| --- | --- |
| Understand why the trial is modelled as agents at all | [Why-Agents](Why-Agents) then [Agents](Agents) |
| See the system design and the engine abstraction | [Architecture](Architecture) |
| Choose the container target for your team | [Docker and Compose](Docker-and-Compose) |
| Point the platform at a real provider | [Configuration and Credentials](Configuration-and-Credentials) and [LLM-Integration](LLM-Integration) |
| Run a production cohort | [Deployment on Databricks and AWS](Deployment-Databricks-AWS) |
| Check what a run's numbers mean | [Statistics and Readouts](Statistics-and-Readouts) and [Pharmacology and Models](Pharmacology-and-Models) |
| Know what the platform must not be used for | [Ethics and Limitations](Ethics-and-Limitations) and [Security](Security) |
| Contribute a change | [Contributing and Development](Contributing-and-Development) |
| Look up an unfamiliar term | [Glossary](Glossary) and [FAQ](FAQ) |

```bash
insilico-trial --help          # every command, including --json on each of them
insilico-trial studio          # interactive: pick protocol, cohort, engine, LLM policy
```
