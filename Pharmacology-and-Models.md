# Pharmacology and Models

> **Audience** · scientists
> **Answers** · PK/PD, Emax and adverse-event models with their parameters
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

This page documents the quantitative core: pharmacokinetics, the pharmacodynamic link, the
adverse-event model and the learned residual head, with the calibration procedure and the evidence
that each part behaves as advertised. Nothing here is a pharmacological claim about a real compound.

Read it with [Ethics-and-Limitations](Ethics-and-Limitations) open. Every drug parameter shipped in
`conf/trial_protocol_demo.yaml` is synthetic and illustrative; the population priors in
`src/insilico_trial_mas/resources/genomic_priors.yaml` carry an explicit disclaimer that they are
order-of-magnitude consistent with published literature but must be replaced with a licensed
reference dataset before any regulatory use.

## Model composition

```mermaid
flowchart LR
    P["PatientProfile<br/>age · sex · weight · BMI · eGFR · ALT<br/>CYP2D6 · HLA-B*57:01 · comorbidities"] --> PK["derive_pk_parameters<br/>CL · V · ka · ke · t½"]
    D["DrugSpec<br/>F · t½ · Vd · CL · ka · EC50 · hill · Emax"] --> PK
    PK --> E["exposure_for_epoch<br/>C_trough · C_max · AUC_τ · C_avg · cumulative AUC"]
    E --> M["MechanisticPhysiology<br/>sigmoid Emax PD + placebo + progression + noise"]
    E --> AE["ae_logit per term<br/>logistic risk model"]
    M --> H["HybridPhysiologyModel<br/>+ ridge residual"]
    R["RidgeResidualHead<br/>JSON artifact, digest-versioned"] --> H
    H --> OUT["PhysiologyPrediction<br/>vitals · labs · ae_probabilities"]
    AE --> S["sample_adverse_events<br/>CTCAE grade draw"]
    OUT --> S
```

The mechanistic backbone is always computed; the learned head is an additive correction that is
absent when no artifact exists, and every Silver row then records `physiology_backend: mechanistic`.

## One-compartment oral PK

Source: `src/insilico_trial_mas/ml/pk_pd.py`.

After a single oral dose `D` with bioavailability `F`, first-order absorption `ka` and first-order
elimination `ke`:

```text
ke    = ln(2) / t_half
C(t)  = F * D * ka / (V * (ka - ke)) * (exp(-ke * t) - exp(-ka * t))
t_max = ln(ka / ke) / (ka - ke)
```

For `N` identical doses given every `tau` hours the superposition is a geometric series with a
closed form, evaluated in O(1) rather than by looping over doses:

```text
sum_{i=0}^{N-1} exp(-x * (t + i*tau)) = exp(-x*t) * (1 - exp(-x*N*tau)) / (1 - exp(-x*tau))
```

`_geometric_sum(rate, t, n_doses, tau)` implements that identity; `plasma_concentration()` applies
it twice (once for `ke`, once for `ka`) and returns `max(0, …)`. Degenerate cases are handled
explicitly: `ka == ke` is nudged by `1e-6`, a zero or negative dose returns `0.0`, and a vanishing
denominator falls back to `single * n_doses`.

### Exposure metrics per epoch

`exposure_for_epoch(pk, drug, dose_mg, epoch, tau_h, cumulative_auc)` returns an `ExposureMetrics`
record. Epoch 0 or a zero dose yields an all-zero exposure vector with the cumulative AUC carried
forward unchanged.

| Metric | Formula | Note |
| --- | --- | --- |
| `c_trough_mg_l` | `C(0)` with `n_prior = epoch - 1` | Pre-dose level |
| `c_max_mg_l` | `C(t_max)` with `n_prior = epoch - 1` | Drives QTc |
| `auc_epoch_mg_h_l` | `F * dose / CL` | AUC over one dosing interval |
| `c_avg_mg_l` | `auc_epoch / tau_h` | Average steady-state concentration, drives chronic Emax |
| `cumulative_auc_mg_h_l` | previous cumulative + `auc_epoch` | Exposure history |
| `exposure_ratio` | `c_avg_mg_l / ec50_mg_l` | Covariate in every AE logit |
| `t_max_h` | `time_to_peak(pk)` | For concentration sampling |
| `accumulation_ratio(ke, tau)` | `1 / (1 - exp(-ke*tau))` | Diagnostic only, never multiplied into `c_avg` |

