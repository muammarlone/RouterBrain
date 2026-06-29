# RESILIENT_MEMORY_ARCHITECTURE.md
## Persona P1 — The Router | 3-Layer Resilient Memory

**Version:** 1.0.0
**Status:** Draft
**Date:** 2026-06-28
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`
**Backend Standards:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\architecture.md`
**Related:** Initiative 04 (KnowledgeWorker) + Initiative 05 (Memory Architecture) patterns

---

## 1. Memory Architecture Philosophy

P1 The Router operates as the **nervous system** of the GAI-OBSERVE ecosystem, where every routing decision, intent classification, confidence score, and advisor selection must be retained for learning, audit, and compliance. The memory architecture follows the **Initiative 04/05 resilient memory patterns** with routing-specific adaptations. All customer data is anonymized; all routing decisions are provenance-tagged.

```mermaid
graph TB
    subgraph Memory_Architecture["🧠 P1 3-Layer Resilient Memory"]
        subgraph Layer1["Layer 1: Short-Term Memory (STM)"]
            STM[Redis + pgvector<br/>128-dim embeddings<br/>TTL: 24h active / 7d recent]
        end
        subgraph Layer2["Layer 2: Long-Term Memory (LTM)"]
            LTM[PostgreSQL JSONB<br/>Intent DB + Advisor Profiles<br/>Routing History + Cost Records]
        end
        subgraph Layer3["Layer 3: Episodic Memory (EM)"]
            EM[TimescaleDB<br/>Routing Sessions<br/>Confidence Trends<br/>Council Episodes]
        end
    end

    Sensor --> STM
    STM -->|Write, Compress, Sync| LTM
    LTM -->|Aggregate, Archive| EM
    EM -->|Retrieve, Pattern Match| ARM[Arms]
    ARM -->|Query| STM
    ARM -->|Query| LTM
    ARM -->|Query| EM
```

---

## 2. Layer 1: Short-Term Memory (STM)

### 2.1 Technology Stack

| Component | Technology | Purpose | Standard |
|-----------|------------|---------|----------|
| **Cache** | Redis 7.x | Active session cache, intent classification cache, routing state cache | GAI-OBSERVE standard |
| **Vector Store** | pgvector (PostgreSQL 15) | Semantic search, similarity matching, intent embeddings | GAI-OBSERVE standard |
| **Embedding Model** | sentence-transformers (`all-MiniLM-L6-v2`) | 128-dim embeddings for intent classification and routing decisions | GAI-OBSERVE standard |
| **TTL** | Redis EXPIRE | Active: 24h; Recent: 7d | GAI-OBSERVE standard |

### 2.2 STM Schema

```json
{
  "turn_id": "string (uuid-v4)",
  "timestamp": "ISO 8601",
  "persona_id": "P1",
  "arm_id": "enum [ARM-01, ARM-02, ARM-03, ARM-04]",
  "request_id": "string (uuid-v4)",
  "customer_id_hash": "SHA-256 (anonymized)",
  "intent_classification": {
    "primary_domain": "string",
    "secondary_domains": ["string"],
    "tertiary_domains": ["string"],
    "sub_domains": ["string"],
    "complexity": "enum [simple, medium, high, critical]",
    "urgency": "enum [low, medium, high, critical]",
    "constraints": "object",
    "required_capabilities": ["string"]
  },
  "advisor_selection": {
    "selected_advisors": ["string"],
    "council_composition": "object",
    "cost_estimate": "object",
    "budget_status": "string"
  },
  "confidence_scores": {
    "bayesian": "float",
    "frequentist": "float",
    "ml": "float",
    "ensemble": "float",
    "calibrated": "float"
  },
  "routing_state": "enum [pending, dispatched, in_progress, completed, failed, rerouted]",
  "sub_tasks": ["object"],
  "confidence": "float 0.0-1.0",
  "confidence_source": "string",
  "tags": ["string"],
  "embedding": ["float (128-dim)"],
  "ttl_active_seconds": 86400,
  "ttl_recent_seconds": 604800
}
```

