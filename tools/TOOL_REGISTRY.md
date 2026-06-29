# TOOL_REGISTRY.md
## Persona P1 — The Router | Complete Tool Registry

**Version:** 1.0.0  
**Status:** Draft  
**Date:** 2026-06-28  
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`  
**Backend Standards:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\architecture.md`

---

## 1. Registry Overview

This document defines all 15 tools available to P1 The Router's agentic arms. Each tool is a discrete, executable capability with a defined interface, auth model, and error-handling contract. Tools are bound to one or more arms via the arm manifest. Every tool includes timeout, retry, and permissions fields.

```mermaid
graph LR
    subgraph P1_Tools["🔧 P1 Tool Registry — 15 Tools"]
        direction TB
        CLASSIFY[Classification<br/>IntentClassifier, MultiModalParser]
        SCORE[Scoring<br/>ConfidenceScorer, CalibrationEngine]
        SELECT[Selection<br/>AdvisorMatcher, CostEstimator, BudgetGuard, CouncilComposer]
        ROUTE[Routing<br/>RequestDecomposer, RoutingEngine, FallbackHandler]
        CONTEXT[Context<br/>ContextAssembler, StateManager]
        TRACK[Tracking<br/>OutcomeTracker, FeedbackCollector]
    end
```

---

## 2. Classification Tools

### TOOL-01: `IntentClassifier`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-01` |
| **Name** | `IntentClassifier` |
| **Description** | Domain classification, sub-domain identification, complexity assessment, urgency scoring, and constraint extraction using NLU + deterministic rules + LLM ensemble. Maps plain-language requests to advisor taxonomy. |
| **Owner** | ARM-01 (Intent Classifier) |
| **Execution Mode** | Hybrid (deterministic rules + LLM ensemble) |
| **Input Schema** | `p1/tools/intent_classifier_input.json` |
| **Output Schema** | `p1/tools/intent_classifier_output.json` |
| **Side Effects** | Writes to STM (intent cache), queries LTM (historical patterns), may trigger LLM calls (budget-guarded) |
| **Auth** | JWT RS256 + RBAC `router:classify` |
| **Rate Limits** | Max 1000 req/min per customer; max 10000 req/min globally |
| **Timeout** | 500ms (simple), 2000ms (complex), 5000ms (multi-modal) |
| **Retry** | 3 retries, exponential backoff, base 100ms, max 2s, jitter |
| **Permissions** | `router:classify`, `router:multimodal`, `router:batch` |
| **Error Handling** | Timeout: degrade to deterministic-only. Failure: safe default with `primary_domain: "D8"`, `confidence: 0.30`. All errors logged to P2 |
| **Example** | `POST /v1/tools/IntentClassifier {request_id: "req-001", request_payload: "Migrate monolith to microservices, HIPAA-compliant, ship by Q3", request_type: "text"}` |

```yaml
tool_contract:
  id: TOOL-01
  input:
    request_id: { type: string, format: uuid, required: true }
    customer_id: { type: string, required: true }
    request_payload: { type: object, required: true }
    request_type: { type: enum, values: [text, voice, image, structured, multimodal], required: true }
    context: { type: object, required: false }
    constraints: { type: object, required: false }
    extraction_depth: { type: enum, values: [standard, deep, comprehensive], default: standard }
  output:
    intent_classification:
      primary_domain: { type: string, required: true }
      secondary_domains: { type: array, items: string, required: true }
      tertiary_domains: { type: array, items: string, required: true }
      sub_domains: { type: array, items: string, required: true }
      complexity: { type: enum, values: [simple, medium, high, critical], required: true }
      urgency: { type: enum, values: [low, medium, high, critical], required: true }
      constraints: { type: object, required: true }
      required_capabilities: { type: array, items: string, required: true }
    confidence: { type: float, range: [0.0, 1.0], required: true }
    confidence_source: { type: string, required: true }
    processing_time_ms: { type: int, required: true }
    ledger_hash: { type: string, required: true }
```

---

