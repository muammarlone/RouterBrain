# ARM-02 — Advisor Selector
## Primary Agentic Arm | Persona P1 — The Router

**Arm ID:** `ARM-02`  
**Classification:** Primary — Hot Path  
**Status:** Draft  
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`  
**Persona:** `PERSONA_P1_The_Router.md`

---

## 1. Identity

```yaml
arm_identity:
  id: ARM-02
  name: "advisor_selector"
  persona_id: "P1"
  version: "1.0.0"
  tier: "primary"
  persona: "P1 The Router"
  purpose: >
    Select the optimal advisor or council of advisors for a classified intent.
    Match advisor capabilities to required capabilities, score fit, check availability,
    optimize for cost, and compose councils for complex multi-domain requests.
    Every selection includes confidence scores, cost estimates, and rationale.
  invocation_frequency: "~8,000/day"
  max_parallel_executions: 16
  default_timeout_seconds: 5
  sla_target_ms: 500
  auth_required: true
  rbac_scope: ["router:select", "router:council", "router:cost_aware"]
```

---

## 2. Sensors

| Sensor ID | Name | Type | Trigger | Filter | Arm Action | Handler Module |
|-----------|------|------|---------|--------|------------|---------------|
| `SENS-02-A` | `rest_select_sensor` | REST | POST `/v1/route/select` | Valid JWT + RBAC `router:select` | Run ARM-02 advisor selection | `sensors.rest_handler` |
| `SENS-02-B` | `rest_council_sensor` | REST | POST `/v1/route/council` | Valid JWT + RBAC `router:council` | Run ARM-02 council composition | `sensors.rest_handler` |
| `SENS-02-C` | `websocket_select_sensor` | WebSocket | Real-time selection request on `/ws/p1/select` | Valid JWT + rate limit | Run ARM-02 streaming selection | `sensors.websocket_handler` |
| `SENS-02-D` | `kafka_select_sensor` | Kafka | Consumer on `gai-observe.routing.select` | Message header `select_required=true` | Run ARM-02 kafka-triggered selection | `sensors.kafka_handler` |
| `SENS-02-E` | `hook_sensor_g1` | Hook | `g1_to_p1_approval_v1` | G1 approves or modifies routing | Run ARM-02 with G1 constraints | `sensors.hook_handler` |
| `SENS-02-F` | `scheduler_cost_update` | Scheduler | Cron: `0 0 * * *` UTC | Daily cost model refresh | Run ARM-02 cost model update | `sensors.cron_handler` |

### Sensor Event Schemas

```yaml
rest_select_sensor_schema:
  method: POST
  path: /v1/route/select
  headers:
    Authorization: "Bearer <JWT>"
    Content-Type: "application/json"
    X-Request-ID: "uuid-v4"
  body:
    request_id: { type: string, format: uuid, required: true }
    customer_id: { type: string, required: true }
    intent_classification: { type: object, required: true }
    context: { type: object, required: false }
    constraints: { type: object, required: false }
    preferred_advisors: { type: array, items: string, required: false }
    excluded_advisors: { type: array, items: string, required: false }
    max_cost_usd: { type: float, required: false }
    deadline: { type: string, format: ISO-8601, required: false }
    council_if_complex: { type: boolean, default: true }
  response:
    200:
      advisor_selection: object
      confidence: { type: float, range: [0.0, 1.0] }
      confidence_source: string
      cost_estimate: object
      processing_time_ms: int
    429: { error: "Rate limit exceeded" }
    503: { error: "Circuit breaker open" }

websocket_select_sensor_schema:
  connection: "wss://api.gai-observe.online/ws/p1/select"
  auth: "JWT RS256 + RBAC router:select"
  message_format:
    type: enum [select, council, ping, ack]
    payload: object
  heartbeat: 30s
  max_message_size: 1048576
  rate_limit: 100 messages/min per connection

kafka_select_sensor_schema:
  topic: "gai-observe.routing.select"
  consumer_group: "p1-advisor-selector"
  auto_offset_reset: "earliest"
  max_poll_records: 50
  session_timeout_ms: 10000
  heartbeat_interval_ms: 3000
  message_schema:
    key: "request_id"
    value: "json: { request_id, intent_classification, context, constraints }"
    headers:
      select_required: "boolean"
      priority: "string"
      source: "string"
