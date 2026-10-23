# Docker and Compose

> **Audience** · developers, operators
> **Answers** · build the four image targets, run the stack, ports and volumes
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

The container wraps the whole platform — CLI, report templates, example profiles
and the engine hooks — into one image that needs no Python, no JVM and no
credentials on the host. It is the fastest way to try the platform, and it is what
CI builds on every pull request, so the image cannot silently rot.

```bash
git clone https://github.com/SergeyGer/InSilicoTrial_MAS.git
cd InSilicoTrial_MAS

docker compose up -d studio     # Studio UI on http://localhost:8765
docker compose run --rm demo    # one trial, results in the `artifacts` volume
docker compose cp studio:/data/artifacts ./artifacts
```

Source of record:
[Dockerfile](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/Dockerfile),
[docker-compose.yml](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/docker-compose.yml),
[docs/DOCKER.md](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/docs/DOCKER.md),
[.hadolint.yaml](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/.hadolint.yaml),
[Makefile](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/Makefile).

---

## 1. The four build targets

| Target | Size | Contents | Use it for |
| --- | --- | --- | --- |
| `runtime` (default) | 647 MB | Python 3.12 slim, the package in its own virtual environment, `conf/` profiles, unprivileged user | CLI runs, the Studio UI, CI smoke tests |
| `spark` | 1.63 GB | `runtime` + headless OpenJDK 17 + PySpark/Delta extras | Reproducing the Databricks engine locally |
| `dev` | 904 MB | `runtime` + dev tooling, the test suite and the linters, sources in `/app` | Interactive shell, running tests against mounted sources |
| `test` | 904 MB | `dev` + pytest/ruff/mypy executed **during the build** | A build-time quality gate |

```bash
docker build -t insilico-trial-mas .                        # runtime (default)
docker build --target spark -t insilico-trial-mas:spark .
docker build --target dev   -t insilico-trial-mas:dev   .
docker build --target test  .                               # fails if a gate fails
```

```mermaid
flowchart LR
    B["builder: python:3.12-slim-bookworm -> /opt/venv"] --> R["runtime 647 MB<br/>uid 10001, ENTRYPOINT insilico-trial"]
    R --> S["spark 1.63 GB: OpenJDK 17 + PySpark/Delta"]
    R --> D["dev 904 MB: pytest, ruff, mypy, sources"]
    D --> T["test 904 MB: runs the suite during the build"]
```

Design consequences worth knowing:

| Decision | Why it matters |
| --- | --- |
| The virtual environment is built in a separate `builder` stage | No compiler, no build headers and no pip cache reach the runtime image; the dependency layer is cached until `pyproject.toml` changes |
| The report templates and priors ship inside the wheel via `package-data` | The image behaves exactly like a `pip install`; a missing `templates/*.j2` was a real regression, guarded by `tests/test_packaging.py` |
| `conf/` is copied to `/app/conf` and the CLI resolves assets against candidate roots | `insilico-trial demo` works from any working directory — inside the image that is `/data`, not the checkout root |
| `dev` re-declares `ARG APP_UID`/`APP_GID` | `ARG` is stage-scoped; without the redeclaration `chown -R "${APP_UID}:${APP_GID}"` expands to `chown -R ":"`, succeeds silently and leaves pytest unable to read the sources |
| The `test` target runs `pytest -q -m "not spark"`, then `ruff check src tests scripts`, then `mypy` | A failing gate fails `docker build`; Spark tests are excluded because this image has no JVM |

Build arguments:

| Argument | Default | Effect |
| --- | --- | --- |
| `PYTHON_VERSION` | `3.12` | Base interpreter of both stages; the supported range is 3.10–3.12 |
| `EXTRAS` | empty | Comma-separated optional dependency groups installed instead of the bare package (section 6) |
| `APP_UID`, `APP_GID` | `10001` | Identity of the unprivileged user |
| `VERSION` | `1.0.0` | Written into the `org.opencontainers.image.version` label |

---

## 2. The runtime image, precisely