### TOOL-02: `MultiModalParser`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-02` |
| **Name** | `MultiModalParser` |
| **Description** | Parse text, voice, image, and structured data into unified intent representation. Extract entities, sentiment, visual cues, and audio transcription. |
| **Owner** | ARM-01 (Intent Classifier) |
| **Execution Mode** | Local (Python + Pydantic v2 + ONNX Runtime) |
| **Input Schema** | `p1/tools/multimodal_parser_input.json` |
| **Output Schema** | `p1/tools/multimodal_parser_output.json` |
| **Side Effects** | Temporary file storage in `/tmp/multimodal`, cache in Redis |
| **Auth** | JWT RS256 + RBAC `router:multimodal` |
| **Rate Limits** | Max 100 req/min per customer; max 500 req/min globally; max file size 10MB |
| **Timeout** | 2000ms (text), 5000ms (image), 8000ms (voice) |
| **Retry** | 2 retries, fixed interval 500ms |
| **Permissions** | `router:multimodal`, `router:batch` |
| **Error Handling** | Unsupported modality: return error with supported list. Parse failure: fallback to text extraction. Timeout: return partial extraction |
| **Example** | `POST /v1/tools/MultiModalParser {request_id: "req-001", payload: {type: "image", data: "base64..."}}` |

```yaml
tool_contract:
  id: TOOL-02
  input:
    request_id: { type: string, format: uuid, required: true }
    payload: { type: object, required: true }
      type: { type: enum, values: [text, voice, image, structured, multimodal], required: true }
      data: { type: string, required: true }
      mime_type: { type: string, required: false }
      encoding: { type: enum, values: [utf-8, base64, binary], default: utf-8 }
  output:
    unified_representation:
      text: { type: string, required: true }
      entities: { type: array, items: {entity: string, type: string, confidence: float}, required: true }
      sentiment: { type: float, range: [-1.0, 1.0], required: true }
      visual_cues: { type: array, items: string, required: false }
      audio_transcription: { type: string, required: false }
    confidence: { type: float, range: [0.0, 1.0], required: true }
    processing_time_ms: { type: int, required: true }
```

---

## 3. Scoring Tools

### TOOL-03: `ConfidenceScorer`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-03` |
| **Name** | `ConfidenceScorer` |
| **Description** | Calculate Bayesian, frequentist, and ML-based confidence scores for routing decisions. Ensemble combination with weight optimization. Returns calibrated confidence with source attribution. |
| **Owner** | ARM-03 (Confidence Scorer) |
| **Execution Mode** | Local (Python + scikit-learn + ONNX Runtime) |
| **Input Schema** | `p1/tools/confidence_scorer_input.json` |
| **Output Schema** | `p1/tools/confidence_scorer_output.json` |
| **Side Effects** | Writes to STM (score cache), queries LTM (historical calibration) |
| **Auth** | JWT RS256 + RBAC `router:score` |
| **Rate Limits** | Max 5000 req/min globally; no per-customer limit |
| **Timeout** | 200ms (cached), 1000ms (fresh calculation) |
| **Retry** | 3 retries, exponential backoff, base 50ms, max 500ms, jitter |
| **Permissions** | `router:score`, `router:calibrate` |
| **Error Handling** | Model failure: exclude model and reweight. Timeout: return prior-based score. Calibration failure: return uncalibrated with warning |
| **Example** | `POST /v1/tools/ConfidenceScorer {request_id: "req-001", routing_decision: {selected_advisors: ["G7", "D9"]}, calibration_model: "ensemble"}` |

```yaml
tool_contract:
  id: TOOL-03
  input:
    request_id: { type: string, format: uuid, required: true }
    routing_decision: { type: object, required: true }
    classification_result: { type: object, required: true }
    historical_context: { type: object, required: false }
    calibration_model: { type: enum, values: [ensemble, bayesian, frequentist, ml, prior], default: ensemble }
  output:
    confidence: { type: float, range: [0.0, 1.0], required: true }
    confidence_source: { type: string, required: true }
    calibration_status: { type: enum, values: [well_calibrated, under_confident, over_confident, unknown], required: true }
    calibration_gap: { type: float, required: true }
    source_attribution: { type: array, items: {model: string, weight: float, confidence: float}, required: true }
    recommended_action: { type: enum, values: [proceed, caution, review, escalate], required: true }
    processing_time_ms: { type: int, required: true }
```

---

### TOOL-04: `CalibrationEngine`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-04` |
| **Name** | `CalibrationEngine` |
| **Description** | Calibrate confidence scores using Platt scaling, isotonic regression, or temperature scaling. Compute ECE, Brier score, reliability diagrams. Batch calibration on historical data. |
| **Owner** | ARM-03 (Confidence Scorer) |
| **Execution Mode** | Local (Python + scikit-learn) |
| **Input Schema** | `p1/tools/calibration_engine_input.json` |
| **Output Schema** | `p1/tools/calibration_engine_output.json` |
| **Side Effects** | Writes calibration models to disk, updates LTM calibration metrics |
| **Auth** | JWT RS256 + RBAC `router:calibrate` |
| **Rate Limits** | Max 10 batch calibrations per hour |
| **Timeout** | 5000ms (batch of 1000), 500ms (single score) |
| **Retry** | 2 retries, fixed interval 1s |
| **Permissions** | `router:calibrate`, `router:score` |
| **Error Handling** | Insufficient data: return calibration with warning. Model divergence: flag for retraining. Timeout: return cached calibrator |
| **Example** | `POST /v1/tools/CalibrationEngine {model_version: "ensemble_v1", lookback_days: 30, method: "temperature_scaling"}` |

