# ARM-03 — Confidence Scorer
## Secondary Agentic Arm | Persona P1 — The Router

**Arm ID:** `ARM-03`  
**Classification:** Secondary — Support Path  
**Status:** Draft  
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`  
**Persona:** `PERSONA_P1_The_Router.md`

---

## 1. Identity

```yaml
arm_identity:
  id: ARM-03
  name: "confidence_scorer"
  persona_id: "P1"
  version: "1.0.0"
  tier: "secondary"
  persona: "P1 The Router"
  purpose: >
    Score and calibrate confidence for all routing decisions.
    Calculate Bayesian, frequentist, and ML-based confidence scores.
    Maintain calibration metrics (ECE, Brier score, reliability diagrams).
    Perform trend analysis on confidence over time.
    Provide source attribution for every confidence score.
    Every score includes calibration status and recommended action.
  invocation_frequency: "~5,000/day"
  max_parallel_executions: 8
  default_timeout_seconds: 2
  sla_target_ms: 200
  auth_required: true
  rbac_scope: ["router:score", "router:calibrate", "router:trend"]
```

---

## 2. Sensors

| Sensor ID | Name | Type | Trigger | Filter | Arm Action | Handler Module |
|-----------|------|------|---------|--------|------------|---------------|
| `SENS-03-A` | `rest_score_sensor` | REST | POST `/v1/route/confidence` | Valid JWT + RBAC `router:score` | Run ARM-03 confidence scoring | `sensors.rest_handler` |
| `SENS-03-B` | `rest_calibrate_sensor` | REST | POST `/v1/route/calibrate` | Valid JWT + RBAC `router:calibrate` | Run ARM-03 calibration batch | `sensors.rest_handler` |
| `SENS-03-C` | `kafka_score_sensor` | Kafka | Consumer on `gai-observe.routing.scored` | Message header `calibration_required=true` | Run ARM-03 kafka-triggered scoring | `sensors.kafka_handler` |
| `SENS-03-D` | `scheduler_calibration` | Scheduler | Cron: `0 */6 * * *` UTC | Every 6 hours | Run ARM-03 batch calibration | `sensors.cron_handler` |
| `SENS-03-E` | `hook_sensor_p3` | Hook | `p3_to_p1_low_confidence_v1` | P3 reports low-confidence routing | Run ARM-03 recalibration | `sensors.hook_handler` |
| `SENS-03-F` | `hook_sensor_feedback` | Hook | `p2_to_p1_outcome_v1` | P2 reports routing outcome | Run ARM-03 outcome-based calibration | `sensors.hook_handler` |

### Sensor Event Schemas

```yaml
rest_score_sensor_schema:
  method: POST
  path: /v1/route/confidence
  headers:
    Authorization: "Bearer <JWT>"
    Content-Type: "application/json"
    X-Request-ID: "uuid-v4"
  body:
    request_id: { type: string, format: uuid, required: true }
    routing_decision: { type: object, required: true }
    classification_result: { type: object, required: true }
    historical_context: { type: object, required: false }
    calibration_model: { type: string, default: "ensemble" }
  response:
    200:
      confidence: { type: float, range: [0.0, 1.0] }
      confidence_source: string
      calibration_status: string
      calibration_gap: float
      recommended_action: string
      processing_time_ms: int
    429: { error: "Rate limit exceeded" }
    503: { error: "Circuit breaker open" }

scheduler_calibration_schema:
  cron: "0 */6 * * *"
  timezone: "UTC"
  arm: "ARM-03"
  action: "batch_calibration"
  batch_size: 1000
  lookback_days: 30
  metrics: ["ECE", "Brier", "reliability_diagram", "calibration_curve"]