| Fact | Detail |
| --- | --- |
| User | `insilico`, uid/gid 10001, shell `/usr/sbin/nologin`; the image never runs as root |
| Entry point and working directory | `ENTRYPOINT ["insilico-trial"]`, `CMD ["--help"]`, `WORKDIR /data` declared as `VOLUME ["/data"]`, so `docker run … demo --patients 200` needs no module path |
| Output | `INSILICO_OUTPUT_DIR=/data/artifacts` |
| Defaults baked in | `INSILICO_LLM__PROVIDER=offline`, `INSILICO_STORAGE__BACKEND=local`, `INSILICO_LOG_LEVEL=INFO` |
| Layers | `PYTHONUNBUFFERED=1`, `PYTHONDONTWRITEBYTECODE=1`, no pip cache in the final image; OpenContainers labels carry title, source, documentation URL, licence and version |
| Port | `EXPOSE 8765` (the Compose Studio service publishes `${INSILICO_STUDIO_PORT:-8765}`) |
| Ownership fix | `chmod -R a+rX /app` runs before `chown -R 10001:10001`, because files copied from a host with a restrictive umask arrive as mode 600 and would stay unreadable to the unprivileged user |

### Healthcheck

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8765/api/config', timeout=4).status == 200 else 1)"
```

`GET /api/config` is served by the Studio's standard-library HTTP server, which is
why `docker compose ps` reports the Studio as *healthy* rather than merely *up*.
Two caveats follow from the placement of the directive:

* the healthcheck lives in the `runtime` stage, so **every** service inherits it —
  including the one-shot `demo` and `spark` services, which never bind a port and
  therefore always look unhealthy; their exit code is the meaningful signal;
* the probe targets loopback inside the container, so it works even when the
  service is published on a different host port or not published at all.

---

## 3. The Compose stack

`docker-compose.yml` defines five services, a named volume and two YAML anchors
(`x-image`, `x-runtime`) so that the build context, target, version argument and
mounts are declared once.

| Service | Target | Profiles | Command | Lifecycle |
| --- | --- | --- | --- | --- |
| `studio` | `runtime` | default | `studio --host 0.0.0.0 --port 8765 --no-browser --config /app/conf/simulation_local.yaml` | `restart: unless-stopped`, published on `${INSILICO_STUDIO_PORT:-8765}` |
| `demo` | `runtime` | default | `demo --patients ${INSILICO_DEMO_PATIENTS:-400} --epochs ${INSILICO_DEMO_EPOCHS:-6} --output-dir /data/artifacts/demo` | One-shot, `restart: "no"` |
| `spark` | `spark` | `spark` | `simulate --config /app/conf/simulation_local.yaml --patients ${INSILICO_DEMO_PATIENTS:-2000} --engine spark --output-dir /data/artifacts/spark` | One-shot |
| `dev` | `dev` | `tools` | `bash` in `/app` with `./src`, `./tests` and `./conf` mounted | Interactive |
| `test` | `test` | `ci` | none — the image runs the suite while it is built | Build only |

The project name is `insilico-trial-mas`, so the named volume is
`insilico-trial-mas_artifacts`. The `demo` service exits when the report is written,
so plain `docker compose up` starts the Studio **and** finishes one trial.

| Command | Effect |
| --- | --- |
| `docker compose up -d studio` | Studio in the background |
| `docker compose up` | Studio plus one demo trial, logs attached |
| `docker compose run --rm demo` | A single trial, container removed afterwards |
| `docker compose --profile spark run --rm spark` | Spark engine, 2,000 patients on `local[*]`, 8 shuffle partitions, `single_node: false` |
| `docker compose --profile tools run --rm dev` | Shell with the dev extras, sources mounted read-write from the checkout |
| `docker compose --profile ci build test` | Runs pytest + ruff + mypy inside the build |
| `docker compose down -v` | Stops the stack and deletes the results volume (`logs -f studio` and `ps` cover logs and health) |

`SPARK_MASTER`, `INSILICO_ENGINE__SPARK_SHUFFLE_PARTITIONS` and
`INSILICO_ENGINE__SINGLE_NODE` are read from the host with documented defaults.

---

## 4. Volumes, artefacts and file ownership

All writable state is on `/data`. The image writes to `/data/artifacts`
(`INSILICO_OUTPUT_DIR`) and the lake lives under `storage.local_root` — for the
local profile, `artifacts/local/lake` relative to `/data`.

| Approach | Command | Notes |
| --- | --- | --- |
| Named volume (default) | `docker compose up -d studio` | Docker creates it with the right ownership; no permission friction |
| Copy results to the host | `docker compose cp studio:/data/artifacts ./artifacts` | Works while the container runs |
| Bind mount | add `--user "$(id -u):$(id -g)"` and `-v "$PWD/artifacts:/data/artifacts"` | Match the ids, or the unprivileged container user cannot write into a host directory it does not own |

Why uid 10001 needs the `--user` flag: Docker copies numeric ids, not names, and a
host directory created by your account is usually uid 1000 — so the container's
`insilico` user cannot write into it. Matching the ids removes the mismatch without
weakening the image:

```bash
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD/artifacts/docker:/data/artifacts" \
  insilico-trial-mas demo --patients 400 --epochs 6