```yaml
tool_contract:
  id: TOOL-04
  input:
    model_version: { type: string, required: true }
    lookback_days: { type: int, default: 30 }
    method: { type: enum, values: [platt_scaling, isotonic_regression, temperature_scaling], default: temperature_scaling }
    batch_size: { type: int, default: 1000 }
  output:
    calibration_model_path: { type: string, required: true }
    metrics:
      ece: { type: float, required: true }
      brier_score: { type: float, required: true }
      reliability_gap: { type: float, required: true }
      expected_calibration_error: { type: float, required: true }
      max_calibration_error: { type: float, required: true }
    training_samples: { type: int, required: true }
    validation_samples: { type: int, required: true }
    last_retrained: { type: string, format: ISO-8601, required: true }
    status: { type: enum, values: [calibrated, insufficient_data, diverged], required: true }
```

---

## 4. Selection Tools

### TOOL-05: `AdvisorMatcher`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-05` |
| **Name** | `AdvisorMatcher` |
| **Description** | Match required capabilities to advisor capability registry. Score each advisor on relevance, depth, recency, and historical success. Returns ranked candidate list. |
| **Owner** | ARM-02 (Advisor Selector) |
| **Execution Mode** | Local (PostgreSQL + Redis + Pydantic v2) |
| **Input Schema** | `p1/tools/advisor_matcher_input.json` |
| **Output Schema** | `p1/tools/advisor_matcher_output.json` |
| **Side Effects** | Queries advisor registry, writes candidate cache to Redis |
| **Auth** | JWT RS256 + RBAC `router:select` |
| **Rate Limits** | Max 5000 req/min globally |
| **Timeout** | 500ms (cached), 2000ms (fresh query) |
| **Retry** | 3 retries, exponential backoff, base 100ms, max 2s |
| **Permissions** | `router:select`, `router:council` |
| **Error Handling** | Registry unavailable: use cached registry (max 1h stale). No match: return empty list with gap analysis. Timeout: return cached results |
| **Example** | `POST /v1/tools/AdvisorMatcher {required_capabilities: ["architecture_design", "security_review"], domain: "G7"}` |

```yaml
tool_contract:
  id: TOOL-05
  input:
    required_capabilities: { type: array, items: string, required: true }
    domain: { type: string, required: true }
    context: { type: object, required: false }
    min_relevance: { type: float, range: [0.0, 1.0], default: 0.60 }
  output:
    candidate_advisors: { type: array, items: {advisor_id: string, relevance_score: float, depth_score: float, recency_score: float, historical_success: float, overall_score: float}, required: true }
    gap_analysis: { type: object, required: true }
      missing_capabilities: { type: array, items: string }
      suggested_alternatives: { type: array, items: string }
    processing_time_ms: { type: int, required: true }
```

---

### TOOL-06: `CostEstimator`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-06` |
| **Name** | `CostEstimator` |
| **Description** | Estimate cost for each advisor or council based on hourly rates, complexity, estimated effort, and historical data. Returns cost breakdown with confidence intervals. |
| **Owner** | ARM-02 (Advisor Selector) |
| **Execution Mode** | Local (Pydantic v2 + pricing DB) |
| **Input Schema** | `p1/tools/cost_estimator_input.json` |
| **Output Schema** | `p1/tools/cost_estimator_output.json` |
| **Side Effects** | Queries pricing database, may cache estimates in Redis |
| **Auth** | JWT RS256 + RBAC `router:select` |
| **Rate Limits** | Max 5000 req/min globally |
| **Timeout** | 100ms (cached), 500ms (fresh calculation) |
| **Retry** | 2 retries, fixed interval 100ms |
| **Permissions** | `router:select`, `router:cost_aware` |
| **Error Handling** | Pricing unavailable: use historical average. Timeout: return cached estimate with freshness warning |
| **Example** | `POST /v1/tools/CostEstimator {advisors: ["G7", "D9"], complexity: "HIGH", estimated_weeks: 12}` |

