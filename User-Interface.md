# User Interface

> **Audience** · analysts, reviewers
> **Answers** · the dashboard sections and the live Studio
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

The platform has two user-facing surfaces and no front-end build step:

* a **readout dashboard** — one self-contained HTML file per run, with inline SVG charts,
  no CDN and no external asset of any kind;
* a **live Studio** — a control panel served by Python's `http.server` on loopback, which
  launches the real pipeline and streams phase progress.

Both are dependency-free by construction. `ui/__init__.py` states the constraints that
produced them: no build step, no CDN, no extra dependency, because a readout has to
survive being attached to a ticket, opened from a Unity Catalog volume, mailed to a
medical monitor, rendered inside a Databricks notebook and printed to PDF.

Sources: `src/insilico_trial_mas/ui/` (`dashboard.py`, `studio.py`, `charts.py`,
`data.py`, `theme.py`), `docs/UI.md`, `tests/test_ui_dashboard.py`,
`tests/test_ui_studio.py`.

---

## 1. The readout dashboard

![Dashboard overview](images/dashboard-overview.png)

<sub>The opening screen of a generated readout: primary endpoint with its confidence
interval, responder rate, safety signals and the CONSORT-style disposition, captured
by `scripts/capture_media.py` from a 400-patient, 6-visit demo run.</sub>

### Generation

```bash
# Normally it is written automatically by every run (export_dashboard: true)
insilico-trial dashboard --run artifacts/<RUN-ID>            # -> <run>/report/dashboard.html
insilico-trial dashboard --run artifacts/                    # newest run inside a directory
insilico-trial dashboard --run <dir> --out board.html --open --json
```text

From Python:

```python
from insilico_trial_mas.ui.dashboard import write_dashboard
path = write_dashboard("artifacts/<RUN-ID>")       # -> report/dashboard.html
```

`write_dashboard(run_dir, output_path=None)` loads the run directory through
`ui/data.py::load_dashboard_data()`, renders it with `build_dashboard()` and writes the
file. `ui/data.py::resolve_run_dir()` accepts either a run directory or a parent
directory containing runs. The pipeline calls the same function at the end of every run
when `export_dashboard` is true (the default) and records the path back into
`run_manifest.json` under `dashboard`; a dashboard failure is logged as a warning and
never fails a run.

### Inputs

`load_dashboard_data()` reads, in order of availability, `run_manifest.json`,
`report/trial_report.json` and `silver_observations.parquet`, and degrades gracefully when
any of them is missing — a partial run still renders, with the missing panels replaced by
a note. A missing run directory raises `FileNotFoundError`.

The patient explorer embeds a sample rather than the whole cohort: at most
`MAX_PATIENTS_IN_DETAIL = 150` patient detail payloads and `MAX_PATIENT_ROWS = 2_000_000`
Silver rows are read, and at most `MAX_RENDERED_TIMELINES = 40` trajectories are
pre-rendered as SVG. Interactive filtering of a full cohort is explicitly a non-goal.

### The six screens

