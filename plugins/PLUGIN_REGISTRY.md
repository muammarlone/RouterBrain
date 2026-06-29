# PLUGIN_REGISTRY.md
## Persona P1 — The Router | Plugin Configurations

**Version:** 1.0.0  
**Status:** Draft  
**Date:** 2026-06-28  
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`  
**Backend Standards:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\architecture.md`

---

## 1. Plugin Taxonomy

P1 The Router integrates with **15 plugins** spanning platform arms, multi-domain connectors, memory fabrics, multi-modal ingest, NLU pipelines, probabilistic classifiers, ML routing models, cost optimizers, budget enforcement, context preservation, state machines, feedback loops, calibration tools, and fallback engines. Each plugin exposes an MCP tool or internal API that P1 arms invoke via the FastAPI backend.

```mermaid
graph LR
    subgraph P1_Plugins["🔌 P1 Plugin Registry — 15 Plugins"]
        PLATFORM[Platform<br/>RouterBrain, MDO_Connector]
        MEMORY[Memory<br/>MemoryFabric, Context_Preserver, State_Manager]
        INGEST[Ingest<br/>Sensorium, MultiModal_Ingest, NLU_Engine]
        ML[ML & Scoring<br/>Bayesian_Classifier, ML_Router, Calibration_Tool]
        OPT[Optimization<br/>Cost_Optimizer, Budget_Guard]
        FEEDBACK[Feedback<br/>Feedback_Loop, Fallback_Defaults]
    end
```

---

## 2. Platform Plugins

### PLUGIN-01: RouterBrain

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-01` |
| **Name** | RouterBrain |
| **Type** | Platform Arm (Internal FastAPI) |
| **Installation** | Docker Compose: `routerbrain: gai-observe/routerbrain:1.0.0` |
| **Config** | `ROUTERBRAIN_URL`, `ROUTERBRAIN_API_KEY`, `ROUTERBRAIN_MODEL_TIER` |
| **Auth** | API key (256-bit random) + JWT RS256 for P1 invocation |
| **Health Check** | `GET http://routerbrain:8001/v1/health` |
| **Quotas** | Max 10000 req/min; timeout 5000ms |
| **Security** | Runs in internal network; mTLS in production; API key rotated weekly |
| **Arm Integration** | ARM-01: Primary intent classification; ARM-02: Secondary advisor selection; ARM-04: Secondary routing |

```yaml
plugin_config:
  id: PLUGIN-01
  name: "RouterBrain"
  type: "platform_arm"
  version: "1.0.0"
  dependencies:
    - "FastAPI >= 0.104.0"
    - "Pydantic >= 2.0"
    - "Redis >= 7.0"
    - "PostgreSQL >= 15"
  container:
    image: "gai-observe/routerbrain:1.0.0"
    ports: ["8001:8001"]
    environment:
      ROUTERBRAIN_API_KEY: "${ROUTERBRAIN_API_KEY}"
      ROUTERBRAIN_MODEL_TIER: "${ROUTERBRAIN_MODEL_TIER:-balanced}"
    volumes:
      - "routerbrain-models:/models"
    network: "internal"
  mcp_endpoint: "http://routerbrain:8001/v1/"
  timeout_ms: 5000
  retry:
    max: 3
    backoff: exponential
    base_delay_ms: 100
    max_delay_ms: 2000
  circuit_breaker:
    threshold: 5
    recovery_timeout_ms: 30000
    fallback: "deterministic_rule_classifier"
  permissions:
    - "router:classify"
    - "router:select"
    - "router:route"
  error_handling:
    timeout: { retry: 3, fallback: "deterministic_rule_classifier" }
    auth_failure: { abort: true, alert: "G1 + D5", log_level: "critical" }
    model_unavailable: { fallback: "cached_model", alert: "D5" }
```

---