```yaml
tool_contract:
  id: TOOL-06
  input:
    advisors: { type: array, items: string, required: true }
    complexity: { type: enum, values: [simple, medium, high, critical], required: true }
    estimated_weeks: { type: float, required: false }
    estimated_hours: { type: float, required: false }
    currency: { type: enum, values: [USD, EUR, GBP, JPY], default: USD }
  output:
    cost_estimate: { type: object, required: true }
      total: { type: float, required: true }
      breakdown: { type: object, required: true }
      currency: { type: string, required: true }
      confidence_interval: { type: object, required: true }
        lower: { type: float }
        upper: { type: float }
    processing_time_ms: { type: int, required: true }
```

---

### TOOL-07: `BudgetGuard`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-07` |
| **Name** | `BudgetGuard` |
| **Description** | Enforce budget constraints: check monthly ceiling, track spend per customer, trigger fail-closed when exceeded. Ledger every LLM call. |
| **Owner** | ARM-02 (Advisor Selector) |
| **Execution Mode** | Local (deterministic rules + PostgreSQL + Redis) |
| **Input Schema** | `p1/tools/budget_guard_input.json` |
| **Output Schema** | `p1/tools/budget_guard_output.json` |
| **Side Effects** | Writes to budget ledger (PostgreSQL), updates Redis spend counters |
| **Auth** | JWT RS256 + RBAC `router:cost_aware` |
| **Rate Limits** | Max 10000 req/min globally (lightweight) |
| **Timeout** | 50ms |
| **Retry** | No retry (deterministic) |
| **Permissions** | `router:cost_aware`, `router:select` |
| **Error Handling** | Budget exceeded: fail-closed with error. Ledger failure: alert D5 + P2. Timeout: allow with warning |
| **Example** | `POST /v1/tools/BudgetGuard {customer_id: "cust-001", estimated_cost_usd: 45000, action: "check_and_reserve"}` |

```yaml
tool_contract:
  id: TOOL-07
  input:
    customer_id: { type: string, required: true }
    estimated_cost_usd: { type: float, required: true }
    action: { type: enum, values: [check, check_and_reserve, release, query], required: true }
  output:
    status: { type: enum, values: [ok, warning, exceeded, unknown], required: true }
    monthly_ceiling_usd: { type: float, required: true }
    spent_this_month_usd: { type: float, required: true }
    remaining_budget_usd: { type: float, required: true }
    alert_threshold: { type: float, required: true }
    ledger_entry_id: { type: string, required: true }
    processing_time_ms: { type: int, required: true }
```

---

### TOOL-08: `CouncilComposer`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-08` |
| **Name** | `CouncilComposer` |
| **Description** | Compose optimal council for complex multi-domain requests: primary, secondary, and advisory roles with integration points and execution sequence. |
| **Owner** | ARM-02 (Advisor Selector) |
| **Execution Mode** | Local (optimization algorithm + Pydantic v2) |
| **Input Schema** | `p1/tools/council_composer_input.json` |
| **Output Schema** | `p1/tools/council_composer_output.json` |
| **Side Effects** | Writes council composition to STM, queries LTM for historical council success |
| **Auth** | JWT RS256 + RBAC `router:council` |
| **Rate Limits** | Max 1000 req/min globally |
| **Timeout** | 1000ms |
| **Retry** | 2 retries, fixed interval 200ms |
| **Permissions** | `router:council`, `router:select` |
| **Error Handling** | Missing domain coverage: flag gap and suggest expansion. Optimization timeout: return greedy solution. Timeout: return cached composition |
| **Example** | `POST /v1/tools/CouncilComposer {required_domains: ["G7", "D9", "D2"], complexity: "HIGH", budget_usd: 45000}` |

```yaml
tool_contract:
  id: TOOL-08
  input:
    required_domains: { type: array, items: string, required: true }
    complexity: { type: enum, values: [simple, medium, high, critical], required: true }
    budget_usd: { type: float, required: false }
    timeline_weeks: { type: float, required: false }
    preferred_advisors: { type: array, items: string, required: false }
  output:
    council_composition:
      primary: { type: array, items: {advisor_id: string, role: string, rationale: string}, required: true }
      secondary: { type: array, items: {advisor_id: string, role: string, rationale: string}, required: true }
      advisory: { type: array, items: {advisor_id: string, role: string, rationale: string}, required: true }
      integration_points: { type: array, items: string, required: true }
      execution_sequence: { type: array, items: string, required: true }
    total_cost_estimate_usd: { type: float, required: true }
    total_timeline_weeks: { type: float, required: true }
    confidence: { type: float, range: [0.0, 1.0], required: true }
    processing_time_ms: { type: int, required: true }
```

