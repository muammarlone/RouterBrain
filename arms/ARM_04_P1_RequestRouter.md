# ARM-04 — Request Router
## Secondary Agentic Arm | Persona P1 — The Router

**Arm ID:** `ARM-04`  
**Classification:** Secondary — Support Path  
**Status:** Draft  
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`  
**Persona:** `PERSONA_P1_The_Router.md`

---

## 1. Identity

```yaml
arm_identity:
  id: ARM-04
  name: "request_router"
  persona_id: "P1"
  version: "1.0.0"
  tier: "secondary"
  persona: "P1 The Router"
  purpose: >
    Decompose complex requests into sub-tasks, route each independently to selected advisors,
    synthesize responses, manage fallback strategies, and handle graceful degradation.
    Monitor execution, detect failures, trigger re-routing, and maintain state across distributed routing.
    Every route includes confidence scores, source attribution, and audit trails.
  invocation_frequency: "~6,000/day"
  max_parallel_executions: 16
  default_timeout_seconds: 30
  sla_target_ms: 5000
  auth_required: true
  rbac_scope: ["router:route", "router:decompose", "router:fallback", "router:reroute"]
```

---

## 2. Sensors

| Sensor ID | Name | Type | Trigger | Filter | Arm Action | Handler Module |
|-----------|------|------|---------|--------|------------|---------------|
| `SENS-04-A` | `rest_route_sensor` | REST | POST `/v1/route/dispatch` | Valid JWT + RBAC `router:route` | Run ARM-04 request routing | `sensors.rest_handler` |
| `SENS-04-B` | `rest_fallback_sensor` | REST | POST `/v1/route/fallback` | Valid JWT + RBAC `router:fallback` | Run ARM-04 fallback handling | `sensors.rest_handler` |
| `SENS-04-C` | `websocket_route_sensor` | WebSocket | Real-time routing request on `/ws/p1/route` | Valid JWT + rate limit | Run ARM-04 streaming routing | `sensors.websocket_handler` |
| `SENS-04-D` | `kafka_route_sensor` | Kafka | Consumer on `gai-observe.routing.dispatch` | Message header `route_required=true` | Run ARM-04 kafka-triggered routing | `sensors.kafka_handler` |
| `SENS-04-E` | `hook_sensor_advisor_failure` | Hook | Any advisor reports failure | Failure event from any advisor | Run ARM-04 re-routing | `sensors.hook_handler` |
| `SENS-04-F` | `file_watcher_route_sensor` | File watcher | New `.json` in `/incoming/routing/dispatch/` | File pattern match | Run ARM-04 file-based routing | `sensors.file_handler` |

### Sensor Event Schemas

```yaml
rest_route_sensor_schema:
  method: POST
  path: /v1/route/dispatch
  headers:
    Authorization: "Bearer <JWT>"
    Content-Type: "application/json"
    X-Request-ID: "uuid-v4"
  body:
    request_id: { type: string, format: uuid, required: true }
    customer_id: { type: string, required: true }
    intent_classification: { type: object, required: true }
    advisor_selection: { type: object, required: true }
    context: { type: object, required: false }
    constraints: { type: object, required: false }
    decompose_if_complex: { type: boolean, default: true }
    fallback_enabled: { type: boolean, default: true }
    max_retries: { type: int, default: 3 }
  response:
    200:
      routing_result: object
      sub_tasks: array
      dispatch_status: string
      confidence: { type: float, range: [0.0, 1.0] }
      processing_time_ms: int
    429: { error: "Rate limit exceeded" }
    503: { error: "Circuit breaker open" }

websocket_route_sensor_schema:
  connection: "wss://api.gai-observe.online/ws/p1/route"
  auth: "JWT RS256 + RBAC router:route"
  message_format:
    type: enum [route, decompose, fallback, ping, ack]
    payload: object
  heartbeat: 30s
  max_message_size: 1048576
  rate_limit: 100 messages/min per connection

kafka_route_sensor_schema:
  topic: "gai-observe.routing.dispatch"
  consumer_group: "p1-request-router"
  auto_offset_reset: "earliest"
  max_poll_records: 50
  session_timeout_ms: 10000
  heartbeat_interval_ms: 3000
  message_schema:
    key: "request_id"
    value: "json: { request_id, intent_classification, advisor_selection, context, constraints }"
    headers:
      route_required: "boolean"
      priority: "string"
      source: "string"