```

---

## 5. Credentials: injected only when present

Provider credentials are never baked into the image: `.dockerignore` excludes
`.env`, `.env.*`, `*.tfvars`, `*.tfstate` and `.terraform/`. Compose injects a
`.env` file only when one exists:

```yaml
env_file:
  - path: .env
    required: false
```

That single `required: false` is what keeps the stack usable in CI and on a fresh
clone, where no `.env` exists and the default offline provider runs everything.

Configuration follows the native rules — YAML profiles plus `INSILICO_*`
overrides — and the image already points `--config` at `/app/conf`:

```bash
docker run --rm -e INSILICO_N_PATIENTS=10000 -e INSILICO_ENGINE__BACKEND=local \
  -e INSILICO_LLM_MODE=all -v insilico-artifacts:/data/artifacts \
  insilico-trial-mas simulate --config /app/conf/simulation_local.yaml
```

To use a real provider, build the variant that contains the SDK and then pass the
standard chain at run time. `--build-arg` is a *build* flag, so the two steps are
separate:

```bash
docker build --build-arg EXTRAS=llm -t insilico-trial-mas:bedrock .

docker run --rm -e INSILICO_LLM__PROVIDER=bedrock \
  -e INSILICO_LLM__MODEL=us.anthropic.claude-3-5-sonnet-20241022-v2:0 \
  -e AWS_REGION=us-east-1 -e AWS_PROFILE=default \
  -v "$HOME/.aws:/home/insilico/.aws:ro" -v insilico-artifacts:/data/artifacts \
  insilico-trial-mas:bedrock demo --patients 200
```

`insilico-trial env-check` inside the container prints which credential chains it
can see — presence only, never a value. Precedence, per-provider chains and
secret-scope patterns: [Configuration and Credentials](Configuration-and-Credentials).

---

## 6. Build variants with `--build-arg EXTRAS=`

The extras map one-to-one onto the optional dependency groups in `pyproject.toml`:

| Value | Adds | When |
| --- | --- | --- |
| *(empty, default)* | numpy, pandas, pyarrow, pydantic, PyYAML, Jinja2 | Offline runs, the Studio, CI smoke tests |
| `llm` | `langchain-core`, `langchain-aws`, `boto3` | Bedrock or OpenAI personas |
| `ml` | `scikit-learn`, `xgboost` | Gradient-boosting head instead of the ridge residual |
| `spark` | `pyspark`, `delta-spark` | Already in the `spark` target |
| `tracking` | `mlflow-skinny` | MLflow tracking and the model registry |
| `dev` | pytest, pytest-cov, pytest-asyncio, ruff, mypy | Already in the `dev` target |
| `all` | spark + llm + tracking + scikit-learn | Everything except the dev tooling (and except `xgboost`, which only the `ml` group pulls in) |

```bash
docker build --build-arg EXTRAS=llm      -t insilico-trial-mas:bedrock .   # + boto3
docker build --build-arg EXTRAS=llm,ml   -t insilico-trial-mas:full .      # + scikit-learn/xgboost
docker build --build-arg PYTHON_VERSION=3.12 -t insilico-trial-mas:py312 .
```

A smaller image is usually a matter of extras rather than base Python: `pyarrow`
(156 MB) and `pandas` (72 MB) dominate the size and are required for the Parquet
lake.

---

## 7. The Spark image

The `spark` target is the same agent code with a JVM and the Spark extras —
exactly what the Databricks engine needs locally.

```bash
docker compose --profile spark run --rm spark        # 2,000 patients, local[*]