### 2.3 STM Special Collections

| Collection | Key Pattern | TTL | Purpose | Example |
|------------|-------------|-----|---------|---------|
| `p1:stm:active_sessions` | `session:{session_id}` | 24h | Active routing session state | `session-p1-arm04-20260628-001` |
| `p1:stm:intent_cache` | `intent:{turn_id}` | 24h | Intent classification cache | `intent-turn-p1-arm01-20260628-001` |
| `p1:stm:advisor_cache` | `advisor:{turn_id}` | 24h | Advisor selection cache | `advisor-turn-p1-arm02-20260628-001` |
| `p1:stm:confidence_cache` | `conf:{turn_id}` | 24h | Confidence score cache | `conf-turn-p1-arm03-20260628-001` |
| `p1:stm:routing_cache` | `route:{turn_id}` | 24h | Routing decision cache | `route-turn-p1-arm04-20260628-001` |
| `p1:stm:tool_results` | `tool:{tool_id}:{session_id}` | 7d | Raw tool output cache | `tool-IntentClassifier:session-001` |
| `p1:stm:embeddings` | `emb:{turn_id}` | 7d | 128-dim embeddings for similarity | `emb-turn-p1-arm01-20260628-001` |
| `p1:stm:context_packs` | `ctx:{request_id}` | 7d | Assembled context packs | `ctx-req-20260628-001` |
| `p1:stm:rate_limiters` | `rl:{customer_id_hash}` | 1h | Per-customer rate limit counters | `rl-sha256:abc123...` |
| `p1:stm:budget_counters` | `budget:{customer_id_hash}` | 24h | Per-customer budget spend counters | `budget-sha256:abc123...` |

### 2.4 STM Resilience Patterns

```yaml
stm_resilience:
  write_pattern:
    - action: "write"
      destination: "Redis primary"
      replication: "Redis replica (1 sync + 1 async)"
      persistence: "AOF everysec + RDB every 15 min"
    - action: "compress"
      trigger: "session_close"
      target: "LTM"
      transform: "STM record → LTM JSONB fact"
    - action: "sync"
      trigger: "every 5 min + session_close"
      target: "LTM"
      conflict_resolution: "last-write-wins (routing_state)"
    - action: "prune"
      trigger: "TTL expiry"
      policy: "Redis auto-expire"
      backup: "archive to EM before expiry if not yet synced"
  circuit_breaker:
    redis_unavailable: "fallback to in-memory LRU cache (max 1000 items)"
    pgvector_unavailable: "skip semantic search, use exact match"
```

### 2.5 STM Privacy Rules

| Data Field | STM Treatment | Rationale |
|------------|--------------|-----------|
| `customer_id` | **SHA-256 hashed** (`customer_id_hash`) | Active sessions must not leak customer identity |
| `request_payload` | **Embedded only** (128-dim vector) | Raw text/voice/image data never stored in STM |
| `intent_classification` | **Full text** | Required for real-time routing decisions |
| `advisor_selection` | **Full text** | Required for cross-arm coordination |
| `confidence_scores` | **Full text** | Required for confidence-based alerting |
| `routing_state` | **Full text** | Required for execution monitoring |
| `sub_tasks` | **Full text** | Required for re-routing and synthesis |
| `source_ip` | **Redacted** (hashed) | Never store raw customer IPs in STM |
| `raw_multimodal_data` | **Never stored** | Streamed to LTM directly if needed |

---

## 3. Layer 2: Long-Term Memory (LTM)

### 3.1 Technology Stack