```

---

## 3. Tools

| Tool ID | Name | Description | Execution Mode | Bound To ARM-04 |
|---------|------|-------------|---------------|-----------------|
| `TOOL-31` | `request_decomposer` | Split complex multi-domain requests into independent sub-tasks with clear boundaries and dependencies | Local (deterministic rules + LLM) | ✅ Primary |
| `TOOL-32` | `routing_engine` | Dispatch sub-tasks to selected advisors with full context, constraints, and routing metadata. Handle parallel and sequential routing | Local (async FastAPI + Kafka) | ✅ Primary |
| `TOOL-33` | `fallback_handler` | Generate safe fallback responses when routing fails, no advisor matches, or confidence is low. Include escalation paths | Local (template engine + LLM) | ✅ Primary |
| `TOOL-34` | `state_manager` | Manage request state across distributed routing: pending, dispatched, in_progress, completed, failed, rerouted | Local (Redis + PostgreSQL) | ✅ Primary |
| `TOOL-35` | `response_synthesizer` | Synthesize responses from multiple advisors into coherent deliverable. Resolve conflicts, merge findings, preserve provenance | Local (LLM + deterministic rules) | ✅ Primary |
| `TOOL-36` | `re_routing_engine` | Detect advisor failures and re-route to alternative advisors with preserved context and state | Local (async FastAPI) | ✅ Primary |
| `TOOL-37` | `dependency_mapper` | Map dependencies between sub-tasks: sequential, parallel, conditional, and cyclic detection | Local (graph algorithm) | ✅ Secondary |
| `TOOL-38` | `graceful_degradation` | Gradually reduce scope when resources are constrained: drop non-critical sub-tasks, use cached responses, simplify deliverables | Local (deterministic rules) | ✅ Secondary |
| `TOOL-39` | `execution_monitor` | Monitor sub-task execution: progress, latency, quality, and failure detection. Trigger alerts and re-routing | Local (Redis + Prometheus) | ✅ Primary |
| `TOOL-40` | `routing_audit_trail` | Generate complete audit trail of all routing decisions: intent, classification, confidence, selection, execution, outcome, feedback | Local (PostgreSQL + P2) | ✅ Primary |

### Tool Invocation Chain (Typical Routing)

```mermaid
sequenceDiagram
    participant ARM as ARM-04
    participant RD as request_decomposer
    participant DM as dependency_mapper
    participant RE as routing_engine
    participant SM as state_manager
    participant EM as execution_monitor
    participant RS as response_synthesizer
    participant FH as fallback_handler
    participant STM as STM (Redis)

    ARM->>STM: Create session: {session_id, request_id, start_time}
    ARM->>RD: Decompose request into sub-tasks
    RD-->>ARM: {sub_tasks: [{task_id, domain, required_capabilities, complexity}]}
    ARM->>DM: Map dependencies between sub-tasks
    DM-->>ARM: {dependency_graph: {nodes, edges, execution_order}}
    ARM->>SM: Initialize state for all sub-tasks
    SM-->>ARM: {states: [{task_id, status: pending}]}
    ARM->>RE: Dispatch sub-tasks in execution order
    RE-->>ARM: {dispatched_tasks: [{task_id, advisor_id, dispatch_time}]}
    ARM->>EM: Monitor execution
    EM-->>ARM: {progress: {completed: 2, in_progress: 3, failed: 0}}
    EM-->>ARM: {alert: {task_id: "t-003", status: failed, reason: "advisor_timeout"}}
    ARM->>RE: Re-route failed task t-003
    RE-->>ARM: {re_route: {task_id: "t-003", new_advisor_id: "D9", preserved_context: true}}
    EM-->>ARM: {progress: {completed: 5, in_progress: 0, failed: 0}}
    ARM->>RS: Synthesize responses from all advisors
    RS-->>ARM: {synthesized_response: {content, provenance, conflict_resolution}}
    ARM->>FH: Prepare fallback plan
    FH-->>ARM: {fallback_plan: {trigger_conditions, safe_response, escalation_path}}
    ARM->>STM: Write routing result + close session