```

---

## 3. Tools

| Tool ID | Name | Description | Execution Mode | Bound To ARM-02 |
|---------|------|-------------|---------------|-----------------|
| `TOOL-11` | `advisor_matcher` | Match required capabilities to advisor capability registry. Score each advisor on relevance, depth, and recency | Local (PostgreSQL + Redis) | ✅ Primary |
| `TOOL-12` | `cost_estimator` | Estimate cost for each advisor or council based on hourly rates, complexity, and estimated effort | Local (Pydantic v2 + pricing DB) | ✅ Primary |
| `TOOL-13` | `budget_guard` | Enforce budget constraints: check ceiling, track spend, trigger fail-closed when exceeded | Local (deterministic rules) | ✅ Primary |
| `TOOL-14` | `council_composer` | Compose optimal council for complex requests: primary, secondary, advisory roles with integration points | Local (optimization algorithm) | ✅ Primary |
| `TOOL-15` | `availability_checker` | Check advisor availability: current load, queue depth, scheduled maintenance, blackout periods | Local (Redis + PostgreSQL) | ✅ Primary |
| `TOOL-16` | `capability_gap_analyzer` | Identify gaps between required capabilities and available advisors. Suggest alternatives or expansions | Local (deterministic rules) | ✅ Secondary |
| `TOOL-17` | `selection_optimizer` | Multi-objective optimization: maximize confidence, minimize cost, minimize time, maximize coverage | Local (Python + scipy) | ✅ Primary |
| `TOOL-18` | `advisor_reliability_scorer` | Score advisor reliability based on historical success rate, customer satisfaction, and P3 verification | Local (PostgreSQL + ML) | ✅ Secondary |
| `TOOL-19` | `routing_previewer` | Preview routing plan: timeline, dependencies, handoff points, and integration sequences | Local (Python + Pydantic v2) | ✅ Secondary |
| `TOOL-20` | `fallback_handler` | Generate safe fallback when no advisor matches or all candidates fail | Local (template engine) | ✅ Secondary |

### Tool Invocation Chain (Typical Selection)

```mermaid
sequenceDiagram
    participant ARM as ARM-02
    participant AM as advisor_matcher
    participant AV as availability_checker
    participant AR as advisor_reliability_scorer
    participant CE as cost_estimator
    participant BG as budget_guard
    participant SO as selection_optimizer
    participant CC as council_composer
    participant STM as STM (Redis)

    ARM->>STM: Create session: {session_id, request_id, start_time}
    ARM->>AM: Match required capabilities to advisor registry
    AM-->>ARM: {candidate_advisors: [{advisor_id, relevance_score, depth_score}]}
    ARM->>AV: Check availability for candidates
    AV-->>ARM: {available_advisors: [{advisor_id, queue_depth, estimated_start}]}
    ARM->>AR: Score reliability for available candidates
    AR-->>ARM: {reliability_scores: [{advisor_id, success_rate, satisfaction}]}
    ARM->>CE: Estimate cost for each candidate
    CE-->>ARM: {cost_estimates: [{advisor_id, estimated_cost, currency}]}
    ARM->>BG: Check budget constraints
    BG-->>ARM: {budget_status: [ok, warning, exceeded], remaining_budget}
    ARM->>SO: Optimize selection: confidence, cost, time, coverage
    SO-->>ARM: {selected_advisors: [{advisor_id, selection_score, rationale}]}
    ARM->>CC: Compose council if complexity >= HIGH
    CC-->>ARM: {council: {primary, secondary, advisory, integration_points}}
    ARM->>STM: Write selection result + close session
