# Deployment on Databricks and AWS

> **Audience** · platform engineers
> **Answers** · deploying to Databricks on AWS: jobs, storage, MLflow
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

The production path is three artefacts:

| Artefact | What it is | Command |
| --- | --- | --- |
| **Terraform module** | Unity Catalog governance, S3 storage, IAM, service principals, the secret scope, the SQL warehouse, the MLflow experiment and the cluster policy | `terraform -chdir=terraform apply` |
| **Databricks Asset Bundle** | The wheel build, job definitions and target-specific variables | `bash scripts/databricks_deploy.sh --target prod` |
| **Job** | Protocol validation, the distributed simulation and model training as three dependent tasks | `databricks bundle run insilico_trial_simulation -t prod` |

```mermaid
flowchart LR
    A["S3 buckets + IAM role"] --> B["UC storage credential,<br/>external locations"]
    B --> C["Catalog, 3 schemas, 2 volumes, grants"]
    A --> D["Secret scope insilico-llm"]
    C --> E["Per-agent service principals<br/>+ reviewer group"]
    F["wheel artifact"] --> G["validate_protocol"]
    G --> H["simulate_trial (Spark applyInPandas)"]
    H --> I["train_physiology_model"]
    C --> H
    E --> H
    H --> J["Gold tables, artefacts, MLflow run, lineage"]
```

