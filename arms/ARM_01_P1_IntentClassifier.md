# ARM-01 — Intent Classifier
## Primary Agentic Arm | Persona P1 — The Router

**Arm ID:** `ARM-01`  
**Classification:** Primary — Hot Path  
**Status:** Draft  
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`  
**Persona:** `PERSONA_P1_The_Router.md`

---

## 1. Identity

```yaml
arm_identity:
  id: ARM-01
  name: "intent_classifier"
  persona_id: "P1"
  version: "1.0.0"
  tier: "primary"
  persona: "P1 The Router"
  purpose: >
    Classify customer intent across all input modalities (text, voice, image, structured data).
    Map plain-language requests to advisor domains, sub-domains, complexity levels, urgency scores,
    and constraint extractions. Produce a structured IntentClassification that drives downstream
    advisor selection, council composition, and request routing. Every classification includes
    confidence scores and source attribution.
  invocation_frequency: "~10,000/day"
  max_parallel_executions: 16
  default_timeout_seconds: 5
  sla_target_ms: 500
  auth_required: true
  rbac_scope: ["router:classify", "router:multimodal", "router:batch"]
```

---

## 2. Sensors

| Sensor ID | Name | Type | Trigger | Filter | Arm Action | Handler Module |
|-----------|------|------|---------|--------|------------|---------------|
| `SENS-01-A` | `rest_classify_sensor` | REST | POST `/v1/route/classify` | Valid JWT + RBAC `router:classify` | Run ARM-01 intent classification | `sensors.rest_handler` |
| `SENS-01-B` | `websocket_stream_sensor` | WebSocket | Real-time message stream on `/ws/p1/intent` | Valid JWT + rate limit | Run ARM-01 streaming classification | `sensors.websocket_handler` |
| `SENS-01-C` | `cli_batch_sensor` | CLI | `gai-observe route classify --file <path>` | Filesystem auth + RBAC | Run ARM-01 batch classification | `sensors.cli_handler` |
| `SENS-01-D` | `file_watcher_sensor` | File watcher | New `.json` in `/incoming/routing/requests/` | File pattern match + checksum | Run ARM-01 file-based classification | `sensors.file_handler` |
| `SENS-01-E` | `kafka_request_sensor` | Kafka | Consumer on `gai-observe.routing.requests` | Message header `intent_required=true` | Run ARM-01 kafka-triggered classification | `sensors.kafka_handler` |
| `SENS-01-F` | `cross_persona_hook_sensor` | Hook | `d4_to_p1_context_request_v1` | D4 requests intent context enrichment | Run ARM-01 context enrichment | `sensors.hook_handler` |

### Sensor Event Schemas

```yaml
rest_sensor_schema:
  method: POST
  path: /v1/route/classify
  headers:
    Authorization: "Bearer <JWT>"
    Content-Type: "application/json"
    X-Request-ID: "uuid-v4"
  body:
    request_id: { type: string, format: uuid, required: true }
    customer_id: { type: string, required: true }
    request_payload: { type: object, required: true }
    request_type: { type: enum, values: [text, voice, image, structured, multimodal], required: true }
    context: { type: object, required: false }
    constraints: { type: object, required: false }
    priority: { type: enum, values: [critical, high, normal, low], default: normal }
    preferred_advisors: { type: array, items: string, required: false }
    excluded_advisors: { type: array, items: string, required: false }
  response:
    200:
      intent_classification: object
      confidence: { type: float, range: [0.0, 1.0] }
      confidence_source: string
      processing_time_ms: int
    429: { error: "Rate limit exceeded" }
    503: { error: "Circuit breaker open" }

websocket_sensor_schema:
  connection: "wss://api.gai-observe.online/ws/p1/intent"
  auth: "JWT RS256 + RBAC router:classify"
  message_format:
    type: enum [classify, ping, ack]
    payload: object
  heartbeat: 30s
  max_message_size: 1048576
  rate_limit: 100 messages/min per connection