```

---

## 3. Tools

| Tool ID | Name | Description | Execution Mode | Bound To ARM-03 |
|---------|------|-------------|---------------|-----------------|
| `TOOL-21` | `confidence_scorer` | Calculate confidence scores using Bayesian, frequentist, and ML-based methods. Ensemble combination with weight optimization | Local (Python + scikit-learn) | ✅ Primary |
| `TOOL-22` | `calibration_engine` | Calibrate confidence scores using Platt scaling, isotonic regression, or temperature scaling. Compute ECE, Brier score, reliability diagrams | Local (Python + scikit-learn) | ✅ Primary |
| `TOOL-23` | `outcome_tracker` | Track routing outcomes over time: success/failure, customer satisfaction, resolution time, advisor performance | Local (PostgreSQL + Redis) | ✅ Primary |
| `TOOL-24` | `feedback_collector` | Collect structured feedback from customers, advisors, and P3 verification to improve confidence models | Local (PostgreSQL + Kafka) | ✅ Primary |
| `TOOL-25` | `bayesian_calculator` | Bayesian confidence calculation using prior distributions, likelihood updates, and posterior sampling | Local (Python + PyMC or numpy) | ✅ Primary |
| `TOOL-26` | `frequentist_scorer` | Frequentist confidence intervals using bootstrap, permutation tests, and historical success rates | Local (Python + scipy) | ✅ Primary |
| `TOOL-27` | `ml_confidence_model` | ML-based confidence prediction using gradient boosting or neural networks on historical features | Local (ONNX Runtime) | ✅ Primary |
| `TOOL-28` | `trend_analyzer` | Time-series analysis of confidence trends: drift detection, seasonal patterns, anomaly detection | Local (Python + statsmodels) | ✅ Secondary |
| `TOOL-29` | `source_attributor` | Attribute confidence score to specific sources: model version, training data, historical performance, domain expertise | Local (deterministic rules) | ✅ Primary |
| `TOOL-30` | `reliability_diagram_generator` | Generate reliability diagrams and calibration curves for visualization and reporting | Local (Python + matplotlib) | ✅ Secondary |

### Tool Invocation Chain (Typical Scoring)

```mermaid
sequenceDiagram
    participant ARM as ARM-03
    participant BS as bayesian_calculator
    participant FS as frequentist_scorer
    participant ML as ml_confidence_model
    participant CS as confidence_scorer
    participant CE as calibration_engine
    participant SA as source_attributor
    participant STM as STM (Redis)

    ARM->>STM: Create session: {session_id, request_id, start_time}
    ARM->>BS: Calculate Bayesian confidence
    BS-->>ARM: {bayesian_confidence: 0.88, prior: "domain_prior", posterior_samples: 1000}
    ARM->>FS: Calculate frequentist confidence
    FS-->>ARM: {frequentist_confidence: 0.90, ci_lower: 0.85, ci_upper: 0.95, n_samples: 500}
    ARM->>ML: Predict ML confidence
    ML-->>ARM: {ml_confidence: 0.92, model_version: "v1.2.3", feature_importance: {...}}
    ARM->>CS: Ensemble combination
    CS-->>ARM: {ensemble_confidence: 0.91, weights: {bayesian: 0.3, frequentist: 0.3, ml: 0.4}, divergence: 0.02}
    ARM->>CE: Calibrate ensemble confidence
    CE-->>ARM: {calibrated_confidence: 0.90, calibration_gap: 0.03, ece: 0.02, brier: 0.08}
    ARM->>SA: Attribute sources
    SA-->>ARM: {sources: [{model: "bayesian", weight: 0.3}, {model: "frequentist", weight: 0.3}, {model: "ml", weight: 0.4}]}
    ARM->>STM: Write score result + close session
