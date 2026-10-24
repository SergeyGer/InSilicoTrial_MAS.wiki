# LLM quality and guardrails

> **Audience** · developers, science reviewers
> **Answers** · how model output is kept from distorting results, and how to audit a run
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

An LLM writes the patient's narrative in this platform. It never writes a number that
appears in a result table: concentrations, effects, probabilities and confidence
intervals come from the mechanistic and statistical code. Everything below follows from
that split — model output is untrusted input, validated like any other external data.

The authoritative document, with file and line references for every control, lives in
the repository:
[**docs/LLM_QUALITY.md**](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/docs/LLM_QUALITY.md).
This page is the summary and the entry point.

## When the model is called

`PatientAgent._should_consult_llm` decides, and the decision is itself reproducible:

* never at `epoch == 0` and never when `llm_mode: off`;
* at most `MAX_LLM_CALLS_PER_PATIENT = 6` narratives per patient;
* `llm_mode: triggered` — only when the worst CTCAE grade reaches `llm_trigger_grade`
  (default `2`), or when a seeded sample draw fires (`llm_sample_rate`, default `0.05`);
* the sample draw uses `rng_for(seed, run_id, patient_id, epoch, "llm-sample")`, so
  *which* patients get a narrative replays exactly.

## The eight controls

| # | Control | What it does | Where |
| --- | --- | --- | --- |
| 1 | Prompt contract | demands a single JSON object with a fixed schema and enum values | `llm/prompts.py` |
| 2 | Extraction and repair | handles fenced JSON, trailing commas, Python literals via `ast.literal_eval` — never `eval` | `_extract_payload` |
| 3 | Structural validation | caps 5 symptoms, truncates 120/400 chars, clamps the grade, rejects unknown enum values | `parse_symptom_response` |
| 4 | Safety filter | rejects the whole answer if it contains prescriptive medical advice | `FORBIDDEN_MEDICAL_ADVICE` |
| 5 | Merge policy | the model may only **escalate** severity; unknown terms are kept but flagged `source = "llm"` | `_apply_narration` |
| 6 | Resilience | cache, rate limit, timeout, bounded retries, deterministic offline fallback | `ResilientLLMClient` |
| 7 | Replay | answers cached by a stable digest so a run replays the exact text | `LLMResponseCache` |
| 8 | Verification | unit tests, calibration bounds, bit-identical reproducibility check in CI | `tests/test_llm.py`, `tests/test_calibration.py`, `scripts/verify_reproducibility.py` |

Numbers that never depend on the model: exposure, effect sizes, adverse-event
probabilities, intervals, p-values. The model can add a symptom the drug model did not
predict — it is recorded with `source = "llm"` and counted in `llm_reported_patients`.

## What happens when the model misbehaves

| Failure | Detected by | Result |
| --- | --- | --- |
| prose instead of JSON | extraction step | empty symptom list, `llm_error` recorded, run continues |
| invalid JSON that is *almost* valid | repair strategies | accepted, `repaired=True` kept for audit |
| grade out of range | grade clamp | valid CTCAE grade |
| unknown enum | whitelist | safe default (`acceptable` / `continue`) |
| medical advice | safety filter | whole answer discarded |
| invented symptom | merge policy | kept, flagged `source = "llm"` |
| provider down or throttled | resilient client | retries, then deterministic fallback |

## Auditing a finished run

```bash
# provider, mode, call and error counts recorded by the run itself
python - <<'PY'
import json, pathlib
manifest = json.loads(max(pathlib.Path("artifacts").rglob("run_manifest.json")).read_text())
print(json.dumps(manifest["provenance"], indent=2))
PY

# rows where the model failed, and who influenced each adverse event
python - <<'PY'
import glob, pandas as pd
silver = sorted(glob.glob("artifacts/lake/silver/patient_states/_version=*"))[-1]
print(pd.read_parquet(silver)["llm_used"].value_counts())
events = sorted(glob.glob("artifacts/lake/silver/adverse_events/_version=*"))[-1]
print(pd.read_parquet(events)["source"].value_counts())
PY

# rerun with the model disabled and compare the numbers
python -m insilico_trial_mas.cli simulate --patients 200 --epochs 3 --llm-mode off --json
```

## Limits worth stating

* No clinical validity claim: synthetic data, decision support for design only.
* The offline heuristic is a documented stand-in, not a model of a patient.
* The cache replays text; it does not verify truth — which is exactly why the numbers
  never depend on it.
* A model can still add a plausible-sounding symptom; those rows are qualitative and
  are marked as such.

Related: [Agents](Agents) · [Reproducibility](Reproducibility) ·
[Testing and Verification](Testing-and-Verification) · [Ethics and Limitations](Ethics-and-Limitations)