cli_sensor_schema:
  command: "gai-observe route classify"
  flags:
    --file: "Path to JSON request file"
    --output: "Output format: json | markdown | yaml"
    --multimodal: "Enable image/voice parsing"
    --timeout: "Per-request timeout in seconds (default: 5)"
  exit_codes:
    0: "Success"
    1: "Classification error"
    2: "Invalid input"
    3: "Timeout"
    4: "Circuit breaker open"

file_watcher_schema:
  watch_path: "/incoming/routing/requests/"
  pattern: "*.json"
  recursive: false
  debounce_ms: 500
  max_file_size: 10485760
  on_create: "classify_and_route"
  on_modify: "ignore"
  on_delete: "ignore"
  lock_file: ".processing"

kafka_sensor_schema:
  topic: "gai-observe.routing.requests"
  consumer_group: "p1-intent-classifier"
  auto_offset_reset: "earliest"
  max_poll_records: 100
  session_timeout_ms: 10000
  heartbeat_interval_ms: 3000
  message_schema:
    key: "customer_id"
    value: "json: { request_id, request_payload, request_type, context, constraints }"
    headers:
      intent_required: "boolean"
      priority: "string"
      source: "string"
```

---

## 3. Tools

| Tool ID | Name | Description | Execution Mode | Bound To ARM-01 |
|---------|------|-------------|---------------|-----------------|
| `TOOL-01` | `intent_classifier` | Domain classification, sub-domain identification, complexity assessment, urgency scoring, constraint extraction using NLU + deterministic rules | Hybrid (deterministic + LLM) | ✅ Primary |
| `TOOL-02` | `multimodal_parser` | Parse text, voice, image, structured data into unified intent representation. Extract entities, sentiment, and visual cues from images | Local (Python + Pydantic v2 + ONNX) | ✅ Primary |
| `TOOL-03` | `context_assembler` | Gather relevant history, previous interactions, knowledge base entries, and constraints from memory layers | Local (async PostgreSQL + Redis) | ✅ Primary |
| `TOOL-04` | `confidence_scorer` | Calculate Bayesian, frequentist, and ML-based confidence scores for classification results | Local (Python + scikit-learn) | ✅ Secondary |
| `TOOL-05` | `nlu_engine` | Natural language understanding pipeline: tokenization, entity recognition, dependency parsing, coreference resolution, sentiment analysis | Local (spaCy + transformers) | ✅ Primary |
| `TOOL-06` | `domain_mapper` | Map extracted entities and intent signals to advisor domain taxonomy (G1-G7, D1-D9, P1-P3) | Local (Pydantic v2 + JSON) | ✅ Primary |
| `TOOL-07` | `complexity_assessor` | Assess request complexity: single-domain, multi-domain, simple, medium, high, critical. Count required capabilities | Local (deterministic rules) | ✅ Primary |
| `TOOL-08` | `urgency_detector` | Detect urgency signals: explicit deadlines, customer complaints, production incidents, regulatory deadlines | Local (rule-based + LLM) | ✅ Primary |
| `TOOL-09` | `constraint_extractor` | Extract budget, timeline, compliance, privacy, and technical constraints from request text | Local (regex + LLM) | ✅ Primary |
| `TOOL-10` | `feedback_collector` | Collect post-routing feedback to improve future classification accuracy | Local (PostgreSQL) | ✅ Secondary |

### Tool Invocation Chain (Typical Classification)

```mermaid
sequenceDiagram
    participant ARM as ARM-01
    participant MP as multimodal_parser
    participant NLU as nlu_engine
    participant DM as domain_mapper
    participant CA as complexity_assessor
    participant UD as urgency_detector
    participant CE as constraint_extractor
    participant IC as intent_classifier
    participant CS as confidence_scorer
    participant STM as STM (Redis)

    ARM->>STM: Create session: {session_id, request_id, start_time}
    ARM->>MP: Parse request_payload (text/voice/image/structured)
    MP-->>ARM: Unified representation: {text, entities, sentiment, visual_cues}
    ARM->>NLU: Run NLU pipeline on unified text
    NLU-->>ARM: {tokens, entities, dependencies, coreferences, sentiment}
    ARM->>DM: Map entities to advisor domain taxonomy
    DM-->>ARM: {primary_domain, secondary_domains, tertiary_domains}
    ARM->>CA: Assess complexity
    CA-->>ARM: {complexity_level, capability_count, estimated_effort}
    ARM->>UD: Detect urgency
    UD-->>ARM: {urgency_level, urgency_signals, deadline}
    ARM->>CE: Extract constraints
    CE-->>ARM: {budget, timeline, compliance, privacy, technical}
    ARM->>IC: Classify intent with all signals
    IC-->>ARM: {intent_class, sub_domains, required_capabilities}
    ARM->>CS: Score confidence
    CS-->>ARM: {confidence, confidence_source, calibration_gap}
    ARM->>STM: Write classification result + close session