docker build --target spark -t insilico-trial-mas:spark .
docker run --rm -v insilico-artifacts:/data/artifacts insilico-trial-mas:spark \
  simulate --config /app/conf/simulation_local.yaml --patients 2000 --engine spark
```

| Detail | Value |
| --- | --- |
| JVM | `openjdk-17-jre-headless`, resolved through `/usr/lib/jvm/default-java` so the Debian path difference between amd64 and arm64 does not matter |
| Environment | `JAVA_HOME=/usr/lib/jvm/default-java`, `INSILICO_ENGINE__BACKEND=spark` |
| Master | `SPARK_MASTER`, the standard Spark variable, `local[*]` in the Compose service |
| Sizing knobs | `INSILICO_ENGINE__SPARK_SHUFFLE_PARTITIONS`, `INSILICO_ENGINE__MAX_WORKERS`, `INSILICO_ENGINE__PARTITION_MODE` (`cohort` or `balanced`), `INSILICO_ENGINE__SINGLE_NODE` |
| Memory | The JVM inherits the container limit, so `docker run --memory 8g` behaves as expected |
| Model path | The cluster profile points `ml.model_path` at `/dbfs/...`; outside a workspace the head falls back to `<output_dir>/models` with a warning naming both paths, so a run is not lost because a model cache could not be written |

Engines are verified to produce bit-identical results (`make test-spark`), so a
container run can be compared against a laptop run directly. See
[Engines and Scaling](Engines-and-Scaling).

---

## 8. Publishing to GHCR on tags

`.github/workflows/release.yml` runs on `v*` tags (and on a manual dispatch with an
existing tag). The `images` job logs in to GitHub Container Registry with the
workflow token, builds from the same Dockerfile and pushes four tags:

| Tag | Built from | Pull |
| --- | --- | --- |
| `<version>`, `latest` | `--target runtime --build-arg VERSION=<version>` | `docker pull ghcr.io/sergeyger/insilico-trial-mas:1.0.0` |
| `<version>-spark`, `spark` | `--target spark --build-arg VERSION=<version>` | `docker pull ghcr.io/sergeyger/insilico-trial-mas:spark` |

Before the images are pushed, the `build` job builds the sdist and wheel, installs
the wheel into a clean virtual environment, runs `insilico-trial env-check --json`
and a 120-patient demo, and checks that the generated diagrams are current. After
the push, the published `:latest` image is smoke-tested with
`demo --patients 100 --epochs 3`.

For another architecture, build with buildx; the image is architecture-neutral
apart from the JVM, which `openjdk-17-jre-headless` provides for amd64 and arm64:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t insilico-trial-mas .
```

---

## 9. The eight `make docker-*` targets

| Target | Recipe | Purpose |
| --- | --- | --- |
| `make docker-build` | `docker build -t insilico-trial-mas:local .` | Runtime image |
| `make docker-spark` | `docker build --target spark -t insilico-trial-mas:spark .` | Spark image |
| `make docker-test` | `docker build --target test -t insilico-trial-mas:test .` | pytest + ruff + mypy inside the image |
| `make docker-demo` | `mkdir -p artifacts/docker` then `docker run --rm --user "$(id -u):$(id -g)" -v "$PWD/artifacts/docker:/data/artifacts" insilico-trial-mas:local demo --patients $(PATIENTS) --epochs $(EPOCHS) --output-dir /data/artifacts/demo` | One trial with the results visible on the host |
| `make docker-studio` | `docker compose up studio` | Studio in the foreground, Ctrl-C to stop |
| `make docker-shell` | `docker compose --profile tools run --rm dev` | Interactive shell with mounted sources |
| `make docker-down` | `docker compose down -v` | Stop the stack and remove volumes |
| `make docker-clean` | `docker image rm insilico-trial-mas:local :spark :test` | Remove the three local images |