```

---

## 4. Skills

| Skill ID | Name | Description | Steps | Validation | Error Handling | Bound To ARM-04 |
|----------|------|-------------|-------|------------|----------------|-----------------|
| `SKILL-16` | `RequestDecomposition` | Split complex requests into independent sub-tasks with clear boundaries | 1. Analyze intent classification. 2. Identify independent domains. 3. Define sub-task boundaries. 4. Map dependencies. 5. Estimate effort per sub-task. 6. Validate decomposition coverage. | All domains must be covered. Dependencies must be acyclic. Sub-tasks must be independently executable. | On missing domain coverage: flag gap. On cyclic dependency: break cycle with manual review trigger. | ✅ Primary |
| `SKILL-17` | `RoutingExecution` | Execute routing plan: dispatch sub-tasks, monitor execution, handle failures, re-route if needed | 1. Initialize state machine. 2. Dispatch sub-tasks in order. 3. Monitor execution. 4. Detect failures. 5. Re-route failed tasks. 6. Collect responses. 7. Update state. 8. Return result. | All sub-tasks must complete or fallback. Responses must be collected within SLA. | On advisor failure: re-route to alternative. On all alternatives exhausted: trigger fallback. On timeout: partial delivery with status. | ✅ Primary |
| `SKILL-18` | `FallbackManagement` | Generate and execute fallback strategies when routing fails | 1. Assess failure reason. 2. Select fallback strategy (degrade, safe_default, human_escalate). 3. Generate safe response. 4. Preserve context for retry. 5. Notify relevant personas. 6. Log fallback decision. | Fallback response must be safe and helpful. Escalation path must be clear. Context must be preserved. | On fallback generation failure: return generic safe response. On escalation failure: alert D5. | ✅ Primary |
| `SKILL-19` | `ContextPreparation` | Prepare and preserve context across distributed routing and sub-task execution | 1. Assemble request context. 2. Split context per sub-task. 3. Preserve provenance. 4. Maintain state across handoffs. 5. Validate context freshness. | Context must be complete for each sub-task. Provenance must be tracked. State must be consistent. | On context loss: reconstruct from LTM. On stale context: flag freshness. | ✅ Primary |
| `SKILL-20` | `FeedbackCollection` | Collect and integrate post-routing feedback to improve future routing decisions | 1. Track routing outcome per sub-task. 2. Compare predicted vs actual execution. 3. Update routing heuristics. 4. Write to LTM learning queue. 5. Trigger periodic model retraining. | Feedback must have outcome and request_id. | On missing feedback: queue reminder. On outcome mismatch: flag for review. | ✅ Secondary |

---

## 5. Plugins

| Plugin ID | Name | Type | Config | Version | Dependencies | Bound To ARM-04 |
|-----------|------|------|--------|---------|--------------|-----------------|
| `PLUGIN-28` | `Context_Preserver` | Cross-Request Context Manager (MCP) | `CONTEXT_PRESERVER_TTL`, `CONTEXT_PRESERVER_MAX_CONTEXT_SIZE` | 1.0.0 | Redis >= 7.0, pydantic v2 | ✅ Primary |
| `PLUGIN-29` | `State_Manager` | Request State Machine (Internal) | `STATE_MANAGER_PG_URL`, `STATE_MANAGER_REDIS_URL` | 1.0.0 | PostgreSQL >= 15, Redis >= 7.0, asyncpg | ✅ Primary |
| `PLUGIN-30` | `Fallback_Defaults` | Fallback Template Engine (Local) | `FALLBACK_TEMPLATES_PATH`, `FALLBACK_DEFAULT_LANGUAGE` | 1.0.0 | Jinja2 >= 3.1, pydantic v2, markdown-it-py | ✅ Primary |
| `PLUGIN-31` | `MemoryFabric` | Context Persistence (MCP) | `MEMORYFABRIC_REDIS_URL`, `MEMORYFABRIC_PG_URL` | 1.0.0 | Redis >= 7.0, PostgreSQL >= 15, pgvector, asyncpg | ✅ Primary |
| `PLUGIN-32` | `RouterBrain` | Platform Arm (Internal FastAPI) | `ROUTERBRAIN_URL`, `ROUTERBRAIN_API_KEY` | 1.0.0 | FastAPI >= 0.104.0, Pydantic v2 | ✅ Secondary |
| `PLUGIN-33` | `Feedback_Loop` | Feedback Integration (Internal) | `FEEDBACK_LOOP_KAFKA_TOPIC`, `FEEDBACK_LOOP_BATCH_SIZE` | 1.0.0 | Kafka, PostgreSQL >= 15, pydantic v2 | ✅ Secondary |
| `PLUGIN-34` | `MDO_Connector` | Multi-Domain Orienter (Internal API) | `MDO_URL`, `MDO_API_KEY`, `MDO_CACHE_TTL` | 1.0.0 | FastAPI >= 0.104.0, Pydantic v2, Redis | ✅ Secondary |
| `PLUGIN-35` | `Budget_Guard` | Budget Enforcement (Local) | `BUDGET_GUARD_MONTHLY_CEILING`, `BUDGET_GUARD_ALERT_THRESHOLD` | 1.0.0 | PostgreSQL >= 15, Redis >= 7.0, pydantic v2 | ✅ Secondary |
| `PLUGIN-36` | `Sensorium` | Multi-Modal Ingest (Local + MCP) | `SENSORIUM_IMAGE_MODEL`, `SENSORIUM_VOICE_MODEL` | 1.0.0 | ONNX Runtime, Pillow, librosa, pydantic v2 | ✅ Secondary |

```yaml
plugin_configs:
  Context_Preserver:
    id: PLUGIN-28
    redis:
      url: "redis://redis:6379/1"
      ttl: 86400
    max_context_size: 1048576
    timeout_ms: 500

  State_Manager:
    id: PLUGIN-29
    postgres:
      url: "postgresql+asyncpg://user:pass@postgres:5432/gai_observe"
    redis:
      url: "redis://redis:6379/2"
    timeout_ms: 1000

  Fallback_Defaults:
    id: PLUGIN-30
    local_path: "/opt/gai-observe/plugins/fallback_defaults"
    templates_path: "/templates/fallbacks"
    default_language: "en"
    supported_languages: ["en", "zh", "es", "de", "fr"]
    timeout_ms: 2000

  MemoryFabric:
    id: PLUGIN-31
    redis:
      url: "redis://redis:6379/0"
      prefix: "p1:mf:"
    postgres:
      url: "postgresql+asyncpg://user:pass@postgres:5432/gai_observe"
      vector_dim: 128
    timeout_ms: 2000

  RouterBrain:
    id: PLUGIN-32
    container:
      image: "gai-observe/routerbrain:1.0.0"
      ports: ["8001:8001"]
    mcp_endpoint: "http://routerbrain:8001/v1/"
    timeout_ms: 5000

  Feedback_Loop:
    id: PLUGIN-33
    kafka:
      topic: "gai-observe.routing.feedback"
      producer_config:
        acks: "all"
        retries: 3
    batch_size: 100
    flush_interval_ms: 5000

  MDO_Connector:
    id: PLUGIN-34
    container:
      image: "gai-observe/mdo:1.0.0"
      ports: ["8002:8002"]
    mcp_endpoint: "http://mdo:8002/v1/"
    timeout_ms: 3000

  Budget_Guard:
    id: PLUGIN-35
    local_path: "/opt/gai-observe/plugins/budget_guard"
    monthly_ceiling_usd: 50000
    alert_threshold: 0.80
    fail_closed_threshold: 1.00
    ledger_every_call: true
    timeout_ms: 100

  Sensorium:
    id: PLUGIN-36
    local_path: "/opt/gai-observe/plugins/sensorium"
    models:
      image: "clip-vit-base-patch32"
      voice: "whisper-base"
    max_file_size: 10485760
    timeout_ms: 10000