### PLUGIN-02: MDO_Connector

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-02` |
| **Name** | MDO_Connector |
| **Type** | Multi-Domain Orienter (Internal FastAPI) |
| **Installation** | Docker Compose: `mdo: gai-observe/mdo:1.0.0` |
| **Config** | `MDO_URL`, `MDO_API_KEY`, `MDO_CACHE_TTL` |
| **Auth** | API key + JWT RS256 + mTLS |
| **Health Check** | `GET http://mdo:8002/v1/health` |
| **Quotas** | Max 5000 req/min; timeout 3000ms |
| **Security** | Internal network only; mTLS mandatory; request signing with Ed25519 |
| **Arm Integration** | ARM-02: Primary advisor selection; ARM-04: Secondary routing |

```yaml
plugin_config:
  id: PLUGIN-02
  name: "MDO_Connector"
  type: "domain_orienter"
  version: "1.0.0"
  dependencies:
    - "FastAPI >= 0.104.0"
    - "Pydantic >= 2.0"
    - "Redis >= 7.0"
  container:
    image: "gai-observe/mdo:1.0.0"
    ports: ["8002:8002"]
    environment:
      MDO_API_KEY: "${MDO_API_KEY}"
      MDO_CACHE_TTL: "3600"
    network: "internal"
  mcp_endpoint: "http://mdo:8002/v1/"
  timeout_ms: 3000
  retry:
    max: 3
    backoff: exponential
    base_delay_ms: 100
    max_delay_ms: 2000
  circuit_breaker:
    threshold: 5
    recovery_timeout_ms: 30000
    fallback: "static_advisor_registry"
  permissions:
    - "router:select"
    - "router:council"
  error_handling:
    timeout: { retry: 3, fallback: "static_advisor_registry" }
    auth_failure: { abort: true, alert: "G1 + D5", log_level: "critical" }
    cache_miss: { fallback: "query_database", alert: false }
```

---

## 3. Memory Plugins

### PLUGIN-03: MemoryFabric

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-03` |
| **Name** | MemoryFabric |
| **Type** | Context Persistence (MCP) |
| **Installation** | Built-in P1 service; requires Redis + PostgreSQL |
| **Config** | `MEMORYFABRIC_REDIS_URL`, `MEMORYFABRIC_PG_URL` |
| **Auth** | Redis password + PostgreSQL SSL + JWT RS256 |
| **Health Check** | Redis: `PING`; PostgreSQL: `SELECT 1` |
| **Quotas** | Max 10000 req/min; STM timeout 2000ms |
| **Security** | Redis: AUTH + TLS; PostgreSQL: SSL + role-based access; PII hashed |
| **Arm Integration** | All arms: STM/LTM/EM access |

```yaml
plugin_config:
  id: PLUGIN-03
  name: "MemoryFabric"
  type: "memory_persistence"
  version: "1.0.0"
  dependencies:
    - "Redis >= 7.0"
    - "PostgreSQL >= 15"
    - "pgvector >= 0.5"
    - "asyncpg >= 0.29"
  redis:
    url: "redis://redis:6379/0"
    password: "${REDIS_PASSWORD}"
    prefix: "p1:mf:"
    ssl: true
  postgres:
    url: "postgresql+asyncpg://user:pass@postgres:5432/gai_observe"
    vector_dim: 128
    ssl: "require"
  timeout_ms: 2000
  retry:
    max: 3
    backoff: exponential
    base_delay_ms: 50
    max_delay_ms: 1000
  circuit_breaker:
    threshold: 5
    recovery_timeout_ms: 30000
    fallback: "in_memory_lru"
  permissions:
    - "router:read"
    - "router:write"
  error_handling:
    redis_unavailable: { fallback: "in_memory_lru", alert: "D5" }
    pg_unavailable: { fallback: "redis_only", alert: "D5" }
    pgvector_unavailable: { fallback: "exact_match", alert: "D5" }
