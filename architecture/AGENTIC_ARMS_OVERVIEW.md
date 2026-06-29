# P1 The Router — Agentic Arms Overview
## Persona P1 | Platform Enabler — Master Architecture Document

**Version:** 1.0.0  
**Status:** Draft  
**Date:** 2026-06-28  
**Parent Strategy:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\skills-hooks-plugins-strategy\STRATEGY.md`  
**Persona Definition:** `C:\KimiWork Projects\CORPORATE V 0.5\PERSONA_P1_The_Router.md`  
**Backend Standards:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\architecture.md`

---

## 1. Agentic Arm Architecture Philosophy

An **Agentic Arm** is a self-contained, autonomous module permanently attached to a persona. It bundles executable capability, reusable knowledge, external integrations, memory substrates, event sensors, and output actuators into a single deployable unit. Arms are not functions — they are **micro-agents** with internal state, error recovery, and cross-persona delegation contracts.

For **P1 The Router**, arms embody the nervous system of the GAI-OBSERVE advisory ecosystem. Every arm is designed to **listen first, classify second, route third, and learn always**. P1 does not solve problems — it finds the right advisor to solve them, with confidence, transparency, and audit trails.

---

## 2. Arm Taxonomy

### 2.1 Primary Arms (Hot Path — Frequently Invoked)

| Arm ID | Name | Purpose | Invocation Frequency | Target Persona Delegation |
|--------|------|---------|--------------------|--------------------------|
| `ARM-01` | **Intent Classifier** | Intent classification — domain classification, sub-domain identification, complexity assessment, urgency scoring, constraint extraction, multi-modal (text, voice, image, structured data) | ~10,000/day | All advisors (routing target) |
| `ARM-02` | **Advisor Selector** | Advisor selection optimization — capability matching, cost-aware selection, council composition for complex requests, availability checking | ~8,000/day | All advisors (routing target) |

### 2.2 Secondary Arms (Support Path — Conditionally Invoked)

| Arm ID | Name | Purpose | Invocation Frequency | Target Persona Delegation |
|--------|------|---------|--------------------|--------------------------|
| `ARM-03` | **Confidence Scorer** | Confidence scoring and calibration — Bayesian, frequentist, ML-based confidence with calibration metrics, trend analysis, source attribution | ~5,000/day | P1 internal (self-calibration), P3 (verification) |
| `ARM-04` | **Request Router** | Request decomposition and routing — sub-task splitting, independent routing, response synthesis, fallback strategy, graceful degradation, re-routing on failure | ~6,000/day | All advisors (routing target), P2 (ledger) |

### 2.3 Arm Registry — Complete P1 Arm Map

```mermaid
graph TB
    subgraph P1_Persona["🎯 Persona P1 — The Router"]
        direction TB
        CORE[Core Persona Engine<br/>FastAPI + Pydantic v2]
        
        subgraph Primary_Arms["🔵 Primary Arms"]
            ARM01[ARM-01<br/>Intent Classifier]
            ARM02[ARM-02<br/>Advisor Selector]
        end
        
        subgraph Secondary_Arms["🟡 Secondary Arms"]
            ARM03[ARM-03<br/>Confidence Scorer]
            ARM04[ARM-04<br/>Request Router]
        end
        
        subgraph Memory_Layers["🧠 Memory Substrate"]
            STM[STM — Redis + pgvector<br/>24h / 7d TTL]
            LTM[LTM — PostgreSQL JSONB<br/>Intent DB + Advisor Profiles]
            EM[EM — TimescaleDB<br/>Routing Sessions + Confidence Trends]
        end
        
        subgraph Sensors_Actuators["📡 Sensors & ⚙️ Actuators"]
            SENS[Event Sensors<br/>REST, WebSocket, CLI, File, Kafka, Schedule]
            ACT[Actuators<br/>REST, CLI, File, WebSocket, Kafka, Git, Webhook, MCP, EventBus]
        end
    end
    
    ARM01 --> SENS
    ARM02 --> SENS
    ARM03 --> SENS
    ARM04 --> SENS
    
    SENS --> STM
    STM --> LTM
    LTM --> EM
    
    ARM01 --> ACT
    ARM02 --> ACT
    ARM03 --> ACT
    ARM04 --> ACT
    
    subgraph Cross_Persona_Hooks["🔗 Cross-Persona Hooks"]
        H1[p1_to_g3_knowledge_v1]
        H2[p1_to_g1_governance_v1]
        H3[p1_to_p2_ledger_v1]
        H4[p1_to_p3_hallucination_v1]
        H5[p1_to_d8_experience_v1]
    end
    
    ACT --> H1
    ACT --> H2
    ACT --> H3
    ACT --> H4
    ACT --> H5
    
    H1 --> G3["🔍 G3 The Synthesist"]
    H2 --> G1["⚖️ G1 The Arbiter"]
    H3 --> P2["📒 P2 Ledger Keeper"]
    H4 --> P3["🛡️ P3 The Hallucination Guard"]
    H5 --> D8["📊 D8 The Experience Designer"]
```