```

---

## 4. Skills

| Skill ID | Name | Description | Steps | Validation | Error Handling | Bound To ARM-01 |
|----------|------|-------------|-------|------------|----------------|-----------------|
| `SKILL-01` | `IntentClassification` | Classify customer intent into structured taxonomy with domain, sub-domain, complexity, urgency, and constraints | 1. Parse input modality. 2. Extract entities and signals. 3. Map to domain taxonomy. 4. Assess complexity. 5. Detect urgency. 6. Extract constraints. 7. Produce IntentClassification object. 8. Score confidence. | Intent class must map to valid domain. Complexity must be in [simple, medium, high, critical]. Urgency must be in [low, medium, high, critical]. Confidence must be in [0.0, 1.0]. | On parse failure: retry with relaxed parser. On domain mismatch: flag for human review. On low confidence: trigger fallback. | ✅ Primary |
| `SKILL-02` | `ContextPreparation` | Gather relevant history, previous interactions, and knowledge base entries to enrich classification context | 1. Query STM for recent sessions. 2. Query LTM for customer history. 3. Query EM for pattern matches. 4. Assemble context pack. 5. Validate provenance. | Context must be from verified sources. Provenance tags required. | On missing history: proceed with empty context. On stale context: flag freshness. | ✅ Primary |
| `SKILL-03` | `MultiModalParsing` | Parse multi-modal inputs (text, voice, image, structured) into unified intent representation | 1. Detect input modality. 2. Apply modality-specific parser. 3. Extract entities and signals. 4. Normalize to unified representation. 5. Validate schema. | Unified representation must match schema. Entities must have type and confidence. | On unsupported modality: return error with supported list. On parse failure: fallback to text extraction. | ✅ Primary |
| `SKILL-04` | `CostOptimization` | Optimize classification pipeline for cost and latency under budget constraints | 1. Check budget guard. 2. Select model tier based on complexity. 3. Cache frequent classifications. 4. Batch similar requests. 5. Monitor cost per request. | Cost per request must not exceed budget. Latency must meet SLA. | On budget exceeded: downgrade model tier. On latency exceeded: return partial result. | ✅ Secondary |
| `SKILL-05` | `FeedbackCollection` | Collect and integrate post-routing feedback to improve classification accuracy | 1. Track routing outcome. 2. Compare predicted vs actual advisor fit. 3. Update confidence calibration. 4. Write to LTM learning queue. 5. Trigger periodic model retraining. | Feedback must have outcome and request_id. | On missing feedback: queue reminder. On outcome mismatch: flag for review. | ✅ Secondary |

---

## 5. Plugins

| Plugin ID | Name | Type | Config | Version | Dependencies | Bound To ARM-01 |
|-----------|------|------|--------|---------|--------------|-----------------|
| `PLUGIN-01` | `RouterBrain` | Platform Arm (Internal FastAPI) | `ROUTERBRAIN_URL`, `ROUTERBRAIN_API_KEY`, `ROUTERBRAIN_MODEL_TIER` | 1.0.0 | FastAPI >= 0.104.0, Pydantic v2, Redis | ✅ Primary |
| `PLUGIN-02` | `NLU_Engine` | NLP Pipeline (Local) | `NLU_MODEL_PATH`, `TRANSFORMERS_CACHE`, `SPACY_MODEL` | 1.0.0 | spaCy >= 3.7, transformers >= 4.35, torch >= 2.1 | ✅ Primary |
| `PLUGIN-03` | `Sensorium` | Multi-Modal Ingest (Local + MCP) | `SENSORIUM_IMAGE_MODEL`, `SENSORIUM_VOICE_MODEL`, `SENSORIUM_MAX_FILE_SIZE` | 1.0.0 | ONNX Runtime, Pillow, librosa, pydantic v2 | ✅ Primary |
| `PLUGIN-04` | `MultiModal_Ingest` | Multi-Modal Parser (Local) | `MULTIMODAL_TEMP_DIR`, `MULTIMODAL_MAX_DIMENSIONS` | 1.0.0 | Pillow >= 10.0, pydantic v2, aiofiles | ✅ Primary |
| `PLUGIN-05` | `MemoryFabric` | Context Persistence (MCP) | `MEMORYFABRIC_REDIS_URL`, `MEMORYFABRIC_PG_URL` | 1.0.0 | Redis >= 7.0, PostgreSQL >= 15, pgvector, asyncpg | ✅ Primary |
| `PLUGIN-06` | `Bayesian_Classifier` | Probabilistic Classifier (Local) | `BAYESIAN_PRIOR_DB`, `BAYESIAN_UPDATE_RATE` | 1.0.0 | numpy >= 1.24, scikit-learn >= 1.3, pydantic v2 | ✅ Secondary |
| `PLUGIN-07` | `ML_Router` | ML-Based Routing Model (Local) | `MLROUTER_MODEL_PATH`, `MLROUTER_INFERENCE_BATCH_SIZE` | 1.0.0 | onnxruntime >= 1.16, pydantic v2, numpy >= 1.24 | ✅ Secondary |
| `PLUGIN-08` | `Context_Preserver` | Cross-Request Context Manager (MCP) | `CONTEXT_PRESERVER_TTL`, `CONTEXT_PRESERVER_MAX_CONTEXT_SIZE` | 1.0.0 | Redis >= 7.0, pydantic v2 | ✅ Primary |
| `PLUGIN-09` | `State_Manager` | Request State Machine (Internal) | `STATE_MANAGER_PG_URL`, `STATE_MANAGER_REDIS_URL` | 1.0.0 | PostgreSQL >= 15, Redis >= 7.0, asyncpg | ✅ Primary |

```yaml
plugin_configs:
  RouterBrain:
    id: PLUGIN-01
    container:
      image: "gai-observe/routerbrain:1.0.0"
      ports: ["8001:8001"]
      environment:
        ROUTERBRAIN_API_KEY: "${ROUTERBRAIN_API_KEY}"
        ROUTERBRAIN_MODEL_TIER: "${ROUTERBRAIN_MODEL_TIER:-balanced}"
    mcp_endpoint: "http://routerbrain:8001/v1/"
    timeout_ms: 5000
    retry:
      max: 3
      backoff: exponential
    circuit_breaker:
      threshold: 5
      fallback: "deterministic_rule_classifier"

  NLU_Engine:
    id: PLUGIN-02
    local_path: "/opt/gai-observe/plugins/nlu_engine"
    models:
      spacy: "en_core_web_trf"
      transformers: "sentence-transformers/all-MiniLM-L6-v2"
    timeout_ms: 2000
    retry:
      max: 2
      backoff: fixed

  Sensorium:
    id: PLUGIN-03
    local_path: "/opt/gai-observe/plugins/sensorium"
    models:
      image: "clip-vit-base-patch32"
      voice: "whisper-base"
    max_file_size: 10485760
    timeout_ms: 10000

  MultiModal_Ingest:
    id: PLUGIN-04
    local_path: "/opt/gai-observe/plugins/multimodal_ingest"
    temp_dir: "/tmp/multimodal"
    max_dimensions: [4096, 4096]
    timeout_ms: 5000

  MemoryFabric:
    id: PLUGIN-05
    redis:
      url: "redis://redis:6379/0"
      prefix: "p1:mf:"
    postgres:
      url: "postgresql+asyncpg://user:pass@postgres:5432/gai_observe"
      vector_dim: 128
    timeout_ms: 2000

  Bayesian_Classifier:
    id: PLUGIN-06
    local_path: "/opt/gai-observe/plugins/bayesian_classifier"
    prior_db: "/data/priors.json"
    update_rate: 0.01
    timeout_ms: 500

  ML_Router:
    id: PLUGIN-07
    local_path: "/opt/gai-observe/plugins/ml_router"
    model_path: "/models/router_v1.onnx"
    inference_batch_size: 16
    timeout_ms: 200

  Context_Preserver:
    id: PLUGIN-08
    redis:
      url: "redis://redis:6379/1"
      ttl: 86400
    max_context_size: 1048576
    timeout_ms: 500

  State_Manager:
    id: PLUGIN-09
    postgres:
      url: "postgresql+asyncpg://user:pass@postgres:5432/gai_observe"
    redis:
      url: "redis://redis:6379/2"
    timeout_ms: 1000