---

## 5. Routing Tools

### TOOL-09: `RequestDecomposer`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-09` |
| **Name** | `RequestDecomposer` |
| **Description** | Split complex multi-domain requests into independent sub-tasks with clear boundaries, dependencies, and effort estimates. Detect cycles and validate coverage. |
| **Owner** | ARM-04 (Request Router) |
| **Execution Mode** | Local (deterministic rules + LLM) |
| **Input Schema** | `p1/tools/request_decomposer_input.json` |
| **Output Schema** | `p1/tools/request_decomposer_output.json` |
| **Side Effects** | Writes decomposition to STM, may trigger LLM calls (budget-guarded) |
| **Auth** | JWT RS256 + RBAC `router:decompose` |
| **Rate Limits** | Max 1000 req/min globally |
| **Timeout** | 2000ms (simple), 5000ms (complex) |
| **Retry** | 2 retries, fixed interval 500ms |
| **Permissions** | `router:decompose`, `router:route` |
| **Error Handling** | Missing domain coverage: flag gap. Cyclic dependency: break cycle with manual review trigger. Timeout: return single-task decomposition |
| **Example** | `POST /v1/tools/RequestDecomposer {request_id: "req-001", intent_classification: {primary_domain: "G7", secondary_domains: ["D9", "D2"]}}` |

```yaml
tool_contract:
  id: TOOL-09
  input:
    request_id: { type: string, format: uuid, required: true }
    intent_classification: { type: object, required: true }
    context: { type: object, required: false }
    max_sub_tasks: { type: int, default: 10 }
  output:
    sub_tasks: { type: array, items: {task_id: string, domain: string, description: string, required_capabilities: array, estimated_effort_hours: float, complexity: enum}, required: true }
    dependency_graph: { type: object, required: true }
      nodes: { type: array, items: string }
      edges: { type: array, items: {from: string, to: string, type: enum}}}
      execution_order: { type: array, items: string }
    coverage_validation: { type: enum, values: [complete, partial, gaps], required: true }
    gaps: { type: array, items: string, required: false }
    processing_time_ms: { type: int, required: true }
```

---

### TOOL-10: `RoutingEngine`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-10` |
| **Name** | `RoutingEngine` |
| **Description** | Dispatch sub-tasks to selected advisors with full context, constraints, and routing metadata. Handle parallel and sequential routing. Manage execution state. |
| **Owner** | ARM-04 (Request Router) |
| **Execution Mode** | Local (async FastAPI + Kafka) |
| **Input Schema** | `p1/tools/routing_engine_input.json` |
| **Output Schema** | `p1/tools/routing_engine_output.json` |
| **Side Effects** | Dispatches to advisor endpoints, writes state to STM, produces Kafka events |
| **Auth** | JWT RS256 + RBAC `router:route` |
| **Rate Limits** | Max 5000 req/min globally; max 100 req/min per advisor |
| **Timeout** | 1000ms per sub-task dispatch, 30000ms total |
| **Retry** | 3 retries per sub-task, exponential backoff, base 100ms, max 2s |
| **Permissions** | `router:route`, `router:reroute` |
| **Error Handling** | Advisor unavailable: re-route to alternative. All alternatives exhausted: trigger fallback. Timeout: mark as failed and trigger re-routing |
| **Example** | `POST /v1/tools/RoutingEngine {request_id: "req-001", sub_tasks: [{task_id: "t-001", advisor_id: "G7"}], context: {...}}` |

```yaml
tool_contract:
  id: TOOL-10
  input:
    request_id: { type: string, format: uuid, required: true }
    sub_tasks: { type: array, items: {task_id: string, advisor_id: string, context: object, constraints: object}, required: true }
    routing_mode: { type: enum, values: [parallel, sequential, hybrid], default: hybrid }
    max_retries: { type: int, default: 3 }
  output:
    dispatch_status: { type: enum, values: [dispatched, partial, failed], required: true }
    dispatched_tasks: { type: array, items: {task_id: string, advisor_id: string, dispatch_time: string, status: enum}, required: true }
    failed_tasks: { type: array, items: {task_id: string, reason: string}, required: false }
    processing_time_ms: { type: int, required: true }
```

---