Source: [runbook](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/docs/RUNBOOK_DATABRICKS_AWS.md),
[terraform/](https://github.com/SergeyGer/InSilicoTrial_MAS/tree/main/terraform),
[databricks.yml](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/databricks.yml),
[resources/jobs.yml](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/resources/jobs.yml),
[scripts/databricks_deploy.sh](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/scripts/databricks_deploy.sh).

---

## 1. Production-shaped versus illustrative

Being explicit about this is cheaper than discovering it during an audit.

| Area | Status | Note |
| --- | --- | --- |
| Catalog, schemas, volumes, grants | Production-shaped | `isolation_mode = "ISOLATED"`, per-layer retention, per-principal `grant {}` blocks; `terraform validate` runs in CI |
| S3 buckets | Production-shaped | Versioning, KMS encryption, public access blocked, lifecycle archive for genomic data |
| IAM role and trust policy | Production-shaped | Assume-role restricted to the Databricks control-plane account; the `sts:ExternalId` condition applies only when `databricks_external_id` is set |
| Service principals and reviewer group | Production-shaped | Created by Terraform, so `apply` converges on a fresh workspace; grants reference them by display name |
| Secret scope | Container only | Scope and Secrets Manager secret are created; no secret **version** is managed, so storing the value is a manual, auditable step |
| SQL warehouse, MLflow experiment, cluster policy | Production-shaped | Cost caps live in the cluster policy (worker range and DBU/hour) |
| AWS Batch for genomic pre-processing | Off by default | `enable_aws_batch = false`; when enabled the module ships empty `subnets` and `security_group_ids`, which AWS rejects at apply time |
| Bundle job definition | Works after validation | See the review notes in section 9 |
| Population priors, drug parameters, statistics | **Illustrative** | Replace with licensed reference data and validated PK/PD estimates before any regulated use. Regulatory posture is decision support only: a Part 11-style audit trail and full CDISC SDTM/ADaM are on the [Roadmap](Roadmap) — [Ethics and Limitations](Ethics-and-Limitations) |

---

## 2. What Terraform provisions

| File | Resources |
| --- | --- |
| `versions.tf` | Terraform `>= 1.5.0`, Databricks provider `~> 1.50`, AWS provider `~> 6.0`, commented remote-state block |
| `variables.tf` | Host, auth type, account ids, external id, environment, region, catalog and schema names, bucket names, the agent privilege map, reader users, warehouse size, tags |
| `unity_catalog.tf` | Catalog, three medallion schemas, two volumes, all grants |
| `service_principals.tf` | One service principal per agent role, the reviewer group and its members, the secret scope and its Secrets Manager secret |
| `aws_storage.tf` | Two S3 buckets, versioning, encryption, public-access block, lifecycle rule, IAM role and policy, storage credential, two external locations, optional AWS Batch |
| `warehouses.tf` | SQL warehouse, MLflow experiment, cluster policy |
| `outputs.tf` | Catalog, schema and table names, credential name and external id, external locations, service-principal application ids, warehouse id, experiment path, volume path, policy id |

### 2.1 Unity Catalog objects

| Object | Definition |
| --- | --- |
| Catalog | `var.catalog_name` (default `trial_simulations_prod`), `isolation_mode = "ISOLATED"`, tagged `purpose`, `environment`, `owner-team` |
| `bronze` schema | Raw ingestion: synthetic cohorts, protocol definitions, raw LLM traces; `retention_days = 365` |
| `silver` schema | Per-epoch patient states, adverse events, protocol deviations; `delta_log_retention = 90`, `retention_days = 1825` |
| `gold` schema | Arm summaries, endpoint comparisons, safety analytics, reports; `retention_days = 3650` |
| Volumes | `bronze.genomics_reference` (**EXTERNAL**, licensed genomic reference datasets, inside the genomics external location) and `gold.simulation_artifacts` (**MANAGED**, reports, CDISC-inspired exports, LLM traces, manifests) |

`force_destroy = false` on the schemas and buckets, so a `terraform destroy` cannot
silently delete a study's data.

### 2.2 Privilege separation

| Principal | Scope | Privileges |
| --- | --- | --- |
| `protocol_agent_service_principal` | `bronze` | `USE_SCHEMA`, `SELECT`, `MODIFY`, `CREATE_TABLE`; `READ_VOLUME` on `bronze.genomics_reference` |
| `patient_agent_service_principal` | `silver` | `USE_SCHEMA`, `SELECT`, `MODIFY`, `CREATE_TABLE`; `READ_VOLUME` + `WRITE_VOLUME` on `gold.simulation_artifacts` |
| `biostatistician_agent_service_principal` | `gold` | `USE_SCHEMA`, `SELECT`, `MODIFY`, `CREATE_TABLE`; `READ_VOLUME` + `WRITE_VOLUME` on `gold.simulation_artifacts` |
| `simulation_readers` (group) | catalog + all three schemas | `USE_CATALOG`, `USE_SCHEMA`, `SELECT` — the reviewer group, including the DSMB members added by `reader_user_names` |
| `account users` | catalog | `USE_CATALOG`, `USE_SCHEMA` without `SELECT`: a workspace user can see that the platform exists but cannot read a table |

Each agent role has its own identity, so Unity Catalog lineage and the audit log
attribute every write to the agent that made it. Full rationale:
[Configuration and Credentials](Configuration-and-Credentials), [Security](Security).

### 2.3 S3 and IAM

| Resource | Configuration |
| --- | --- |
| `aws_s3_bucket.lakehouse` | Delta tables for the medallion layers; tagged `insilico-trial-lakehouse`, `Layer = silver-gold` |
| `aws_s3_bucket.genomics` | Raw genomic reference data; tagged `Layer = bronze` |
| Durability | Versioning enabled on both buckets, complementing Delta time travel; `aws:kms` encryption with `bucket_key_enabled = true` |
| Public access | `block_public_acls`, `block_public_policy`, `ignore_public_acls`, `restrict_public_buckets` all true |
| Lifecycle (`genomics` prefix) | `STANDARD_IA` after 30 days, `GLACIER_IR` after 120 days |
| IAM role and trust policy | `insilico-trial-mas-unity-catalog`, `max_session_duration = 3600`, `sts:AssumeRole` for `arn:aws:iam::<databricks_aws_account_id>:root`, plus `StringEquals sts:ExternalId` when an external id is supplied |
| Role policy | Object read/write/delete/multipart on `<bucket>/*` for both buckets, plus `s3:ListBucket`, `s3:GetBucketLocation`, `s3:ListBucketMultipartUploads` on the buckets |
| Unity Catalog side | Storage credential `insilico_trial_storage_credential`; external locations `insilico_trial_lakehouse` → `s3://<lakehouse_bucket>` and `insilico_trial_genomics` → `s3://<genomics_bucket>/<genomics_prefix>` |

### 2.4 Consumption layer and cost caps

| Resource | Definition |
| --- | --- |
| SQL warehouse | `insilico-trial-analytics-<env>`, type `PRO`, size from `sql_warehouse_size` (default `2X-Small`), `min_num_clusters = 1`, `max_num_clusters = 3`, serverless, `auto_stop_mins = 10` |
| MLflow experiment | `/Shared/insilico_trial_mas_<env>` with artefacts under the lakehouse external location (`/mlflow-artifacts`) |
| Cluster policy | `insilico-trial-simulation-<env>`: Spark `15.4.x-scala2.12` fixed, node types allow-listed (`m5.2xlarge`, `m5.4xlarge`, `m5.8xlarge`, `m5a.2xlarge`, `m5a.4xlarge`), autoscale within 1–16 workers, Arrow on, Delta `optimizeWrite` and `autoCompact` fixed, `dbus_per_hour` capped at 400 |

The policy is the cost control that survives contact with a deadline: a
"temporary" 200-node cluster cannot be created through it.

### 2.5 Optional AWS Batch

`enable_aws_batch = true` creates `insilico-genomics-<env>` (`MANAGED`, EC2,
`m5.4xlarge`/`m5a.4xlarge`, `SPOT_CAPACITY_OPTIMIZED`, `min_vcpus = 0`,
`max_vcpus = 256`) and the `AWSBatchServiceRole` attachment. It is for burst
genomic pre-processing outside Spark and is off by default: the module ships empty
`subnets` and `security_group_ids`, so fill those in first.

### 2.6 The two-phase apply

The IAM trust policy needs the external id that Databricks generates for the
storage credential, while the credential needs the role ARN. That circularity is
documented rather than hidden:

```bash
cd terraform && cp terraform.tfvars.example terraform.tfvars   # host, buckets, account id
terraform init && terraform validate
terraform apply                                                # phase 1: buckets, IAM role
terraform apply -target=databricks_storage_credential.lakehouse
terraform apply -var databricks_external_id="$(terraform output -raw storage_credential_external_id)"
```

Permissions the deploying identity needs: `CREATE CATALOG` / `CREATE SCHEMA` on the
metastore (or catalog ownership), `CREATE SERVICE PRINCIPAL` on the account, and
`iam:CreateRole` / `iam:PutRolePolicy` on AWS. In CI, authenticate the Databricks
provider with OAuth machine-to-machine (`databricks_auth_type = "oauth-m2m"` with
`DATABRICKS_CLIENT_ID` / `DATABRICKS_CLIENT_SECRET`) and use a remote backend.

The names created here are mirrored in code by
`governance.namespace.UnityCatalogNamespace`, which reads them from
`storage.catalog` and the three `storage.*_schema` fields;
`tests/test_governance_and_tracking.py` asserts that the declared table registry
and the storage layer agree.

---

## 3. The Databricks Asset Bundle

| Element | Value |
| --- | --- |
| Bundle name | `insilico-trial-mas` |
| Workspace root | `/Workspace/Users/${workspace.current_user.userName}/.bundle/insilico-trial-mas/<target>` (dev), `/Workspace/Shared/.bundle/…` (prod) |
| Artefact | `whl`, built with `python -m build --wheel --outdir dist`, path `.` |
| Includes | `resources/*.yml` |
| Variables | `catalog`, `protocol_path` (`conf/trial_protocol_demo.yaml`), `config_path` (`conf/simulation_cluster.yaml`), `node_type` (`m5.2xlarge`), `n_patients` (`10000`) |
| `dev` target | `mode: development`, catalog `trial_simulations_dev`, 2,000 patients |
| `prod` target | `mode: production`, catalog `trial_simulations_prod`, 10,000 patients, `CAN_VIEW` for `simulation_readers`, `CAN_MANAGE_RUN` for `biostatistician_agent_service_principal` |

```bash
databricks bundle validate -t dev                 # schema and target check
databricks bundle deploy   -t prod
databricks bundle run insilico_trial_simulation -t prod

bash scripts/databricks_deploy.sh --target prod        # validate + deploy
bash scripts/databricks_deploy.sh --target prod --run  # deploy and trigger
```

`scripts/databricks_deploy.sh` needs the Databricks CLI (>= 0.220) authenticated
against the workspace, and Terraform applied first so the catalog, schemas, service
principals and external locations exist. CI checks the bundle's shape — bundle
name, the two targets and the simulation job's task keys — without a live
workspace; `make bundle-validate` runs `databricks bundle validate -t dev`.

---

## 4. The job graph

| Task | Command | Compute declared |
| --- | --- | --- |
| `validate_protocol` | `validate-protocol --config {{config_path}} --protocol {{protocol_path}} --json` | Serverless environment `insilico` |
| `simulate_trial` | `simulate --config … --protocol … --patients {{n_patients}} --engine spark --json` | Classic cluster: `15.4.x-scala2.12`, `m5.2xlarge`, 4 workers with autoscale 2–12, `SINGLE_USER`, `SPOT_WITH_FALLBACK`, 200 GB EBS, Arrow `maxRecordsPerBatch 2048` |
| `train_physiology_model` | `train-physiology --config … --rows 60000 --register --json` | Classic cluster: `15.4.x-scala2.12`, 2 workers |

The environment spec pins `client: "3"` and `dist/*.whl`, `pyspark==3.5.3`,
`delta-spark==3.2.1`, `mlflow-skinny>=2.12`, `langchain-core>=0.2`,
`langchain-aws>=0.1` — the wheel built from `pyproject.toml`, which is why the
package version is bumped in the same commit as a release.

| Job guardrail | Value | Effect |
| --- | --- | --- |
| `timeout_seconds` | 14400 | Four hours, after which a stuck run is killed rather than billed |
| `max_concurrent_runs` | 4 | A parameter sweep cannot fork without bound |
| `email_notifications.on_failure` | empty list | Wire your own destination before going live |
| Tags | `project: insilico-trial-mas`, `layer: gold` | Cost attribution per run |

A second job, `insilico_trial_nightly_regression`, is defined with a paused
`0 0 2 * * ?` UTC schedule: 500 patients through
`scripts/verify_reproducibility.py`, the cheapest guard against silent model or
dependency drift. Read section 9 before relying on it.

---

## 5. Sizing and cost control

Sizing table from the runbook (labelled indicative there, reproduced here):

| Cohort | Epochs | Rows | Recommended cluster | Wall clock |
| --- | --- | --- | --- | --- |
| 1,000 | 8 | 9,000 | 1 driver + 2 workers (m5.xlarge) | under 1 minute |
| 10,000 | 8 | 90,000 | 4–8 workers (m5.2xlarge) | 3–8 minutes |
| 100,000 | 8 | 900,000 | 16–32 workers (m5.2xlarge), autoscale | 20–45 minutes |
| 1,000,000 | 8 | 9,000,000 | 32+ workers, `partition_mode: balanced` | hours |

| Knob | Guidance |
| --- | --- |
| `engine.batch_size`, `engine.cohorts_per_partition` | Batch size 256–1024: smaller batches add scheduling overhead, larger ones raise peak worker memory (each patient holds PK state and prompt context). 1–4 cohorts per partition amortises worker start-up; higher values increase skew |
| `engine.partition_mode` | Beyond roughly 200 cohorts, switch to `balanced` and set `engine.spark_shuffle_partitions` explicitly |
| `llm_mode`, `llm_sample_rate`, `llm_trigger_grade` | The dominant cost driver; `llm_mode: all` on a million rows means millions of API calls. The pipeline logs an estimate of rows, LLM calls and partitions at run start |

| Cost lever | Where | Effect |
| --- | --- | --- |
| `llm.cache_enabled` + `llm.cache_path` | Simulation config | Re-runs and sweeps reuse identical prompts; put the cache on shared storage (DBFS or a UC volume) so executors hit it |
| Spot with fallback | `resources/jobs.yml` (`availability: SPOT_WITH_FALLBACK`) | Cheaper workers; retry-safe because runs are deterministic |
| Cluster policy caps | `terraform/warehouses.tf` | Blocks runaway autoscaling and caps DBU/hour at 400 |
| `tracking.log_artifacts` | Simulation config | Set `false` for huge sweeps, keep it for headline runs |

Every run logs `duration_seconds`, LLM tokens and the engine to MLflow and into
`gold.run_manifest`, so spend is attributable per run.

---

## 6. Running a cohort at scale

```bash
databricks bundle deploy -t prod
databricks bundle run insilico_trial_simulation -t prod      # params from resources/jobs.yml
# runtime override instead of a redeploy: cluster env vars
#   INSILICO_N_PATIENTS=100000  INSILICO_ENGINE__BACKEND=spark
```

```python
from insilico_trial_mas.config import load_config
from insilico_trial_mas.pipeline import TrialSimulationPipeline, load_protocol

config = load_config("conf/simulation_cluster.yaml", {"n_patients": 10000})
pipeline = TrialSimulationPipeline(config, load_protocol(config.protocol_path))
result = pipeline.run()
print(result.run_id, result.silver_location, result.report.markdown)
```

| Topic | Action |
| --- | --- |
| Cohort size per run | The job exposes `n_patients`; the equivalent runtime override is `INSILICO_N_PATIENTS` (plus `INSILICO_ENGINE__BACKEND`) as cluster environment variables, read after the YAML profile |
| Worker Python | The engine pins and verifies `PYSPARK_PYTHON` against the driver interpreter (`spark_runner.ensure_worker_python`), so a mismatch fails at start-up rather than inside a task |
| Rate limits | Lower `llm.requests_per_second` and raise `llm.max_retries` when the provider throttles; the fallback provider keeps the run alive and flags affected rows in `llm_error` |
| Executor traces | `tracking.trace_path` must be a shared path (DBFS or a UC volume), otherwise each executor writes to its own disk and only driver spans reach the report |
| Interactive work | `notebooks/insilico_trial_demo.ipynb` with `config` and `n_patients` widgets; the Spark Jobs UI shows one `applyInPandas` stage with one task per cohort partition |

---

## 7. Inspecting the results

Artefacts land in `<output_dir>/<RUN-ID>/` (`run_manifest.json`, `report/`,
`cdisc/`); the medallion tables land in the catalog.

```sql
-- Newest runs with their headline metrics
SELECT sim_run_id, protocol_id, engine_backend, n_patients, n_epochs, duration_seconds
FROM trial_simulations_prod.gold.run_manifest ORDER BY started_at DESC LIMIT 20;

-- Safety signals raised (arm, term, risk difference, q-value)
SELECT arm_id, term, rate, risk_difference, q_value
FROM trial_simulations_prod.gold.safety_summary WHERE q_value < 0.10
ORDER BY risk_difference DESC;

-- Audit trail, then a point-in-time read of the Silver table
DESCRIBE HISTORY trial_simulations_prod.silver.patient_states;
SELECT arm_id, COUNT(*) AS n, AVG(sbp_change) AS mean_change
FROM trial_simulations_prod.silver.patient_states VERSION AS OF 1
WHERE sbp > 140 GROUP BY arm_id;
```

| Question | Where to look |
| --- | --- |
| What did this run actually do? | `<run>/run_manifest.json` — seed, engine, provider, digests, `duration_seconds`, replay command |
| Is the readout sound? | `report/trial_report.md` and the dashboard's Reproducibility panel (`insilico-trial dashboard --run <dir> --open`) |
| Which agent wrote which table? | `gold.lineage_edges`, `insilico-trial lineage --run <dir> --format mermaid` |
| Which model narrated, and how fast? | `insilico-trial traces --tree first`, plus the MLflow run |
| Can I reproduce last week's number? | Re-run the recorded `sim_run_id` and compare `gold.arm_summaries`; differences are acceptable only when the model or protocol changed |

---

## 8. Operational runbook

| Item | Guidance |
| --- | --- |
| Simulation cluster | Spark `15.4.x-scala2.12`, `m5.2xlarge` workers, 2–12 autoscaling, spot with fallback, 200 GB EBS, Arrow on |
| Analysis | SQL warehouse `2X-Small`, serverless, auto-stop after 10 minutes |
| Local reproduction | `conf/simulation_local.yaml` on any machine: the engines are bit-identical, so a disputed number can be re-derived without a cluster |
| Spot strategy | Workers use `SPOT_WITH_FALLBACK` in an automatic AZ, so a reclaim degrades to on-demand instead of failing the run. This is safe because runs are deterministic and idempotent per `sim_run_id`. Driver and interactive clusters should not use spot |
| What to monitor | `gold.run_manifest` for duration and cohort size; `llm_retries` / `llm_fallbacks` and `llm_error_pct` for provider health; `gold.safety_summary` for signals; `numRecords` of each Delta write for volume. Lakehouse Monitoring on Silver is not wired yet — [Roadmap](Roadmap) |

Failure playbook:

| Symptom | Likely cause | Action |
| --- | --- | --- |
| `ModuleNotFoundError: No module named 'pandas'` inside a task | Executors use a Python interpreter without the package | Start-up logs the mismatch (`ensure_worker_python`); install the wheel on the cluster (the bundle does) or pin `spark.pyspark.python` |
| `Only remote Spark sessions using Databricks Connect are supported` | `databricks-connect` replaced local PySpark with a remote-only client | `pip install "pyspark==3.5.3"` for local runs, or set `DATABRICKS_HOST`/`DATABRICKS_TOKEN`; the engine detects it (`detect_databricks_connect_shadowing`) |
| `ThrottlingException` from the provider | Rate limit exceeded | Lower `llm.requests_per_second`, raise `llm.max_retries`, or reduce `llm_sample_rate` |
| Every row has `llm_error` and `llm_used = false` | Missing or expired credentials, or a bad model id | `insilico-trial simulate --offline` to prove the pipeline is healthy, then fix the credential chain or the secret scope |
| Results change between runs with the same seed | A code or dependency change, or an unseeded random source | `python scripts/verify_reproducibility.py`; compare `git_revision` and `physiology_model_digest` in `gold.run_manifest` |
| `ConcurrentAppendException` on a Delta write | Two runs writing the same partition | Expected with `delta_partition_by: [arm_id]`; serialise runs or partition by `sim_run_id` in high-concurrency setups |
| Run far slower than expected | Skewed partitioning, or per-patient LLM calls dominating | Switch to `partition_mode: balanced`, inspect the Spark UI stage timeline, check `llm_mean_latency_ms` in MLflow |

Further diagnostics: [Observability and Troubleshooting](Observability-and-Troubleshooting).

---

## 9. Upgrade, rollback and review notes

1. `git pull && make test && make verify-repro` — a reproducibility failure is a
   release blocker.
2. `databricks bundle deploy -t prod`, bumping the version in `pyproject.toml` in
   the same commit, because the bundle installs the wheel it builds.
3. Re-run a historical `sim_run_id` and compare `gold.arm_summaries` with the
   stored version. Differences are acceptable only when the model or the protocol
   changed, and the manifest will show it.
4. Roll back by redeploying the previous wheel. Delta tables are append-only, so no
   data migration is required; `RESTORE TABLE … VERSION AS OF n` reverts a corrupted
   table if a bad write ever lands.

Review notes, verified against the files, worth fixing before a first production
deploy:

| Observation | Detail |
| --- | --- |
| The nightly job is nested under an unknown resource type | `resources/jobs.yml` declares `resources.jobs.insilico_trial_simulation` and then `resources.jobs_regression.insilico_trial_nightly_regression`. `jobs_regression` is not an Asset Bundle resource type; the job belongs at `resources.jobs.insilico_trial_nightly_regression`. CI only inspects the simulation job's task keys, so it does not catch this — `databricks bundle validate` does. The schedule is also `pause_status: PAUSED`, so enable it deliberately once the shape is fixed |
| Two compute models declared for one task | `simulate_trial` and `train_physiology_model` carry both an `environment_key` (serverless environment spec) and a `new_cluster` block (classic compute with `node_type_id`, `num_workers`, `autoscale`, EBS). They are alternative selections; normalise to one. `simulate_trial` also sets the serverless-oriented keys `spark.databricks.cluster.profile` and the `ResourceClass: Serverless` tag on a classic cluster |
| One cluster environment variable is a no-op | `simulate_trial` sets `INSILICO_CATALOG`, but the loader accepts only `INSILICO_<SECTION>__<FIELD>` or a whitelisted top-level name, so it is silently ignored and the active catalog comes from `storage.catalog` in the profile. The variable that works is `INSILICO_STORAGE__CATALOG` |
| Grants are matched by display name | Terraform creates `patient_agent_service_principal`, `protocol_agent_service_principal`, `biostatistician_agent_service_principal` and the `simulation_readers` group; the bundle's `prod` permissions reference two of them by name. Rename in one place only if you rename in both |
| Secret values are not managed | The scope and the Secrets Manager secret are created, but no `aws_secretsmanager_secret_version` is, so storing the value is a manual step. Terraform state therefore never contains a key — a deliberate trade-off |
| AWS Batch needs subnets | `enable_aws_batch = true` ships empty `subnets` and `security_group_ids`; supply real ids or the apply fails |
| Science parameters are illustrative | Replace priors and drug parameters with licensed reference data before any decision that matters — [Pharmacology and Models](Pharmacology-and-Models), [Ethics and Limitations](Ethics-and-Limitations) |

Related: [Architecture](Architecture), [Engines and Scaling](Engines-and-Scaling),
[Configuration and Credentials](Configuration-and-Credentials), [Data Model](Data-Model), [Reproducibility](Reproducibility), [Security](Security).