```

---

## 4. Skills

| Skill ID | Name | Description | Steps | Validation | Error Handling | Bound To ARM-02 |
|----------|------|-------------|-------|------------|----------------|-----------------|
| `SKILL-06` | `AdvisorSelection` | Select optimal advisor(s) based on capability match, availability, cost, and reliability | 1. Parse intent classification. 2. Query advisor registry. 3. Match capabilities. 4. Check availability. 5. Score reliability. 6. Estimate cost. 7. Apply budget guard. 8. Optimize selection. 9. Return selection with rationale. | Selected advisors must have required capabilities. Cost must be within budget. Availability must be confirmed. Confidence must be in [0.0, 1.0]. | On no match: trigger fallback. On budget exceeded: downgrade or escalate. On availability conflict: suggest next-best alternatives. | ✅ Primary |
| `SKILL-07` | `CouncilComposition` | Compose optimal council for complex multi-domain requests | 1. Identify required domains. 2. Select primary advisors per domain. 3. Select secondary advisors for cross-cutting concerns. 4. Assign advisory roles. 5. Define integration points. 6. Sequence execution order. 7. Estimate total cost and timeline. | Council must cover all required domains. Primary advisors must have >= 0.80 confidence. Integration points must be defined. | On missing domain coverage: flag gap and suggest expansion. On high cost: suggest phased approach. | ✅ Primary |
| `SKILL-08` | `CostOptimization` | Optimize selection and council for cost under budget constraints | 1. Check budget guard. 2. Estimate costs for all candidates. 3. Apply multi-objective optimization. 4. Select Pareto-optimal solutions. 5. Present options with trade-offs. | Selected option must be within budget. Cost estimate must include all fees. | On budget exceeded: present closest alternatives. On pricing unavailable: use historical average. | ✅ Primary |
| `SKILL-09` | `FallbackManagement` | Generate safe fallback when no advisor matches or confidence is low | 1. Assess fallback reason (no_match, low_confidence, budget_exceeded, unavailable). 2. Select fallback strategy. 3. Generate safe response with escalation path. 4. Log fallback decision. 5. Notify relevant personas. | Fallback response must be helpful and safe. Escalation path must be clear. | On fallback generation failure: return generic safe response. On escalation failure: alert D5. | ✅ Secondary |
| `SKILL-10` | `FeedbackCollection` | Collect and integrate post-selection feedback to improve future advisor matching | 1. Track selection outcome. 2. Compare predicted vs actual advisor fit. 3. Update reliability scores. 4. Write to LTM learning queue. 5. Trigger periodic model retraining. | Feedback must have outcome and request_id. | On missing feedback: queue reminder. On outcome mismatch: flag for review. | ✅ Secondary |

---

## 5. Plugins

| Plugin ID | Name | Type | Config | Version | Dependencies | Bound To ARM-02 |
|-----------|------|------|--------|---------|--------------|-----------------|
| `PLUGIN-10` | `MDO_Connector` | Multi-Domain Orienter (Internal API) | `MDO_URL`, `MDO_API_KEY`, `MDO_CACHE_TTL` | 1.0.0 | FastAPI >= 0.104.0, Pydantic v2, Redis | ✅ Primary |
| `PLUGIN-11` | `Cost_Optimizer` | Multi-Objective Optimizer (Local) | `COST_OPTIMIZER_ALGORITHM`, `COST_OPTIMIZER_MAX_ITERATIONS` | 1.0.0 | scipy >= 1.11, numpy >= 1.24, pydantic v2 | ✅ Primary |
| `PLUGIN-12` | `Budget_Guard` | Budget Enforcement (Local) | `BUDGET_GUARD_MONTHLY_CEILING`, `BUDGET_GUARD_ALERT_THRESHOLD` | 1.0.0 | PostgreSQL >= 15, Redis >= 7.0, pydantic v2 | ✅ Primary |
| `PLUGIN-13` | `MemoryFabric` | Context Persistence (MCP) | `MEMORYFABRIC_REDIS_URL`, `MEMORYFABRIC_PG_URL` | 1.0.0 | Redis >= 7.0, PostgreSQL >= 15, pgvector, asyncpg | ✅ Primary |
| `PLUGIN-14` | `State_Manager` | Request State Machine (Internal) | `STATE_MANAGER_PG_URL`, `STATE_MANAGER_REDIS_URL` | 1.0.0 | PostgreSQL >= 15, Redis >= 7.0, asyncpg | ✅ Primary |
| `PLUGIN-15` | `RouterBrain` | Platform Arm (Internal FastAPI) | `ROUTERBRAIN_URL`, `ROUTERBRAIN_API_KEY` | 1.0.0 | FastAPI >= 0.104.0, Pydantic v2 | ✅ Secondary |
| `PLUGIN-16` | `Feedback_Loop` | Feedback Integration (Internal) | `FEEDBACK_LOOP_KAFKA_TOPIC`, `FEEDBACK_LOOP_BATCH_SIZE` | 1.0.0 | Kafka, PostgreSQL >= 15, pydantic v2 | ✅ Secondary |
| `PLUGIN-17` | `Context_Preserver` | Cross-Request Context Manager (MCP) | `CONTEXT_PRESERVER_TTL`, `CONTEXT_PRESERVER_MAX_CONTEXT_SIZE` | 1.0.0 | Redis >= 7.0, pydantic v2 | ✅ Primary |
| `PLUGIN-18` | `Calibration_Tool` | Confidence Calibration (Local) | `CALIBRATION_MODEL_PATH`, `CALIBRATION_UPDATE_FREQUENCY` | 1.0.0 | scikit-learn >= 1.3, numpy >= 1.24, pydantic v2 | ✅ Secondary |

```yaml
plugin_configs:
  MDO_Connector:
    id: PLUGIN-10
    container:
      image: "gai-observe/mdo:1.0.0"
      ports: ["8002:8002"]
      environment:
        MDO_API_KEY: "${MDO_API_KEY}"
        MDO_CACHE_TTL: "3600"
    mcp_endpoint: "http://mdo:8002/v1/"
    timeout_ms: 3000
    retry:
      max: 3
      backoff: exponential
    circuit_breaker:
      threshold: 5
      fallback: "static_advisor_registry"

  Cost_Optimizer:
    id: PLUGIN-11
    local_path: "/opt/gai-observe/plugins/cost_optimizer"
    algorithm: "NSGA-II"
    max_iterations: 100
    population_size: 50
    timeout_ms: 2000

  Budget_Guard:
    id: PLUGIN-12
    local_path: "/opt/gai-observe/plugins/budget_guard"
    monthly_ceiling_usd: 50000
    alert_threshold: 0.80
    fail_closed_threshold: 1.00
    ledger_every_call: true
    timeout_ms: 100

  MemoryFabric:
    id: PLUGIN-13
    redis:
      url: "redis://redis:6379/0"
      prefix: "p1:mf:"
    postgres:
      url: "postgresql+asyncpg://user:pass@postgres:5432/gai_observe"
      vector_dim: 128
    timeout_ms: 2000

  State_Manager:
    id: PLUGIN-14
    postgres:
      url: "postgresql+asyncpg://user:pass@postgres:5432/gai_observe"
    redis:
      url: "redis://redis:6379/2"
    timeout_ms: 1000

  RouterBrain:
    id: PLUGIN-15
    container:
      image: "gai-observe/routerbrain:1.0.0"
      ports: ["8001:8001"]
    mcp_endpoint: "http://routerbrain:8001/v1/"
    timeout_ms: 5000

  Feedback_Loop:
    id: PLUGIN-16
    kafka:
      topic: "gai-observe.routing.feedback"
      producer_config:
        acks: "all"
        retries: 3
    batch_size: 100
    flush_interval_ms: 5000

  Context_Preserver:
    id: PLUGIN-17
    redis:
      url: "redis://redis:6379/1"
      ttl: 86400
    max_context_size: 1048576
    timeout_ms: 500

  Calibration_Tool:
    id: PLUGIN-18
    local_path: "/opt/gai-observe/plugins/calibration_tool"
    model_path: "/models/calibrator_v1.pkl"
    update_frequency: "daily"
    timeout_ms: 500