```

---

## 4. Skills

| Skill ID | Name | Description | Steps | Validation | Error Handling | Bound To ARM-03 |
|----------|------|-------------|-------|------------|----------------|-----------------|
| `SKILL-11` | `ConfidenceScoring` | Calculate comprehensive confidence scores using multiple methods with ensemble combination | 1. Parse routing decision. 2. Calculate Bayesian confidence. 3. Calculate frequentist confidence. 4. Predict ML confidence. 5. Ensemble combine with weight optimization. 6. Calibrate final score. 7. Attribute sources. 8. Return score with metadata. | Confidence must be in [0.0, 1.0]. Calibration gap must be < 0.10. Source attribution must be complete. | On model failure: exclude model and reweight. On calibration failure: return uncalibrated score with warning. On timeout: return prior-based score. | ✅ Primary |
| `SKILL-12` | `FeedbackCollection` | Collect and integrate feedback to improve confidence calibration | 1. Track routing outcome. 2. Compare predicted vs actual confidence. 3. Update calibration model. 4. Compute calibration metrics. 5. Write to LTM learning queue. 6. Trigger periodic model retraining. | Feedback must have outcome and predicted confidence. | On missing feedback: queue reminder. On outcome mismatch: flag for review. | ✅ Primary |
| `SKILL-13` | `CostOptimization` | Optimize scoring pipeline for cost and latency | 1. Check budget guard. 2. Select model tier based on request priority. 3. Cache frequent scores. 4. Batch calibration runs. 5. Monitor cost per request. | Cost per request must not exceed budget. Latency must meet SLA. | On budget exceeded: downgrade model tier. On latency exceeded: return cached score. | ✅ Secondary |
| `SKILL-14` | `ContextPreparation` | Gather historical context for confidence scoring | 1. Query STM for recent scores. 2. Query LTM for historical calibration. 3. Query EM for trend data. 4. Assemble context pack. 5. Validate provenance. | Context must be from verified sources. Provenance tags required. | On missing history: proceed with default priors. | ✅ Secondary |
| `SKILL-15` | `FallbackManagement` | Handle scoring failures with safe defaults | 1. Assess failure reason. 2. Select fallback strategy. 3. Return conservative score with uncertainty. 4. Log fallback decision. | Fallback score must be conservative (<= 0.50). Uncertainty must be quantified. | On fallback failure: return 0.30 with "unknown" source. | ✅ Secondary |

---

## 5. Plugins

| Plugin ID | Name | Type | Config | Version | Dependencies | Bound To ARM-03 |
|-----------|------|------|--------|---------|--------------|-----------------|
| `PLUGIN-19` | `Bayesian_Classifier` | Probabilistic Classifier (Local) | `BAYESIAN_PRIOR_DB`, `BAYESIAN_UPDATE_RATE` | 1.0.0 | numpy >= 1.24, scikit-learn >= 1.3, pydantic v2 | ✅ Primary |
| `PLUGIN-20` | `ML_Router` | ML Confidence Model (Local) | `MLROUTER_MODEL_PATH`, `MLROUTER_INFERENCE_BATCH_SIZE` | 1.0.0 | onnxruntime >= 1.16, pydantic v2, numpy >= 1.24 | ✅ Primary |
| `PLUGIN-21` | `Calibration_Tool` | Confidence Calibration (Local) | `CALIBRATION_MODEL_PATH`, `CALIBRATION_UPDATE_FREQUENCY` | 1.0.0 | scikit-learn >= 1.3, numpy >= 1.24, pydantic v2 | ✅ Primary |
| `PLUGIN-22` | `Feedback_Loop` | Feedback Integration (Internal) | `FEEDBACK_LOOP_KAFKA_TOPIC`, `FEEDBACK_LOOP_BATCH_SIZE` | 1.0.0 | Kafka, PostgreSQL >= 15, pydantic v2 | ✅ Primary |
| `PLUGIN-23` | `MemoryFabric` | Context Persistence (MCP) | `MEMORYFABRIC_REDIS_URL`, `MEMORYFABRIC_PG_URL` | 1.0.0 | Redis >= 7.0, PostgreSQL >= 15, pgvector, asyncpg | ✅ Primary |
| `PLUGIN-24` | `State_Manager` | Request State Machine (Internal) | `STATE_MANAGER_PG_URL`, `STATE_MANAGER_REDIS_URL` | 1.0.0 | PostgreSQL >= 15, Redis >= 7.0, asyncpg | ✅ Primary |
| `PLUGIN-25` | `RouterBrain` | Platform Arm (Internal FastAPI) | `ROUTERBRAIN_URL`, `ROUTERBRAIN_API_KEY` | 1.0.0 | FastAPI >= 0.104.0, Pydantic v2 | ✅ Secondary |
| `PLUGIN-26` | `Context_Preserver` | Cross-Request Context Manager (MCP) | `CONTEXT_PRESERVER_TTL`, `CONTEXT_PRESERVER_MAX_CONTEXT_SIZE` | 1.0.0 | Redis >= 7.0, pydantic v2 | ✅ Secondary |
| `PLUGIN-27` | `Cost_Optimizer` | Multi-Objective Optimizer (Local) | `COST_OPTIMIZER_ALGORITHM`, `COST_OPTIMIZER_MAX_ITERATIONS` | 1.0.0 | scipy >= 1.11, numpy >= 1.24, pydantic v2 | ✅ Secondary |

```yaml
plugin_configs:
  Bayesian_Classifier:
    id: PLUGIN-19
    local_path: "/opt/gai-observe/plugins/bayesian_classifier"
    prior_db: "/data/priors.json"
    update_rate: 0.01
    timeout_ms: 500

  ML_Router:
    id: PLUGIN-20
    local_path: "/opt/gai-observe/plugins/ml_router"
    model_path: "/models/confidence_v1.onnx"
    inference_batch_size: 32
    timeout_ms: 200

  Calibration_Tool:
    id: PLUGIN-21
    local_path: "/opt/gai-observe/plugins/calibration_tool"
    model_path: "/models/calibrator_v1.pkl"
    update_frequency: "daily"
    timeout_ms: 500

  Feedback_Loop:
    id: PLUGIN-22
    kafka:
      topic: "gai-observe.routing.feedback"
      producer_config:
        acks: "all"
        retries: 3
    batch_size: 100
    flush_interval_ms: 5000

  MemoryFabric:
    id: PLUGIN-23
    redis:
      url: "redis://redis:6379/0"
      prefix: "p1:mf:"
    postgres:
      url: "postgresql+asyncpg://user:pass@postgres:5432/gai_observe"
      vector_dim: 128
    timeout_ms: 2000

  State_Manager:
    id: PLUGIN-24
    postgres:
      url: "postgresql+asyncpg://user:pass@postgres:5432/gai_observe"
    redis:
      url: "redis://redis:6379/2"
    timeout_ms: 1000