| Screen | Content |
| --- | --- |
| **Overview** | Ten KPI cards (Patients, Silver rows, Primary effect, Responder rate, Adverse events, Grade >= 3, Serious AEs, Safety alerts, Duration, Model); primary-endpoint bar chart with 95% confidence intervals; responder-rate bar chart; forest plot of every declared comparison against control with a no-effect reference line; CONSORT-style participant disposition (screened, screen failures with reasons, randomised and simulated, completed, discontinued); safety signals for DSMB review, or an explicit statement that nothing crossed the thresholds — including the reminder that absence of a signal in a synthetic cohort is not evidence of safety. |
| **Efficacy** | Per-arm summary table (arm, dose, n, dSBP, SD, dDBP, dHR, responders, ALT ratio, discontinued); dose-response bar chart with the fitted linear trend and R²; full comparison table (endpoint, arm, effect, 95% CI low/high, p, q, test, MCID met); mean trajectories with 95% confidence bands for systolic BP, diastolic BP and heart rate; exposure (PK) trajectory with mean steady-state concentration per arm; demographics and baseline table. |
| **Safety** | Adverse-event incidence heatmap (preferred term × arm, patient-level percentage); CTCAE grade distribution as stacked bars per arm; safety table (arm, term, SOC, patients, rate, control rate, risk difference, G3+, SAE, G5, p, q); the triggered stopping-rule table (rule, arm, epoch, metric, observed, threshold, action) with a count of triggered evaluations; threshold monitors per rule and arm, up to four rules, showing where the DSMB threshold was crossed. |
| **Patients** | Searchable list of individual agents, each row showing patient id, arm, worst CTCAE grade and responder flag, sorted by worst grade descending then by identifier. Selecting a patient renders a detail card: the pre-rendered individual trajectory (administered dose as bars, plasma concentration as a solid line, systolic BP as a dashed line, adverse-event markers per epoch), an epoch table (dose, concentration, SBP, DBP, HR, ALT, adverse events), and the persona's verbatim narration per epoch marked as LLM-generated. When `silver_observations.parquet` is absent the panel says so instead of rendering empty charts. |
| **Reproducibility** | Run provenance (run id, protocol digest, package version, git revision, master seed, engine, Spark version, storage backend, Silver location, physiology model version and backend, model digest, LLM policy, LLM calls and cache hits, duration, start/finish); execution environment (Python, platform, CPU cores, memory, PySpark, JVM, Databricks, Community Edition, recommended engine); data-quality audit (Silver rows, distinct patients, narrated rows and percentage, narration failures, model versions, physiology backends, count of columns with nulls); pre-run cost estimate (planned rows, planned LLM calls, Spark partitions, epochs); and the exact replay command with the note that draws derive from `sha256(seed, run, patient, epoch, purpose)` while `observation_ts` and `llm_latency_ms` are excluded by design. |
| **Lineage & traces** | The agent → table → report lineage flow (up to 24 edges) with node kinds, plus a summary line (nodes, edges, agents); trace KPIs (LLM calls, cache hit rate, prompt tokens, completion tokens, narration error rate); prompt-token and provider-latency histograms; a note that per-call spans are written to `tracking.trace_path` as JSONL and copied to `bronze.llm_raw_traces`; and the Mermaid source of the lineage graph for pasting into GitHub, a Databricks markdown cell or mermaid.live. |

Tabs are deep-linkable: the tab script writes `#efficacy`, `#safety` and so on into
`history.replaceState`, and reads the hash on load.

### Embedding

The file is static, self-contained and has no external references, so every one of these
works without a server:

| Destination | How |
| --- | --- |
| Databricks notebook cell | `displayHTML(Path("artifacts/<RUN-ID>/report/dashboard.html").read_text())` |
| E-mail or ticket attachment | Attach the single `.html` file; images, styles and scripts are inline |
| PDF for a dose-escalation meeting | The *Print / PDF* button calls `window.print()`; the print stylesheet expands every panel |
| Shared storage | Open it from a Unity Catalog volume or DBFS, or serve it as a static file behind a portal |
| CI artefact | `.github/workflows/ci.yml` uploads the dashboard produced by the end-to-end demo |
| Programmatic consumption | The underlying payload is also written as `report/trial_report.json` |

---

### Screens

| Screen | What a reviewer gets | Capture |
| --- | --- | --- |
| Overview | KPI strip, primary endpoint with 95 % CI, responder rate, forest plot, disposition, DSMB signals | `images/dashboard-overview.png` |
| Efficacy | Per-arm summaries, dose-response, comparison table, mean trajectories, exposure | `images/dashboard-efficacy.png` |
| Safety | AE heatmap by arm and term, CTCAE grade distribution, risk differences, stopping-rule monitors | `images/dashboard-safety.png` |
| Patients | Searchable digital twins with per-visit trajectories and verbatim persona reports | `images/dashboard-patients.png` |
| Reproducibility | Protocol and model digests, seed, environment, data-quality audit, replay command | `images/dashboard-reproducibility.png` |
| Lineage and traces | Agent to table to report graph, token and latency distributions, Mermaid source | `images/dashboard-lineage.png` |

![Efficacy](images/dashboard-efficacy.png)

<sub>The efficacy screen: arm summaries, the dose-response relationship and the
comparison table with effect sizes, intervals, p-values and Benjamini-Hochberg
q-values.</sub>

![Safety](images/dashboard-safety.png)

