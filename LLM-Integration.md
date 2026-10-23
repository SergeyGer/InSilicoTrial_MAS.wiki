# LLM Integration

> **Audience** · developers
> **Answers** · providers, prompts, caching, cost and failure handling
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

A language model is used in exactly one place in this platform: to give a Synthetic
Patient Persona Agent a voice for its symptoms in one epoch. Nothing that determines a
number goes through a model. This page covers that boundary, the provider abstraction, the
resilience chain, the prompt and JSON contract, caching and telemetry, the error taxonomy,
cost control and the credential model.

Sources: `src/insilico_trial_mas/llm/*`, `src/insilico_trial_mas/credentials.py`,
`src/insilico_trial_mas/agents/patient_agent.py`, `docs/CONFIGURATION.md`,
`tests/test_llm.py`.

---

## 1. Where a model is used, and where it deliberately is not

| Concern | Implementation | LLM involved |
| --- | --- | --- |
| Population and allocation: demographics, comorbidities, pharmacogenomics; eligibility screening; stratified permuted-block randomisation | `cohort/generator.py`, `ProtocolAgent.screen()`, `ProtocolAgent.randomize()` | No |
| Mechanistic and learned modelling: PK/PD exposure, physiology, adverse-event probabilities, AE sampling and CTCAE grading | `ml/pk_pd.py`, `ml/physiology.py`, `sample_adverse_events` | No |
| Trial conduct: dose directives, titration, adherence and discontinuation thresholds | `ProtocolAgent.directive()`, `PatientPersonaAgent._discontinuation_reason()` | No |
| Readout: statistics, safety tabulation, stopping rules | `stats/estimators.py`, `BiostatisticianAgent` | No |
| **Persona narration** | `PatientPersonaAgent._narrate()` → `build_patient_prompt()` → `ResilientLLMClient.acomplete()` → `parse_symptom_response()` | **Yes** |

The narration produces up to three *reported* symptoms per narrated epoch, entering the
analysis as records with `source: "llm"`, `soc: "Reported by patient (LLM)"` and
`relatedness: "possible"`, kept separable from modelled events in `adverse_events_json`.
One LLM-derived signal does affect behaviour: if the persona answers `adherence_intent:
"discontinue"`, the agent records a discontinuation with the reason *"patient withdrew
consent after reported symptoms"*.

---

## 2. Provider abstraction

`llm/base.py` defines three things every provider shares: `LLMRequest` (`prompt`,
`system`, `context` — structured data, never sent as free text — `temperature`,
`max_tokens`, `cache_key`, `timeout_seconds`); `LLMResponse` (`text`, `provider`, `model`,
`tokens_in`, `tokens_out`, `latency_ms`, `cache_hit`, `attempts`, `error`, `raw`); and
`BaseLLMClient` (`async acomplete(request)`, `async aclose()`, `provider`, `model`,
`offline`, `estimate_tokens(text)` ≈ 4 characters per token).

| Provider | Client | Credentials | Determinism |
| --- | --- | --- | --- |
| `offline` (default) | `OfflineLLMClient`, `provider="offline"`, `model="offline-heuristic-v1"`, `offline=True` | none | Fully deterministic: emits `heuristic_symptom_response(...)` with the same JSON contract as a real model |
| `mock` | Same as `offline` (`OFFLINE_PROVIDERS = {"offline", "mock", "none"}` in `llm/factory.py`) | none | Deterministic; the alias exists for notebooks |
| `bedrock` | `LangChainChatClient` over `langchain_aws.ChatBedrock` | AWS chain | Not guaranteed |
| `openai` | `LangChainChatClient` over `langchain_openai.ChatOpenAI` | `OPENAI_API_KEY` | Not guaranteed |
| `langchain` | Bring-your-own `options.chat_model` | whatever that model needs | Depends on the model |
| `echo` | `EchoLLMClient`, `model="echo-v1"`, fixed answer `{"symptoms": []}`, records requests | none | Deterministic test double |