```

---

## 6. Memory

### 6.1 STM — Active Scoring Session Cache

```json
{
  "turn_id": "turn-p1-arm03-20260628-001",
  "timestamp": "2026-06-28T12:00:47Z",
  "persona_id": "P1",
  "arm_id": "ARM-03",
  "request_id": "req-20260628-001",
  "routing_decision_id": "turn-p1-arm02-20260628-001",
  "confidence_scores": {
    "bayesian": 0.88,
    "frequentist": 0.90,
    "ml": 0.92,
    "ensemble": 0.91,
    "calibrated": 0.90
  },
  "calibration_metrics": {
    "ece": 0.02,
    "brier_score": 0.08,
    "reliability_gap": 0.03,
    "calibration_status": "well_calibrated"
  },
  "source_attribution": [
    { "model": "bayesian", "weight": 0.30, "confidence": 0.88 },
    { "model": "frequentist", "weight": 0.30, "confidence": 0.90 },
    { "model": "ml", "weight": 0.40, "confidence": 0.92 }
  ],
  "recommended_action": "proceed",
  "tags": ["well_calibrated", "high_confidence", "ensemble"],
  "ttl_active_seconds": 86400,
  "ttl_recent_seconds": 604800
}
```

### 6.2 LTM — Confidence Calibration Database

```json
{
  "fact_id": "fact-20260628-003",
  "category": "confidence_calibration",
  "key": "ensemble_v1_20260628",
  "value": {
    "model_version": "ensemble_v1.0.0",
    "calibration_method": "temperature_scaling",
    "metrics": {
      "ece": 0.02,
      "brier_score": 0.08,
      "reliability_gap": 0.03,
      "expected_calibration_error": 0.02,
      "max_calibration_error": 0.05
    },
    "source_weights": { "bayesian": 0.30, "frequentist": 0.30, "ml": 0.40 },
    "training_samples": 50000,
    "validation_samples": 10000,
    "last_retrained": "2026-06-28T00:00:00Z"
  },
  "source": "ARM-03-calibration_engine",
  "timestamp": "2026-06-28T12:00:47Z",
  "confidence": 0.95,
  "expiry": "2027-06-28T00:00:00Z",
  "request_id": "req-20260628-001",
  "domain_tags": ["calibration", "ensemble"],
  "ledger_hash": "sha256:ledger012..."
}
```

### 6.3 EM — Scoring Session Record

```json
{
  "session_id": "session-20260628-003",
  "customer_id_hash": "sha256:abc123...",
  "persona_id": "P1",
  "arm_id": "ARM-03",
  "start_time": "2026-06-28T12:00:47Z",
  "end_time": "2026-06-28T12:00:48Z",
  "scoring_steps": ["bayesian", "frequentist", "ml", "ensemble", "calibrate", "attribute"],
  "tools_used": ["TOOL-21", "TOOL-22", "TOOL-25", "TOOL-26", "TOOL-27", "TOOL-29"],
  "skills_used": ["SKILL-11", "SKILL-12"],
  "plugins_used": ["PLUGIN-19", "PLUGIN-20", "PLUGIN-21", "PLUGIN-22"],
  "confidence_result": { "ensemble": 0.91, "calibrated": 0.90, "source": "ensemble" },
  "calibration_metrics": { "ece": 0.02, "brier": 0.08 },
  "embedding": [0.18, -0.38, 0.85, ...],
  "compression_ratio": 0.08,
  "ledger_hash": "sha256:ledger012..."
}
```

---

## 7. Actuators

| Output ID | Name | Format | Destination | Generation Trigger | Arm Binding |
|-----------|------|--------|-------------|-------------------|-------------|
| `ACT-03-A` | `confidence_score_json` | JSON (Pydantic v2) | `/v1/route/confidence` response | Every scoring | ARM-03 |
| `ACT-03-B` | `calibration_report_json` | JSON | Dashboard / API | Every calibration batch | ARM-03 |
| `ACT-03-C` | `confidence_dashboard_data` | JSON + PNG | Grafana / Customer dashboard | Every batch | ARM-03 |
| `ACT-03-D` | `reliability_diagram` | SVG / PNG | Dashboard / Report | On request | ARM-03 |
| `ACT-03-E` | `kafka_event` | JSON (Avro) | `gai-observe.routing.scored` | Every scoring | ARM-03 |
| `ACT-03-F` | `ledger_entry` | Hash-chained record | P2 PostgreSQL | Every scoring | ARM-03 |
| `ACT-03-G` | `mcp_invoke` | JSON-RPC | MCP server | When calibration updated | ARM-03 |
| `ACT-03-H` | `eventbus_publish` | CloudEvents | Internal event bus | Every scoring | ARM-03 |

---

## 8. Circuit Breaker

```yaml
circuit_breaker:
  name: "arm_03_cb"
  thresholds:
    consecutive_failures: 5
    failure_rate: 0.25
    slow_call_rate: 0.50
    slow_call_duration_ms: 2000
  states:
    - CLOSED: normal operation
    - OPEN: reject all invocations, return 503 with fallback
    - HALF_OPEN: allow 3 test invocations after recovery_timeout
  recovery_timeout_ms: 30000
  half_open_max_calls: 3
  health_check_interval: 5000
  fallback_action: "prior_based_score"
  fallback:
    action: "prior_based_score"
    response:
      confidence: 0.50
      confidence_source: "prior"
      calibration_status: "unknown"
      calibration_gap: 0.20
      message: "Confidence scoring service temporarily unavailable. Using prior-based conservative estimate."
    dlq_topic: "p1.arm03.fallback"
    alert: "D5 SRE Commander + G1 The Arbiter"