<sub>The safety screen: adverse events by arm and MedDRA-style term, CTCAE grade
distribution and the threshold monitors behind every Data Safety Monitoring Board
rule.</sub>

---

## 2. The live Studio

![Studio launcher](images/studio-launcher.png)

<sub>The Studio after a completed run: the form that launches the real pipeline, the
run list with its progress bar and the result summary. The recording below was made
from the live application.</sub>

![Studio walkthrough](images/demo-tour.gif)

<sub>Studio launch, phase progress and the generated readout, captured frame by frame
([`scripts/capture_media.py`](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/scripts/capture_media.py)).</sub>

```bash
insilico-trial studio --config conf/simulation_local.yaml --port 8765
insilico-trial studio --config conf/simulation_local.yaml --no-browser --port 8765
```

`run_studio(config_path, host="127.0.0.1", port=8765, open_browser=True)` loads the base
configuration, builds a `StudioState`, binds a `ThreadingHTTPServer` and serves until
interrupted, returning `0` on success and `1` when the configuration cannot be loaded.
`create_server(state, host, port)` binds without serving, which is what lets the tests use
an ephemeral port (`port=0`) and drive the server from their own thread.

The Studio drives the **real** pipeline — the same `TrialSimulationPipeline` the Databricks
job uses — not a mock. `StudioState.submit()` validates the request, derives a run id,
registers a `StudioRun` and starts a daemon thread that builds a configuration through
`load_config(config_path, overrides)` and calls `pipeline.run()`. Each run gets its own
configuration object, so a demo cannot corrupt the profile on disk. Runs live under
`<config.output_dir>/studio/<RUN-ID>/`.

### HTTP API

| Method | Route | Behaviour |
| --- | --- | --- |
| `GET` | `/` | The Studio page (self-contained HTML, no external assets) |
| `GET` | `/api/config` | Config path, protocol catalog with descriptors, form defaults, and the allowed `engines` and `llm_modes` |
| `GET` | `/api/runs` | Every run, newest first |
| `GET` | `/api/runs/{id}` | One run snapshot |
| `GET` | `/api/runs/{id}/dashboard` | The generated dashboard HTML; falls back to `report/trial_report.html`; `202` with a self-refreshing "not ready" page before a report exists |
| `GET` | `/api/runs/{id}/artifacts/{name}` | Report files; only `.md`, `.html` and `.json` are allowed |
| `POST` | `/api/runs` | Start a run: `201` with the run snapshot, or `400` with a user-facing message |

`HEAD` is treated as `GET`. `PUT`, `PATCH`, `DELETE` and `OPTIONS` return `405` with an
`Allow: GET, POST` header. Unknown routes return `404`; for `/api/*` routes the body is
JSON, otherwise it is plain text. Any unexpected handler exception is logged with a
traceback and returned as a `500` JSON error.

`GET /api/runs*` responses are produced by `StudioRun.to_dict()`, which snapshots a
run that the worker thread mutates in place, so a half-written run never reaches the JSON
encoder.

### Run lifecycle and the progress stream

```text
queued → configuring → protocol → cohort → screening → simulate → silver-write
       → analysis → report → gold → tracking → dashboard → done
                                                       ↘ error
```

The phase names after `configuring` are exactly the strings the pipeline passes to its
`progress(phase, fraction)` callback; `StudioState._execute()` sets `configuring` (0.01)
and `dashboard` (>= 0.98) itself. The page polls `/api/runs` every `POLL_MS = 1500`
milliseconds and renders status, phase, an accessible progress bar and elapsed time. On
completion the run shows headline metrics and embeds the finished dashboard in an
`iframe`; while a dashboard is missing the `202` page refreshes itself every 3 seconds.

`_run_pipeline()` calls `pipeline.run` with only the keywords that revision of the API
accepts: it inspects the signature, and if `progress` is unsupported and the callback was
never invoked it retries without the keyword. Anything else propagates, so a genuine
failure is never silently executed twice.

### Input guard rails

The limits protect the demo machine, not the science.