```

---

## 6. Memory

### 6.1 STM — Active Classification Session Cache

```json
{
  "turn_id": "turn-p1-arm01-20260628-001",
  "timestamp": "2026-06-28T12:00:00Z",
  "persona_id": "P1",
  "arm_id": "ARM-01",
  "request_id": "req-20260628-001",
  "customer_id_hash": "sha256:abc123...",
  "request_type": "text",
  "intent_classification": {
    "primary_domain": "G7",
    "secondary_domains": ["D9", "D2"],
    "tertiary_domains": ["G1"],
    "sub_domains": ["architecture_migration", "microservices", "security_compliance", "hipaa"],
    "complexity": "HIGH",
    "urgency": "HIGH",
    "constraints": {
      "budget_usd": 45000,
      "timeline_weeks": 12,
      "compliance": ["HIPAA"],
      "privacy_level": "phi"
    },
    "required_capabilities": ["architecture_design", "security_review", "implementation", "delivery_planning", "compliance_certification"]
  },
  "confidence": 0.91,
  "confidence_source": "ensemble",
  "tags": ["microservices", "hipaa", "migration", "high_complexity"],
  "ttl_active_seconds": 86400,
  "ttl_recent_seconds": 604800
}
```

### 6.2 LTM — Intent Classification Database

```json
{
  "fact_id": "fact-20260628-001",
  "category": "intent_classification",
  "key": "microservices_migration_hipaa_q3",
  "value": {
    "primary_domain": "G7",
    "secondary_domains": ["D9", "D2"],
    "sub_domains": ["architecture_migration", "microservices", "security_compliance", "hipaa"],
    "complexity": "HIGH",
    "urgency": "HIGH",
    "required_capabilities": ["architecture_design", "security_review", "implementation", "delivery_planning", "compliance_certification"],
    "classification_history": [
      { "timestamp": "2026-06-28T12:00:00Z", "confidence": 0.91, "classifier_version": "1.0.0" }
    ]
  },
  "source": "ARM-01-intent_classifier",
  "timestamp": "2026-06-28T12:00:00Z",
  "confidence": 0.91,
  "expiry": "2027-06-28T00:00:00Z",
  "customer_id_hash": "sha256:abc123...",
  "request_id": "req-20260628-001",
  "domain_tags": ["G7", "D9", "D2", "G1"],
  "ledger_hash": "sha256:ledger456..."
}
```

### 6.3 EM — Classification Session Record

```json
{
  "session_id": "session-20260628-001",
  "customer_id_hash": "sha256:abc123...",
  "persona_id": "P1",
  "arm_id": "ARM-01",
  "start_time": "2026-06-28T12:00:00Z",
  "end_time": "2026-06-28T12:00:45Z",
  "request_type": "text",
  "classification_steps": ["parse", "nlu", "domain_map", "complexity_assess", "urgency_detect", "constraint_extract", "classify", "score"],
  "tools_used": ["TOOL-01", "TOOL-02", "TOOL-03", "TOOL-05", "TOOL-06", "TOOL-07", "TOOL-08", "TOOL-09"],
  "skills_used": ["SKILL-01", "SKILL-02", "SKILL-03"],
  "plugins_used": ["PLUGIN-01", "PLUGIN-02", "PLUGIN-03", "PLUGIN-04", "PLUGIN-05"],
  "intent_result": { "primary_domain": "G7", "complexity": "HIGH", "urgency": "HIGH" },
  "confidence": 0.91,
  "confidence_source": "ensemble",
  "calibration_gap": 0.03,
  "embedding": [0.12, -0.45, 0.89, ...],
  "compression_ratio": 0.12,
  "ledger_hash": "sha256:ledger456..."
}
```

---

## 7. Actuators

| Output ID | Name | Format | Destination | Generation Trigger | Arm Binding |
|-----------|------|--------|-------------|-------------------|-------------|
| `ACT-01-A` | `intent_classification_json` | JSON (Pydantic v2) | `/v1/route/classify` response | Every classification | ARM-01 |
| `ACT-01-B` | `intent_classification_markdown` | Markdown | Customer dashboard / File | Every classification | ARM-01 |
| `ACT-01-C` | `intent_classification_visualization` | SVG / PNG | Dashboard / Grafana | When complexity >= HIGH | ARM-01 |
| `ACT-01-D` | `websocket_push` | JSON | Customer WebSocket | Real-time streaming | ARM-01 |
| `ACT-01-E` | `kafka_event` | JSON (Avro) | `gai-observe.routing.classified` | Every classification | ARM-01 |
| `ACT-01-F` | `ledger_entry` | Hash-chained record | P2 PostgreSQL | Every classification | ARM-01 |
| `ACT-01-G` | `mcp_invoke` | JSON-RPC | MCP server | When advisor selected | ARM-01 |
| `ACT-01-H` | `eventbus_publish` | CloudEvents | Internal event bus | Every classification | ARM-01 |

```yaml
actuator_schemas:
  intent_classification_json:
    request_id: string
    customer_id_hash: string
    primary_domain: string
    secondary_domains: array
    sub_domains: array
    complexity: enum [simple, medium, high, critical]
    urgency: enum [low, medium, high, critical]
    constraints: object
    required_capabilities: array
    confidence: float
    confidence_source: string
    processing_time_ms: int
    ledger_hash: string

  intent_classification_markdown:
    template: "intent_classification_report.md"
    sections: [executive_summary, domain_analysis, complexity_assessment, urgency_analysis, constraint_summary, required_capabilities, confidence_statement]
    branding: true

  kafka_event:
    topic: "gai-observe.routing.classified"
    key: "customer_id_hash"
    value: "json: intent_classification_json"
    headers:
      confidence: "float"
      complexity: "string"
      timestamp: "ISO 8601"