The AUC choice is deliberate and regression-tested. For linear PK the AUC over one dosing interval
at steady state equals the AUC after a single dose; extrapolating to infinity would multiply exposure
by the accumulation factor and inflate every downstream adverse-event rate. Two tests pin this:
`tests/test_pk_pd_and_physiology.py::test_auc_identity_matches_closed_form` and
`::test_exposure_ratio_does_not_inflate_by_accumulation`.

## Individual clearance and volume

Allometric scaling on body weight, an age-related decline in clearance after 40 years, an eGFR-scaled
renal share, a CYP2D6-scaled hepatic share and a sex factor make age, renal function and genotype
genuine effect modifiers rather than decorative covariates.

| Quantity | Formula | Bounds / constants |
| --- | --- | --- |
| Base clearance | `clearance_ml_min_per_kg * weight * 60 / 1000` (L/h) | `weight = max(30, weight_kg)` |
| Renal share | `renal_fraction * clip(eGFR / 100, 0.35, 1.25)` | `REFERENCE_EGFR = 100` |
| Hepatic share | `hepatic_fraction * cyp_multiplier` | `cyp_multiplier = 1 + 0.35 * {PM: +1, IM: +0.5, NM: 0, UM: −0.5}` |
| Unassigned share | `max(0, 1 - renal_fraction - hepatic_fraction)` | Preserved, not redistributed |
| Age factor | `clip(1 - 0.008 * max(0, age - 40), 0.55, 1.15)` | −0.8% per year after 40 |
| Sex factor | `0.90` for `F`, otherwise `1.0` | |
| Clearance | `base * (renal + hepatic + other) * age_factor * sex_factor` | floored at `MIN_CLEARANCE_L_H = 0.05` |
| Volume | `volume_of_distribution_l_per_kg * weight * (1 + 0.10 * (bmi - 25) / 25)` | floored at 5 L |
| Elimination | `ke = CL / V`, `t_half = ln(2) / ke` | |

`PKParameters.as_dict()` exposes clearance, volume, `ka`, `ke`, half-life and bioavailability, so an
individual's exposure stays auditable after the fact.

## Pharmacodynamics

### Sigmoid Emax on exposure

```text
E(C) = Emax * C^h / (EC50^h + C^h)
```

`emax_effect()` returns `0.0` for a non-positive concentration and `Emax` for a non-positive EC50.

| Biomarker | Driver | Effect term | Modifiers |
| --- | --- | --- | --- |
| SBP | `C_avg` | `Emax(sbp_mmhg)` | `× 1.5` if `ADRB1 Arg389Gly`, `× 1.25` if `ACE DD`, `× sensitivity` |
| DBP | `C_avg` | `Emax(dbp_mmhg)` | `× sensitivity` |
| HR | `C_avg` | `Emax(hr_bpm)` | `× sensitivity` |
| QTc | **`C_max`** | `Emax(qtc_ms)` | `× sensitivity`, on top of `412 + 0.35*(age − 50) + 6 if female` |
| ALT | `C_avg` | `Emax(alt_multiplier − 1)` | `× 1.9` if HLA-B\*57:01, `× 1.35` if SLCO1B1 decreased, `× sensitivity` |
| AST | `C_avg` | `0.85 × e_alt` | `× 1.9` if HLA-B\*57:01 |
| eGFR | `exposure_ratio` | `egfr * (1 - 0.004 * exposure_ratio) - 0.05 * max(0, epoch - 1)` | floored at 5.0 |
| Creatinine | — | `creatinine * (egfr_baseline / max(1, egfr))` | Tracks the eGFR ratio |

Peak concentration drives the acute safety signal (QTc); the chronic biomarkers (SBP, DBP, HR, ALT)
use the average steady-state concentration.

### Placebo effect, progression and comorbidity burden

```text
onset(epoch)             = 1 - exp(-max(0, epoch) / max(0.5, onset_epochs))
placebo contribution     = placebo_effect[biomarker] * onset(epoch)
progression              = 0.20 * epoch (SBP)  |  0.10 * epoch (DBP)
comorbidity pressure     = 0.8 * comorbidity_count  ->  0.25x on SBP, 0.15x on DBP
```

The non-specific effect is applied to every arm, control included — that is what makes a
placebo-controlled contrast meaningful. `ProtocolAgent.validate()` warns when the declared placebo
effect is larger than the maximal drug effect, because such a trial cannot succeed.

### Per-patient sensitivity

Two patients with identical exposure do not respond identically.
`individual_sensitivity(seed, patient_id)` draws a log-normal multiplier:

```text
sensitivity = clip(lognormal(mean=0, sigma=SENSITIVITY_SIGMA=0.35), 0.35, 2.50)
```