```

---

## 9. Error Handler

| Error Scenario | Strategy | Retry | Fallback | Escalate | Compensate | Log |
|----------------|----------|-------|----------|----------|------------|-----|
| **Bayesian calculator timeout** | Retry (exponential backoff) | 2×, base 50ms, max 500ms | Exclude Bayesian, reweight ensemble | If all models fail: alert D5 | N/A | Error + model state to P2 |
| **ML model inference failure** | Retry with CPU fallback | 2× | Exclude ML, use Bayesian + frequentist only | If all models fail: alert D5 | N/A | Model error to P2 |
| **Calibration engine failure** | Retry with cached calibrator | 1× | Return uncalibrated score | If calibration gap > 0.15: alert P3 | N/A | Calibration error to P2 |
| **Feedback loop unavailable** | Retry with local queue | 3× | Write to local disk queue | If queue full: alert D5 | N/A | Kafka error to P2 |
| **Historical data missing** | No retry | 0 | Use default priors | If priors also missing: alert D5 | N/A | Data error to P2 |
| **Circuit breaker open** | Stop | 0 | Prior-based score | Alert D5 + G1 | N/A | CB state to P2 |
| **STM unavailable** | Retry with fallback to in-memory LRU | 3× | In-memory cache (max 1000 items) | If cache full: alert D5 | N/A | Redis error to P2 |
| **Auth failure** | Abort | 0 | N/A | Alert G1 + D5 immediately | N/A | Security event to P2 |
| **Rate limit exceeded** | Retry after cooldown | 3× with jitter | Queue to async processor | If queue full: alert D5 | N/A | Rate limit event to P2 |
| **Budget exceeded** | Fail-closed | 0 | Prior-based score with budget message | Alert G1 + D5 | N/A | Budget event to P2 |

```yaml
error_handler:
  retry:
    policy: exponential_backoff
    base_delay_ms: 50
    max_delay_ms: 2000
    max_attempts: 3
    jitter: true
  fallback:
    enabled: true
    degrade_order: ["ensemble → bayesian → frequentist → prior"]
    prior_based_score:
      confidence: 0.50
      confidence_source: "prior"
      calibration_status: "unknown"
      calibration_gap: 0.20
  escalate:
    conditions:
      - "all models fail"
      - "calibration gap > 0.15"
      - "auth failure"
      - "budget exceeded"
    targets:
      - persona: "D5"
        channel: "pagerduty"
        severity: "critical"
      - persona: "G1"
        channel: "email"
        severity: "high"
      - persona: "P2"
        channel: "ledger"
        severity: "audit"
  circuit_break:
    enabled: true
    threshold: 5
    recovery_timeout_ms: 30000
  compensate:
    enabled: true
    actions:
      - "undo partial writes to STM"
      - "notify downstream consumers of cancellation"
  log:
    level: "info"
    audit_level: "full_payload"
    destination: "P2 Ledger + Structured Logs (Loki)"
    retention_days: 90