---

## 3. Arm Composition Model

### 3.1 Internal Composition (Per Arm)

```
┌─────────────────────────────────────────────────────────────┐
│                      ARM CONTAINER                          │
│  (FastAPI router + Pydantic v2 schemas + async handler)     │
├─────────────────────────────────────────────────────────────┤
│  SENSORS          │  TOOLS           │  SKILLS              │
│  • REST endpoints  │  • IntentClassifier │  • IntentClassification │
│  • WebSocket      │  • ConfidenceScorer │  • ConfidenceScoring    │
│  • CLI            │  • AdvisorMatcher   │  • AdvisorSelection     │
│  • File watcher   │  • RequestDecomposer│  • RequestDecomposition │
│  • Kafka consumer │  • RoutingEngine    │  • ContextPreparation   │
│  • Scheduler      │  • FallbackHandler  │  • RoutingExecution     │
│                   │  • CouncilComposer  │  • FallbackManagement   │
│                   │  • CostEstimator    │  • CouncilComposition   │
│                   │  • BudgetGuard      │  • CostOptimization     │
│                   │  • MultiModalParser │  • FeedbackCollection   │
│                   │  • StateManager     │                        │
│                   │  • OutcomeTracker   │                        │
│                   │  • FeedbackCollector│                        │
│                   │  • CalibrationEngine│                        │
├─────────────────────────────────────────────────────────────┤
│  PLUGINS (MCP)    │  MEMORY          │  ACTUATORS           │
│  • RouterBrain    │  • STM cache     │  • REST dispatch      │
│  • MDO_Connector  │  • LTM vault     │  • CLI emitter       │
│  • MemoryFabric   │  • EM timeseries │  • File writer       │
│  • Sensorium      │  • Embeddings    │  • WebSocket push    │
│  • NLU_Engine     │                  │  • Kafka producer    │
│  • Bayesian_Classifier│              │  • Git commit        │
│  • ML_Router      │                  │  • Webhook caller    │
│  • Cost_Optimizer │                  │  • MCP tool invoke   │
│  • Budget_Guard   │                  │  • EventBus publish  │
│  • Context_Preserver│                │                      │
│  • State_Manager  │                  │                      │
│  • Feedback_Loop  │                  │                      │
│  • Calibration_Tool│                 │                      │
│  • MultiModal_Ingest│                │                      │
│  • Fallback_Defaults│                │                      │
├─────────────────────────────────────────────────────────────┤
│  CIRCUIT BREAKER  │  ERROR HANDLING  │  DELEGATION          │
│  • Threshold: 5   │  • Retry: exp    │  • G3: knowledge     │
│  • Fallback: safe_default│  • Max: 5 │  • G1: governance    │
│  • Timeout: 30s   │  • DLQ: ledger   │  • P2: audit trail   │
│  • Half-open: 3   │  • Escalate: human│  • P3: hallucination │
│                   │  • Compensate: undo│  • D8: experience   │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Cross-Persona Chaining

| From Arm | Trigger Condition | To Persona | Hook Contract | Purpose |
|----------|-------------------|------------|---------------|---------|
| ARM-01 (Intent Classifier) | Multi-domain request detected | G3 The Synthesist | `p1_to_g3_knowledge_v1` | Cross-domain pattern analysis for decomposition |
| ARM-02 (Advisor Selector) | High-stakes or ambiguous routing | G1 The Arbiter | `p1_to_g1_governance_v1` | Governance oversight for binding decision |
| ARM-04 (Request Router) | Every routing event | P2 Ledger Keeper | `p1_to_p2_ledger_v1` | Immutable audit record of all routing decisions |
| ARM-01 / ARM-02 | Low-confidence routing decision | P3 Hallucination Guard | `p1_to_p3_hallucination_v1` | Verify routing is based on real capabilities |
| ARM-04 (Request Router) | Post-routing feedback collected | D8 Experience Designer | `p1_to_d8_experience_v1` | Experience feedback loop for routing UX |

---

## 4. Arm Invocation Contracts

### 4.1 Generic Invocation Schema (All Arms)

```yaml
arm_invocation:
  version: "p1.arm.invoke.v1"
  trigger_conditions:
    - type: "rest"
      endpoint: "/v1/route/{arm_id}/invoke"
      auth: "JWT RS256 + RBAC router:invoke"
      methods: ["POST", "GET"]
    - type: "websocket"
      channel: "/ws/p1/{arm_id}"
      auth: "JWT RS256 + RBAC router:invoke"
    - type: "cli"
      command: "gai-observe route --arm {arm_id} --request <file>"
    - type: "file_watcher"
      path: "/incoming/routing/requests/"
      pattern: "*.json"
      auth: "filesystem + RBAC"
    - type: "kafka"
      topic: "gai-observe.routing.requests"
      consumer_group: "p1-router"
      auth: "SASL_SSL + RBAC"
    - type: "schedule"
      cron: "0 */6 * * *"
      timezone: "UTC"
      arm: "ARM-03"
      action: "confidence_calibration_batch"
  
  input_contract:
    schema: "p1/arm_input.json"
    required_fields:
      - request_id: UUID              # Unique request identifier
      - customer_id: string           # Customer identifier (hashed in STM)
      - request_payload: object       # Raw request (text, structured, voice, image)
      - request_type: enum            # [text, voice, image, structured, multimodal]
      - context: object               # Previous interactions, history, constraints
      - constraints: object           # Budget, timeline, compliance, privacy
      - priority: enum                # [critical, high, normal, low]
    optional_fields:
      - preferred_advisors: array     # Customer-requested advisors
      - excluded_advisors: array      # Advisors to exclude
      - max_cost_usd: float           # Budget ceiling
      - deadline: ISO 8601             # Hard deadline
      - callback_url: string          # Async completion webhook
      - evidence_required: boolean    # Attach provenance to routing
  
  output_contract:
    schema: "p1/arm_output.json"
    required_fields:
      - arm_id: string
      - session_id: UUID
      - routing_decision: object
      - confidence: float              # 0.0 - 1.0
      - confidence_source: string     # [model, prior, ensemble, bayesian, frequentist]
      - advisor_selection: array
      - ledger_hash: string            # P2 immutable reference
      - processing_time_ms: int
    optional_fields:
      - intent_classification: object
      - council_composition: object
      - fallback_plan: object
      - cost_estimate: object
      - decomposition: object
      - next_advisors: array
      - routing_audit_trail: array
  
  execution_policy:
    timeout_seconds: 30               # Simple routing < 1s; complex < 5s; multi-modal < 30s
    retry_policy:
      max_attempts: 3
      backoff: exponential
      base_delay_ms: 100
      max_delay_ms: 5000
    circuit_breaker:
      failure_threshold: 5
      recovery_timeout_ms: 30000
      half_open_max_calls: 3
      fallback_action: "safe_default_response"
    concurrency:
      max_parallel: 16
      per_customer: 4                 # Fair sharing across customers