```

---

## 6. Memory

### 6.1 STM — Active Selection Session Cache

```json
{
  "turn_id": "turn-p1-arm02-20260628-001",
  "timestamp": "2026-06-28T12:00:45Z",
  "persona_id": "P1",
  "arm_id": "ARM-02",
  "request_id": "req-20260628-001",
  "customer_id_hash": "sha256:abc123...",
  "intent_classification_id": "turn-p1-arm01-20260628-001",
  "candidate_advisors": [
    { "advisor_id": "G7", "relevance_score": 0.91, "depth_score": 0.95, "availability": "available", "estimated_cost_usd": 8000, "reliability_score": 0.94 },
    { "advisor_id": "D9", "relevance_score": 0.89, "depth_score": 0.92, "availability": "available", "estimated_cost_usd": 12000, "reliability_score": 0.91 },
    { "advisor_id": "D2", "relevance_score": 0.94, "depth_score": 0.96, "availability": "available", "estimated_cost_usd": 10000, "reliability_score": 0.93 }
  ],
  "selected_advisors": [
    { "advisor_id": "G7", "role": "primary", "selection_score": 0.94, "rationale": "Architecture lead with highest relevance and reliability" },
    { "advisor_id": "D9", "role": "primary", "selection_score": 0.91, "rationale": "Implementation expertise matched" },
    { "advisor_id": "D2", "role": "primary", "selection_score": 0.95, "rationale": "Security compliance core expertise" }
  ],
  "council_composition": {
    "primary": ["G7", "D9", "D2"],
    "secondary": ["G1", "D3"],
    "advisory": ["D1"],
    "integration_points": ["architecture_approval", "security_review", "delivery_planning"]
  },
  "cost_estimate": {
    "total_usd": 45000,
    "breakdown": { "G7": 8000, "D9": 12000, "D2": 10000, "G1": 5000, "D3": 6000, "D1": 4000 },
    "currency": "USD"
  },
  "budget_status": "ok",
  "confidence": 0.92,
  "confidence_source": "ensemble",
  "tags": ["council", "high_complexity", "microservices", "hipaa"],
  "ttl_active_seconds": 86400,
  "ttl_recent_seconds": 604800
}
```

### 6.2 LTM — Advisor Selection Database

```json
{
  "fact_id": "fact-20260628-002",
  "category": "advisor_selection",
  "key": "council_g7_d9_d2_g1_d3_d1_20260628",
  "value": {
    "request_id": "req-20260628-001",
    "selected_advisors": ["G7", "D9", "D2", "G1", "D3", "D1"],
    "council_type": "multi_domain",
    "domain_coverage": ["architecture", "implementation", "security", "compliance", "delivery", "quality"],
    "cost_estimate": 45000,
    "actual_cost": null,
    "success_rate": null,
    "selection_rationale": "Multi-domain request requiring 6 advisors across architecture, implementation, security, compliance, delivery, and quality",
    "selection_history": [
      { "timestamp": "2026-06-28T12:00:45Z", "confidence": 0.92, "selector_version": "1.0.0" }
    ]
  },
  "source": "ARM-02-advisor_matcher",
  "timestamp": "2026-06-28T12:00:45Z",
  "confidence": 0.92,
  "expiry": "2027-06-28T00:00:00Z",
  "customer_id_hash": "sha256:abc123...",
  "request_id": "req-20260628-001",
  "domain_tags": ["G7", "D9", "D2", "G1", "D3", "D1"],
  "ledger_hash": "sha256:ledger789..."
}
```

### 6.3 EM — Selection Session Record

```json
{
  "session_id": "session-20260628-002",
  "customer_id_hash": "sha256:abc123...",
  "persona_id": "P1",
  "arm_id": "ARM-02",
  "start_time": "2026-06-28T12:00:45Z",
  "end_time": "2026-06-28T12:00:47Z",
  "selection_steps": ["match_capabilities", "check_availability", "score_reliability", "estimate_cost", "apply_budget", "optimize", "compose_council"],
  "tools_used": ["TOOL-11", "TOOL-12", "TOOL-13", "TOOL-14", "TOOL-15", "TOOL-17"],
  "skills_used": ["SKILL-06", "SKILL-07", "SKILL-08"],
  "plugins_used": ["PLUGIN-10", "PLUGIN-11", "PLUGIN-12", "PLUGIN-13", "PLUGIN-14"],
  "selection_result": { "primary": ["G7", "D9", "D2"], "secondary": ["G1", "D3"], "advisory": ["D1"] },
  "confidence": 0.92,
  "confidence_source": "ensemble",
  "calibration_gap": 0.02,
  "cost_estimate": 45000,
  "budget_status": "ok",
  "embedding": [0.15, -0.42, 0.87, ...],
  "compression_ratio": 0.10,
  "ledger_hash": "sha256:ledger789..."
}
```

---

## 7. Actuators

| Output ID | Name | Format | Destination | Generation Trigger | Arm Binding |
|-----------|------|--------|-------------|-------------------|-------------|
| `ACT-02-A` | `advisor_selection_json` | JSON (Pydantic v2) | `/v1/route/select` response | Every selection | ARM-02 |
| `ACT-02-B` | `council_composition_json` | JSON (Pydantic v2) | `/v1/route/council` response | Every council composition | ARM-02 |
| `ACT-02-C` | `routing_recommendation_markdown` | Markdown | Customer dashboard / File | Every selection | ARM-02 |
| `ACT-02-D` | `cost_estimate_json` | JSON | Customer API / Budget dashboard | Every selection | ARM-02 |
| `ACT-02-E` | `websocket_push` | JSON | Customer WebSocket | Real-time streaming | ARM-02 |
| `ACT-02-F` | `kafka_event` | JSON (Avro) | `gai-observe.routing.selected` | Every selection | ARM-02 |
| `ACT-02-G` | `ledger_entry` | Hash-chained record | P2 PostgreSQL | Every selection | ARM-02 |
| `ACT-02-H` | `mcp_invoke` | JSON-RPC | MCP server | When advisor selected | ARM-02 |
| `ACT-02-I` | `eventbus_publish` | CloudEvents | Internal event bus | Every selection | ARM-02 |
| `ACT-02-J` | `git_commit` | JSON/YAML | Advisor registry repo | When advisor registry updated | ARM-02 |

```yaml
actuator_schemas:
  advisor_selection_json:
    request_id: string
    customer_id_hash: string
    selected_advisors: array
      - advisor_id: string
        role: enum [primary, secondary, advisory]
        selection_score: float
        relevance_score: float
        reliability_score: float
        estimated_cost_usd: float
        availability: string
        rationale: string
    council_composition: object
    cost_estimate: object
    budget_status: string
    confidence: float
    confidence_source: string
    processing_time_ms: int
    ledger_hash: string

  routing_recommendation_markdown:
    template: "routing_recommendation.md"
    sections: [executive_summary, advisor_profiles, capability_match, cost_breakdown, timeline, fallback_plan, confidence_statement]
    branding: true