```

---

## 8. Circuit Breaker

```yaml
circuit_breaker:
  name: "arm_01_cb"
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
      primary_domain: "D8"
      complexity: "unknown"
      urgency: "medium"
      confidence: 0.30
      confidence_source: "fallback"
      message: "Classification service temporarily unavailable. Request has been queued for human review."
    dlq_topic: "p1.arm01.fallback"
    alert: "D5 SRE Commander + G1 The Arbiter"
```

---

## 9. Error Handler

| Error Scenario | Strategy | Retry | Fallback | Escalate | Compensate | Log |
|----------------|----------|-------|----------|----------|------------|-----|
| **NLU timeout** | Retry (exponential backoff) | 3×, base 100ms, max 2s | Degrade to regex-based extraction | If all retries fail: alert D5 | N/A | Full payload + stack trace to P2 |
| **Multi-modal parse failure** | Retry with relaxed parser | 2× | Fallback to text-only extraction | If unsupported modality: notify customer | N/A | Error + input metadata to P2 |
| **Domain taxonomy mismatch** | Retry with expanded taxonomy | 1× | Degrade to "general" domain | If confidence < 0.30: escalate to G1 | N/A | Mismatch + request to P2 |
| **STM unavailable** | Retry with fallback to in-memory LRU | 3× | In-memory cache (max 1000 items) | If cache full: alert D5 | N/A | Redis error to P2 |
| **Confidence score anomaly** | No retry | 0 | Use prior distribution | If calibration gap > 0.20: escalate to P3 | N/A | Anomaly to P2 |
| **Circuit breaker open** | Stop | 0 | Safe default response | Alert D5 + G1 | N/A | CB state to P2 |
| **Plugin unavailable** | Retry with alternate plugin | 2× | Skip plugin, continue | If critical plugin missing: alert D5 | N/A | Plugin error to P2 |
| **Auth failure** | Abort | 0 | N/A | Alert G1 + D5 immediately | N/A | Security event to P2 |
| **Rate limit exceeded** | Retry after cooldown | 3× with jitter | Queue to async processor | If queue full: alert D5 | N/A | Rate limit event to P2 |
| **Budget exceeded** | Fail-closed | 0 | Safe default with budget message | Alert G1 + D5 | N/A | Budget event to P2 |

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
    degrade_order: ["llm → deterministic → regex → safe_default"]
    safe_default:
      primary_domain: "D8"
      complexity: "unknown"
      urgency: "medium"
      confidence: 0.30
      confidence_source: "fallback"
  escalate:
    conditions:
      - "confidence < 0.30"
      - "all retries exhausted"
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
| Multi-domain request detected (domains >= 2) | G3 The Synthesist | `p1_to_g3_knowledge_v1` | {request_id, domains, complexity, customer_context} | G3 returns cross-domain pattern analysis + decomposition suggestions within 5s |
| High-stakes or ambiguous routing (confidence < 0.60) | G1 The Arbiter | `p1_to_g1_governance_v1` | {request_id, intent, candidate_advisors, confidence, rationale} | G1 returns binding decision or deferral within 48h |
| Every classification event | P2 Ledger Keeper | `p1_to_p2_ledger_v1` | {session_id, request_id, classification_hash, timestamp, confidence} | P2 returns ledger_hash within 10s |
| Low-confidence routing decision (confidence < 0.50) | P3 Hallucination Guard | `p1_to_p3_hallucination_v1` | {request_id, routing_decision, confidence, advisor_capabilities} | P3 returns verification verdict within 10s |
| Post-routing feedback collected | D8 Experience Designer | `p1_to_d8_experience_v1` | {request_id, routing_outcome, customer_satisfaction, ux_notes} | D8 returns experience improvement suggestions within 24h |
| Intent requires deep domain knowledge | D4 Knowledge Curator | `p1_to_d4_knowledge_v1` | {request_id, domain, sub_domain, knowledge_query} | D4 returns knowledge context within 3s |
| Classification failure / fallback | P2 Ledger Keeper | `p1_to_p2_ledger_v1` | {session_id, request_id, error_type, fallback_action} | P2 returns ledger_hash within 10s |

```yaml
persona_delegation:
  trigger_rules:
    - rule_id: "R-DELEGATE-01"
      condition: "intent_classification.secondary_domains.length >= 2"
      target: "G3"
      hook: "p1_to_g3_knowledge_v1"
      priority: "high"
      timeout_ms: 5000
    - rule_id: "R-DELEGATE-02"
      condition: "confidence < 0.60"
      target: "G1"
      hook: "p1_to_g1_governance_v1"
      priority: "critical"
      timeout_ms: 60000
    - rule_id: "R-DELEGATE-03"
      condition: "always"
      target: "P2"
      hook: "p1_to_p2_ledger_v1"
      priority: "mandatory"
      timeout_ms: 10000
    - rule_id: "R-DELEGATE-04"
      condition: "confidence < 0.50"
      target: "P3"
      hook: "p1_to_p3_hallucination_v1"
      priority: "high"
      timeout_ms: 10000
    - rule_id: "R-DELEGATE-05"
      condition: "routing_completed AND feedback_available"
      target: "D8"
      hook: "p1_to_d8_experience_v1"
      priority: "normal"
      timeout_ms: 86400000
    - rule_id: "R-DELEGATE-06"
      condition: "intent_classification.complexity == 'critical' OR intent_classification.urgency == 'critical'"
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
    - condition: "P3_rejects_routing"
      action: "re-classify with expanded context + alert G1"
      timeout_ms: 30000

  handoff_protocol:
    - step: "prepare_context_pack"
      source: "ARM-01"
      action: "Assemble request context, intent classification, confidence scores, and provenance"
      format: "JSON (Pydantic v2)"
    - step: "fire_hook"
      source: "ARM-01"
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
      target: "ARM-01"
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