| Field | Validation |
| --- | --- |
| `engine` | Must be one of `auto`, `sequential`, `local`, `spark` |
| `llm_mode` | Must be one of `off`, `sample`, `triggered`, `all` |
| `storage_backend` | Optional; when present must be `local`, `delta` or `memory` |
| `protocol` | Resolved against an allow-list: the discovered `conf/*.yaml` protocols, or a file that parses as a trial protocol. Anything else is rejected. |
| `n_patients` | Integer, clamped to 10 … 20,000 |
| `n_cohorts` | Integer, clamped to 1 … min(256, `n_patients`) |
| `epochs` | Integer, clamped to 1 … 32 |
| `llm_sample_rate` | Number, clamped to 0.0 … 1.0 |
| `seed` | Integer |
| Request body | JSON object, at most `MAX_BODY_BYTES = 64 * 1024`; a missing, oversized, non-UTF-8 or non-object body is a `400` |

Studio runs also disable CDISC export and MLflow tracking unless the request explicitly
sets `tracking: true`, so a demo leaves small artefacts and does not touch shared
infrastructure.

### Security posture

The Studio is a developer and demo tool, not a multi-user service, and it is explicit
about that:

* it binds to `127.0.0.1` by default; `--host` is required to expose it further, which is
  a deliberate act;
* path traversal is rejected before routing, for both the plain (`../`) and the encoded
  (`..%2F`) form, and NUL bytes are rejected with a `400`;
* artefact downloads are restricted to a fixed extension allow-list, resolved inside the
  run's `report/` directory and checked to be a regular file whose parent is exactly that
  directory;
* there is no authentication and no CSRF token, which is consistent with a loopback-only
  tool. For shared access the supported path is the Databricks job plus Unity Catalog
  permissions, not an exposed Studio. See [Security](Security).

---

## 3. Design system

`ui/theme.py` defines the look once, as CSS custom properties, so light and dark mode are
a variable swap and inline SVG inherits the palette through `var(--c-*)` — no colour is
duplicated between Python and CSS.

| Token group | Intent | Examples (light) |
| --- | --- | --- |
| `--c-bg`, `--c-surface`, `--c-surface-2/3` | Neutral slate surfaces | `#f6f8fa`, `#ffffff`, `#f2f5f8`, `#e9eef3` |
| `--c-border`, `--c-border-strong` | Hairlines | `#d7dee6`, `#bcc7d3` |
| `--c-text`, `--c-text-muted`, `--c-text-faint` | Three-level text hierarchy | `#101c28`, `#5a6b7b`, `#8798a8` |
| `--c-accent`, `--c-accent-strong`, `--c-accent-soft` | One clinical blue, for structure and the primary series | `#0b6e99`, `#085a7d`, `#e3f0f7` |
| `--c-good`, `--c-warn`, `--c-critical` (+ `*-soft`) | Semantic risk colours, used only for risk | `#1c7c54`, `#a2701a`, `#a8321f` |
| `--c-series-1..6` | Categorical series for charts | `#0b6e99`, `#7a5ea8`, `#1c7c54`, `#a2701a`, `#a8321f`, `#5a6b7b` |
| `--c-grade-1..5` | CTCAE severity ramp, pale blue to red | `#bcd9e6`, `#7fb3cc`, `#d9a441`, `#c96a34`, `#a8321f` |
| `--c-grid`, `--c-shadow` | Chart gridlines and a restrained shadow | `#e5eaef`, low-opacity two-layer shadow |

`DARK_TOKENS` re-tunes the same roles for a dark background (`--c-bg: #0d141b`,
`--c-accent: #4aa8d0`, and so on). `stylesheet()` emits `:root` with the light tokens, a
`prefers-color-scheme: dark` block guarded by `:root:not([data-theme="light"])`, an
explicit `[data-theme="dark"]` block, and then `STRUCTURE_CSS`.

Typography and density conventions: a system font stack
(`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial`),
15 px at 1.55 line height, `font-variant-numeric: tabular-nums` on the body so metrics
align, uppercase micro-labels with letter-spacing (`.eyebrow`, `.kpi__label`) instead of
bold headings, a content width of 1240 px, hairline borders rather than heavy shadows, and
cards that avoid page breaks when printed.

Chart grammar (`ui/charts.py`) is a small set of primitives, each returning a `Chart`
dataclass (`svg`, `title`, `description`, `height`):