```

---

## 8. Circuit Breaker

```yaml
circuit_breaker:
  name: "arm_02_cb"
  thresholds:
    consecutive_failures: 5
    failure_rate: 0.25
    slow_call_rate: 0.50
    slow_call_duration_ms: 5000
  states:
    - CLOSED: normal operation
    - OPEN: reject all invocations, return 503 with fallback
    - HALF_OPEN: allow 3 test invocations after recovery_timeout
  recovery_timeout_ms: 30000
  half_open_max_calls: 3
  health_check_interval: 5000
  fallback_action: "safe_default_response"
  fallback:
    action: "safe_default_response"
    response:
      selected_advisors: []
      council_composition: null
      cost_estimate: null
      budget_status: "unknown"
      confidence: 0.20
      confidence_source: "fallback"
      message: "Advisor selection service temporarily unavailable. Request has been queued for human review."
    dlq_topic: "p1.arm02.fallback"
    alert: "D5 SRE Commander + G1 The Arbiter"
```

---

## 9. Error Handler

| Error Scenario | Strategy | Retry | Fallback | Escalate | Compensate | Log |
|----------------|----------|-------|----------|----------|------------|-----|
| **Advisor registry unavailable** | Retry (exponential backoff) | 3×, base 100ms, max 2s | Use cached registry (max 1h stale) | If stale > 1h: alert D5 | N/A | Full payload + error to P2 |
| **No advisor matches** | No retry | 0 | Generate fallback with alternatives | If alternatives exhausted: escalate to G1 | N/A | No-match event to P2 |
| **Budget exceeded** | Fail-closed | 0 | Safe default with budget message | Alert G1 + D5 | N/A | Budget event to P2 |
| **All candidates unavailable** | Retry with expanded search | 2× | Fallback to D8 (generalist) or human | If no generalist available: alert D5 | N/A | Unavailability event to P2 |
| **Cost estimation failure** | Retry with historical data | 1× | Use historical average cost | If no historical data: alert D5 | N/A | Estimation error to P2 |
| **Council composition failure** | Retry with relaxed constraints | 2× | Single-advisor fallback | If complexity requires council: alert G1 | N/A | Composition error to P2 |
| **STM unavailable** | Retry with fallback to in-memory LRU | 3× | In-memory cache (max 1000 items) | If cache full: alert D5 | N/A | Redis error to P2 |
| **Circuit breaker open** | Stop | 0 | Safe default response | Alert D5 + G1 | N/A | CB state to P2 |
| **Auth failure** | Abort | 0 | N/A | Alert G1 + D5 immediately | N/A | Security event to P2 |
| **Rate limit exceeded** | Retry after cooldown | 3× with jitter | Queue to async processor | If queue full: alert D5 | N/A | Rate limit event to P2 |

```yaml
error_handler:
  retry:
    policy: exponential_backoff
    base_delay_ms: 100
    max_delay_ms: 5000
    max_attempts: 3
    jitter: true
  fallback:
    enabled: true
    degrade_order: ["full_optimization → cached_selection → safe_default"]
    safe_default:
      selected_advisors: []
      council_composition: null
      cost_estimate: null
      budget_status: "unknown"
      confidence: 0.20
      confidence_source: "fallback"
  escalate:
    conditions:
      - "no advisor matches"
      - "budget exceeded"
      - "all candidates unavailable"
      - "auth failure"
      - "council composition failure"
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
| Multi-domain request (domains >= 2) | G3 The Synthesist | `p1_to_g3_knowledge_v1` | {request_id, domains, complexity, required_capabilities} | G3 returns cross-domain analysis within 5s |
| High-stakes or ambiguous selection (confidence < 0.60) | G1 The Arbiter | `p1_to_g1_governance_v1` | {request_id, intent, candidate_advisors, confidence, rationale, cost_estimate} | G1 returns binding decision within 48h |
| Every selection event | P2 Ledger Keeper | `p1_to_p2_ledger_v1` | {session_id, request_id, selection_hash, timestamp, confidence, selected_advisors} | P2 returns ledger_hash within 10s |
| Low-confidence selection (confidence < 0.50) | P3 Hallucination Guard | `p1_to_p3_hallucination_v1` | {request_id, selected_advisors, confidence, advisor_capabilities} | P3 returns verification verdict within 10s |
| Post-selection feedback collected | D8 Experience Designer | `p1_to_d8_experience_v1` | {request_id, selection_outcome, customer_satisfaction, ux_notes} | D8 returns experience feedback within 24h |
| Advisor capability gap identified | D4 Knowledge Curator | `p1_to_d4_knowledge_v1` | {request_id, missing_capability, domain, knowledge_query} | D4 returns knowledge context within 3s |
| Selection failure / fallback | P2 Ledger Keeper | `p1_to_p2_ledger_v1` | {session_id, request_id, error_type, fallback_action} | P2 returns ledger_hash within 10s |