```

---

### PLUGIN-04: Context_Preserver

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-04` |
| **Name** | Context_Preserver |
| **Type** | Cross-Request Context Manager (MCP) |
| **Installation** | Built-in P1 service; requires Redis |
| **Config** | `CONTEXT_PRESERVER_TTL`, `CONTEXT_PRESERVER_MAX_CONTEXT_SIZE` |
| **Auth** | Redis password + JWT RS256 |
| **Health Check** | Redis: `PING` |
| **Quotas** | Max 10000 req/min; timeout 500ms |
| **Security** | Redis: AUTH + TLS; context encrypted at rest (AES-256-GCM) |
| **Arm Integration** | All arms: context preservation across requests |

```yaml
plugin_config:
  id: PLUGIN-04
  name: "Context_Preserver"
  type: "context_manager"
  version: "1.0.0"
  dependencies:
    - "Redis >= 7.0"
    - "Pydantic >= 2.0"
  redis:
    url: "redis://redis:6379/1"
    password: "${REDIS_PASSWORD}"
    ssl: true
    ttl: 86400
  max_context_size: 1048576
  timeout_ms: 500
  retry:
    max: 3
    backoff: exponential
    base_delay_ms: 50
    max_delay_ms: 500
  circuit_breaker:
    threshold: 5
    recovery_timeout_ms: 30000
    fallback: "no_context"
  permissions:
    - "router:read"
    - "router:write"
  error_handling:
    redis_unavailable: { fallback: "no_context", alert: "D5" }
    context_too_large: { fallback: "truncate_context", alert: false }
```

---

### PLUGIN-05: State_Manager

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-05` |
| **Name** | State_Manager |
| **Type** | Request State Machine (Internal) |
| **Installation** | Built-in P1 service; requires Redis + PostgreSQL |
| **Config** | `STATE_MANAGER_PG_URL`, `STATE_MANAGER_REDIS_URL` |
| **Auth** | Redis password + PostgreSQL SSL + JWT RS256 |
| **Health Check** | Redis: `PING`; PostgreSQL: `SELECT 1` |
| **Quotas** | Max 10000 req/min; timeout 1000ms |
| **Security** | Redis: AUTH + TLS; PostgreSQL: SSL + row-level security |
| **Arm Integration** | ARM-04: Primary state management; all arms: state queries |

```yaml
plugin_config:
  id: PLUGIN-05
  name: "State_Manager"
  type: "state_machine"
  version: "1.0.0"
  dependencies:
    - "Redis >= 7.0"
    - "PostgreSQL >= 15"
    - "asyncpg >= 0.29"
  redis:
    url: "redis://redis:6379/2"
    password: "${REDIS_PASSWORD}"
    ssl: true
  postgres:
    url: "postgresql+asyncpg://user:pass@postgres:5432/gai_observe"
    ssl: "require"
  timeout_ms: 1000
  retry:
    max: 3
    backoff: exponential
    base_delay_ms: 50
    max_delay_ms: 500
  circuit_breaker:
    threshold: 5
    recovery_timeout_ms: 30000
    fallback: "in_memory_state"
  permissions:
    - "router:read"
    - "router:write"
  error_handling:
    redis_unavailable: { fallback: "postgres_only", alert: "D5" }
    postgres_unavailable: { fallback: "in_memory_state", alert: "D5" }
```

---

## 4. Ingest Plugins

### PLUGIN-06: Sensorium

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-06` |
| **Name** | Sensorium |
| **Type** | Multi-Modal Ingest (Local + MCP) |
| **Installation** | Docker Compose: `sensorium: gai-observe/sensorium:1.0.0` |
| **Config** | `SENSORIUM_IMAGE_MODEL`, `SENSORIUM_VOICE_MODEL`, `SENSORIUM_MAX_FILE_SIZE` |
| **Auth** | None (internal) + JWT RS256 for API invocation |
| **Health Check** | `GET http://sensorium:8003/v1/health` |
| **Quotas** | Max 500 req/min; max file size 10MB; timeout 10000ms |
| **Security** | File type validation; sandboxed processing; no external egress |
| **Arm Integration** | ARM-01: Primary multi-modal parsing |