```

---

## 6. Memory

### 6.1 STM — Active Routing Session Cache

```json
{
  "turn_id": "turn-p1-arm04-20260628-001",
  "timestamp": "2026-06-28T12:00:47Z",
  "persona_id": "P1",
  "arm_id": "ARM-04",
  "request_id": "req-20260628-001",
  "customer_id_hash": "sha256:abc123...",
  "sub_tasks": [
    { "task_id": "t-001", "domain": "G7", "advisor_id": "G7", "status": "completed", "dispatch_time": "2026-06-28T12:00:48Z", "completion_time": "2026-06-28T12:02:00Z" },
    { "task_id": "t-002", "domain": "D9", "advisor_id": "D9", "status": "completed", "dispatch_time": "2026-06-28T12:00:48Z", "completion_time": "2026-06-28T12:03:30Z" },
    { "task_id": "t-003", "domain": "D2", "advisor_id": "D2", "status": "completed", "dispatch_time": "2026-06-28T12:00:48Z", "completion_time": "2026-06-28T12:01:15Z" }
  ],
  "routing_state": "completed",
  "synthesized_response": {
    "status": "delivered",
    "content_summary": "Architecture migration plan + security compliance roadmap + implementation timeline",
    "provenance": ["t-001:G7", "t-002:D9", "t-003:D2"]
  },
  "fallback_plan": {
    "triggered": false,
    "reason": null,
    "escalation_path": "human_project_manager"
  },
  "confidence": 0.90,
  "confidence_source": "ensemble",
  "tags": ["multi_domain", "synthesized", "completed"],
  "ttl_active_seconds": 86400,
  "ttl_recent_seconds": 604800
}
```

### 6.2 LTM — Routing History Database

```json
{
  "fact_id": "fact-20260628-004",
  "category": "routing_execution",
  "key": "route_req_20260628_001",
  "value": {
    "request_id": "req-20260628-001",
    "sub_tasks": [
      { "task_id": "t-001", "domain": "G7", "advisor_id": "G7", "status": "completed", "outcome": "success", "latency_ms": 72000 },
      { "task_id": "t-002", "domain": "D9", "advisor_id": "D9", "status": "completed", "outcome": "success", "latency_ms": 102000 },
      { "task_id": "t-003", "domain": "D2", "advisor_id": "D2", "status": "completed", "outcome": "success", "latency_ms": 27000 }
    ],
    "synthesis_status": "completed",
    "fallback_triggered": false,
    "reroute_count": 0,
    "total_latency_ms": 105000,
    "customer_satisfaction": 0.95,
    "routing_history": [
      { "timestamp": "2026-06-28T12:00:47Z", "event": "dispatch", "details": {} },
      { "timestamp": "2026-06-28T12:03:52Z", "event": "synthesis_complete", "details": {} }
    ]
  },
  "source": "ARM-04-routing_engine",
  "timestamp": "2026-06-28T12:03:52Z",
  "confidence": 0.90,
  "expiry": "2027-06-28T00:00:00Z",
  "customer_id_hash": "sha256:abc123...",
  "request_id": "req-20260628-001",
  "domain_tags": ["G7", "D9", "D2"],
  "ledger_hash": "sha256:ledger345..."
}
```

### 6.3 EM — Routing Session Record

```json
{
  "session_id": "session-20260628-004",
  "customer_id_hash": "sha256:abc123...",
  "persona_id": "P1",
  "arm_id": "ARM-04",
  "start_time": "2026-06-28T12:00:47Z",
  "end_time": "2026-06-28T12:03:52Z",
  "routing_steps": ["decompose", "map_dependencies", "dispatch", "monitor", "synthesize", "fallback_check"],
  "tools_used": ["TOOL-31", "TOOL-32", "TOOL-34", "TOOL-35", "TOOL-36", "TOOL-39", "TOOL-40"],
  "skills_used": ["SKILL-16", "SKILL-17", "SKILL-18", "SKILL-19"],
  "plugins_used": ["PLUGIN-28", "PLUGIN-29", "PLUGIN-30", "PLUGIN-31"],
  "routing_result": { "status": "completed", "sub_tasks_completed": 3, "reroutes": 0, "fallback_triggered": false },
  "confidence": 0.90,
  "confidence_source": "ensemble",
  "calibration_gap": 0.02,
  "embedding": [0.20, -0.35, 0.82, ...],
  "compression_ratio": 0.10,
  "ledger_hash": "sha256:ledger345..."
}
```

---

## 7. Actuators

| Output ID | Name | Format | Destination | Generation Trigger | Arm Binding |
|-----------|------|--------|-------------|-------------------|-------------|
| `ACT-04-A` | `routing_result_json` | JSON (Pydantic v2) | `/v1/route/dispatch` response | Every routing | ARM-04 |
| `ACT-04-B` | `fallback_response_markdown` | Markdown + JSON | Customer API / Human escalation | When fallback triggered | ARM-04 |
| `ACT-04-C` | `synthesized_response_json` | JSON | Customer API / Dashboard | When synthesis complete | ARM-04 |
| `ACT-04-D` | `routing_audit_trail_json` | JSON | P2 PostgreSQL / Dashboard | Every routing | ARM-04 |
| `ACT-04-E` | `websocket_push` | JSON | Customer WebSocket | Real-time status updates | ARM-04 |
| `ACT-04-F` | `kafka_event` | JSON (Avro) | `gai-observe.routing.completed` | Every routing | ARM-04 |
| `ACT-04-G` | `ledger_entry` | Hash-chained record | P2 PostgreSQL | Every routing | ARM-04 |
| `ACT-04-H` | `mcp_invoke` | JSON-RPC | MCP server | When advisor invoked | ARM-04 |
| `ACT-04-I` | `eventbus_publish` | CloudEvents | Internal event bus | Every routing | ARM-04 |
| `ACT-04-J` | `webhook_dispatch` | JSON | Customer callback URL | On completion or failure | ARM-04 |
| `ACT-04-K` | `cli_output` | Markdown + JSON | Terminal | On CLI invocation | ARM-04 |
| `ACT-04-L` | `file_write` | JSON / YAML | Filesystem / S3 | On batch routing | ARM-04 |

```yaml
actuator_schemas:
  routing_result_json:
    request_id: string
    customer_id_hash: string
    sub_tasks: array
      - task_id: string
        domain: string
        advisor_id: string
        status: enum [pending, dispatched, in_progress, completed, failed, rerouted]
        dispatch_time: ISO-8601
        completion_time: ISO-8601 (nullable)
        response_summary: string (nullable)
    synthesized_response: object
    fallback_triggered: boolean
    fallback_reason: string (nullable)
    confidence: float
    confidence_source: string
    processing_time_ms: int
    ledger_hash: string