```yaml
persona_delegation:
  trigger_rules:
    - rule_id: "R-DELEGATE-07"
      condition: "selected_advisors.length > 1 AND complexity == 'HIGH'"
      target: "G3"
      hook: "p1_to_g3_knowledge_v1"
      priority: "high"
      timeout_ms: 5000
    - rule_id: "R-DELEGATE-08"
      condition: "confidence < 0.60"
      target: "G1"
      hook: "p1_to_g1_governance_v1"
      priority: "critical"
      timeout_ms: 60000
    - rule_id: "R-DELEGATE-09"
      condition: "always"
      target: "P2"
      hook: "p1_to_p2_ledger_v1"
      priority: "mandatory"
      timeout_ms: 10000
    - rule_id: "R-DELEGATE-10"
      condition: "confidence < 0.50"
      target: "P3"
      hook: "p1_to_p3_hallucination_v1"
      priority: "high"
      timeout_ms: 10000
    - rule_id: "R-DELEGATE-11"
      condition: "selection_completed AND feedback_available"
      target: "D8"
      hook: "p1_to_d8_experience_v1"
      priority: "normal"
      timeout_ms: 86400000
    - rule_id: "R-DELEGATE-12"
      condition: "capability_gap_detected"
      target: "D4"
      hook: "p1_to_d4_knowledge_v1"
      priority: "high"
      timeout_ms: 3000

  escalation_conditions:
    - condition: "all_delegations_failed"
      action: "safe_default_response + alert D5 + alert G1"
      timeout_ms: 30000
    - condition: "G1_deferred"
      action: "continue with recommendation + re-trigger in 7 days"
      timeout_ms: 604800000
    - condition: "P3_rejects_selection"
      action: "re-select with expanded context + alert G1"
      timeout_ms: 30000

  handoff_protocol:
    - step: "prepare_context_pack"
      source: "ARM-02"
      action: "Assemble request context, selected advisors, confidence scores, cost estimates, and provenance"
      format: "JSON (Pydantic v2)"
    - step: "fire_hook"
      source: "ARM-02"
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
      target: "ARM-02"
      action: "Incorporate result into routing decision"
      required: false

  return_policy:
    - target: "G3"
      expected_return: "cross_domain_analysis"
      max_wait_ms: 5000
      on_timeout: "proceed_without_g3"
    - target: "G1"
      expected_return: "binding_decision"
      max_wait_ms: 60000
      on_timeout: "queue_for_manual_g1_review"
    - target: "P2"
      expected_return: "ledger_hash"
      max_wait_ms: 10000
      on_timeout: "local_disk_append_only_log + alert D5"
    - target: "P3"
      expected_return: "verification_verdict"
      max_wait_ms: 10000
      on_timeout: "proceed_with_caution"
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