### TOOL-11: `FallbackHandler`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-11` |
| **Name** | `FallbackHandler` |
| **Description** | Generate safe fallback responses when routing fails, no advisor matches, or confidence is low. Include escalation paths and human handoff options. |
| **Owner** | ARM-04 (Request Router) |
| **Execution Mode** | Local (template engine + LLM) |
| **Input Schema** | `p1/tools/fallback_handler_input.json` |
| **Output Schema** | `p1/tools/fallback_handler_output.json` |
| **Side Effects** | Writes fallback to STM, may trigger human escalation webhook |
| **Auth** | JWT RS256 + RBAC `router:fallback` |
| **Rate Limits** | Max 1000 req/min globally |
| **Timeout** | 2000ms |
| **Retry** | 1 retry, fixed interval 500ms |
| **Permissions** | `router:fallback`, `router:route` |
| **Error Handling** | Template failure: return generic safe response. LLM failure: return static fallback. Timeout: return minimal safe response |
| **Example** | `POST /v1/tools/FallbackHandler {request_id: "req-001", reason: "no_advisor_match", intent: "quantum computing algorithm"}` |

```yaml
tool_contract:
  id: TOOL-11
  input:
    request_id: { type: string, format: uuid, required: true }
    reason: { type: enum, values: [no_match, low_confidence, budget_exceeded, all_unavailable, service_failure, timeout], required: true }
    intent: { type: string, required: true }
    customer_context: { type: object, required: false }
    language: { type: string, default: "en" }
  output:
    fallback_response: { type: string, required: true }
    escalation_path: { type: string, required: true }
    human_handoff_available: { type: boolean, required: true }
    estimated_human_response_time: { type: string, required: false }
    alternatives: { type: array, items: string, required: false }
    confidence: { type: float, range: [0.0, 1.0], required: true }
    processing_time_ms: { type: int, required: true }
```

---

## 6. Context Tools

### TOOL-12: `ContextAssembler`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-12` |
| **Name** | `ContextAssembler` |
| **Description** | Gather relevant history, previous interactions, knowledge base entries, and constraints from memory layers. Assemble context packs for routing. |
| **Owner** | ARM-01 (Intent Classifier) |
| **Execution Mode** | Local (async PostgreSQL + Redis + pgvector) |
| **Input Schema** | `p1/tools/context_assembler_input.json` |
| **Output Schema** | `p1/tools/context_assembler_output.json` |
| **Side Effects** | Queries STM, LTM, EM; writes context pack to Redis |
| **Auth** | JWT RS256 + RBAC `router:classify` |
| **Rate Limits** | Max 10000 req/min globally |
| **Timeout** | 500ms (STM), 2000ms (LTM), 3000ms (EM) |
| **Retry** | 3 retries per layer, exponential backoff, base 50ms, max 1s |
| **Permissions** | `router:classify`, `router:route` |
| **Error Handling** | Missing history: proceed with empty context. Stale context: flag freshness. Timeout: return partial context |
| **Example** | `POST /v1/tools/ContextAssembler {request_id: "req-001", customer_id: "cust-001", query: "microservices migration", max_results: 10}` |

```yaml
tool_contract:
  id: TOOL-12
  input:
    request_id: { type: string, format: uuid, required: true }
    customer_id: { type: string, required: true }
    query: { type: string, required: true }
    max_results: { type: int, default: 10 }
    sources: { type: array, items: enum, values: [stm, ltm, em], default: [stm, ltm] }
  output:
    context_pack: { type: object, required: true }
      history: { type: array, items: object }
      knowledge_entries: { type: array, items: object }
      constraints: { type: object }
      provenance: { type: array, items: string }
    freshness_scores: { type: object, required: true }
    processing_time_ms: { type: int, required: true }
```

---

### TOOL-13: `StateManager`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-13` |
| **Name** | `StateManager` |
| **Description** | Manage request state across distributed routing: pending, dispatched, in_progress, completed, failed, rerouted. Provide state transitions and consistency checks. |
| **Owner** | ARM-04 (Request Router) |
| **Execution Mode** | Local (Redis + PostgreSQL) |
| **Input Schema** | `p1/tools/state_manager_input.json` |
| **Output Schema** | `p1/tools/state_manager_output.json` |
| **Side Effects** | Writes state to Redis + PostgreSQL, triggers events on state changes |
| **Auth** | JWT RS256 + RBAC `router:route` |
| **Rate Limits** | Max 10000 req/min globally |
| **Timeout** | 100ms (Redis), 500ms (PostgreSQL) |
| **Retry** | 3 retries, exponential backoff, base 50ms, max 500ms |
| **Permissions** | `router:route`, `router:reroute` |
| **Error Handling** | Redis failure: fallback to PostgreSQL only. PostgreSQL failure: in-memory state (max 1000). Timeout: return stale state with warning |
| **Example** | `POST /v1/tools/StateManager {request_id: "req-001", action: "transition", task_id: "t-001", from_state: "pending", to_state: "dispatched"}` |