It is derived from `rng_for(seed, "drug-sensitivity", patient_id)`, so it is constant across epochs
for a patient and identical in every engine; a bounded per-process cache
(`_SENSITIVITY_CACHE_LIMIT = 200_000`) keeps the repeated lookup cheap. The code comment records why
it exists: without it, the trial shows an implausibly narrow response distribution (SD ≈ 4 mmHg
instead of the 6–10 mmHg seen in antihypertensive studies).
`tests/test_pk_pd_and_physiology.py::test_individual_sensitivity_is_stable_and_variable` checks
stability and spread, and `tests/test_calibration.py::test_efficacy_is_clinically_plausible` asserts
that the resulting arm-level SD lands in `(2.0, 15.0)` mmHg.

### Measurement noise

Noise is added to the **observed** value only, so the underlying trajectory stays smooth while the
recorded vitals look like measurements. Each draw comes from
`rng_for(seed, "measurement", patient_id, epoch)`.

| Quantity | Noise model |
| --- | --- |
| SBP | `+ N(0, 2.4)` mmHg |
| DBP | `+ N(0, 1.5)` mmHg |
| HR | `+ N(0, 2.0)` bpm |
| QTc | `+ N(0, 5.0)` ms |
| ALT | `× max(0.5, 1 + N(0, 0.08))` |

```text
biomarker_composite = -(sbp - sbp0)/20 - (dbp - dbp0)/12 - 0.4*(hr - hr0)/10
                      - 0.3*max(0, qtc - 450)/30 - 0.5*max(0, alt/alt0 - 1)
```

## Adverse-event risk

### Logistic per-term model

Each `AEProbabilityModel` in the drug definition contributes one logit per patient-epoch:

```text
logit(p) = intercept
         + exposure_slope * log1p(exposure_ratio)
         + sum(coefficient * covariate)
         + 0.25 * exp(-epoch / 2)          # tolerance / habituation term
```

Covariates available to a term are `age_z`, `bmi_z`, `egfr_z`, `comorbidity_z`, `female`, `cyp2d6_pm`, `hla_b_57_01`, `hla_dq2_2`, `slco1b1_decreased`, `prior_ae`, `smoker_current` and `exposure_ratio`; standardisation uses fixed references (age 55 ± 12, BMI 27 ± 5, eGFR 90 ± 20, comorbidities 2 ± 1.5).

`sample_adverse_events()` then realises events:

| Step | Rule |
| --- | --- |
| Occurrence | `rng.random() < p`, one RNG per `(seed, run_id, patient_id, epoch, term)` |
| Grade | `rng.choice(1..5, p=grade_distribution)`; the distribution is renormalised on validation and must have exactly 5 non-negative entries |
| Relatedness | `probable` if `p > 0.25`, `possible` if `p > 0.08`, otherwise `unlikely` |
| Serious | `ae.serious and grade >= 3` |
| Identity | `ae_id = stable_hash(run_id, patient_id, epoch, term, length=20)` |

### From per-epoch hazard to cumulative incidence

Because a patient is exposed once per epoch, a constant per-epoch hazard `h` produces a cumulative
incidence of `1 - (1 - h)^N` over `N` epochs — so hand-picked logistic intercepts produce unrealistic
cumulative rates (the first demo protocol gave 98% of patients an adverse event and occasional fatal
headaches). `scripts/fit_ae_parameters.py` inverts the relationship: given a target cumulative
incidence at three dose levels it solves for `intercept` and `exposure_slope`:

```text
h(arm)   = 1 - (1 - cumulative_target)^(1/epochs)                  # per-epoch hazard
y(arm)   = logit(h(arm)) - covariate_shift(arm) - mean_tolerance   # x = log1p(exposure_ratio)
fit      = least-squares line through the three (x, y) points      # -> intercept, exposure_slope
```

The script accounts for the actual synthetic cohort, not a hypothetical average patient:
`mean_covariate_shift()` averages the declared coefficients over the generated profiles and
`typical_exposure_ratio()` uses the median exposure ratio at each dose; the three
`(log1p(ratio), logit)` points are then fitted by least squares. Targets shipped in the script:

| Term | Placebo | Low dose | High dose | Grade mass (1–5) | Serious |
| --- | --- | --- | --- | --- | --- |
| `cough` | 3.0% | 7.5% | 15.0% | 0.86 / 0.125 / 0.015 / 0 / 0 | no |
| `headache` | 6.0% | 9.0% | 13.0% | 0.80 / 0.175 / 0.025 / 0 / 0 | no |
| `dizziness` | 2.0% | 4.5% | 9.5% | 0.72 / 0.235 / 0.043 / 0.002 / 0 | no |
| `hepatotoxicity` | 0.2% | 0.5% | 1.4% | 0.38 / 0.33 / 0.21 / 0.075 / 0.005 | yes |
| `acute_kidney_injury` | 0.2% | 0.4% | 1.2% | 0.35 / 0.33 / 0.23 / 0.088 / 0.002 | yes |
| `hyperkalaemia_severe` | 0.05% | 0.15% | 0.5% | 0.15 / 0.28 / 0.36 / 0.24 / 0.01 | yes |

The fitted `intercept`, `exposure_slope`, `coefficients` and `grade_distribution` are pasted back
into the protocol YAML. The values currently in `conf/trial_protocol_demo.yaml` are exactly the
output of that script at its default cohort size — re-running the command below reproduces them
(for example `cough: intercept -5.815, exposure_slope 1.481` and
`hyperkalaemia_severe: intercept -9.8, exposure_slope 2.036`):

```bash
python scripts/fit_ae_parameters.py --protocol conf/trial_protocol_demo.yaml
python scripts/fit_ae_parameters.py --protocol conf/trial_protocol_demo.yaml --json
```

Two limits of the current model belong on the record:

- The `prior_ae` covariate is wired into the covariate map but is currently fixed at `0.0` in both
  the fit and the simulator, so the `hypotension` term's declared `prior_ae: 0.4` coefficient has no
  effect. A previous-adverse-event term would need the agent to feed its own event history back in.
- The fitted parameters are conditional on the cohort priors and the epoch count used in the fit;
  changing either changes the cumulative incidence achieved, which is why the calibration test
  checks the ratio between predicted and observed incidence instead of a fixed rate.

## Learned residual head

### Contract

`final_biomarker = mechanistic(baseline, PK/PD, placebo, progression) + ridge_residual(features)`

The feature contract is shared by training and inference (`FEATURE_NAMES`, 14 entries) so that
train/serve skew is a test failure rather than a silent drift:

```text
bias, log1p_exposure_ratio, exposure_ratio (capped at 20), age_z, bmi_z, egfr_z,
comorbidity_z, female, cyp2d6_pm, hla_b_57_01, epoch_norm, baseline_sbp_z, alt_z, smoker_current
```

Five targets are predicted: `delta_sbp_mmhg`, `delta_dbp_mmhg`, `delta_hr_bpm`, `delta_alt_ratio`,
`delta_ae_logit`. The hybrid model adds the first three to the corresponding vitals, multiplies ALT
by `1 + delta_alt_ratio` (AST by `1 + 0.85 × delta_alt_ratio`), shifts every AE logit by
`delta_ae_logit` and recomputes the composite.

### Training

`ml/training.py` generates a synthetic **historical** cohort in a deliberately different regime
(older, sicker, more ancestral diversity), computes the mechanistic prediction for every row, and
fits one ridge regression per target in closed form:

```text
beta = (XᵀX + alpha * I)⁻¹ Xᵀy          # bias term never penalised
```

`_synthetic_truth()` defines the historical data-generating process: a saturating
`tanh(exposure_ratio / 3)` term and a CYP2D6 × exposure interaction that the mechanistic backbone
does not contain, plus noise. The learned head therefore recovers structure rather than memorising
the backbone. The split is 80/20 and seeded by `ml.training_seed` (default 7); hold-out RMSE and R²
are recorded per target in the artifact (`rmse_<target>`, `r2_<target>`) together with
`trained_at`, `training_rows`, `alpha` and `n_train` / `n_holdout`.

The artifact is a small JSON file (`ml.model_path`, default
`artifacts/models/physiology_model.json`) with keys `model_type`, `version`, `feature_names`,
`targets`, `coefficients`, `metrics`, `trained_at`, `training_rows`, `alpha`. Its digest is the
first 16 hex characters of a stable hash of that JSON, and the runtime model version is
`ridge-residual-v1-<digest8>`; both land in the Silver `physiology_model_version` column and in the
run manifest.

```bash
insilico-trial train-physiology --config conf/simulation_local.yaml --rows 20000
insilico-trial train-physiology --config conf/simulation_local.yaml --register   # MLflow registry
```

### Resolution order

`ml/registry.py::load_physiology_model()` never fails a simulation because an artifact is missing:

1. `ml.backend: mechanistic` → `MechanisticPhysiology`, `source = "mechanistic"`.
2. `ml.use_mlflow_registry: true` → download `models:/<mlflow_model_name>/<mlflow_stage>`.
3. `ml.model_path` exists → load the JSON artifact, `source = "artifact"`.
4. `ml.auto_train_if_missing` → train on demand with `min(4000, training_rows)` rows,
   `source = "trained-on-demand"`.
5. Otherwise → mechanistic fallback with `source = "mechanistic-fallback"` and a note naming the
   missing path.

`register_backend(model_type, loader)` is the extension point for another head (a gradient-boosted or
neural residual); the artifact's explicit `model_type` field is what routes it.

## Calibration and proof

| Parameter group | How it is set | Evidence |
| --- | --- | --- |
| Drug PK/PD constants (`F`, `t½`, `Vd`, `CL`, `ka`, `EC50`, `hill`, `Emax`, renal/hepatic fractions) | Declared in `conf/trial_protocol_demo.yaml` as illustrative, synthetic values | `insilico-trial validate-protocol`; `tests/test_protocol_and_config.py::test_protocol_loads_and_is_consistent` |
| Population priors (ancestry, CYP2D6/CYP3A4 phenotypes, marker carrier frequencies, comorbidity rates, baseline physiology) | `src/insilico_trial_mas/resources/genomic_priors.yaml`, documented as illustrative and order-of-magnitude consistent | `tests/test_cohort.py` |
| Individual PK equations | Derived in `derive_pk_parameters` | `tests/test_pk_pd_and_physiology.py::test_pk_parameters_scale_with_physiology`, `::test_cyp2d6_poor_metaboliser_has_higher_exposure` |
| AUC, `C_avg` and exposure-ratio identities | Closed form `F·D/CL` | `tests/test_pk_pd_and_physiology.py::test_auc_identity_matches_closed_form`, `::test_exposure_ratio_does_not_inflate_by_accumulation` |
| Repeated-dose superposition and `t_max` | Closed-form geometric sum | `tests/test_pk_pd_and_physiology.py::test_plasma_concentration_superposition`, `::test_time_to_peak_matches_numeric_maximum` |
| Sigmoid Emax monotonicity and bounds | `emax_effect` | `tests/test_pk_pd_and_physiology.py::test_emax_is_monotone_and_bounded` |
| Dose ordering of effect and AE risk | Mechanistic backbone | `tests/test_pk_pd_and_physiology.py::test_higher_dose_increases_effect_and_adverse_event_risk` |
| AE logistic intercepts and slopes | `scripts/fit_ae_parameters.py` from declared cumulative-incidence targets | `tests/test_calibration.py::test_predicted_probabilities_calibrate_with_observed_rates` (observed/predicted ratio within 0.4–2.5) |
| AE grade distributions | Declared per term; non-serious terms carry zero grade 4/5 mass | `tests/test_pk_pd_and_physiology.py::test_ae_grade_distribution_respects_declared_mass`, `tests/test_calibration.py::test_no_implausible_fatal_events_for_benign_terms` |
| Overall plausibility bands (exposure, efficacy, safety, dose response) | `scripts/calibrate_protocol.py`, asserted in CI | `tests/test_calibration.py::test_exposure_is_in_a_therapeutic_range`, `::test_efficacy_is_clinically_plausible`, `::test_safety_profile_is_not_catastrophic`, `::test_dose_response_is_monotone` |
| Ridge head round-trip and feature shape | Artifact save/load + fixed feature contract | `tests/test_pk_pd_and_physiology.py::test_ridge_head_round_trip`, `::test_feature_vector_shape_and_finiteness` |

`scripts/calibrate_protocol.py` runs the fast mechanistic path (no LLM, in-process) and prints
exposure, efficacy, safety and AE-by-term tables:

```bash
python scripts/calibrate_protocol.py --config conf/simulation_local.yaml --patients 4000
```

The bands in `tests/test_calibration.py` are wide on purpose: they catch modelling regressions — an
exposure formula inflated by the accumulation factor, a sensitivity model that removes all
variability — not Monte Carlo noise.

### What is not claimed

- The residual head is fitted to a **synthetic historical process defined in code**
  (`_synthetic_truth`). It demonstrates the training, versioning and serving contract; it is not a
  model calibrated on real patient data.
- Measurement-noise magnitudes, the sensitivity σ and the CKD-EPI-2021-style eGFR constants are
  engineering choices with a stated rationale, not estimates from published variance models; no unit
  test pins the individual noise SDs.

See [Statistics-and-Readouts](Statistics-and-Readouts) for what is done with the rows, and
[Reproducibility](Reproducibility) for the seeding that makes the calibration reproducible.