```

---

## 8. Circuit Breaker

```yaml
circuit_breaker:
  name: "arm_04_cb"
  thresholds:
    consecutive_failures: 5
    failure_rate: 0.25
    slow_call_rate: 0.50
    slow_call_duration_ms: 10000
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
      status: "failed"
      sub_tasks: []
      synthesized_response: null
      fallback_triggered: true
      fallback_reason: "circuit_breaker_open"
      confidence: 0.20
      confidence_source: "fallback"
      message: "Routing service temporarily unavailable. Request has been queued for human review."
    dlq_topic: "p1.arm04.fallback"
    alert: "D5 SRE Commander + G1 The Arbiter"
```

---

## 9. Error Handler

| Error Scenario | Strategy | Retry | Fallback | Escalate | Compensate | Log |
|----------------|----------|-------|----------|----------|------------|-----|
| **Decomposition failure** | Retry with relaxed rules | 2× | Single-task routing | If complexity > critical: alert G1 | N/A | Error + request to P2 |
| **Advisor dispatch failure** | Retry with alternative advisor | 3×, base 100ms, max 2s | Safe default with alternatives | If all alternatives exhausted: alert D5 | Notify downstream of cancellation | Dispatch error to P2 |
| **Sub-task timeout** | Retry with extended timeout | 1× | Partial synthesis with completed tasks | If critical task failed: alert G1 | Cancel timed-out task | Timeout event to P2 |
| **Synthesis failure** | Retry with simplified synthesis | 2× | Concatenate responses without synthesis | If synthesis critical: alert G1 | N/A | Synthesis error to P2 |
| **State manager failure** | Retry with in-memory state | 3× | In-memory state (max 1000 items) | If cache full: alert D5 | N/A | State error to P2 |
| **Re-routing exhausted** | Stop | 0 | Safe default with human escalation | Alert D5 + G1 | Notify customer of delay | Re-routing failure to P2 |
| **Circuit breaker open** | Stop | 0 | Safe default response | Alert D5 + G1 | N/A | CB state to P2 |
| **Auth failure** | Abort | 0 | N/A | Alert G1 + D5 immediately | N/A | Security event to P2 |
| **Rate limit exceeded** | Retry after cooldown | 3× with jitter | Queue to async processor | If queue full: alert D5 | N/A | Rate limit event to P2 |
| **Budget exceeded** | Fail-closed | 0 | Safe default with budget message | Alert G1 + D5 | Cancel pending dispatches | Budget event to P2 |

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
    degrade_order: ["full_routing → partial_routing → single_advisor → safe_default"]
    safe_default:
      status: "failed"
      sub_tasks: []
      synthesized_response: null
      fallback_triggered: true
      fallback_reason: "service_unavailable"
      confidence: 0.20
      confidence_source: "fallback"
  escalate:
    conditions:
      - "decomposition failure"
      - "all advisors unavailable"
      - "re-routing exhausted"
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
      - "cancel pending advisor dispatches"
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
| Multi-domain decomposition needed | G3 The Synthesist | `p1_to_g3_knowledge_v1` | {request_id, domains, sub_tasks, dependencies} | G3 returns decomposition suggestions within 5s |
| High-stakes routing failure | G1 The Arbiter | `p1_to_g1_governance_v1` | {request_id, intent, failed_sub_tasks, impact_assessment} | G1 returns binding decision within 48h |
| Every routing event | P2 Ledger Keeper | `p1_to_p2_ledger_v1` | {session_id, request_id, routing_hash, timestamp, sub_tasks, outcomes} | P2 returns ledger_hash within 10s |
| Low-confidence routing (confidence < 0.50) | P3 Hallucination Guard | `p1_to_p3_hallucination_v1` | {request_id, routing_decision, sub_tasks, confidence} | P3 returns verification verdict within 10s |
| Post-routing feedback collected | D8 Experience Designer | `p1_to_d8_experience_v1` | {request_id, routing_outcome, customer_satisfaction, ux_notes} | D8 returns experience feedback within 24h |
| Routing failure / fallback | P2 Ledger Keeper | `p1_to_p2_ledger_v1` | {session_id, request_id, error_type, fallback_action, affected_sub_tasks} | P2 returns ledger_hash within 10s |

```yaml
persona_delegation:
  trigger_rules:
    - rule_id: "R-DELEGATE-18"
      condition: "sub_tasks.length > 1 AND complexity == 'HIGH'"
      target: "G3"
      hook: "p1_to_g3_knowledge_v1"
      priority: "high"
      timeout_ms: 5000
    - rule_id: "R-DELEGATE-19"
      condition: "routing_failed AND impact == 'critical'"
      target: "G1"
      hook: "p1_to_g1_governance_v1"
      priority: "critical"
      timeout_ms: 60000
    - rule_id: "R-DELEGATE-20"
      condition: "always"
      target: "P2"
      hook: "p1_to_p2_ledger_v1"
      priority: "mandatory"
      timeout_ms: 10000
    - rule_id: "R-DELEGATE-21"
      condition: "confidence < 0.50"
      target: "P3"
      hook: "p1_to_p3_hallucination_v1"
      priority: "high"
      timeout_ms: 10000
    - rule_id: "R-DELEGATE-22"
      condition: "routing_completed AND feedback_available"
      target: "D8"
      hook: "p1_to_d8_experience_v1"
      priority: "normal"
      timeout_ms: 86400000

  escalation_conditions:
    - condition: "all_delegations_failed"
      action: "safe_default_response + alert D5 + alert G1"
      timeout_ms: 30000
    - condition: "G1_deferred"
      action: "continue with fallback + re-trigger in 7 days"
      timeout_ms: 604800000
    - condition: "P3_rejects_routing"
      action: "re-route with expanded context + alert G1"
      timeout_ms: 30000

  handoff_protocol:
    - step: "prepare_context_pack"
      source: "ARM-04"
      action: "Assemble routing context, sub-tasks, state, confidence scores, and provenance"
      format: "JSON (Pydantic v2)"
    - step: "fire_hook"
      source: "ARM-04"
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
      target: "ARM-04"
      action: "Incorporate result into routing state"
      required: false

  return_policy:
    - target: "G3"
      expected_return: "decomposition_suggestions"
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
```

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team  
**Classification:** Internal — Platform Critical  
**Next Review:** 2026-07-28