`docker-demo` is the pattern that matters for bind mounts: the `--user` flag and
the mount are supplied together, so the container writes into a host directory that
your own account owns. Its `PATIENTS` and `EPOCHS` variables have no default in the
`Makefile`, so pass them explicitly:

```bash
make docker-demo PATIENTS=400 EPOCHS=6
```

---

## 10. hadolint policy

`.hadolint.yaml` is the lint policy of record for the Dockerfile. Two rules are
disabled deliberately; everything else is expected to stay clean.

| Rule | Disabled because |
| --- | --- |
| `DL3013` (pin versions in pip) | Dependencies are declared with ranges in `pyproject.toml` and updated by Dependabot (pip ecosystem, weekly). Pinning them again inside the Dockerfile would create a second, drifting source of truth and bypass dependency review on every pull request |
| `DL3008` (pin versions in apt-get install) | The JVM follows the Debian base image (`openjdk-17-jre-headless`); pinning a point release would break the build as soon as the base image is refreshed, and the base image digest is what actually pins the OS packages |

The enforced container gates are `docker build --target test .` and the CI `docker`
job (build the runtime target, run a trial in it, assert `id -u` prints `10001`,
check the packaged templates, curl the Compose Studio, build the `test` target). No
workflow invokes hadolint itself, so a change that trips an unignored rule is a
policy violation nothing catches automatically — worth knowing when reviewing a
Dockerfile patch ([Testing and Verification](Testing-and-Verification)).

---

## 11. Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `Permission denied` writing to a bind-mounted `./artifacts` | The container user (10001) does not own the host directory. Add `--user "$(id -u):$(id -g)"`, or use the named volume |
| `docker compose build` says *buildx isn't installed*, or a build times out behind a proxy | Compose falls back to the legacy builder, which is fine (install `docker-buildx-plugin` for cached builds); pass `--build-arg HTTP_PROXY=… --build-arg HTTPS_PROXY=…`, or add the proxy to `~/.docker/config.json` |
| Studio unreachable on `localhost:8765` | Confirm the port mapping with `docker compose ps`. The image default binds loopback inside the container; Compose passes `--host 0.0.0.0`, and `${INSILICO_STUDIO_PORT:-8765}` selects the host port |
| `docker run … --build-arg EXTRAS=llm` does nothing | `--build-arg` is a `docker build` flag. Build the variant first, then run the image you built |
| The `demo` or `spark` container reports *unhealthy* although the run succeeded | The healthcheck probes port 8765; those one-shot services never serve HTTP, so read the exit code and log instead of the health status |
| Spark run is very slow on Apple Silicon | The `spark` image runs amd64 under emulation unless you build for `linux/arm64`: `docker buildx build --platform linux/arm64` |
| `TemplateNotFound: report.md.j2` after hacking on the image | A wheel built before the templates were declared in `package-data`; rebuild (`tests/test_packaging.py` guards this) |

More runtime diagnostics — engine selection, worker Python mismatches, LLM
fallbacks — are on [Observability and Troubleshooting](Observability-and-Troubleshooting).

---

## 12. Security posture in one screen

Unprivileged by default (uid 10001, no login shell, no elevated capabilities); no
secret can reach a layer, because `.dockerignore` excludes `.env`, `*.tfvars`,
`*.tfstate` and `.terraform/` and the build never reads a credential; the root
filesystem can be mounted read-only with only `/data` and `/tmp` writable; the
offline provider needs no network, so the image works air-gapped. Threat model:
[Security](Security).
