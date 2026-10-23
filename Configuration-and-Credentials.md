# Configuration and Credentials

> **Audience** · developers, operators
> **Answers** · settings precedence, credentials and secrets
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

Two questions come up first when someone adopts the platform: *where do my
settings go?* and *where do my keys go?* The answers are deliberately narrow —
YAML profiles plus `INSILICO_*` overrides for the first, standard SDK credential
chains for the second — and this page documents both, including the failure modes
that are easy to get wrong.

Source of record:
[docs/CONFIGURATION.md](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/docs/CONFIGURATION.md),
[conf/](https://github.com/SergeyGer/InSilicoTrial_MAS/tree/main/conf),
[src/insilico_trial_mas/config.py](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/src/insilico_trial_mas/config.py),
[src/insilico_trial_mas/credentials.py](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/src/insilico_trial_mas/credentials.py),
[.env.example](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/.env.example).

---

## 1. Precedence

Lowest to highest:

| # | Source | Example |
| --- | --- | --- |
| 1 | Dataclass defaults (`SimulationConfig` and its sections) | `n_patients = 1000`, `engine.backend = "auto"`, `llm.provider = "offline"` |
| 2 | The YAML profile passed with `--config` | `conf/simulation_cluster.yaml` |
| 3 | Environment variables `INSILICO_<SECTION>__<FIELD>` (or `INSILICO_<FIELD>` for top-level fields) | `INSILICO_ENGINE__BACKEND=spark` |
| 4 | Explicit CLI flags | `--patients`, `--engine`, `--llm-provider`, `--offline` |

```mermaid
flowchart LR
    D["1. dataclass defaults<br/>SimulationConfig"] --> Y["2. YAML profile<br/>--config conf/*.yaml"]
    Y --> E["3. INSILICO_* environment<br/>section__field overrides"]
    E --> C["4. CLI flags<br/>--patients, --engine, ..."]
    C --> V["validate_config()<br/>guard-rails"]
    V --> R["Resolved SimulationConfig"]
```

The two commands below are equivalent, which is the practical test of the
precedence rule:

```bash
insilico-trial simulate --config conf/simulation_cluster.yaml --patients 10000 --engine spark

INSILICO_N_PATIENTS=10000 INSILICO_ENGINE__BACKEND=spark \
  insilico-trial simulate --config conf/simulation_cluster.yaml
```

The environment layer is a deep merge over the YAML, so setting one field never
discards the rest of a section. Unknown keys are rejected rather than ignored, so a
typo cannot silently change a trial.

---

## 2. The shipped profiles

| File | Use case | Engine | LLM | Storage |
| --- | --- | --- | --- | --- |
| `conf/simulation_local.yaml` | Laptop and CI: everything offline, zero credentials | `auto` → `local` process pool | `offline` | Local versioned Parquet |
| `conf/simulation_cluster.yaml` | AWS Databricks production | `spark` (`applyInPandas`) | Bedrock Claude | Delta in Unity Catalog |
| `conf/simulation_community_edition.yaml` | Databricks Community Edition: single-node driver, no worker pools | `local`, `single_node: true` | `offline` | Delta on the Hive metastore |
| `conf/trial_protocol_demo.yaml` | The Phase II dose-finding protocol used by the demo, the notebooks and CI | — (protocol, not a profile) | — | — |

`trial_protocol_demo.yaml` is a **protocol definition**, not a runtime profile: it
carries the three arms, titration, endpoints, DSMB stopping rules and the drug PK/AE
models. Validate it with `insilico-trial validate-protocol --protocol conf/trial_protocol_demo.yaml`.

What actually differs between the three runtime profiles:

| Setting | `simulation_local.yaml` | `simulation_cluster.yaml` | `simulation_community_edition.yaml` |
| --- | --- | --- | --- |
| `n_patients` / `n_cohorts` | 1000 / 8 | 10000 / 40 | 10000 / 20 |
| `output_dir` | `artifacts/local` | `/dbfs/insilico-trial/artifacts` | `/dbfs/insilico-trial-ce/artifacts` |
| `engine.backend` | `auto` | `spark` | `local` |
| `engine.batch_size` | 256 | 512 | 128 |
| `engine.partition_mode` | `cohort` | `cohort`, 2 cohorts per partition | `balanced` |
| `storage.backend` | `local` | `delta` | `delta` |
| `storage.catalog` | `trial_simulations_prod` | `trial_simulations_prod` | `hive_metastore` |
| `llm.provider` | `offline` | `bedrock` | `offline` |
| `llm_trigger_grade` / `llm_sample_rate` | 2 / 0.05 | 3 / 0.03 | 3 / 0.02 |
| `llm.cache_path` | `artifacts/local/llm_cache.jsonl` | shared DBFS path | `/tmp/insilico-llm-cache.jsonl` |
| `ml.backend` / `ml.training_rows` / registry | `auto` / 8000 / off | `ridge` / 60000 / on | `ridge` / 6000 / off |
| `tracking.tracking_uri` | `""` (file-based) | `databricks` | `databricks` |
| `export_cdisc` | `true` | `true` | `false` (keeps the CE driver's disk usage low) |
| `report_formats` | markdown, html, json | markdown, html, json | markdown, json |

`insilico-trial env-check --config <profile>` prints what the runtime can actually
do with the profile you selected, so the profile and the machine can be checked
against each other before a run starts.

---

## 3. The environment variable grammar

```text
INSILICO_<SECTION>__<FIELD>      # nested field, double underscore separates the levels
INSILICO_<FIELD>                 # top-level field, no separator
```

Rules, as implemented in `config.py::_env_overrides`:

| Rule | Detail |
| --- | --- |
| Prefix | `INSILICO_` only; provider SDK variables (`AWS_*`, `OPENAI_*`, `DATABRICKS_*`, `MLFLOW_*`) are read by those SDKs, not by this loader |
| Nested names | Split on the **first** `__`; section and field are lower-cased, so `INSILICO_ENGINE__BACKEND` and `insilico_engine__backend` are the same key |
| Section-less names | Honoured only for the top-level whitelist below; anything else (`INSILICO_LOG_LEVEL`, a credential variable) is left alone |
| Unknown keys inside a known section | Rejected with `ConfigurationError: engine: unknown configuration keys ['backends']` — a typo fails fast |
| `None` values | Skipped, so a YAML `null` never overwrites a default with nothing |

Top-level fields that may be set without a section prefix:

```text
protocol_path  n_patients  n_cohorts  seed  epochs  llm_mode  llm_sample_rate
llm_trigger_grade  output_dir  include_baseline_epoch  export_cdisc
export_dashboard  report_formats  strict_engines  max_patients
```

Value coercion:

| Target type | Accepted text |
| --- | --- |
| `bool` | `1`, `true`, `yes`, `on` (case-insensitive) are true; anything else is false |
| `int`, `float` | Parsed with `int()` / `float()` |
| list | Comma-separated: `INSILICO_REPORT_FORMATS=markdown,json` |
| dict | A JSON object literal |
| `Literal[...]` | Exact member (case-insensitive for strings), with the YAML-boolean mapping described below |

```bash
# A cluster-sized run with a Bedrock persona on a laptop-equivalent cheap engine
INSILICO_N_PATIENTS=50000 \
INSILICO_ENGINE__BACKEND=spark \
INSILICO_ENGINE__PARTITION_MODE=balanced \
INSILICO_LLM__PROVIDER=bedrock \
INSILICO_LLM__MODEL=us.anthropic.claude-3-5-sonnet-20241022-v2:0 \
insilico-trial simulate --config conf/simulation_cluster.yaml
```

Guard-rails applied after resolution (`validate_config`):

| Check | Failure message |
| --- | --- |
| `n_patients >= 1` | `n_patients must be >= 1` |
| `n_patients <= max_patients` (default 2,000,000) | `n_patients=… exceeds the safety cap max_patients=…` |
| `n_cohorts >= 1` | `n_cohorts must be >= 1` |
| `engine.batch_size >= 1` | `engine.batch_size must be >= 1` |
| `cohorts_per_partition >= 1` in `cohort` mode | `engine.cohorts_per_partition must be >= 1` |
| `0.0 <= llm_sample_rate <= 1.0` | `llm_sample_rate must be within [0, 1]` |
| `llm.max_concurrency >= 1`, `llm.requests_per_second > 0` | `llm.max_concurrency must be >= 1`, `llm.requests_per_second must be > 0` |
| `storage.backend == delta` needs `root_uri` or `local_root` | `delta storage backend requires storage.root_uri or storage.local_root` |

The safety cap exists so that an accidental extra zero fails in validation instead
of OOM-ing a cluster.

---

## 4. The YAML-boolean pitfall

YAML 1.1 — which is what `yaml.safe_load` implements — turns unquoted `off`, `on`,
`yes` and `no` into booleans. That collides with `llm_mode`, whose legal values are
`off`, `sample`, `triggered` and `all`.

| Written as | Arrives as | Result |
| --- | --- | --- |
| `llm_mode: off` | `False` | Accepted: the loader maps `False → "off"` and `True → "on"` for enumerated fields |
| `llm_mode: OFF` | `"OFF"` | Accepted: string members are matched case-insensitively |
| `llm_mode: sometimes` | `"sometimes"` | Rejected: `llm_mode: 'sometimes' is not one of ('off', 'sample', 'triggered', 'all')` |
| `notes: no` on a `str` field | `False` | Coerced to the string `"False"` by the `str` branch — quote it as `notes: "no"` when the literal text matters |

The mapping is deliberately limited to enumerated (`Literal`) fields: a boolean
field keeps boolean semantics, and a genuine mistake still fails loudly. The rule of
thumb for a profile is to quote any scalar that a human would read as a word.

---

## 5. The credential model

### 5.1 Why there is no `.env` in the repository

There is a `.env.example` template and a git-ignored `.env`, but no committed
`.env`, on purpose:

| Reason | Detail |
| --- | --- |
| Secrets must not be versioned | A committed `.env` leaks keys to everyone with repository access and to every clone, fork and CI log. `.gitignore` excludes `.env`, `.env.*` (except `.env.example`) and `*.tfvars` |
| The platform must run without credentials | CI, a laptop, a Databricks Community Edition notebook and `insilico-trial demo` all use the deterministic offline provider. That is what keeps runs reproducible and the test suite hermetic |
| Cloud-native identity beats keys | On Databricks the cluster's instance profile or IAM role and the Unity Catalog storage credential grant access to S3 and Bedrock without a long-lived key existing in code or configuration |
| Every SDK already defines its own variable names | boto3, the OpenAI client, the Databricks SDK and MLflow resolve credentials from their documented variables. A `.env` file would add a second, drifting convention |

A local `.env` is still supported and is the convenient option for development:
`.vscode/settings.json` sets `"python.envFile": "${workspaceFolder}/.env"`, so the
debugger, the test runner and integrated terminals pick it up; a plain shell needs
`set -a; source .env; set +a`. Databricks jobs should not use a `.env` file at all —
use cluster environment variables or a secret scope.

### 5.2 Presence-only detection

`credentials.py` answers exactly one question per provider: *is a credential chain
configured?* It never reads, logs or returns a value, so the answer can be printed,
put in a run manifest or pasted into a bug report.

| Label | True when |
| --- | --- |
| `aws-bedrock` | `AWS_ACCESS_KEY_ID` **and** `AWS_SECRET_ACCESS_KEY`, **or** any of `AWS_PROFILE`, `AWS_ROLE_ARN`, `AWS_WEB_IDENTITY_TOKEN_FILE` |
| `openai` | `OPENAI_API_KEY` is set, **or** `OPENAI_BASE_URL` alone |
| `databricks` | `DATABRICKS_HOST` is set **and** any of `DATABRICKS_TOKEN`, `DATABRICKS_CLIENT_ID`, `DATABRICKS_CONFIG_PROFILE` |
| `mlflow` | `MLFLOW_TRACKING_URI` is set; `bedrock_region` is true when `AWS_REGION` or `AWS_DEFAULT_REGION` is set |

```bash
insilico-trial env-check
#   credentials       : aws-bedrock=no, bedrock_region=yes, databricks=no, mlflow=no, openai=no
#                       (presence only - values are never read or logged)
#   note              : no LLM credentials detected: the deterministic offline persona
#                       provider is used (identical JSON contract, no network, reproducible)
```

`env-check --json` exposes the same map as `credentials`, and the run manifest
records the provider and model that were actually used.

### 5.3 What each provider needs

| Provider | Configuration | Credentials |
| --- | --- | --- |
| `offline` (default) | `llm.provider: offline` | None — deterministic local personas |
| `mock` | `llm.provider: mock` | None — alias kept for notebooks |
| `bedrock` | `llm.provider: bedrock`, `llm.model` (a cross-region inference profile id, e.g. `us.anthropic.claude-3-5-sonnet-20241022-v2:0`), `llm.region` | `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY`, or `AWS_PROFILE`, or `AWS_ROLE_ARN` (+ `AWS_WEB_IDENTITY_TOKEN_FILE`), or the instance role |
| `openai` | `llm.provider: openai`, `llm.model`, optional `llm.endpoint_url` | `OPENAI_API_KEY` (plus `OPENAI_BASE_URL` for a gateway) |
| `langchain` | `llm.options.chat_model` — a pre-built LangChain chat model | Whatever that model needs |
| MLflow tracking and model registry | `tracking.tracking_uri` (empty → `file://<output_dir>/mlruns`, or `databricks` in a workspace), `ml.use_mlflow_registry`, `ml.mlflow_model_name`, `ml.mlflow_stage` | `DATABRICKS_HOST` + `DATABRICKS_TOKEN`, or OAuth M2M |
| Delta / Unity Catalog | `storage.backend: delta`, `storage.catalog`, `storage.root_uri` | The workspace identity; no keys in the configuration |
| Genomic reference data (S3) | `storage.root_uri`, or a Unity Catalog external volume | The storage credential provisioned by Terraform |

When the selected provider needs credentials and none are found, the platform does
not fail silently. `missing_credentials_hint` produces an actionable message that
names every accepted variable *and* the way out:

```text
llm.provider='bedrock' is configured but no credentials were detected.
Provide one of: AWS_ACCESS_KEY_ID + AWS_SECRET_ACCESS_KEY, AWS_PROFILE (a named profile in
~/.aws/credentials), AWS_ROLE_ARN (+ AWS_WEB_IDENTITY_TOKEN_FILE) for IRSA/EKS, the EC2
instance profile or Databricks cluster IAM role. Alternatively set llm.provider=offline for
a deterministic, credential-free run with the same JSON contract.
```

### 5.4 Cloud-native identity first

Three supported patterns, in order of preference:

| # | Pattern | How it works | When |
| --- | --- | --- | --- |
| 1 | **No secret at all** | Attach the storage credential or instance profile to the cluster and let boto3 resolve the role. This is how the reference deployment reaches S3 and Bedrock | Production on AWS Databricks |
| 2 | **Secret scope** | Read at runtime and inject into the environment before the pipeline starts | Teams that must hold a provider key |
| 3 | **Cluster environment variables** | Set `AWS_REGION`, `INSILICO_LLM__PROVIDER` and friends in *Advanced options → Spark → Environment variables* | Non-secret configuration |

Terraform provisions an AWS Secrets Manager backed scope for pattern 2:

```hcl
resource "databricks_secret_scope" "llm" {
  name = "insilico-llm"
  keyvault_metadata {
    resource_id = aws_secretsmanager_secret.llm_credentials.arn
    dns_name    = "secretsmanager.<region>.amazonaws.com"
  }
}
```

```python
import os
os.environ["OPENAI_API_KEY"] = dbutils.secrets.get("insilico-llm", "openai_api_key")  # noqa: F821
```

Never write the value into a notebook cell, a Delta table or a log line. The scope
name `insilico-llm` and the secret name
`insilico-trial-mas/<environment>/llm-credentials` come from
`terraform/service_principals.tf`, so the identifiers are reviewable infrastructure
rather than a convention in someone's notebook.

### 5.5 Unity Catalog privilege separation

Each agent role has its own service principal, so Unity Catalog lineage and the
audit log attribute every write to the agent that made it:

| Principal | Schema | Privileges | Volume |
| --- | --- | --- | --- |
| `protocol_agent_service_principal` | `bronze` | `USE_SCHEMA`, `SELECT`, `MODIFY`, `CREATE_TABLE` | `READ_VOLUME` on `bronze.genomics_reference` |
| `patient_agent_service_principal` | `silver` | `USE_SCHEMA`, `SELECT`, `MODIFY`, `CREATE_TABLE` | `READ_VOLUME`, `WRITE_VOLUME` on `gold.simulation_artifacts` |
| `biostatistician_agent_service_principal` | `gold` | `USE_SCHEMA`, `SELECT`, `MODIFY`, `CREATE_TABLE` | `READ_VOLUME`, `WRITE_VOLUME` on `gold.simulation_artifacts` |
| `simulation_readers` (group) | all three | `USE_CATALOG`, `USE_SCHEMA`, `SELECT` (reviewers and DSMB members) | `READ_VOLUME` on both volumes |

The consequence a security reviewer cares about: a leaked LLM key cannot read the
clinical tables, because the key is not the identity that holds the Silver grant.
Details and the full Terraform resource list are on
[Deployment on Databricks and AWS](Deployment-Databricks-AWS) and [Security](Security).

---

## 6. Running with a real provider without leaking anything

| Context | Recommended pattern | Why |
| --- | --- | --- |
| Laptop | `cp .env.example .env`, fill in only what you need; `.env` is git-ignored and excluded by `.dockerignore` | Nothing to unset later, nothing to commit |
| Shell session | `export AWS_PROFILE=…` or `set -a; source .env; set +a` | The SDK chain resolves it; the platform never reads the value |
| Container | Build the `EXTRAS=llm` variant, then pass variables with `-e` and mount credentials read-only (`-v "$HOME/.aws:/home/insilico/.aws:ro"`) | The image stays free of secrets, and layers stay cacheable |
| CI | Databricks: OAuth M2M (`databricks_auth_type = "oauth-m2m"` with `DATABRICKS_CLIENT_ID`/`DATABRICKS_CLIENT_SECRET`). AWS: the runner's role, never a stored key | Short-lived credentials, no repository secret sprawl |
| Databricks job | Cluster instance profile (pattern 1). If a key is unavoidable, secret scope (pattern 2) | Cloud-native identity is not copyable |

Operational rules that keep a run auditable:

* `insilico-trial env-check` before and after a credential change — presence only,
  safe to paste into a ticket.
* Every manifest records `llm_provider`, `llm_model`, prompt hashes, cache hits and
  token counters, so a readout can always be traced to the model that produced it.
* `insilico-trial traces --tree first` shows which model answered with what latency.
* `llm.cache_enabled` with a shared `cache_path` keeps re-runs cheap and makes the
  narrative reproducible for identical prompts.
* For artefacts that must be byte-for-byte reproducible, keep
  `llm.provider: offline` in the profile and treat credentialed providers as a
  qualitative add-on; `insilico-trial simulate --offline` forces the deterministic
  provider for any profile.

```bash
insilico-trial simulate --config conf/simulation_cluster.yaml --offline   # deterministic
make verify-repro                                                          # two runs, identical rows
```

Credentials change *who narrates*, not *what the simulation computes*: the PK/PD,
the learned head and the statistics are seeded and local. See
[Reproducibility](Reproducibility) and [LLM-Integration](LLM-Integration).

---

## 7. Quick reference

| Variable | Purpose |
| --- | --- |
| `INSILICO_LLM__PROVIDER` | `offline` \| `mock` \| `bedrock` \| `openai` \| `langchain` |
| `INSILICO_LLM__MODEL`, `INSILICO_LLM__REGION` | Inference profile id and region for Bedrock |
| `INSILICO_LLM__REQUESTS_PER_SECOND`, `INSILICO_LLM__MAX_CONCURRENCY` | Rate limiting and bounded concurrency |
| `INSILICO_LLM__ENDPOINT_URL` | OpenAI-compatible gateway or proxy |
| `INSILICO_LLM_MODE` | `off` \| `sample` \| `triggered` \| `all` |
| `INSILICO_ENGINE__BACKEND` | `auto` \| `sequential` \| `local` \| `spark` |
| `INSILICO_N_PATIENTS`, `INSILICO_N_COHORTS`, `INSILICO_EPOCHS`, `INSILICO_SEED` | Cohort shape and determinism |
| `INSILICO_STORAGE__BACKEND` | `local` \| `delta` \| `memory` |
| `INSILICO_ML__BACKEND` | `auto` \| `mechanistic` \| `ridge` \| `xgboost` |
| `INSILICO_STORAGE__CATALOG`, `INSILICO_TRACKING__TRACKING_URI` | Unity Catalog name and MLflow tracking endpoint (`INSILICO_TRACKING__ENABLED` toggles tracking) |
| `INSILICO_OUTPUT_DIR` | Root for run directories (`/data/artifacts` in the image) |
| `INSILICO_LOG_LEVEL` | Log verbosity; not a configuration field — `configure_logging` reads it, defaulting to `INFO` |
| `JAVA_HOME`, `PYSPARK_PYTHON` | Optional runtime paths, required only for the Spark engine; `DATABRICKS_RUNTIME_VERSION` is detected by `env-check` |

The full annotated list, with the OpenAI, AWS, Databricks and MLflow SDK variables,
is in `.env.example`. Where a value belongs to a specific provider, the platform
does not rename it — that is the whole point of the credential model.