| Component | Technology | Purpose | Standard |
|-----------|------------|---------|----------|
| **Database** | PostgreSQL 15 | JSONB document store, relational joins, advisor registry | GAI-OBSERVE standard |
| **Driver** | asyncpg | Async PostgreSQL driver | GAI-OBSERVE standard |
| **ORM** | SQLAlchemy 2.0 | Declarative models, async sessions | GAI-OBSERVE standard |
| **Migrations** | Alembic | Schema versioning | GAI-OBSERVE standard |
| **Filesystem** | MinIO / S3 | Large artifacts (context packs, routing diagrams) | GAI-OBSERVE standard |

### 3.2 LTM Schema

```json
{
  "fact_id": "UUID",
  "category": "enum [intent_classification, advisor_selection, confidence_calibration, routing_execution, cost_record, feedback_event, advisor_profile, capability_map]",
  "key": "string",
  "value": "JSONB object",
  "source": "string (arm_id + tool_id + skill_id)",
  "timestamp": "ISO 8601",
  "confidence": "float 0.0-1.0",
  "expiry": "ISO 8601 (nullable)",
  "customer_id_hash": "SHA-256 (anonymized)",
  "request_id": "string (uuid-v4)",
  "domain_tags": ["string"],
  "ledger_hash": "string (P2 reference)",
  "provenance": ["string"],
  "version": "int"
}
```

### 3.3 LTM Collections (PostgreSQL Tables)

| Table | Purpose | Schema | Retention |
|-------|---------|--------|-----------|
| `p1_ltm_intent_classifications` | Intent classification database | `fact_id, primary_domain, secondary_domains, sub_domains, complexity, urgency, confidence, classification_history` | 7 years |
| `p1_ltm_advisor_selections` | Advisor selection history | `fact_id, selected_advisors, council_type, domain_coverage, cost_estimate, success_rate, selection_rationale` | 7 years |
| `p1_ltm_confidence_calibrations` | Confidence calibration records | `fact_id, model_version, calibration_method, metrics, source_weights, training_samples, last_retrained` | 7 years |
| `p1_ltm_routing_executions` | Routing execution history | `fact_id, sub_tasks, synthesis_status, fallback_triggered, reroute_count, total_latency, customer_satisfaction` | 3 years |
| `p1_ltm_cost_records` | Cost tracking and budget history | `fact_id, customer_id_hash, total_cost, currency, breakdown, budget_status, cost_optimization` | 3 years |
| `p1_ltm_feedback_events` | Feedback and learning events | `fact_id, source, feedback_type, rating, predicted_vs_actual, learning_queue_status` | 3 years |
| `p1_ltm_advisor_profiles` | Advisor capability and reliability profiles | `fact_id, advisor_id, capabilities, reliability_score, success_rate, satisfaction, last_updated` | Permanent |
| `p1_ltm_capability_map` | Domain-to-capability-to-advisor mapping | `fact_id, domain, capability, advisor_ids, confidence, last_updated` | Permanent |

### 3.4 LTM Sync & CRDT Patterns

```yaml
ltm_resilience:
  write_pattern:
    - action: "append_only"
      table: "all_p1_ltm_*"
      policy: "INSERT only; UPDATE via new row with version"
      version_field: "fact_version"
    - action: "crdt_merge"
      trigger: "concurrent findings from multiple arms"
      resolution: "max(confidence), union(tags), max(version)"
      conflict_table: "p1_ltm_advisor_profiles"
    - action: "sync"
      trigger: "STM session_close + every 5 min"
      source: "STM Redis"
      target: "LTM PostgreSQL"
      transform: "STM record → LTM JSONB fact"
    - action: "prune"
      trigger: "expiry date reached"
      policy: "soft delete (mark as archived) → hard delete after 30 days"
      archive_target: "EM TimescaleDB"
  crdt_example:
    - "ARM-01 classifies intent with confidence 0.91, domain G7"
    - "ARM-02 selects advisors with confidence 0.92, primary G7"
    - "CRDT merge: confidence = max(0.91, 0.92), tags = union(arm01_tags, arm02_tags), version = max(v1, v2)"
```

