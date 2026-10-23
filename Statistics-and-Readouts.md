# Statistics and Readouts

> **Audience** · statisticians, medical writers
> **Answers** · endpoints, tests, intervals and the structure of a readout
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

This page documents the inference layer: how a simulated trial becomes endpoints, estimates,
confidence intervals, multiplicity-adjusted p-values, DSMB evaluations and submission-shaped
exports.

Code lives in three modules: `src/insilico_trial_mas/stats/estimators.py` (the numeric primitives),
`src/insilico_trial_mas/agents/biostatistician_agent.py` (the analysis pipeline) and
`src/insilico_trial_mas/reporting/` (report payload, templates, CDISC-inspired exports).

## Why the estimators are implemented in-house

`stats/estimators.py` carries the rationale in its module docstring: the local and CI profile of the
project must run on a bare NumPy install. The package's core dependencies are exactly
`numpy`, `pandas`, `pyarrow`, `pydantic`, `PyYAML` and `Jinja2` (`requirements.txt`, `pyproject.toml`)
— SciPy is not among them, and not among the extras. Three consequences follow:

| Consequence | Implementation detail |
| --- | --- |
| No hidden distribution dependency | Incomplete beta (continued fraction, Lentz's method), Student-t tail, normal CDF/SF and an inverse normal CDF (Acklam rational approximation) are implemented locally |
| Bit-reproducible everywhere | Every estimator is pure; the only stochastic one (`bootstrap_difference_ci`) takes an explicit `seed` and uses `numpy.random.default_rng` |
| Comparable across engines | The same functions run in the driver process, a worker process and a Spark executor; there is no "cluster has SciPy, laptop does not" fork |

The primitives are checked against closed forms and published reference values, not snapshots —
see `tests/test_stats.py` and the table below.

## Estimator inventory

| Function | What it computes | Tests |
| --- | --- | --- |
| `betainc(a, b, x)` | Regularised incomplete beta `I_x(a,b)` via `_betacf` | Known values, e.g. `I_0.5(2,3) = 0.6875`, `I_0.25(3,3) = 0.103515625` |
| `student_t_sf`, `student_t_two_sided_p` | Student-t upper tail and two-sided p | `p(t=1.0, df=4) = 0.37390`; `p(2.776445, 4) = 0.05` |
| `normal_cdf`, `normal_sf`, `two_sided_normal_p` | Normal tail probabilities via `math.erf`/`erfc` | `normal_cdf(1.96) ≈ 0.975` |
| `_z_for(confidence)` | Inverse standard normal CDF (Acklam) | `0.95 → 1.959964`, `0.99 → 2.575829` |
| `wilson_interval(s, n)` | Wilson score interval for a proportion | Extreme cases `0/10`, `10/10`, `0/0` |
| `newcombe_difference_interval(s1, n1, s2, n2)` | Newcombe hybrid-score interval for `p1 - p2` | Contains the difference; bounded in `[-1, 1]` |
| `mean_confidence_interval(values)` | Normal-approximation CI for a mean | Mean and bracket sanity |
| `welch_ttest(a, b)` | Unequal-variance t-test, Welch–Satterthwaite df | Reference samples; `n < 2` returns NaN |
| `two_proportion_ztest(s1, n1, s2, n2)` | Pooled two-proportion z-test | `z = 1.9803`, `p = 0.0477` for 20/100 vs 10/100 |
| `fisher_exact_two_sided(a, b, c, d)` | Exact test by summing tables no more likely than observed | Tea-tasting table `p = 0.4857`; `10/0` vs `0/10` `p = 1.07e-5` |
| `mann_whitney_u(a, b)` | Rank-sum test with tie-corrected normal approximation | Separated samples `p < 0.02`; identical samples `p > 0.9` |
| `benjamini_hochberg(p)` | BH adjusted q-values, returned in input order | Monotone in p; bounded in `[0, 1]` |
| `bootstrap_difference_ci(a, b, seed=…)` | Percentile bootstrap CI for a mean difference | Identical for the same seed; brackets the estimate |
| `cohens_d(a, b)` | Standardised effect size (pooled SD) | Sign and magnitude; `d(a, a) = 0` |

Two of these are library-complete but not currently wired into the default comparison path:
`mann_whitney_u` and `cohens_d` (and `mean_confidence_interval`, which the analysis reaches through
an internal normal-approximation helper instead). They are exported from
`insilico_trial_mas.stats` and tested, so a non-parametric sensitivity analysis is a call site away
rather than a new implementation.

One detail worth knowing before reading the code: `benjamini_hochberg(p_values, alpha=0.05)` accepts
an `alpha` argument that the body does not use — the function returns q-values only. Thresholding is
the caller's decision (the safety-alert rule, for example, uses `q < 0.10`).

## Building the analysis frames

`BiostatisticianAgent.analyze()` starts from the Silver frame (one row per patient-epoch) and builds
two analysis objects.

| Function | Output | Definition |
| --- | --- | --- |
| `observations_frame(observations)` | Silver frame | `[obs.as_row() for obs in observations]` in canonical column order |
| `extract_adverse_events(frame)` | Long AE table (12 columns) | Explodes `adverse_events_json`; malformed JSON and non-dict entries are skipped, not fatal; `ctcae_grade` coerced to int with fallback 1, `serious` to bool, `predicted_probability` to float |
| `end_of_treatment_frame(frame)` | One row per patient | Last epoch per patient, merged with the epoch-0 baseline vitals (`baseline_*_sim`) and augmented with `alt_ratio = alt_u_l / baseline_alt_sim` |

The end-of-treatment frame is the analysis unit for every between-arm comparison, so a patient who
discontinued contributes their last observed epoch — an intention-to-treat style readout, not a
per-protocol one. There is no imputation and no survival or repeated-measures model.

## Endpoints and direction handling

An endpoint is declared in the protocol (`EndpointSpec`):

| Field | Meaning |
| --- | --- |
| `name`, `column` | Label and the Silver column analysed |
| `kind` | `continuous`, `binary` or `count` |
| `direction` | `decrease`, `increase` or `two_sided` |
| `mcid` | Minimal clinically important difference (optional) |
| `is_primary` | Marks the primary endpoint; if none is marked, the first endpoint is promoted and `primary_endpoint` returns the first marked one |
| `response_threshold` | For binary endpoints: the value that defines a response |
| `epoch` | Restrict the endpoint to one epoch (default: the final epoch) |

Protocol validation enforces that a binary endpoint declares `response_threshold` and that
`epoch` does not exceed the protocol length. `TrialProtocol.responder_endpoint` returns the *first
declared binary endpoint* if one exists, otherwise the primary endpoint — a declared responder
definition always wins over the MCID fallback, and the docstring records why: with MCID 5 mmHg the
placebo arm of a `≥ 10 mmHg` responder protocol would otherwise be counted as responding.

### Which side counts as a response

`_count_responders(values, endpoint)` and `PatientPersonaAgent._is_responder()` apply the same rule:

| `direction` | Responder condition |
| --- | --- |
| `decrease` | `value <= response_threshold` (e.g. `sbp_change <= -10`) |
| `increase` | `value >= response_threshold` |
| `two_sided` | `abs(value) >= abs(response_threshold)` |

This is a regression-guarded behaviour: the first implementation counted `value >= threshold`, which
counts non-responders for a decrease-oriented endpoint and inverts the reported effect — the report
showed a negative responder-rate difference while the high-dose arm had 64% responders and placebo
0%. `tests/test_agents.py::test_responder_comparison_counts_the_declared_side` now asserts that the
comparison's effect estimate equals the difference of the arm-summary responder rates.

The `responder` column in Silver is set only at the responder endpoint's evaluation epoch
(`endpoint.epoch` or the final epoch) and is `false` everywhere else.

## Treatment-versus-control comparisons

`_comparisons(eot)` iterates treatment arms × endpoints and emits one `ComparisonResult` per pair.
Comparisons need at least one control arm and at least two non-missing values per side; otherwise the
pair is skipped rather than reported as non-significant.

```mermaid
flowchart TB
    E["EndpointSpec<br/>column · kind · direction · mcid"] --> K{"kind"}
    K -->|continuous / count| C["mean difference<br/>Welch t-test<br/>seeded bootstrap CI (2000)"]
    K -->|binary| B["count responders on the declared side<br/>Newcombe difference interval"]
    B --> S{"smallest 2x2 cell below 5?"}
    S -->|yes| F["Fisher exact p"]
    S -->|no| Z["pooled two-proportion z p"]
    C --> M["MCID decision + BH q across secondaries"]
    F --> M
    Z --> M
```

| Endpoint kind | Effect estimate | Interval | Test |
| --- | --- | --- | --- |
| `binary` with `response_threshold` | `s1/n1 - s2/n2` on the declared side | Newcombe hybrid-score interval | Pooled two-proportion z-test; **Fisher exact** when any cell of the 2×2 table is below 5 |
| `binary` without threshold | Difference of the `responder` column sums | Newcombe | Same |
| Continuous / count | `mean(treatment) - mean(control)` | Seeded percentile bootstrap, `bootstrap_resamples = 2000` | Welch t-test |

Each result records `endpoint`, `arm_id`, `control_arm_id`, `metric` (the Silver column), the effect,
`ci_low`/`ci_high`, `p_value`, the human-readable `test` label, sample sizes, `mcid`, `meets_mcid` and
`q_value`. The bootstrap seed is `context.seed`, so the interval is reproducible for a run.

### MCID handling

`meets_mcid` is a directional decision, not a p-value comparison:

```text
direction == "decrease"  ->  meets = effect <= -abs(mcid)
direction == "increase"  ->  meets = effect >= +abs(mcid)      # implemented as -effect <= -abs(mcid)
direction == "two_sided" ->  meets = abs(effect) >= abs(mcid)
```

An endpoint without an MCID reports `meets_mcid = false`; the field is a flag, never a substitute for
the interval. The report's headline summary surfaces the arm with the smallest p-value on the primary
endpoint and its `meets_mcid` flag.

## Multiplicity control

| Family | Adjustment | Where it lands |
| --- | --- | --- |
| Secondary endpoints | Benjamini-Hochberg across every non-primary comparison | `ComparisonResult.q_value` (the primary endpoint keeps `q_value = null`) |
| Adverse events | Benjamini-Hochberg across all arm × term p-values, NaN p-values excluded | `gold/safety_summary.q_value` |

The primary endpoint is deliberately left unadjusted and unmultiplied: a single pre-specified primary
comparison does not need an FDR correction. There is no alpha-spending function and no
group-sequential boundary — see the limitations below.

## Safety analytics

`_safety_summary()` groups the long AE table by `(arm_id, term)` and, for each group, reports patient
level incidence rather than event counts:

| Column | Meaning |
| --- | --- |
| `n_patients`, `n_events`, `n_patients_with_event` | Denominators and counts |
| `rate`, `control_rate`, `risk_difference` | Patient-level incidence and difference versus control |
| `rd_ci_low`, `rd_ci_high` | Newcombe interval for the risk difference |
| `p_value` | Fisher exact test; `NaN` when the protocol has no control arm |
| `q_value` | BH-adjusted across terms |
| `grade3_plus`, `grade5`, `serious` | Patient counts at each severity level |
| `llm_reported_patients` | Patients whose event came from `source in {llm, hybrid}` |
| `mean_predicted_probability` | Mean model probability for the term |
| `grade_distribution` | JSON object of grade → count |

Rows are sorted by descending rate, then term. `_safety_alerts()` applies two threshold monitors on
top of that table — these are the signals a DSMB would want before the final analysis:

| Rule | Threshold | Severity |
| --- | --- | --- |
| Grade ≥ 3 with a multiplicity-adjusted signal | `n_patients_with_event >= 5` **and** `grade3_plus > 0` **and** `q_value < 0.10` | `high` if `grade3_plus >= 3`, else `moderate` |
| High background incidence | `n_patients_with_event >= 5` **and** `rate > 0.25` **and** `risk_difference > 0.10` | `moderate` |

Alerts carry a formatted message (term, affected patients, risk difference, q-value) and are embedded
in the report and rendered on the dashboard.

## DSMB stopping rules

`evaluate_stopping_rules(frame, upto_epoch=None)` loops every rule × arm × epoch from
`rule.min_epoch` to the last simulated epoch, skipping epochs where no patient is at risk. Metrics
are **cumulative up to and including the epoch**, with `n_at_risk` — the number of distinct patients
in that arm at that epoch — as the denominator.

| Metric | Definition |
| --- | --- |
| `grade3_plus_rate` | Patients with any event of grade ≥ 3 up to the epoch / `n_at_risk` |
| `sae_rate` | Patients with any `serious` event up to the epoch / `n_at_risk` |
| `mortality_rate` | Patients with any grade 5 event up to the epoch / `n_at_risk` |
| `alt_elevation_rate` | Patients with `alt_u_l >= 3.0 * baseline_alt` **and** `alt_u_l > 100.0` up to the epoch / `n_at_risk` (Hy's-law-style threshold) |

`triggered` follows the rule's `comparator` (`greater_than` or `greater_or_equal`) and `action` is
`review`, `pause` or `stop`. A rule may be scoped to specific arms via `applies_to_arms`; an empty
list means all arms. The shipped demo protocol declares three rules (`SR-01` grade ≥ 3 at 20% with
`min_epoch: 2`, `SR-02` SAE rate at 10% with `min_epoch: 3`, `SR-03` ALT elevation at 5% with
`min_epoch: 3`).

Every evaluation is stored in `gold/stopping_rule_evaluations` and counted in the analysis overview
(`stopping_rules_triggered`).

## Dose-response trend

`_dose_response(eot)` produces one row per arm — `arm_id`, `label`, nominal `dose_mg`, `n`, `mean` of
the primary endpoint, and a normal-approximation 95% interval (`mean ± 1.96 × SE`). When at least two
arms exist and the nominal doses are not all equal, a straight line is fitted through
(dose, mean) with `numpy.polyfit` and the slope and R² are attached to every row as
`trend_slope_per_mg` and `trend_r_squared`.

The test that proves the trend is real for the shipped protocol is a monotonicity assertion, not a
slope p-value: `tests/test_calibration.py::test_dose_response_is_monotone` requires that higher doses
lower blood pressure further across the ordered arm means.

## Forest plot inputs

The dashboard's forest plot (`ui/charts.py::forest_plot`, called from `ui/dashboard.py`) consumes
exactly the comparison rows, projected as:

```text
{"label": endpoint, "group": arm_id, "group_index": i,
 "estimate": effect_estimate, "low": ci_low, "high": ci_high, "p_value": p_value}
```

`forest_plot(rows, title=…, description=…, unit=…, height=…, width=720)` draws one row per
arm/endpoint with a CI whisker, a dashed no-effect line at zero and the p-value in the tooltip. It is
a pure SVG emitter with no external assets, which is what allows the dashboard to be a single
self-contained HTML file.

One reading caveat is visible in the code: the tooltip labels a negative estimate as
"favours treatment". That convention matches the demo protocol's decrease-oriented primary endpoint;
for an increase-oriented endpoint the label should be read as sign only.

## Report payload and exports

`AnalysisResult.as_dict()` is the JSON-serialisable analysis summary:
`arm_summaries`, `comparisons`, `safety_summary`, `stopping_evaluations`, `cohort_flow`,
`demographics`, `dose_response`, `data_quality`, `safety_alerts`, `overview`.

`ReportBuilder.payload()` wraps it into the full report document — `schema_version: "1.0.0"`,
`generated_at`, the synthetic-data `disclaimer`, the protocol, the `SimulationProvenance`, the
analysis, lineage (with Mermaid source), trace summary, engine info and protocol warnings — and
renders `trial_report.md`, `trial_report.html` and the JSON payload. `ReportBuilder.headline_summary()`
adds `run_id`, `engine`, `model_version`, `best_arm`, `best_effect`, `best_p_value` and `meets_mcid`
for MLflow metrics and console output.

The CDISC-inspired export (`reporting/cdisc.py::export_cdisc`) writes seven CSV datasets plus a data
definition file into `<run_dir>/cdisc/`:

| Dataset | File | Content |
| --- | --- | --- |
| DM | `dm.csv` | Demographics, arm, baseline BMI, comorbidity count, CYP2D6, HLA-B\*57:01 |
| EX | `ex.csv` | Dosed rows only (`dose_mg > 0`): dose, units, epoch, hours from first dose |
| VS | `vs.csv` | One row per patient-epoch per test: `SYSBP`, `DIABP`, `HR`, `QTcF`, `ALT`; baseline flag at epoch 0 |
| AE | `ae.csv` | Term, SOC, CTCAE grade, seriousness, causality, source, predicted probability |
| ADSL | `adsl.csv` | One row per patient at their last epoch; `SAFFL`/`ITTFL` always `Y`, discontinuation flag and reason |
| ADVS | `advs.csv` | `SYSBP`, `DIABP`, `HR`, `COMPOSITE` with change from baseline |
| ADAE | `adae.csv` | Actual treatment, decoded term, grade, treatment-emergent flag (`epoch > 0`), seriousness |

`STUDY_ID = "INSILICO-001"` and every subject id is `INSILICO-001-<patient_id>`. The data definition
is `define.json` (a JSON list of `{name, label}` variables per dataset) — the writer function is
named `write_define_xml` for historical reasons but produces JSON, and the module states the posture
explicitly: this is the structure of a submission package, not a substitute for one.

## Limitations of the readout layer

- No alpha spending, group-sequential boundaries or sample-size re-estimation; stopping rules are
  threshold monitors, and the analysis is performed once, at the end.
- No adjustment of the primary endpoint and no gatekeeping between primary and secondary families —
  secondaries are FDR-controlled on their own.
- No repeated-measures, mixed-effects or time-to-event modelling; the analysis unit is the patient's
  last observed epoch, with complete cases only.
- No handling of missing data beyond dropping non-finite values per comparison.
- The dose-response "trend" is a two-parameter line through arm means, not a model-based exposure-
  response analysis; the exposure-response structure lives in
  [Pharmacology-and-Models](Pharmacology-and-Models).

For how these readouts reach a reviewer, see [User-Interface](User-Interface); for the audit trail
behind them, [Data-Model](Data-Model) and [Reproducibility](Reproducibility).
