# Security

> **Audience** · security reviewers
> **Answers** · threat model, secrets, dependencies and scanning
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

InSilicoTrial MAS simulates clinical trials over **fully synthetic cohorts**. That removes
the usual PHI blast radius, but it does not make the system harmless: it can hold AWS,
Databricks, Bedrock and OpenAI credentials, and it generates narrative text that reads like
sensitive clinical material. This page documents how the codebase is scanned, what the
scanner found and how each finding was resolved, the two hardening patterns the analysis
produced, and how to report a vulnerability.

Everything below is verifiable in the repository: the CodeQL workflow, the triage record in
`docs/SECURITY_NOTES.md`, the security policy in `SECURITY.md`, and the tests that pin the
hardening patterns.

---

## 1. What the system holds

| Asset | Status | Consequence |
| --- | --- | --- |
| Real patient data | Not present. No module reads an external patient dataset; inputs are YAML only (`conf/*.yaml`, `src/insilico_trial_mas/resources/genomic_priors.yaml`) | A repository breach cannot expose a real patient |
| Provider credentials | Possible: `AWS_*`, `OPENAI_API_KEY`, `DATABRICKS_*`, `MLFLOW_TRACKING_URI` | The primary in-scope secret risk; the default profile needs none of them |
| Generated artefacts | Reports, dashboards, `symptoms_json`, LLM caches, trace files | Realistic-looking synthetic personas; treat as sensitive-looking material |
| Clinical tables | Silver/Gold tables under Unity Catalog | Governed by per-agent service principals, not by an application-level ACL |

The no-PHI guarantee is stated in [SECURITY.md](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/SECURITY.md)
and enforced by construction in `cohort/generator.py::CohortGenerator` — every patient is
derived from the run seed, and the strongest identifier in the system is a synthetic
`patient_id` (an uppercased 10-character `stable_hash(seed, protocol_id, index)`). There is
no join key to any real record. The consequences for security reporting are spelled out in
[Ethics-and-Limitations](Ethics-and-Limitations).

---

## 2. Static analysis: CodeQL on every change, plus a weekly scan

`.github/workflows/codeql.yml` runs the CodeQL **`security-and-quality`** query pack over the
Python package:

| Property | Value | Why it matters |
| --- | --- | --- |
| Triggers | `push` to `main`, `pull_request` to `main`, weekly `schedule` (`17 5 * * 1`), `workflow_dispatch` | An unchanged tree is re-scanned when new queries ship, not only when code changes |
| Job | `Analyze Python`, `timeout-minutes: 30` | Bounded runtime; a hung analysis fails instead of blocking the merge queue |
| Workflow permissions | `contents: read` at workflow level, `security-events: write` on the job | Least privilege: the analysis can write findings to the Security tab and nothing else |
| Actions | `github/codeql-action/init@v4` + `analyze@v4`, `category: /language:python` | Uploads under a stable category so alerts do not fragment across runs |
| Concurrency | `${{ github.workflow }}-${{ github.ref }}`, cancel in progress | Superseded pushes stop burning minutes |

`Analyze Python` is one of the required status checks for `main`
(`docs/REPOSITORY_SETTINGS.md` §6, `scripts/github_repo_setup.py::REQUIRED_CHECKS`), so a
security regression cannot be merged. CodeQL **default setup is deliberately off** — default
setup and an advanced workflow cannot both run.

---

## 3. Triage: what was found and how it was resolved

`docs/SECURITY_NOTES.md` records the last full triage in the repository rather than only in
the alert UI: **24 alerts over the project's history — 23 fixed in code, 1 dismissed as
a false positive with a written rationale**. Grouping follows the alert numbers CodeQL assigned.