```yaml
plugin_config:
  id: PLUGIN-06
  name: "Sensorium"
  type: "multimodal_ingest"
  version: "1.0.0"
  dependencies:
    - "ONNX Runtime >= 1.16"
    - "Pillow >= 10.0"
    - "librosa >= 0.10"
    - "Pydantic >= 2.0"
  container:
    image: "gai-observe/sensorium:1.0.0"
    ports: ["8003:8003"]
    environment:
      SENSORIUM_IMAGE_MODEL: "clip-vit-base-patch32"
      SENSORIUM_VOICE_MODEL: "whisper-base"
      SENSORIUM_MAX_FILE_SIZE: "10485760"
    volumes:
      - "sensorium-models:/models"
    network: "internal"
  mcp_endpoint: "http://sensorium:8003/v1/"
  timeout_ms: 10000
  retry:
    max: 2
    backoff: fixed
    base_delay_ms: 500
  circuit_breaker:
    threshold: 3
    recovery_timeout_ms: 30000
    fallback: "text_only_extraction"
  permissions:
    - "router:multimodal"
  error_handling:
    unsupported_modality: { fallback: "text_only_extraction", alert: false }
    model_failure: { fallback: "text_only_extraction", alert: "D5" }
    file_too_large: { fallback: "reject_with_message", alert: false }
```

---

### PLUGIN-07: MultiModal_Ingest

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-07` |
| **Name** | MultiModal_Ingest |
| **Type** | Multi-Modal Parser (Local) |
| **Installation** | Local Python package; no container |
| **Config** | `MULTIMODAL_TEMP_DIR`, `MULTIMODAL_MAX_DIMENSIONS` |
| **Auth** | None (local) + JWT RS256 for API invocation |
| **Health Check** | `GET /v1/plugins/MultiModal_Ingest/health` |
| **Quotas** | Max 500 req/min; max dimensions 4096x4096 |
| **Security** | File type validation; temp file cleanup; no persistent storage |
| **Arm Integration** | ARM-01: Primary multi-modal parsing |

```yaml
plugin_config:
  id: PLUGIN-07
  name: "MultiModal_Ingest"
  type: "multimodal_parser"
  version: "1.0.0"
  dependencies:
    - "Pillow >= 10.0"
    - "Pydantic >= 2.0"
    - "aiofiles >= 23.0"
  local_path: "/opt/gai-observe/plugins/multimodal_ingest"
  temp_dir: "/tmp/multimodal"
  max_dimensions: [4096, 4096]
  timeout_ms: 5000
  retry:
    max: 2
    backoff: fixed
    base_delay_ms: 500
  circuit_breaker:
    threshold: 3
    recovery_timeout_ms: 30000
    fallback: "text_only_extraction"
  permissions:
    - "router:multimodal"
  error_handling:
    parse_failure: { fallback: "text_only_extraction", alert: false }
    temp_disk_full: { fallback: "reject_with_message", alert: "D5" }
```

---

### PLUGIN-08: NLU_Engine

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-08` |
| **Name** | NLU_Engine |
| **Type** | NLP Pipeline (Local) |
| **Installation** | Local Python package; model files in `/models` |
| **Config** | `NLU_MODEL_PATH`, `TRANSFORMERS_CACHE`, `SPACY_MODEL` |
| **Auth** | None (local) + JWT RS256 for API invocation |
| **Health Check** | `GET /v1/plugins/NLU_Engine/health` |
| **Quotas** | Max 10000 req/min; timeout 2000ms |
| **Security** | Model files signed (Cosign); no external API calls |
| **Arm Integration** | ARM-01: Primary NLU pipeline |

```yaml
plugin_config:
  id: PLUGIN-08
  name: "NLU_Engine"
  type: "nlp_pipeline"
  version: "1.0.0"
  dependencies:
    - "spaCy >= 3.7"
    - "transformers >= 4.35"
    - "torch >= 2.1"
    - "Pydantic >= 2.0"
  local_path: "/opt/gai-observe/plugins/nlu_engine"
  models:
    spacy: "en_core_web_trf"
    transformers: "sentence-transformers/all-MiniLM-L6-v2"
  transformers_cache: "/cache/transformers"
  timeout_ms: 2000
  retry:
    max: 2
    backoff: fixed
    base_delay_ms: 200
  circuit_breaker:
    threshold: 3
    recovery_timeout_ms: 30000
    fallback: "regex_extraction"
  permissions:
    - "router:classify"
  error_handling:
    model_unavailable: { fallback: "regex_extraction", alert: "D5" }
    oom: { fallback: "lightweight_model", alert: "D5" }
```