### 3.5 LTM Privacy Rules

| Data Field | LTM Treatment | Rationale |
|------------|--------------|-----------|
| `customer_id` | **SHA-256 hashed** (`customer_id_hash`) | Anonymized for long-term retention |
| `source_ip` | **SHA-256 hashed + salted** | Never recoverable without salt |
| `request_payload` | **128-dim embedding only** | Raw text stored in MinIO with 90-day expiry |
| `raw_artifacts` | **S3 reference only** | Large files stored in MinIO; metadata in JSONB |
| `customer_name` | **Never stored** | Completely excluded from LTM |
| `domain_names` | **Tokenized** (`domain_abc123`) | Reversible only with token map in Vault |
| `advisor_id` | **Full text** | Required for capability mapping and selection history |

---

## 4. Layer 3: Episodic Memory (EM)

### 4.1 Technology Stack

| Component | Technology | Purpose | Standard |
|-----------|------------|---------|----------|
| **Database** | TimescaleDB 2.x (PostgreSQL extension) | Time-series hypertables for routing sessions and confidence trends | GAI-OBSERVE standard |
| **Driver** | asyncpg | Async PostgreSQL driver | GAI-OBSERVE standard |
| **Compression** | TimescaleDB native | Segment-wise compression (15x typical) | GAI-OBSERVE standard |
| **Retention** | TimescaleDB retention policy | Auto-drop after retention period | GAI-OBSERVE standard |

### 4.2 EM Schema

```json
{
  "session_id": "UUID",
  "customer_id_hash": "SHA-256 (anonymized)",
  "persona_id": "P1",
  "arm_id": "enum [ARM-01, ARM-02, ARM-03, ARM-04]",
  "start_time": "ISO 8601",
  "end_time": "ISO 8601",
  "routing_steps": ["string"],
  "tools_used": ["string"],
  "skills_used": ["string"],
  "plugins_used": ["string"],
  "session_result": "JSONB",
  "confidence": "float",
  "confidence_source": "string",
  "calibration_gap": "float",
  "cost_estimate": "float",
  "budget_status": "string",
  "embedding": ["float (512-dim sentence-transformer)"],
  "compression_ratio": "float",
  "ledger_hash": "string (P2 reference)"
}
```

### 4.3 EM Hypertables

| Hypertable | Chunk Interval | Retention | Compression | Purpose |
|------------|---------------|-----------|-------------|---------|
| `p1_em_routing_sessions` | 1 day | 3 years | After 7 days | Full routing session records |
| `p1_em_intent_sessions` | 1 day | 2 years | After 7 days | Intent classification session archives |
| `p1_em_confidence_trends` | 1 hour | 1 year | After 1 day | Time-series of confidence scores |
| `p1_em_council_episodes` | 1 week | 7 years | After 30 days | Council composition and execution records |
| `p1_em_cost_tracking` | 1 day | 3 years | After 7 days | Cost and budget time-series |
| `p1_em_sensor_events` | 1 hour | 90 days | After 1 day | Raw sensor event log |
| `p1_em_feedback_episodes` | 1 day | 3 years | After 7 days | Feedback and learning episode records |

### 4.4 EM Retrieval Patterns

```yaml
em_retrieval:
  pattern_1:
    name: "customer + time_range"
    query: "SELECT * FROM p1_em_routing_sessions WHERE customer_id_hash = $1 AND start_time BETWEEN $2 AND $3"
    use_case: "Show all routing sessions for customer X in Q2 2026"
  pattern_2:
    name: "intent + similarity"
    query: "SELECT * FROM p1_em_intent_sessions ORDER BY embedding <-> $1 LIMIT 10"
    use_case: "Find similar intent classifications to current request"
  pattern_3:
    name: "confidence_trend"
    query: "SELECT time_bucket('1 day', start_time) as day, AVG(confidence), AVG(calibration_gap) FROM p1_em_confidence_trends GROUP BY day"
    use_case: "Trend of confidence and calibration gap over time"
  pattern_4:
    name: "cost_trend"
    query: "SELECT time_bucket('1 day', start_time) as day, SUM(cost_estimate) FROM p1_em_cost_tracking GROUP BY day"
    use_case: "Daily cost trend for budget monitoring"
  pattern_5:
    name: "advisor_reliability"
    query: "SELECT advisor_id, AVG(confidence), COUNT(*) FROM p1_em_routing_sessions WHERE session_result->>'status' = 'completed' GROUP BY advisor_id"
    use_case: "Advisor reliability analysis over time"
```