```yaml
tool_contract:
  id: TOOL-13
  input:
    request_id: { type: string, format: uuid, required: true }
    action: { type: enum, values: [create, transition, query, delete], required: true }
    task_id: { type: string, required: false }
    from_state: { type: enum, values: [pending, dispatched, in_progress, completed, failed, rerouted], required: false }
    to_state: { type: enum, values: [pending, dispatched, in_progress, completed, failed, rerouted], required: false }
    metadata: { type: object, required: false }
  output:
    state: { type: enum, values: [pending, dispatched, in_progress, completed, failed, rerouted], required: true }
    transition_valid: { type: boolean, required: true }
    state_history: { type: array, items: {state: string, timestamp: string, metadata: object}, required: true }
    processing_time_ms: { type: int, required: true }
```

---

## 7. Tracking Tools

### TOOL-14: `OutcomeTracker`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-14` |
| **Name** | `OutcomeTracker` |
| **Description** | Track routing outcomes over time: success/failure, customer satisfaction, resolution time, advisor performance. Feed calibration models. |
| **Owner** | ARM-03 (Confidence Scorer) |
| **Execution Mode** | Local (PostgreSQL + Redis) |
| **Input Schema** | `p1/tools/outcome_tracker_input.json` |
| **Output Schema** | `p1/tools/outcome_tracker_output.json` |
| **Side Effects** | Writes to LTM (outcome facts), updates EM time-series |
| **Auth** | JWT RS256 + RBAC `router:score` |
| **Rate Limits** | Max 5000 req/min globally |
| **Timeout** | 200ms (write), 500ms (query) |
| **Retry** | 3 retries, exponential backoff, base 50ms, max 500ms |
| **Permissions** | `router:score`, `router:calibrate` |
| **Error Handling** | Write failure: queue to local disk. Query failure: return cached aggregates. Timeout: return stale data |
| **Example** | `POST /v1/tools/OutcomeTracker {request_id: "req-001", outcome: "success", satisfaction: 0.95, resolution_time_ms: 105000}` |

```yaml
tool_contract:
  id: TOOL-14
  input:
    request_id: { type: string, format: uuid, required: true }
    outcome: { type: enum, values: [success, partial, failure, cancelled, timeout], required: true }
    satisfaction: { type: float, range: [0.0, 1.0], required: false }
    resolution_time_ms: { type: int, required: false }
    advisor_performance: { type: object, required: false }
    customer_feedback: { type: string, required: false }
  output:
    outcome_id: { type: string, required: true }
    status: { type: enum, values: [recorded, queued, failed], required: true }
    aggregated_metrics: { type: object, required: true }
      total_routes: { type: int }
      success_rate: { type: float }
      avg_satisfaction: { type: float }
      avg_resolution_time_ms: { type: int }
    processing_time_ms: { type: int, required: true }
```

---

### TOOL-15: `FeedbackCollector`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-15` |
| **Name** | `FeedbackCollector` |
| **Description** | Collect structured feedback from customers, advisors, and P3 verification to improve routing decisions. Integrate with feedback loop for model retraining. |
| **Owner** | ARM-03 (Confidence Scorer) |
| **Execution Mode** | Local (PostgreSQL + Kafka) |
| **Input Schema** | `p1/tools/feedback_collector_input.json` |
| **Output Schema** | `p1/tools/feedback_collector_output.json` |
| **Side Effects** | Writes to LTM (feedback facts), produces Kafka events for retraining |
| **Auth** | JWT RS256 + RBAC `router:score` |
| **Rate Limits** | Max 5000 req/min globally |
| **Timeout** | 200ms (write), 500ms (batch) |
| **Retry** | 3 retries, exponential backoff, base 50ms, max 500ms |
| **Permissions** | `router:score`, `router:calibrate` |
| **Error Handling** | Missing feedback: queue reminder. Kafka failure: write to local disk queue. Timeout: return queued status |
| **Example** | `POST /v1/tools/FeedbackCollector {request_id: "req-001", source: "customer", feedback: {rating: 5, comment: "Excellent routing"}}` |