```

---

## 5. Sensor Architecture

### 5.1 Sensor Types

| Sensor ID | Type | Trigger | Arm Binding | Handler Module |
|-----------|------|---------|------------|---------------|
| `SENS-P1-001` | REST API | POST `/v1/route/classify` | ARM-01, ARM-02 | `sensors.rest_handler` |
| `SENS-P1-002` | REST API | POST `/v1/route/select` | ARM-02 | `sensors.rest_handler` |
| `SENS-P1-003` | REST API | POST `/v1/route/council` | ARM-02 | `sensors.rest_handler` |
| `SENS-P1-004` | REST API | POST `/v1/route/fallback` | ARM-04 | `sensors.rest_handler` |
| `SENS-P1-005` | WebSocket | Real-time customer message stream | ARM-01, ARM-04 | `sensors.websocket_handler` |
| `SENS-P1-006` | CLI | `gai-observe route --request <file>` | All arms | `sensors.cli_handler` |
| `SENS-P1-007` | File watcher | New `.json` in `/incoming/routing/` | ARM-01, ARM-04 | `sensors.file_handler` |
| `SENS-P1-008` | Kafka consumer | `gai-observe.routing.requests` topic | All arms | `sensors.kafka_handler` |
| `SENS-P1-009` | Scheduler | Cron: `0 */6 * * *` UTC | ARM-03 | `sensors.cron_handler` |
| `SENS-P1-010` | Cross-persona hook | D4 requests intent context enrichment | ARM-01 | `sensors.hook_handler` |
| `SENS-P1-011` | Cross-persona hook | Any advisor reports failure | ARM-04 | `sensors.hook_handler` |
| `SENS-P1-012` | Cross-persona hook | P3 reports low-confidence routing | ARM-03 | `sensors.hook_handler` |

### 5.2 Sensor Event Flow Diagram

```mermaid
sequenceDiagram
    participant Source as Event Source
    participant Sensor as P1 Sensor Hub
    participant Classifier as ARM-01 Intent Classifier
    participant Selector as ARM-02 Advisor Selector
    participant Scorer as ARM-03 Confidence Scorer
    participant Router as ARM-04 Request Router
    participant Memory as STM/LTM/EM
    participant Actuator as Actuator
    participant Hook as Cross-Persona Hook

    Source->>Sensor: Request payload (text, voice, image, structured)
    Sensor->>Sensor: Validate auth + rate limit + de-PII
    Sensor->>Classifier: "Classify intent"
    Classifier->>Memory: Write STM: intent classification
    Classifier->>Selector: Intent + domain + complexity + urgency
    Selector->>Memory: Write STM: advisor selection candidates
    Selector->>Scorer: Candidate advisors + request context
    Scorer->>Memory: Write STM: confidence scores
    Scorer->>Selector: Calibrated confidence per advisor
    Selector->>Router: Selected advisor(s) + full context
    Router->>Memory: Write STM: routing decision
    Router->>Actuator: Dispatch to target advisor(s)
    Actuator->>Hook: If condition met, fire cross-persona hook
    Router->>Memory: Write EM: full routing session