### 4.5 EM Privacy Rules

| Data Field | EM Treatment | Rationale |
|------------|-------------|-----------|
| `customer_id_hash` | **SHA-256 hashed** | No reversibility in EM |
| `session_result` | **LTM references only** | No duplicate classification text in EM |
| `raw_requests` | **Never stored** | Streamed to cold storage (Glacier) with 90-day expiry |
| `context_packs` | **S3 reference + encrypted** | AES-256-GCM; key in Vault |
| `customer_context` | **Never stored** | Completely excluded |
| `advisor_ids` | **Full text** | Required for reliability and trend analysis |

---

## 5. Memory Hooks & Resilience

### 5.1 Memory Hooks (Same as Initiative 04/05)

```yaml
memory_hooks:
  write_hook:
    trigger: "STM write event"
    action: "Replicate to Redis replica + async flush to LTM"
    retry: "exponential backoff, max 3"
    fallback: "local disk queue"
  read_hook:
    trigger: "Arm query event"
    action: "STM first, LTM if miss, EM if aggregate"
    cache: "Redis LRU for hot LTM queries"
  compress_hook:
    trigger: "STM TTL expiry or session_close"
    action: "Compress STM → LTM; compress LTM → EM"
    algorithm: "TimescaleDB native + JSONB minification"
  sync_hook:
    trigger: "Every 5 minutes + graceful shutdown"
    action: "Sync STM → LTM; verify EM integrity"
    verification: "SHA-256 checksum comparison"
  prune_hook:
    trigger: "Retention policy expiry"
    action: "Soft delete → archive → hard delete"
    audit: "P2 ledger record for every deletion"
```

### 5.2 Special: Intent Classification Correlation Across Requests

```mermaid
sequenceDiagram
    participant ARM01 as ARM-01
    participant ARM02 as ARM-02
    participant LTM as LTM PostgreSQL
    participant EM as EM TimescaleDB

    ARM01->>LTM: Write: intent classification for microservices migration
    ARM02->>LTM: Write: advisor selection for microservices migration
    LTM->>LTM: CRDT merge: union(domains), max(confidence), union(tags)
    LTM->>EM: Write correlation event: {domain, request_count, first_seen, last_seen, avg_confidence}
    EM->>ARM01: Query: "Which requests are similar to current intent?"
    EM-->>ARM01: [3 similar requests in last 30 days]
    ARM01->>ARM01: Cross-request pattern analysis for routing optimization
```

### 5.3 Special: Routing Pattern Recognition

| Pattern | Detection Method | Action | Memory Layer |
|---------|-----------------|--------|--------------|
| **Repeated intent classification** | Semantic similarity search on intent embeddings | Alert D8; update `p1_ltm_intent_classifications` | LTM |
| **Same advisor selected across 5+ requests** | LTM aggregation query | Review advisor capacity; suggest alternatives | LTM → EM |
| **Seasonal routing spike** | EM time-series analysis | Alert D5; pre-position advisor capacity | EM |
| **Novel intent pattern** | No embedding match in LTM | Deep research swarm; create new skill; alert G3 | STM → LTM |
| **Confidence drift** | EM confidence_trend query | Trigger calibration; alert P3; update models | EM |
| **Budget anomaly** | EM cost_tracking query | Alert G1; trigger cost optimization; review pricing | EM |
| **Recurring fallback** | LTM `routing_executions` fallback_triggered | Alert D8; review classification accuracy; trigger retraining | LTM |