| Alerts | Query | Locations | Resolution |
| --- | --- | --- | --- |
| 2 | `py/clear-text-logging-sensitive-data` | `agents/patient_agent.py` | Fixed: provider exception text replaced by `error_kind()`; the Silver `llm_error` column stores the label too |
| 3 | `py/unused-local-variable` | `storage/delta_store.py` | Fixed: the unused `writer` re-assignment is gone; the append path calls `insertInto` directly and documents that it ignores the write mode |
| 4, 5 | `py/unused-global-variable` | `storage/factory.py`, `agents/patient_agent.py` | Fixed: the storage factory logs the selected backend; the unused module logger in the patient agent was removed |
| 6–13 | `py/comparison-of-identical-expressions` | `reporting/report.py`, `ui/dashboard.py`, `ui/data.py`, `scripts/calibrate_protocol.py` | Fixed: NaN guards use `math.isnan()` instead of the `x != x` idiom |
| 14 | `py/ineffectual-statement` | `ml/physiology.py` | Fixed: the `PhysiologyModel` protocol method raises `NotImplementedError` instead of a bare ellipsis, so a subclass that forgets to implement it fails loudly |
| 15, 16 | `py/unnecessary-delete` | `scripts/render_architecture.py`, `tests/test_pipeline.py`, `tests/test_credentials.py` | Fixed: leftover `del` statements and an unused parameter removed |
| 17, 18 | `py/pythagorean` | `stats/estimators.py` | Fixed: Newcombe intervals use `math.hypot(a, b)` |
| 19 | `py/catch-base-exception` | `async_utils.py` | Fixed: `run_sync` catches `Exception` (re-raised in the caller's thread) and lets `KeyboardInterrupt`/`SystemExit` propagate |
| 20, 21 | `py/empty-except` | `llm/prompts.py` | Fixed: the JSON repair strategies record why each attempt failed and report the original decode error when nothing parses |
| 1 | `py/clear-text-storage-sensitive-data` | `ui/dashboard.py` | **Dismissed — false positive**, rationale below |

The fix commits are visible in history (`fix(security): resolve the CodeQL findings`,
`fix(security): log a fixed error vocabulary instead of provider text`,
`fix(security): keep patient identifiers out of log lines`,
`docs(security): record every CodeQL finding and its resolution`).

### The dismissed alert and why the dismissal is defensible

The alert points at `target.write_text(build_dashboard(data), …)` — the line that writes the
run readout. The documented rationale:

| Argument | Evidence |
| --- | --- |
| The artefact contains synthetic simulation output only | No credential, key, token or real patient record is in it; the synthetic-only scope is stated in `README.md` and `docs/ETHICS_AND_LIMITATIONS.md`; `insilico-trial env-check` never reads a credential value |
| The taint source is CodeQL's identifier heuristic, not a secret | The payload carries cohort records (`patient_id`, dose/exposure rows, persona narration) and LLM **token counters** (`prompt_tokens`, `completion_tokens`); names containing *patient* and *token* match the query's private-data patterns |
| The two genuine findings in the same query family were fixed in code | Provider SDK text no longer reaches logs, and log lines carry a digest instead of an identifier; the dashboard payload was additionally reduced to what the UI renders |
| Removing patient-level detail would delete the feature | Per-patient review of dose, exposure, adverse events and narration *is* the Patients screen; deployments that share a dashboard outside the trial team should treat the file as confidential study material and rely on the run manifest for provenance |

The file ends with an explicit revisit condition: if a future release adds support for **real**
patient data, the decision must be re-taken, because the export would then need
pseudonymisation or access control before it leaves the workspace. That condition is mirrored
in section 9 of [Ethics-and-Limitations](Ethics-and-Limitations).

---

## 4. Hardening pattern 1: never log provider exception text

Provider SDKs are not careful about what they echo back — a throttling or authorisation error
can contain the request payload, the prompt or the API key. `logging_utils.error_kind(exc)`
therefore maps an exception to a **constant** from a closed vocabulary
(`timeout`, `connection`, `permission`, `not-found`, `io-error`, `missing-field`,
`invalid-value`, `invalid-type`, `arithmetic-error`, `unexpected-error`) instead of formatting
the exception. The label is what reaches a log line, the Silver `llm_error` column and any
traceback pasted into an issue.

`debug_error_text(exc)` still returns the full `Type: message` text, but its docstring
sanctions it **only** inside an exception (`raise … from`) — exception objects are not
persisted. It must never be passed to a logger or written to a store.

```python
# Wrong: the message is outside our control and may contain the key or the prompt.
logger.warning(f"persona narration failed for {patient_id}: {exc}")

# Right: a fixed label in the log, the identifier reduced to a digest.
logger.warning(
    f"persona narration failed ({error_kind(exc)}) for {anonymised_ref(patient_id)}",
    extra=log_extra(run_id=run_id, epoch=epoch),
)
```

## 5. Hardening pattern 2: never log identifiers

`logging_utils.anonymised_ref(identifier, length=8)` returns a stable SHA-256 digest
truncated to 8 characters. A failing agent stays traceable and correlatable with the run
manifest, but no patient-level value is written into the log stream, a Delta table or an
issue. Both patterns are enforced by tests in `tests/test_credentials.py`:

| Test | What it pins |
| --- | --- |
| `test_error_kind_never_returns_provider_text` | The classifier returns a constant, never interpolation of the exception |
| `test_anonymised_ref_keeps_identifiers_out_of_logs` | Stable digest, no identifier |
| `test_patient_agent_does_not_log_provider_text` | The persona agent logs a label and stores it in `llm_error` |

---

## 6. Data minimisation in the dashboard payload

`ui/data.py` is written on the principle that the dashboard is a **demo artefact, not an
archive**: if a field is not rendered, it is not embedded.

| Control | Value | Effect |
| --- | --- | --- |
| `DASHBOARD_ENVIRONMENT_FIELDS` | `python_version`, `platform`, `cpu_count`, `memory_gb`, `pyspark_available`, `java_available`, `databricks`, `databricks_community`, `recommended_backend` | Only the environment fields the Reproducibility panel displays are carried, instead of the whole `EnvironmentReport` |
| `MAX_PATIENTS_IN_DETAIL` | 150 | The Patients screen embeds a bounded number of individual twins |
| `MAX_PATIENT_ROWS` | 2,000,000 | Larger Silver tables are sampled before they can be inlined |
| Self-containment | No `http://`, no `https://`, no CDN, no external stylesheet or script | No outbound reference to leak a payload to a third party; the file works offline |
| Script-tag escaping | `test_dashboard_embeds_patient_data_safely` asserts the embedded JSON contains no raw `</` sequence | LLM- and model-generated text cannot break out of the `<script>` block |
| Provenance on the artefact | The dashboard states the synthetic-data disclaimer, the protocol digest, the master seed and the exact replay command | A shared file carries its own context |

---

## 7. Container hardening

The image is built by a multi-stage `Dockerfile` and is unprivileged by default. CI enforces
the important properties rather than trusting the Dockerfile.

| Control | Implementation | Verified by |
| --- | --- | --- |
| Non-root runtime | `USER insilico`, `APP_UID=10001`, `APP_GID=10001`, login shell `/usr/sbin/nologin` | CI step *The image must not run as root* asserts `id -u` is exactly `10001` |
| Read-only root filesystem support | Only `/data` and `/tmp` need to be writable: `docker run --rm --read-only --tmpfs /tmp -v insilico-artifacts:/data …` | Documented in `docs/DOCKER.md` §7; `/data` is a `VOLUME` |
| No compiler or build tooling in the runtime layer | Wheels built in the `builder` stage; only `/opt/venv` and `conf/` are copied forward | Multi-stage split; `pip` cache disabled (`PIP_NO_CACHE_DIR=1`) |
| No secrets in layers | `.dockerignore` excludes `.env`, `.env.*` (except `.env.example`), `*.tfvars`, `*.tfstate*`, `.terraform/`, `crash.log`, `.git/`, `artifacts/` | Static exclusion list; the build never reads a credential |
| No credentials needed at runtime | `INSILICO_LLM__PROVIDER=offline` in the image environment | The image runs a full trial with no network and no keys |
| Pinned base image | `python:${PYTHON_VERSION}-slim-bookworm` (default 3.12) | Declared in the Dockerfile. Note: `.github/dependabot.yml` configures three ecosystems (pip, github-actions, terraform) — there is no `docker` entry, so base-image bumps are a manual review item |
| Health without shell tools | `HEALTHCHECK` calls `urllib.request.urlopen('http://127.0.0.1:8765/api/config')` | No `curl`/`wget` dependency in the slim image |
| Packaging regressions visible | CI asserts the Jinja templates resolve inside the wheel | Guards a real regression the container build exposed |

Related deployment guidance lives in [Docker-and-Compose](Docker-and-Compose) and
[Deployment-Databricks-AWS](Deployment-Databricks-AWS).

---

## 8. Credential handling

`src/insilico_trial_mas/credentials.py` answers exactly one question for the rest of the code:
*is a credential chain configured for this provider?* It reports **booleans only**.

| Property | Implementation |
| --- | --- |
| Presence-only detection | `detect_credentials()` returns `dict[str, bool]` for `aws-bedrock`, `openai`, `databricks`, `mlflow`, `bedrock_region`; nothing reads, logs or returns a value |
| No home-grown loader | Each SDK resolves its own chain: `AWS_ACCESS_KEY_ID`+`AWS_SECRET_ACCESS_KEY`, `AWS_PROFILE`, `AWS_ROLE_ARN`, `AWS_WEB_IDENTITY_TOKEN_FILE`, the instance/container role; `OPENAI_API_KEY`; `DATABRICKS_HOST` + `DATABRICKS_TOKEN`/OAuth; `MLFLOW_TRACKING_URI` |
| Actionable failure | `provider_has_credentials()` and `missing_credentials_hint()` name the accepted variables **and** the credential-free way out (`llm.provider=offline`) |
| Presence never becomes prose | `insilico-trial env-check` prints `aws-bedrock=no, databricks=yes, …`; `tests/test_credentials.py::test_env_check_reports_credentials_without_values` asserts no value leaks |
| `.env.example` stays in sync | `test_credential_sources_are_documented_in_the_template` fails if discovery reads a variable the template does not mention |
| Cloud-native identity preferred | On Databricks the cluster instance profile / IAM role and the Unity Catalog storage credential grant S3 and Bedrock access without any long-lived key |
| Secret scope when keys are unavoidable | Terraform provisions `databricks_secret_scope.llm` (`insilico-llm`) backed by **AWS Secrets Manager**, so nothing sensitive lands in Terraform state (`terraform/service_principals.tf`) |
| Unity Catalog privilege separation | Each agent role has its own service principal: protocol agent → bronze, patient agent → silver, biostatistician agent → gold, plus a read-only `simulation_readers` group (`terraform/unity_catalog.tf`, `terraform/service_principals.tf`). A leaked LLM key cannot read the clinical tables; Unity Catalog lineage and the audit log attribute every write to the agent that made it |
| Least-privilege service principals | `allow_cluster_create = false`, `allow_instance_pool_create = false` — agent identities cannot start compute |
| Operator guidance | `TERRAFORM`/`CONFIGURATION` guidance and the hardening checklist in `SECURITY.md`; see [Configuration and Credentials](Configuration-and-Credentials) |

Credential changes never move a number: the PK/PD and ML layers are seeded and local, and the
prompt hash, cache-hit flag and provider name are recorded per observation. Reproducibility is
covered in [Reproducibility](Reproducibility).

---

## 9. Blast-radius controls in the LLM and Studio layers

| Surface | Control | Where |
| --- | --- | --- |
| Persona narration | The LLM cannot change mechanistic output; it may escalate the CTCAE grade of an existing term (`source = "hybrid"`) or add terms (`source = "llm"`, `soc = "Reported by patient (LLM)`) that stay separable in Silver | `agents/patient_agent.py`, `llm/prompts.py` |
| Medical advice | `FORBIDDEN_MEDICAL_ADVICE` markers reject a response wholesale (`parse_error = "response contained medical advice and was rejected by the safety filter"`, zero symptoms) | `llm/prompts.py`, `tests/test_llm.py::test_parse_rejects_medical_advice` |
| Cost ceiling | `MAX_LLM_CALLS_PER_PATIENT = 6`; epoch 0 is never narrated | `agents/patient_agent.py` |
| Untrusted parsing | Protocol, config and priors YAML via `yaml.safe_load`; persona responses repaired and parsed with `ast.literal_eval`, never `eval` | `pipeline.py`, `llm/prompts.py` |
| Studio binding | Defaults to `127.0.0.1` (`ui/studio.py::DEFAULT_HOST`); `--host` is an explicit deployment decision | `ui/studio.py`, `SECURITY.md` |
| Studio request routing | Protocol allow-list (`resolve_protocol`), path-traversal rejection, artifact-type restrictions, input clamping and 404/405 handling | `tests/test_ui_studio.py::test_artifacts_serves_whitelisted_files_and_blocks_traversal`, `::test_unknown_route_returns_404_and_wrong_method_returns_405` |

---

## 10. Dependency and CI hygiene

| Control | Configuration |
| --- | --- |
| Dependabot, three ecosystems | `pip` (weekly, Monday 06:00 UTC, limit 5), `github-actions` (limit 5), `terraform` (limit 3) |
| Grouping | One reviewable PR per ecosystem for **minor and patch** bumps; **majors stay outside the group** so they can be scheduled against a full CI run (`make check`, `make test-spark`) |
| Rebase strategy | `rebase-strategy: auto`, because branch protection requires PRs to be up to date with `main`; without grouping and auto-rebase the queue never drained |
| Commit prefixes | `chore(deps):` for pip/Terraform, `ci(deps):` for Actions |
| Pinned ranges | Direct dependencies carry lower and upper bounds in `pyproject.toml` (for example `pyspark>=3.5,<4.0`, `delta-spark>=3.1,<5.0`); optional stacks are extras (`spark`, `llm`, `tracking`, `ml`) imported lazily |
| Secret scanning | Secret scanning and push protection enabled at repository level (`docs/REPOSITORY_SETTINGS.md` §5) |
| Actions permissions | Default workflow token is read-only; only the CodeQL job requests `security-events: write`. GitHub-authored/verified actions only; first-time fork PR workflows require approval; Actions cannot create or approve pull requests |
| Dependency policy for contributors | No new runtime dependency without justification, licence and Databricks availability — see [Contributing-and-Development](Contributing-and-Development) |

---

## 11. Reporting a vulnerability

Do **not** open a public issue, discussion or pull request for a security problem. Use
GitHub's private vulnerability reporting:

1. Open <https://github.com/SergeyGer/InSilicoTrial_MAS/security/advisories/new> (or the
   repository's **Security** tab → **Report a vulnerability**).
2. Describe the problem in English: affected version, affected module or path, impact, and a
   minimal reproduction (command, config, seed).
3. If the finding involves credentials, rotate them first and redact them — never paste a
   live token, key or connection string.

Include, where possible: the package version, Python version, engine and storage backend; the
reproduction command (`insilico-trial demo --patients 200 --epochs 3` runs offline and needs
no credentials); the `insilico-trial env-check` output; and what an attacker gains.

| Stage | Target |
| --- | --- |
| Acknowledgement | Within 3 business days |
| Initial assessment (severity, affected versions, whether a fix is warranted) | Within 10 business days |
| Fix or mitigation plan | As soon as the assessment completes; a patched release for confirmed high-severity findings |

Supported version: the latest `1.x` (`1.0.0` on `main`); pre-1.0 artefacts, development
branches, forks and unmerged PRs are not supported. This is a community project maintained by
a single maintainer — the targets are best effort, there is no bug bounty, and credit is
offered unless you prefer to stay anonymous. Disclose privately first; if a fix cannot be
produced within 90 days of the assessment, the maintainer will agree a disclosure date with
you. Good-faith research against your own deployment and synthetic data is covered by the
safe-harbour clause in `SECURITY.md`.

### In scope (selected)

* Credential or token leakage into logs, run manifests, trace files, the LLM response cache,
  error messages or the report, and unsafe defaults in the LLM layer.
* Path traversal or allow-list bypass in the Studio server; unsafe deserialisation over
  protocol/config/prior YAML, Parquet/JSON artefacts or the process-pool boundary.
* Injection through protocol YAML or LLM output into the Jinja2 templates, the inline
  dashboard JSON, the SVG charts or the Studio's HTML responses.
* IaC misconfiguration in `terraform/` that could over-expose patient-adjacent data
  (bucket policies, encryption, external locations, grants).
* A vulnerable pin or a CI configuration that would expose secrets to a fork's pull request.

### Out of scope (selected)

The illustrative priors being "clinically wrong" (a documented scientific limitation, not a
vulnerability), simulation results that do not match a real trial, deliberate resource
exhaustion on your own credentials, the Studio having no authentication while it stays on
loopback, third-party provider/package vulnerabilities, and anything requiring a compromised
host or write access to the repository.

---

## 12. Operator hardening checklist

The defaults are safe for a laptop; a shared deployment needs more.

* Keep the offline LLM provider (or a provider you control) and never commit `.env` or
  `terraform.tfvars`.
* Keep the Studio on loopback; put the Databricks job and Unity Catalog permissions in front
  of shared access instead of exposing `--host`.
* Keep `tracking.strict` and storage paths inside a directory whose contents you are willing
  to treat as sensitive-looking — traces and caches contain generated clinical narratives.
* Review `terraform plan` output for grants, bucket policies and public-access blocks before
  every apply, and enable the lifecycle/retention settings you intend to rely on.

---

## 13. Related pages

| Page | Why read it |
| --- | --- |
| [Ethics-and-Limitations](Ethics-and-Limitations) | The synthetic-data boundary the security posture rests on, and the condition under which the dismissed alert must be revisited |
| [Configuration-and-Credentials](Configuration-and-Credentials) | Profile precedence, provider chains and secret scopes in practice |
| [Docker-and-Compose](Docker-and-Compose) | Image targets, volumes, ownership and the read-only-rootfs run form |
| [Testing-and-Verification](Testing-and-Verification) | The credential, packaging and UI tests that pin these controls in CI |
| [Deployment-Databricks-AWS](Deployment-Databricks-AWS) | Terraform-provisioned grants, storage credentials and Unity Catalog identities |