Two precision notes. `echo` and `none` are handled by `create_llm_client` but are **not**
members of the `LLMProviderName` literal in `config.py` (`("offline", "mock", "bedrock",
"openai", "langchain")`), so `llm.provider: echo` in YAML is rejected by configuration
validation; `echo` is reachable through the factory API and is used by tests. Default model
ids are configuration, never hardcoded call sites: `DEFAULT_BEDROCK_MODEL =
"us.anthropic.claude-3-5-sonnet-20241022-v2:0"` (a cross-region inference profile) and
`DEFAULT_OPENAI_MODEL = "gpt-4o-mini"` apply only when `llm.model` is empty, and
`llm.endpoint_url` becomes `base_url` for an OpenAI-compatible endpoint or proxy.

`langchain_provider.LangChainChatClient.build_chain()` exposes the LCEL form
`prompt | model | StrOutputParser()` for notebooks, tracing and tests; the hot path calls
the model directly through `acomplete()` so that `usage_metadata` (real token counts) is
preserved.

The client is constructed **once per worker process**, not per row and not per request:
`engine/runtime.py::WorkerRuntime.create()` builds it and `get_runtime()` caches it under
a key derived from run id, model path/version, provider, model and temperature.

---

## 3. The resilience chain

`llm/factory.create_llm_client` always returns a `ResilientLLMClient` wrapper and attaches
`OfflineLLMClient` as a fallback whenever a real provider is configured. Order inside
`ResilientLLMClient.acomplete`:

| # | Stage | Implementation |
| --- | --- | --- |
| 1 | **Cache** | `LLMResponseCache.get(key)`. A hit returns an `LLMResponse` with `cache_hit=True` and `latency_ms=0.0` without touching the provider. |
| 2 | **Token bucket** | `AsyncTokenBucket.acquire()`, rate `llm.requests_per_second`, capacity `llm.burst`. Disabled for offline providers, which have no quota. |
| 3 | **Timeout** | `asyncio.wait_for(inner.acomplete(request), timeout=request.timeout_seconds or llm.timeout_seconds)`. |
| 4 | **Retry** | `RetryPolicy(max_attempts=llm.max_retries, base_delay_seconds=0.5, max_delay_seconds=8.0, multiplier=2.0, jitter=True)`; full jitter, capped delay. |
| 5 | **Offline fallback** | On exhausted retries, the fallback provider answers; the response keeps `error = "fallback after <Type>: <msg>"` and `attempts = max_attempts`. Without a fallback the client raises `LLMProviderError`. |

`is_retryable(exc)` classifies by marker rather than by SDK exception type, so it works
across providers. Retry on `throttl`, `too many requests`, `rate exceeded`, `timeout`,
`timed out`, `connection reset`, `connection aborted`, `temporarily unavailable`,
`serviceunavailable`, `service unavailable`, `internalservererror`, `internal server
error`, `502`, `503`, `504`, `429`. Do not retry on `validationexception`, `accessdenied`,
`unauthorized`, `invalid api key`, `model not found`, `does not exist`,
`throttlingexception: model`. An unknown error retries only when it is a `TimeoutError`,
`ConnectionError` or `asyncio.TimeoutError`; anything else fails fast rather than burning
budget.

The effect on a long run is the point: a provider outage degrades narration and flags the
affected rows in `llm_error`; it does not abort a 10,000-patient simulation.

---

## 4. Prompt design

`llm/prompts.py` owns both halves of the contract. The system prompt is deliberately
narrow:

```text
You are a synthetic patient persona inside a validated in-silico clinical trial.
You are NOT a physician and you never give medical advice.
Stay strictly in character: report only symptoms consistent with your phenotype,
your medical history and the exposure described to you.
Answer with a single JSON object and nothing else.
```

(the exact `PATIENT_PERSONA_SYSTEM_PROMPT` string)