| Primitive | Draws |
| --- | --- |
| `bar_with_ci` | Category bars with confidence intervals or error bars, direct value labels |
| `forest_plot` | Effect estimates with confidence intervals against a mandatory no-effect reference line |
| `line_with_band` | Mean trajectories per series with an optional 95 % band polygon |
| `heatmap` | Term × arm matrix with per-cell tooltips and a value suffix |
| `stacked_bars` | Grade distribution per arm using the CTCAE ramp |
| `patient_timeline` | One patient: dose bars, concentration curve, systolic BP line, adverse-event markers |
| `histogram` | Distribution of a metric (prompt tokens, provider latency) |
| `threshold_monitor` | A metric per epoch against a DSMB threshold, marking crossings |
| `sparkline` | Compact inline trend for a KPI hint |
| `nice_ticks` | Human-friendly axis ticks (1/2/2.5/5/10 steps) |

Conventions carried by the primitives themselves: direct labels instead of a legend when
the series count allows it, semantic colours only for risk, `_empty_state` for a panel with
no data instead of an empty frame, and `n/a` for a non-finite value rather than a gap that
reads as zero.

### Print

```css
@media print {
  :root { color-scheme: light; }
  body { background: #fff; font-size: 11.5px; }
  .site-header, .tabs, .header-actions, .btn { display: none !important; }
  .panel { display: block !important; page-break-before: always; }
  .panel:first-of-type { page-break-before: avoid; }
  .card { box-shadow: none; break-inside: avoid; }
  .wrap { max-width: none; padding: 0; }
}
```

Every panel is expanded, navigation is hidden and each screen starts on a new page, so a
printed readout is a complete document rather than the currently selected tab.

---

## 4. Accessibility

| Measure | Where |
| --- | --- |
| Every chart is an `svg` with `role="img"`, a `<title>` and a `<desc>` (falling back to the title) | `charts._frame()` |
| Data marks carry native `<title>` tooltips (bars, forest-plot points, heatmap cells, stacked bars, timeline doses and events, histogram bins, threshold points) | `charts.py` |
| Tabs are a `role="tablist"` of `<button>` elements with `aria-selected` maintained by the script | `dashboard._tab_bar()`, `theme.theme_script()` |
| Patient rows are focusable (`role="button"`, `tabindex="0"`) and carry `aria-selected`; the list is filtered by a labelled search input (`type="search"`, `aria-label="Search patients"`) | `dashboard._patients_panel()` |
| Sortable table headers expose `data-sortable="true"`; numeric cells carry `data-value` so sorting is numeric rather than lexicographic | `dashboard._table()`, `theme.theme_script()` |
| The Studio renders `role="progressbar"` with `aria-valuemin`/`aria-valuemax`/`aria-valuenow`, `role="status" aria-live="polite"` for form messages, and an `aria-live="polite"` run list | `studio.py` |
| No information is conveyed by colour alone: values are printed in the cells, and severity is also carried by text such as `G3+` and `SAE` | dashboard panels |
| Charts carry units in labels and axis titles; the forest plot always draws the no-effect line | `charts.py` |
| Light and dark themes both target the same contrast roles; the theme toggle persists in `localStorage` under `insilico-theme` and honours `prefers-color-scheme` | `theme.theme_script()` |

---

## 5. Extending the interface

| Task | Where |
| --- | --- |
| Rebrand (palette, density) | Override the CSS variables in `ui/theme.py` |
| Add a KPI card or a table | `ui/dashboard.py`, in the relevant `_*_panel` function |
| Add a whole screen | Append to `TAB_LABELS` and add a `_panel` function |
| Add a chart type | Add a function to `ui/charts.py` returning `Chart(svg, title, description)` |
| Change what data reaches the UI | `ui/data.py` (`DashboardData`, one loader per artefact) |
| Embed in a customer portal | Serve `dashboard.html` as a static file; `report/trial_report.json` carries the same payload |
| Add a Studio field | `StudioState.normalize_params`, `default_params` and `_overrides`, then the form in `STUDIO_HTML` |

Non-goals, stated in `docs/UI.md`: interactive filtering of a full cohort (the dashboard
embeds a 150-patient sample plus cohort-wide aggregates), authentication (the Studio binds
to loopback and is a demo tool), and live collaboration.

---

## 6. Verification index