```yaml
tool_contract:
  id: TOOL-15
  input:
    request_id: { type: string, format: uuid, required: true }
    source: { type: enum, values: [customer, advisor, p3, system], required: true }
    feedback: { type: object, required: true }
      rating: { type: int, range: [1, 5], required: false }
      comment: { type: string, required: false }
      predicted_confidence: { type: float, range: [0.0, 1.0], required: false }
      actual_outcome: { type: enum, values: [success, partial, failure], required: false }
      advisor_fit_score: { type: float, range: [0.0, 1.0], required: false }
  output:
    feedback_id: { type: string, required: true }
    status: { type: enum, values: [recorded, queued, failed], required: true }
    learning_queue_position: { type: int, required: false }
    next_retraining_trigger: { type: string, format: ISO-8601, required: false }
    processing_time_ms: { type: int, required: true }
```

---

## 8. Tool Binding Matrix

| Tool | ARM-01 | ARM-02 | ARM-03 | ARM-04 | Total |
|------|--------|--------|--------|--------|-------|
| `IntentClassifier` | ✅ | — | — | — | 1 |
| `MultiModalParser` | ✅ | — | — | — | 1 |
| `ConfidenceScorer` | ✅ | — | ✅ | — | 2 |
| `CalibrationEngine` | — | — | ✅ | — | 1 |
| `AdvisorMatcher` | — | ✅ | — | — | 1 |
| `CostEstimator` | — | ✅ | — | — | 1 |
| `BudgetGuard` | — | ✅ | — | — | 1 |
| `CouncilComposer` | — | ✅ | — | — | 1 |
| `RequestDecomposer` | — | — | — | ✅ | 1 |
| `RoutingEngine` | — | — | — | ✅ | 1 |
| `FallbackHandler` | — | — | — | ✅ | 1 |
| `ContextAssembler` | ✅ | — | — | — | 1 |
| `StateManager` | — | — | — | ✅ | 1 |
| `OutcomeTracker` | — | — | ✅ | — | 1 |
| `FeedbackCollector` | — | — | ✅ | — | 1 |
| **Total per arm** | **5** | **4** | **3** | **4** | **15** |

---

## 9. Tool Health & Monitoring

| Tool | Health Check Endpoint | Expected Response | Owner (SRE) |
|------|----------------------|-------------------|-------------|
| `IntentClassifier` | `GET /v1/tools/IntentClassifier/health` | `{"status":"ok","last_run":"2026-06-28T00:00:00Z"}` | D5 |
| `MultiModalParser` | `GET /v1/tools/MultiModalParser/health` | `{"status":"ok","models_loaded":true}` | D5 |
| `ConfidenceScorer` | `GET /v1/tools/ConfidenceScorer/health` | `{"status":"ok","calibration_age_hours":2}` | D5 |
| `CalibrationEngine` | `GET /v1/tools/CalibrationEngine/health` | `{"status":"ok","last_calibration":"2026-06-28T00:00:00Z"}` | D5 |
| `AdvisorMatcher` | `GET /v1/tools/AdvisorMatcher/health` | `{"status":"ok","registry_age_minutes":5}` | D5 |
| `CostEstimator` | `GET /v1/tools/CostEstimator/health` | `{"status":"ok","pricing_db_age_hours":1}` | D5 |
| `BudgetGuard` | `GET /v1/tools/BudgetGuard/health` | `{"status":"ok","ledger_connected":true}` | D5 |
| `CouncilComposer` | `GET /v1/tools/CouncilComposer/health` | `{"status":"ok"}` | D5 |
| `RequestDecomposer` | `GET /v1/tools/RequestDecomposer/health` | `{"status":"ok"}` | D5 |
| `RoutingEngine` | `GET /v1/tools/RoutingEngine/health` | `{"status":"ok","kafka_connected":true}` | D5 |
| `FallbackHandler` | `GET /v1/tools/FallbackHandler/health` | `{"status":"ok","templates_loaded":true}` | D5 |
| `ContextAssembler` | `GET /v1/tools/ContextAssembler/health` | `{"status":"ok","pgvector_connected":true}` | D5 |
| `StateManager` | `GET /v1/tools/StateManager/health` | `{"status":"ok","redis_connected":true,"postgres_connected":true}` | D5 |
| `OutcomeTracker` | `GET /v1/tools/OutcomeTracker/health` | `{"status":"ok"}` | D5 |
| `FeedbackCollector` | `GET /v1/tools/FeedbackCollector/health` | `{"status":"ok","kafka_connected":true}` | D5 |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team  
**Classification:** Internal — Platform Critical  
**Next Review:** 2026-07-28