The user template (`PATIENT_PERSONA_TEMPLATE`) supplies age, sex, BMI, medical history
(`profile.persona_text()`), genotype notes (CYP2D6 metaboliser status, ancestry, and
whichever of HLA-B\*57:01, reduced SLCO1B1 transport and ADRB1 Arg389Gly apply), the arm
label and dose for the epoch, the model-predicted physiology (SBP, DBP, HR, QTc, ALT with
baseline) and the highest-risk adverse-event term with its probability. It then embeds
`SYMPTOM_JSON_SCHEMA` and four output rules: 0 to 3 symptoms most bothersome first, the
CTCAE grade definitions, a prohibition on symptoms that contradict the physiological data,
and JSON only.

The schema itself is short and explicit:

```json
{
  "symptoms": [
    {"term": "<short clinical term>", "ctcae_grade": 1, "verbatim": "<what the patient says>"}
  ],
  "overall_tolerability": "good|acceptable|poor",
  "adherence_intent": "continue|unsure|discontinue"
}
```

Two design decisions are visible here. The prompt contains no formatting ambiguity, so a
model has a contract to satisfy rather than an implied one. And the persona is told what
the mechanistic model predicted, which anchors the narration to the simulation instead of
letting it float free. See [Why-Agents](Why-Agents) for the rationale and
[Ethics-and-Limitations](Ethics-and-Limitations) for the non-clinical scope.

---

## 5. The validated JSON contract

`parse_symptom_response(text, *, source="llm")` **never raises**. Every failure mode is
reported through `parse_error` so the caller can choose a policy.