---

## 6. Memory Resilience Metrics

| Metric | Target | Measurement | Owner |
|--------|--------|-------------|-------|
| STM write latency | < 10 ms | Redis `INFO stats` | D5 |
| STM read latency | < 5 ms | Redis `LATENCY DOCTOR` | D5 |
| STM → LTM sync lag | < 5 min | Custom Prometheus metric | D5 |
| LTM query latency (p99) | < 100 ms | PostgreSQL `pg_stat_statements` | D5 |
| EM time-series query (p99) | < 500 ms | TimescaleDB `chunk_stats` | D5 |
| Compression ratio | > 10x | TimescaleDB `hypertable_compression_stats` | D5 |
| Memory hook reliability | 99.9% | Prometheus counter `p1_memory_hooks_total` | D5 |
| STM data redaction rate | 100% | Audit log verification | G1 + P2 |
| LTM anonymization rate | 100% | Hash verification script | G1 + P2 |
| EM aggregation rate | 100% | No raw customer identifiers | G1 + P2 |
| pgvector embedding accuracy | 95% | Manual audit of similarity search | D5 |
| 128-dim consistency | 100% | Schema validation across all personas | D5 |

---

## 7. Disaster Recovery

| Scenario | Recovery Plan | RPO | RTO | Owner |
|----------|-------------|-----|-----|-------|
| Redis primary failure | Promote replica; replay AOF | 1s | 30s | D5 |
| PostgreSQL primary failure | Failover to standby; verify LTM consistency | 5 min | 5 min | D5 |
| TimescaleDB failure | Restore from backup; replay WAL | 15 min | 15 min | D5 |
| Full data center failure | Restore from cross-region backup | 1 hour | 4 hours | D5 |
| Data corruption | Rollback to last verified snapshot; replay ledger | 1 hour | 2 hours | P2 + D5 |
| Privacy breach | Isolate affected memory layers; rotate salts; re-hash | 0 | 1 hour | G1 + D2 + P2 |
| pgvector extension failure | Rebuild from LTM embeddings; skip semantic search | 5 min | 10 min | D5 |
| STM cache overflow | Evict LRU; compress to LTM; alert D5 | 0 | 1 min | D5 |

---

## 8. Consistency Models

| Layer | Consistency Model | Implementation | Rationale |
|-------|-------------------|------------------|-----------|
| **STM** | Eventual consistency | Redis primary-replica with AOF | Speed prioritized; 1s RPO acceptable |
| **LTM** | Strong consistency | PostgreSQL ACID + append-only | Data integrity critical for routing history |
| **EM** | Eventual consistency | TimescaleDB async compression | Aggregation prioritized; 15 min sync lag acceptable |
| **Cross-layer sync** | Causal consistency | Memory hooks with version vectors | Maintains causality between STM → LTM → EM |

## 9. Conflict Resolution

| Conflict Type | Resolution Strategy | Example |
|---------------|---------------------|---------|
| **Concurrent intent classification** | Last-write-wins with confidence threshold | Two ARM-01 instances classify same request differently; higher confidence wins |
| **Concurrent advisor selection** | CRDT: max(confidence), union(tags), max(version) | ARM-02 and ARM-04 select different advisors; merge with best scores |
| **STM → LTM sync collision** | Version vector comparison; newer version wins | STM record synced after LTM update; use newer timestamp |
| **EM aggregation duplicate** | Idempotent insert with session_id primary key | Same session written twice; second write ignored |
| **Cross-persona memory conflict** | Domain-tag isolation + G1 arbitration | P1 and P3 write conflicting confidence scores; tag by persona, G1 mediates if needed |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team
**Classification:** Internal — Platform Critical — Privacy Critical
**Next Review:** 2026-07-28