---

## 5. ML & Scoring Plugins

### PLUGIN-09: Bayesian_Classifier

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-09` |
| **Name** | Bayesian_Classifier |
| **Type** | Probabilistic Classifier (Local) |
| **Installation** | Local Python package; prior DB in `/data` |
| **Config** | `BAYESIAN_PRIOR_DB`, `BAYESIAN_UPDATE_RATE` |
| **Auth** | None (local) + JWT RS256 for API invocation |
| **Health Check** | `GET /v1/plugins/Bayesian_Classifier/health` |
| **Quotas** | Max 5000 req/min; timeout 500ms |
| **Security** | Prior DB read-only; no external calls |
| **Arm Integration** | ARM-03: Primary Bayesian confidence; ARM-01: Secondary classification |

```yaml
plugin_config:
  id: PLUGIN-09
  name: "Bayesian_Classifier"
  type: "probabilistic_classifier"
  version: "1.0.0"
  dependencies:
    - "numpy >= 1.24"
    - "scikit-learn >= 1.3"
    - "Pydantic >= 2.0"
  local_path: "/opt/gai-observe/plugins/bayesian_classifier"
  prior_db: "/data/priors.json"
  update_rate: 0.01
  timeout_ms: 500
  retry:
    max: 2
    backoff: fixed
    base_delay_ms: 50
  circuit_breaker:
    threshold: 3
    recovery_timeout_ms: 30000
    fallback: "uniform_prior"
  permissions:
    - "router:score"
    - "router:calibrate"
  error_handling:
    prior_missing: { fallback: "uniform_prior", alert: false }
    calculation_error: { fallback: "frequentist_only", alert: "D5" }
```

---

### PLUGIN-10: ML_Router

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-10` |
| **Name** | ML_Router |
| **Type** | ML Confidence Model (Local) |
| **Installation** | Local Python package; ONNX model in `/models` |
| **Config** | `MLROUTER_MODEL_PATH`, `MLROUTER_INFERENCE_BATCH_SIZE` |
| **Auth** | None (local) + JWT RS256 for API invocation |
| **Health Check** | `GET /v1/plugins/ML_Router/health` |
| **Quotas** | Max 5000 req/min; timeout 200ms |
| **Security** | Model signed (Cosign); inference only; no training at runtime |
| **Arm Integration** | ARM-03: Primary ML confidence; ARM-02: Secondary selection optimization |

```yaml
plugin_config:
  id: PLUGIN-10
  name: "ML_Router"
  type: "ml_inference"
  version: "1.0.0"
  dependencies:
    - "onnxruntime >= 1.16"
    - "Pydantic >= 2.0"
    - "numpy >= 1.24"
  local_path: "/opt/gai-observe/plugins/ml_router"
  model_path: "/models/confidence_v1.onnx"
  inference_batch_size: 32
  timeout_ms: 200
  retry:
    max: 2
    backoff: fixed
    base_delay_ms: 50
  circuit_breaker:
    threshold: 3
    recovery_timeout_ms: 30000
    fallback: "rule_based_score"
  permissions:
    - "router:score"
    - "router:select"
  error_handling:
    model_unavailable: { fallback: "rule_based_score", alert: "D5" }
    inference_error: { fallback: "bayesian_only", alert: "D5" }
```

---