| Claim | Test |
| --- | --- |
| Chart primitives emit well-formed, accessible SVG and handle empty/NaN input | `tests/test_ui_dashboard.py::test_bar_with_ci_produces_valid_svg`, `::test_bar_with_ci_handles_empty_and_nan_inputs`, `::test_forest_plot_draws_points_and_confidence_intervals`, `::test_line_with_band_includes_polygon_and_polyline`, `::test_heatmap_and_stacked_bars_render_cells`, `::test_histogram_and_threshold_monitor`, `::test_patient_timeline_marks_doses_and_adverse_events`, `::test_sparkline_and_nice_ticks` |
| The payload loads from a run directory and degrades without optional files | `tests/test_ui_dashboard.py::test_load_dashboard_data_from_run_directory`, `::test_payload_degrades_gracefully_without_optional_files` |
| A missing run directory is reported | `tests/test_ui_dashboard.py::test_missing_run_directory_raises` |
| Every screen renders | `tests/test_ui_dashboard.py::test_dashboard_contains_every_screen` |
| The file is self-contained: no `http://` (other than the SVG namespace), no `https://`, no `cdn.`, inline `<style>`, at least three inline scripts | `tests/test_ui_dashboard.py::test_dashboard_is_self_contained` |
| The disclaimer, provenance and replay command are present; at least eight charts carry `role="img"` and a `<title>` | `tests/test_ui_dashboard.py::test_dashboard_states_the_disclaimer_and_provenance`, `::test_dashboard_has_charts_and_accessible_titles` |
| Embedded JSON cannot break out of its script tag (`</` is escaped as `<\/`) | `tests/test_ui_dashboard.py::test_dashboard_embeds_patient_data_safely` |
| The file is written where expected and exceeds 20 KB | `tests/test_ui_dashboard.py::test_write_dashboard_creates_the_file` |
| A parent directory resolves to the newest run | `tests/test_ui_dashboard.py::test_resolve_run_dir_accepts_a_parent_directory` |
| The Studio page, config endpoint and run list behave as documented | `tests/test_ui_studio.py::test_index_page_has_control_panel_and_disclaimer`, `::test_config_endpoint_documents_protocols_defaults_and_options`, `::test_runs_endpoint_is_newest_first` |
| Input validation rejects bad engines, LLM modes, protocols and malformed bodies | `tests/test_ui_studio.py::test_post_runs_rejects_unknown_engine`, `::test_post_runs_rejects_unknown_llm_mode`, `::test_post_runs_rejects_unknown_protocol`, `::test_post_runs_rejects_a_malformed_body` |
| Out-of-range inputs are clamped, not rejected | `tests/test_ui_studio.py::test_post_runs_clamps_out_of_range_inputs` |
| `202` before a report exists; fallback to the trial report; artefact allow-list and traversal rejection; `404`/`405` | `tests/test_ui_studio.py::test_dashboard_returns_202_while_a_run_has_no_report`, `::test_dashboard_falls_back_to_the_trial_report`, `::test_artifacts_serves_whitelisted_files_and_blocks_traversal`, `::test_unknown_run_is_a_json_404`, `::test_unknown_route_returns_404_and_wrong_method_returns_405` |
| A Studio run reaches `done` and serves its report | `tests/test_ui_studio.py::test_studio_run_reaches_done_and_serves_its_report` |
| Every run produces a dashboard | `tests/test_cli.py::test_dashboard_command_builds_a_self_contained_readout` |
| Both surfaces can be reviewed without running anything | `python scripts/render_ui_previews.py` → `docs/dashboard-preview.html`, `docs/studio-preview.html` |

Run the UI suite on its own with `make verify-ui`
(`pytest -q tests/test_ui_dashboard.py tests/test_ui_studio.py`).

---

## Related pages

[Architecture](Architecture) · [Getting-Started](Getting-Started) ·
[Statistics-and-Readouts](Statistics-and-Readouts) · [Data-Model](Data-Model) ·
[Reproducibility](Reproducibility) · [LLM-Integration](LLM-Integration) ·
[Observability-and-Troubleshooting](Observability-and-Troubleshooting) ·
[Deployment-Databricks-AWS](Deployment-Databricks-AWS) · [Docker-and-Compose](Docker-and-Compose) ·
[Security](Security) · [Ethics-and-Limitations](Ethics-and-Limitations) · [FAQ](FAQ)