| Stage | Behaviour |
| --- | --- |
| Empty input | `parse_error = "empty response"` |
| Safety filter | If the lower-cased answer contains any of `FORBIDDEN_MEDICAL_ADVICE` (`you should take`, `i recommend`, `diagnosis is`, `prescribe`, `stop taking your`), the whole answer is rejected with a `parse_error` naming the safety filter |
| Extraction | Tries the raw text, the first `{...}` object, then the first `[...]` array; then the same candidates after conservative repair (trailing commas, single-quoted keys, `True`/`False`/`None`); then `ast.literal_eval` for Python-literal dicts. `eval` is never used. A ```` ```json ```` fence is unwrapped and flagged as `repaired` |
| Shape tolerance | A bare array becomes `{"symptoms": [...]}`; a bare symptom object becomes a one-element list |
| Grade coercion | Numbers are rounded and clamped to 1–5; the words `mild`, `moderate`, `severe`, `life-threatening`, `fatal`/`death` map to 1–5; otherwise the first digit 1–5 in the string; otherwise 1 |
| Limits and enumerations | At most 5 items; `term` truncated to 120 characters and `verbatim` to 400; `overall_tolerability` falls back to `acceptable` and `adherence_intent` to `continue` outside the allowed sets |

The result is a `ParsedSymptoms` object: `symptoms`, `tolerability`, `adherence_intent`,
`parse_error`, `repaired`, `raw_text`, with `ok` reporting `not parse_error`.

The offline provider uses the same contract through
`heuristic_symptom_response(ae_probabilities, epoch=..., worst_grade=..., threshold=0.15)`:
it emits at most three symptoms whose probability clears the threshold, a tolerability
band, and `adherence_intent` derived from the worst grade (`discontinue` at grade ≥ 4,
`unsure` at grade 3, otherwise `continue`). Switching to Bedrock therefore changes the
content of the qualitative reports but not a line of downstream code.

---

## 6. Prompt hashing and response caching

**Prompt hashing.** `build_patient_prompt()` computes
`prompt_hash = stable_hash(PATIENT_PERSONA_SYSTEM_PROMPT, user, length=16)` and carries it
in `PatientPrompt` and in the request context. `_narrate()` writes it back with
`response.raw.setdefault("prompt_hash", prompt.prompt_hash)`, so it lands in the Silver
`prompt_hash` column and in the cache entry metadata: a readout row can be traced to the
exact prompt that produced it, and two rows with the same hash asked the same question.

**Response caching.** `llm/cache.py` is the reason a regulated replay is possible at all:
a language model is not deterministic even at `temperature=0`.

| Property | Implementation |
| --- | --- |
| Key | `cache_key(provider, model, f"{temperature:.4f}", system, prompt, extra)` → `stable_hash(..., length=32)`. Temperature participates, so changing it invalidates cached answers instead of silently mixing generations. |
| Format | Append-only JSONL at `llm.cache_path` (default `artifacts/llm_cache.jsonl`), one JSON object per line: `key`, `text`, `provider`, `model`, `tokens_in`, `tokens_out`, `created_at`, `metadata`. |
| Safety and correctness | One lock, atomic appends, a per-process in-memory tier loaded once, tolerance for a partially written last line, and `_store()` skipping any response that carries an `error` — a degraded fallback answer is never cached as if it were real. |
| Toggle | `llm.cache_enabled` (default true). On a cluster, point `llm.cache_path` at shared storage (DBFS or a Unity Catalog volume) so executors hit the same cache. |

Reads and writes are counted (`hits`, `misses`, `size`), and cache hits surface in the
Silver `llm_cache_hit` column, in `TraceStore.summary()['cache_hit_rate']`, in
`LLMCallStats.cache_hits` and in `RunResult`/MLflow metrics.

---

## 7. Token and latency telemetry

`LLMCallStats` (`llm/resilient.py`) is a thread-safe accumulator, one per worker process.
It counts `calls`, `cache_hits`, `failures`, `retries`, `fallbacks`, `tokens_in`,
`tokens_out`, tracks `latency_ms_total` and `latency_ms_max`, and exposes `mean_latency_ms`
and an `as_dict()` with the MLflow-friendly key set:

```text
llm_calls, llm_cache_hits, llm_failures, llm_retries, llm_fallbacks,
llm_tokens_in, llm_tokens_out, llm_mean_latency_ms, llm_max_latency_ms
```

Token counts come from the provider's `usage_metadata` when available and fall back to
`estimate_tokens()` (≈ 4 characters per token) otherwise.

Four surfaces consume the same numbers: the per-row Silver columns (`llm_used`,
`llm_provider`, `llm_model`, `llm_latency_ms`, `llm_tokens_in`, `llm_tokens_out`,
`llm_cache_hit`, `llm_attempts`, `llm_error`, `prompt_hash`); the run manifest
(`provenance.total_llm_calls`, `llm_cache_hits`, `total_tokens_in`, `total_tokens_out`
plus the `traces` block with spans, cache-hit rate, error rate, token percentiles and
latency p50/p95); MLflow (the `llm_provider`, `llm_model` and `llm_mode` params and the
same metrics through `analysis.overview`); and the report plus the dashboard's *Lineage &
traces* screen (LLM calls, cache hit rate, prompt and completion tokens, narration error
rate, prompt-token and latency histograms).

`mlflow_tracking/tracing.py` adds span-level detail: `TraceRecorder.record_llm_call(...)`
writes one `LLM` span per persona call (`trace_id`, `span_id`, `parent_id`, name, kind from
`RUN | AGENT | LLM | TOOL | CHAIN`, timings, tokens, cache-hit flag, provider, model,
status, attributes) and lazily emits the parent `patient_agent[...]` span once.
`TraceStore.summary()` always returns a complete key set, so a report template can read any
field even on a run with no persona calls.

---

## 8. The `llm_error` classification

Failures are recorded as typed labels, never as provider text. `logging_utils.error_kind(exc)`
maps an exception to a constant from a fixed vocabulary:

`TimeoutError` → `timeout`; `ConnectionError` → `connection`; `PermissionError` →
`permission`; `FileNotFoundError` → `not-found`; `OSError` → `io-error`; `KeyError` →
`missing-field`; `ValueError` → `invalid-value`; `TypeError` → `invalid-type`;
`ArithmeticError` → `arithmetic-error`; anything else → `unexpected-error`.

Three reasons, all deliberate: provider SDK messages are not careful about what they echo
(a request payload, the prompt or an API key can appear in the text, and a fixed label
cannot leak); a label is safe in a Delta table, a log stream and a pasted issue; and a
label is aggregatable, so `BiostatisticianAgent._data_quality()` can count rows whose
`llm_error` is non-empty into `llm_error_rows` and `llm_error_pct`.

The same module provides `anonymised_ref(value, length=8)` for log lines: a patient
identifier is private health information, so failures are logged against a sha256 digest
instead of the identifier, keeping them correlatable with a manifest without writing
patient-level data into the log stream.

`ResilientLLMClient` failures are recorded differently: a fallback answer keeps
`error = "fallback after <Type>: <msg>"`, which `_narrate()` propagates into the row.

---

## 9. Cost control

`PatientPersonaAgent._should_consult_llm(epoch, worst_grade)` is the whole policy, evaluated
per patient-epoch before any request is built:

| Condition | Result |
| --- | --- |
| `epoch == 0` | Never narrate: baseline is not a treatment experience |
| `llm_mode == "off"` | Never narrate |
| `self._llm_calls >= MAX_LLM_CALLS_PER_PATIENT` (6) | Never narrate |
| `llm_mode == "all"` | Always narrate |
| `llm_mode == "triggered"` and `worst_grade >= llm_trigger_grade` | Narrate |
| `llm_mode` in `{"triggered", "sample"}` | Narrate when the seeded draw `rng_for(seed, run_id, patient_id, epoch, "llm-sample")` is below `llm_sample_rate` |
| otherwise | Never narrate |

The sample draw is seeded, so the *decision* to narrate is reproducible even though the
narration itself is not.

| Knob | Default | Effect |
| --- | --- | --- |
| `llm_mode` | `triggered` | `off`, `sample`, `triggered`, `all` |
| `llm_trigger_grade` | `2` | Narration triggers at or above this CTCAE grade |
| `llm_sample_rate` | `0.05` | Additional random sample of epochs |
| `MAX_LLM_CALLS_PER_PATIENT` | `6` (constant) | Hard per-patient cap |
| `llm.cache_enabled` + `cache_path` | true, `artifacts/llm_cache.jsonl` | Re-use identical prompts across re-runs and sweeps |
| `llm.requests_per_second`, `llm.burst` | `8.0`, `16` | Client-side shaping; protects against `ThrottlingException` |
| `llm.max_retries` | `3` | Retry budget before the fallback answers |
| `llm.temperature`, `llm.max_tokens` | `0.2`, `512` | Also part of the cache key and the request size |

The pre-run estimate `cohort_size_estimate(protocol, config)` predicts rows, LLM calls,
Spark partitions and epochs before the run starts (for `triggered` it assumes
`max(llm_sample_rate, 0.02)`), and the pipeline writes it into the manifest under
`estimate`. `docs/RUNBOOK_DATABRICKS_AWS.md` is explicit that `llm_mode: all` on a million
rows means millions of API calls: estimate before launching.

---

## 10. The credential model

`credentials.py` answers one question — *is a credential chain configured for this
provider?* — and returns booleans only. Nothing in the module reads, logs or returns a
credential value, which is what makes the answer safe to print in `env-check`, embed in a
run manifest or paste into a bug report.

| Label | Detected from |
| --- | --- |
| `aws-bedrock` | `AWS_ACCESS_KEY_ID` **and** `AWS_SECRET_ACCESS_KEY`, or any of `AWS_PROFILE`, `AWS_ROLE_ARN`, `AWS_WEB_IDENTITY_TOKEN_FILE` |
| `openai` | `OPENAI_API_KEY`, or `OPENAI_BASE_URL` |
| `databricks` | `DATABRICKS_HOST` plus any of `DATABRICKS_TOKEN`, `DATABRICKS_CLIENT_ID`, `DATABRICKS_CONFIG_PROFILE` |
| `mlflow` | `MLFLOW_TRACKING_URI` |
| `bedrock_region` | `AWS_REGION` or `AWS_DEFAULT_REGION` |

The platform deliberately ships no credential loader of its own: each SDK already defines
the resolution order for its own variables, and a second convention would drift.
`provider_has_credentials(provider)` returns `True` for providers with no mapped label
(offline, langchain), so an unconfigured instance role on EC2 or Databricks does not cause
a false alarm.

Three behaviours follow. **Preflight warning, not failure:** `create_llm_client` logs
`missing_credentials_hint(provider)`, naming the accepted variables *and* the way out
(`llm.provider=offline`), because on EC2 or Databricks an instance role supplies
credentials that no environment variable reveals. **Environment notes:**
`inspect_environment` adds a note when `llm.provider` is `bedrock` or `openai` without a
detected chain, and a note naming the deterministic offline provider when neither chain is
present. **Presence in the manifest:** `EnvironmentReport.as_dict()` includes the
credential booleans, so a support request can confirm the deployment shape without
exposing a secret.

```bash
insilico-trial env-check
#   credentials : aws-bedrock=no, bedrock_region=yes, databricks=no, mlflow=no, openai=no
#                 (presence only - values are never read or logged)
```

For production secret handling on Databricks — instance profile first, a Secrets
Manager-backed scope second, cluster environment variables third — see
[Configuration-and-Credentials](Configuration-and-Credentials) and [Security](Security).

---

## 11. Verification index

| Claim | Test |
| --- | --- |
| The prompt contains the persona rules and the JSON schema | `tests/test_llm.py::test_prompt_contains_persona_and_schema` |
| The parser accepts plain, fenced, repaired and prose-wrapped JSON, reports unparseable and empty answers, clamps grades and caps the list, and rejects medical advice | `tests/test_llm.py::test_parse_plain_json`, `::test_parse_markdown_fenced_json`, `::test_parse_repairs_trailing_commas_and_single_quotes`, `::test_parse_bare_array_and_extra_prose`, `::test_parse_reports_unparseable_output`, `::test_parse_empty_response`, `::test_parse_clamps_grade_and_limits_count`, `::test_parse_rejects_medical_advice` |
| The offline provider emits valid JSON | `tests/test_llm.py::test_offline_provider_emits_valid_json` |
| The cache round-trips and can be disabled | `tests/test_llm.py::test_cache_round_trip`, `::test_cache_disabled_returns_nothing` |
| Rate limiting, capped backoff and transient/permanent classification | `tests/test_llm.py::test_token_bucket_throttles`, `::test_token_bucket_try_acquire`, `::test_retry_policy_backoff_is_capped`, `::test_retryable_classification` |
| The client retries then succeeds, uses the cache, falls back, times out, and raises without a fallback | `tests/test_llm.py::test_resilient_client_retries_then_succeeds`, `::test_resilient_client_uses_cache`, `::test_resilient_client_falls_back_to_offline_provider`, `::test_resilient_client_times_out`, `::test_resilient_client_raises_without_fallback` |
| The factory selects offline and echo, fails loudly on a missing dependency, and trace spans are hierarchical | `tests/test_llm.py::test_factory_returns_offline_client_for_offline_provider`, `::test_factory_supports_echo_provider`, `::test_factory_requires_optional_dependency_for_bedrock`, `tests/test_governance_and_tracking.py::test_trace_recorder_writes_hierarchical_spans` |
| An LLM failure is recorded, not fatal, and telemetry lands in Silver | `tests/test_agents.py::test_llm_failure_is_recorded_not_fatal`, `::test_patient_agent_records_llm_telemetry` |

---

## Related pages

[Architecture](Architecture) · [Why-Agents](Why-Agents) · [Agents](Agents) · [Configuration-and-Credentials](Configuration-and-Credentials) · [Security](Security) · [Reproducibility](Reproducibility) · [Engines-and-Scaling](Engines-and-Scaling) · [Observability-and-Troubleshooting](Observability-and-Troubleshooting) · [Statistics-and-Readouts](Statistics-and-Readouts) · [Ethics-and-Limitations](Ethics-and-Limitations) · [FAQ](FAQ) · [Glossary](Glossary)