### PLUGIN-11: Calibration_Tool

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-11` |
| **Name** | Calibration_Tool |
| **Type** | Confidence Calibration (Local) |
| **Installation** | Local Python package; calibration models in `/models` |
| **Config** | `CALIBRATION_MODEL_PATH`, `CALIBRATION_UPDATE_FREQUENCY` |
| **Auth** | None (local) + JWT RS256 for API invocation |
| **Health Check** | `GET /v1/plugins/Calibration_Tool/health` |
| **Quotas** | Max 10 batch calibrations per hour; timeout 500ms (single), 5000ms (batch) |
| **Security** | Calibration models signed (Cosign); training data anonymized |
| **Arm Integration** | ARM-03: Primary calibration |

```yaml
plugin_config:
  id: PLUGIN-11
  name: "Calibration_Tool"
  type: "calibration_engine"
  version: "1.0.0"
  dependencies:
    - "scikit-learn >= 1.3"
    - "numpy >= 1.24"
    - "Pydantic >= 2.0"
  local_path: "/opt/gai-observe/plugins/calibration_tool"
  model_path: "/models/calibrator_v1.pkl"
  update_frequency: "daily"
  timeout_ms: 500
  batch_timeout_ms: 5000
  retry:
    max: 2
    backoff: fixed
    base_delay_ms: 100
  circuit_breaker:
    threshold: 3
    recovery_timeout_ms: 30000
    fallback: "identity_scaling"
  permissions:
    - "router:calibrate"
    - "router:score"
  error_handling:
    insufficient_data: { fallback: "identity_scaling", alert: false }
    model_diverged: { fallback: "previous_calibrator", alert: "D5" }
```

---

## 6. Optimization Plugins

### PLUGIN-12: Cost_Optimizer

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-12` |
| **Name** | Cost_Optimizer |
| **Type** | Multi-Objective Optimizer (Local) |
| **Installation** | Local Python package |
| **Config** | `COST_OPTIMIZER_ALGORITHM`, `COST_OPTIMIZER_MAX_ITERATIONS` |
| **Auth** | None (local) + JWT RS256 for API invocation |
| **Health Check** | `GET /v1/plugins/Cost_Optimizer/health` |
| **Quotas** | Max 5000 req/min; timeout 2000ms |
| **Security** | No external calls; deterministic algorithms |
| **Arm Integration** | ARM-02: Primary cost optimization; ARM-03: Secondary scoring optimization |

```yaml
plugin_config:
  id: PLUGIN-12
  name: "Cost_Optimizer"
  type: "optimizer"
  version: "1.0.0"
  dependencies:
    - "scipy >= 1.11"
    - "numpy >= 1.24"
    - "Pydantic >= 2.0"
  local_path: "/opt/gai-observe/plugins/cost_optimizer"
  algorithm: "NSGA-II"
  max_iterations: 100
  population_size: 50
  timeout_ms: 2000
  retry:
    max: 2
    backoff: fixed
    base_delay_ms: 100
  circuit_breaker:
    threshold: 3
    recovery_timeout_ms: 30000
    fallback: "greedy_selection"
  permissions:
    - "router:select"
    - "router:cost_aware"
  error_handling:
    convergence_failure: { fallback: "greedy_selection", alert: false }
    timeout: { fallback: "greedy_selection", alert: "D5" }
```

---

### PLUGIN-13: Budget_Guard

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-13` |
| **Name** | Budget_Guard |
| **Type** | Budget Enforcement (Local) |
| **Installation** | Built-in P1 service; requires PostgreSQL + Redis |
| **Config** | `BUDGET_GUARD_MONTHLY_CEILING`, `BUDGET_GUARD_ALERT_THRESHOLD` |
| **Auth** | PostgreSQL + Redis + JWT RS256 |
| **Health Check** | PostgreSQL: `SELECT 1`; Redis: `PING` |
| **Quotas** | Max 10000 req/min; timeout 100ms |
| **Security** | Ledger every call to P2; no budget overrides without G1 approval |
| **Arm Integration** | All arms: budget enforcement |

```yaml
plugin_config:
  id: PLUGIN-13
  name: "Budget_Guard"
  type: "budget_enforcement"
  version: "1.0.0"
  dependencies:
    - "PostgreSQL >= 15"
    - "Redis >= 7.0"
    - "Pydantic >= 2.0"
  local_path: "/opt/gai-observe/plugins/budget_guard"
  monthly_ceiling_usd: 50000
  alert_threshold: 0.80
  fail_closed_threshold: 1.00
  ledger_every_call: true
  timeout_ms: 100
  retry:
    max: 0
    backoff: none
  circuit_breaker:
    threshold: 5
    recovery_timeout_ms: 30000
    fallback: "allow_with_warning"
  permissions:
    - "router:cost_aware"
    - "router:select"
  error_handling:
    budget_exceeded: { fallback: "fail_closed", alert: "G1 + D5" }
    ledger_failure: { fallback: "allow_with_warning", alert: "P2 + D5" }
    database_unavailable: { fallback: "allow_with_warning", alert: "D5" }