```

---

## 6. Actuator Architecture

### 6.1 Output Channels

| Actuator ID | Output Type | Format | Destination | Arm Binding |
|-------------|-------------|--------|-------------|------------|
| `ACT-P1-001` | Routing Recommendation | JSON + Markdown | Customer API / Dashboard | ARM-02 |
| `ACT-P1-002` | Intent Classification Report | JSON + Markdown + Visualization | Customer API / Dashboard | ARM-01 |
| `ACT-P1-003` | Council Composition Plan | JSON + Markdown + Workflow diagram | Customer API / Dashboard | ARM-02 |
| `ACT-P1-004` | Confidence Dashboard | Interactive dashboard + JSON + PDF | Customer portal / Grafana | ARM-03 |
| `ACT-P1-005` | Fallback Response | Markdown + JSON + Escalation workflow | Customer API / Human escalation | ARM-04 |
| `ACT-P1-006` | Routing Audit Trail | JSON + Ledger events | P2 PostgreSQL / Dashboard | All arms |
| `ACT-P1-007` | Real-time WebSocket Update | JSON | Customer WebSocket | ARM-04 |
| `ACT-P1-008` | Kafka Event Stream | JSON (Avro schema) | Downstream consumers | All arms |
| `ACT-P1-009` | Git Commit (routing config) | YAML/JSON | Advisor registry repo | ARM-02 |
| `ACT-P1-010` | Webhook Dispatch | JSON | Customer callback URL | ARM-04 |
| `ACT-P1-011` | MCP Tool Invocation | JSON-RPC | MCP server | All arms |
| `ACT-P1-012` | EventBus Publication | CloudEvents | Internal event bus | All arms |
| `ACT-P1-013` | CLI Output | Markdown + JSON | Terminal | All arms |
| `ACT-P1-014` | File Write (structured) | JSON / YAML / CSV | Filesystem / S3 | ARM-03 |

---

## 7. Arm Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Idle: Arm registered
    Idle --> Sensing: Sensor event received
    Sensing --> Classifying: Intent classification (ARM-01)
    Classifying --> Scoring: Confidence scoring (ARM-03)
    Scoring --> Selecting: Advisor selection (ARM-02)
    Selecting --> Routing: Request routing (ARM-04)
    Classifying --> Fallback: Confidence < 0.30 (no match)
    Scoring --> Fallback: All confidence < 0.50
    Selecting --> Fallback: No advisor available
    Routing --> ReRouting: Target advisor failure
    ReRouting --> Routing: Re-route with fallback
    ReRouting --> Fallback: Max re-routes exceeded
    Routing --> Writing: Route committed to memory
    Fallback --> Writing: Fallback committed to memory
    Writing --> Delegating: Cross-persona hook condition met
    Delegating --> Complete: Hook acknowledged
    Delegating --> Failed: Hook timeout
    Writing --> Complete: No delegation required
    Complete --> Idle: Session closed
    Failed --> Idle: Error logged to EM
    Failed --> Delegating: Emergency escalation to G1
```

---

## 8. Compliance & Governance

- Every routing decision is **ledgered by P2** with Ed25519 cryptographic signing.
- Every routing decision includes **confidence score and source attribution** (mandatory per R-ARM-ROUTER-2).
- Every route emits **route_class** {single, multi, fallback} (mandatory per R-ARM-ROUTER-1).
- Highest-priority arm wins ties (mandatory per R-ARM-ROUTER-3).
- In-process route decision is **sub-millisecond for policy path** (mandatory per R-ARM-ROUTER-5).
- All customer data in STM is **redacted after 24h**.
- All customer data in LTM is **anonymized** (customer_id hashed, request text embedded only).
- All EM data is **aggregated** (no individual request identifiers retained beyond 90 days).
- Budget guard: **ledger every LLM call**, monthly ceiling triggers fail-closed (ADR-002).
- MemoryFabric: **context survives across workflows** (R-ARM-MF-1), recall is **provenance-tagged** (R-ARM-MF-2).
- Sensorium: **multi-modal ingest is deterministic and provenance-tagged** (R-ARM-SK-5).

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team  
**Classification:** Internal — Platform Critical  
**Next Review:** 2026-07-28