```

---

## 10. Persona Delegation

| Condition | Delegation Target | Hook Contract | Payload | Return Policy |
|-----------|-------------------|---------------|---------|---------------|
| Calibration gap > 0.10 | P3 Hallucination Guard | `p1_to_p3_hallucination_v1` | {request_id, confidence_score, calibration_gap, source_attribution} | P3 returns verification verdict within 10s |
| Every scoring event | P2 Ledger Keeper | `p1_to_p2_ledger_v1` | {session_id, request_id, score_hash, timestamp, confidence, calibration_status} | P2 returns ledger_hash within 10s |
| Calibration model drift detected | G1 The Arbiter | `p1_to_g1_governance_v1` | {model_version, drift_metrics, recommended_action} | G1 returns approval or mandate within 48h |
| Outcome feedback available | D8 Experience Designer | `p1_to_d8_experience_v1` | {request_id, predicted_confidence, actual_outcome, satisfaction} | D8 returns experience feedback within 24h |
| Historical pattern needed | D4 Knowledge Curator | `p1_to_d4_knowledge_v1` | {request_id, domain, historical_query} | D4 returns historical context within 3s |
| Scoring failure / fallback | P2 Ledger Keeper | `p1_to_p2_ledger_v1` | {session_id, request_id, error_type, fallback_action} | P2 returns ledger_hash within 10s |

```yaml
persona_delegation:
  trigger_rules:
    - rule_id: "R-DELEGATE-13"
      condition: "calibration_gap > 0.10"
      target: "P3"
      hook: "p1_to_p3_hallucination_v1"
      priority: "high"
      timeout_ms: 10000
    - rule_id: "R-DELEGATE-14"
      condition: "always"
      target: "P2"
      hook: "p1_to_p2_ledger_v1"
      priority: "mandatory"
      timeout_ms: 10000
    - rule_id: "R-DELEGATE-15"
      condition: "model_drift_detected"
      target: "G1"
      hook: "p1_to_g1_governance_v1"
      priority: "critical"
      timeout_ms: 60000
    - rule_id: "R-DELEGATE-16"
      condition: "outcome_feedback_available"
      target: "D8"
      hook: "p1_to_d8_experience_v1"
      priority: "normal"
      timeout_ms: 86400000
    - rule_id: "R-DELEGATE-17"
      condition: "historical_pattern_needed"
      target: "D4"
      hook: "p1_to_d4_knowledge_v1"
      priority: "high"
      timeout_ms: 3000

  escalation_conditions:
    - condition: "all_delegations_failed"
      action: "prior_based_score + alert D5 + alert G1"
      timeout_ms: 30000
    - condition: "P3_rejects_score"
      action: "recalibrate with expanded context + alert G1"
      timeout_ms: 30000

  handoff_protocol:
    - step: "prepare_context_pack"
      source: "ARM-03"
      action: "Assemble confidence score, calibration metrics, source attribution, and provenance"
      format: "JSON (Pydantic v2)"
    - step: "fire_hook"
      source: "ARM-03"
      action: "POST to target persona hook endpoint with context pack"
      auth: "JWT RS256 + mTLS"
    - step: "acknowledge"
      target: "recipient persona"
      action: "Return ack within timeout_ms with receipt_id"
      required: true
    - step: "process"
      target: "recipient persona"
      action: "Process request and return result within SLA"
      required: true
    - step: "return_result"
      target: "ARM-03"
      action: "Incorporate result into confidence model"
      required: false

  return_policy:
    - target: "P3"
      expected_return: "verification_verdict"
      max_wait_ms: 10000
      on_timeout: "proceed_with_caution"
    - target: "P2"
      expected_return: "ledger_hash"
      max_wait_ms: 10000
      on_timeout: "local_disk_append_only_log + alert D5"
    - target: "G1"
      expected_return: "binding_decision"
      max_wait_ms: 60000
      on_timeout: "queue_for_manual_g1_review"
    - target: "D8"
      expected_return: "experience_feedback"
      max_wait_ms: 86400000
      on_timeout: "queue_for_async_processing"
    - target: "D4"
      expected_return: "knowledge_context"
      max_wait_ms: 3000
      on_timeout: "proceed_without_knowledge"
```

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team  
**Classification:** Internal — Platform Critical  
**Next Review:** 2026-07-28