```

---

## 7. Feedback Plugins

### PLUGIN-14: Feedback_Loop

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-14` |
| **Name** | Feedback_Loop |
| **Type** | Feedback Integration (Internal) |
| **Installation** | Kafka producer + PostgreSQL consumer |
| **Config** | `FEEDBACK_LOOP_KAFKA_TOPIC`, `FEEDBACK_LOOP_BATCH_SIZE` |
| **Auth** | Kafka SASL_SSL + PostgreSQL SSL + JWT RS256 |
| **Health Check** | Kafka: `kafka-topics.sh --list`; PostgreSQL: `SELECT 1` |
| **Quotas** | Max 5000 events/min; batch size 100; flush interval 5s |
| **Security** | Kafka: TLS + SASL; PostgreSQL: SSL; PII hashed |
| **Arm Integration** | ARM-03: Primary feedback collection; all arms: feedback emission |

```yaml
plugin_config:
  id: PLUGIN-14
  name: "Feedback_Loop"
  type: "feedback_bus"
  version: "1.0.0"
  dependencies:
    - "Kafka >= 3.0"
    - "PostgreSQL >= 15"
    - "Pydantic >= 2.0"
  kafka:
    topic: "gai-observe.routing.feedback"
    producer_config:
      acks: "all"
      retries: 3
      bootstrap_servers: "kafka:9092"
      security_protocol: "SASL_SSL"
      sasl_mechanism: "SCRAM-SHA-256"
    consumer_config:
      group_id: "p1-feedback-processor"
      auto_offset_reset: "earliest"
  batch_size: 100
  flush_interval_ms: 5000
  timeout_ms: 500
  retry:
    max: 3
    backoff: exponential
    base_delay_ms: 100
  circuit_breaker:
    threshold: 5
    recovery_timeout_ms: 30000
    fallback: "local_disk_queue"
  permissions:
    - "router:score"
    - "router:write"
  error_handling:
    kafka_unavailable: { fallback: "local_disk_queue", alert: "D5" }
    postgres_unavailable: { fallback: "kafka_only", alert: "D5" }
```

---

### PLUGIN-15: Fallback_Defaults

| Field | Value |
|-------|-------|
| **Plugin ID** | `PLUGIN-15` |
| **Name** | Fallback_Defaults |
| **Type** | Fallback Template Engine (Local) |
| **Installation** | Local Python package; templates in `/templates/fallbacks` |
| **Config** | `FALLBACK_TEMPLATES_PATH`, `FALLBACK_DEFAULT_LANGUAGE` |
| **Auth** | None (local) + JWT RS256 for API invocation |
| **Health Check** | `GET /v1/plugins/Fallback_Defaults/health` |
| **Quotas** | Max 1000 req/min; timeout 2000ms |
| **Security** | Templates signed (Cosign); no external calls; XSS-safe rendering |
| **Arm Integration** | ARM-04: Primary fallback generation; all arms: fallback queries |

```yaml
plugin_config:
  id: PLUGIN-15
  name: "Fallback_Defaults"
  type: "template_engine"
  version: "1.0.0"
  dependencies:
    - "Jinja2 >= 3.1"
    - "Pydantic >= 2.0"
    - "markdown-it-py >= 3.0"
  local_path: "/opt/gai-observe/plugins/fallback_defaults"
  templates_path: "/templates/fallbacks"
  default_language: "en"
  supported_languages: ["en", "zh", "es", "de", "fr"]
  timeout_ms: 2000
  retry:
    max: 1
    backoff: fixed
    base_delay_ms: 500
  circuit_breaker:
    threshold: 3
    recovery_timeout_ms: 30000
    fallback: "generic_safe_response"
  permissions:
    - "router:fallback"
    - "router:route"
  error_handling:
    template_missing: { fallback: "generic_safe_response", alert: false }
    rendering_error: { fallback: "generic_safe_response", alert: "D5" }
    llm_failure: { fallback: "static_template", alert: "D5" }
```

---

## 8. Plugin Health Dashboard

| Plugin | Status Endpoint | P0/P1/P2 | Expected Uptime | Alert On |
|--------|----------------|----------|-----------------|----------|
| RouterBrain | `GET :8001/v1/health` | P0 | 99.9% | >1 min down |
| MDO_Connector | `GET :8002/v1/health` | P1 | 99.5% | >5 min down |
| MemoryFabric | Redis `PING` + PG `SELECT 1` | P0 | 99.9% | >1 min down |
| Context_Preserver | Redis `PING` | P1 | 99.5% | >5 min down |
| State_Manager | Redis `PING` + PG `SELECT 1` | P0 | 99.9% | >1 min down |
| Sensorium | `GET :8003/v1/health` | P1 | 99.5% | >5 min down |
| MultiModal_Ingest | `GET /v1/plugins/MultiModal_Ingest/health` | P1 | 99.5% | >5 min down |
| NLU_Engine | `GET /v1/plugins/NLU_Engine/health` | P1 | 99.5% | >5 min down |
| Bayesian_Classifier | `GET /v1/plugins/Bayesian_Classifier/health` | P1 | 99.5% | >5 min down |
| ML_Router | `GET /v1/plugins/ML_Router/health` | P1 | 99.5% | >5 min down |
| Calibration_Tool | `GET /v1/plugins/Calibration_Tool/health` | P1 | 99.5% | >5 min down |
| Cost_Optimizer | `GET /v1/plugins/Cost_Optimizer/health` | P2 | 99.0% | >10 min down |
| Budget_Guard | PG `SELECT 1` + Redis `PING` | P0 | 99.9% | >1 min down |
| Feedback_Loop | Kafka `kafka-topics.sh --list` | P1 | 99.5% | >5 min down |
| Fallback_Defaults | `GET /v1/plugins/Fallback_Defaults/health` | P1 | 99.5% | >5 min down |

---

## 9. Plugin Security Matrix

| Plugin | Secrets in Vault | Network Isolation | mTLS | Signed Artifacts | Audit Log | PII Redaction |
|--------|-----------------|-------------------|------|------------------|-----------|---------------|
| RouterBrain | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| MDO_Connector | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| MemoryFabric | ✅ | ✅ | — | — | ✅ | ✅ |
| Context_Preserver | ✅ | ✅ | — | — | ✅ | ✅ |
| State_Manager | ✅ | ✅ | — | — | ✅ | ✅ |
| Sensorium | — | ✅ | — | ✅ | ✅ | ✅ |
| MultiModal_Ingest | — | ✅ | — | — | ✅ | ✅ |
| NLU_Engine | — | ✅ | — | ✅ | ✅ | ✅ |
| Bayesian_Classifier | — | ✅ | — | — | ✅ | ✅ |
| ML_Router | — | ✅ | — | ✅ | ✅ | ✅ |
| Calibration_Tool | — | ✅ | — | ✅ | ✅ | ✅ |
| Cost_Optimizer | — | ✅ | — | — | ✅ | ✅ |
| Budget_Guard | ✅ | ✅ | — | — | ✅ | ✅ |
| Feedback_Loop | ✅ | ✅ | ✅ | — | ✅ | ✅ |
| Fallback_Defaults | — | ✅ | — | ✅ | ✅ | ✅ |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team  
**Classification:** Internal — Platform Critical  
**Next Review:** 2026-07-28
