# SKILL_REGISTRY.md
## Persona P1 — The Router | Skill Definitions

**Version:** 1.0.0
**Status:** Draft
**Date:** 2026-06-28
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`
**Master Strategy:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\skills-hooks-plugins-strategy\STRATEGY.md`

---

## 1. Skill Taxonomy

P1 The Router leverages **10 skills** from the GAI-OBSERVE ecosystem, designed for intent classification, confidence scoring, advisor selection, request decomposition, context preparation, routing execution, fallback management, council composition, cost optimization, and feedback collection. Skills are reusable procedures defined in `SKILL.md` files that provide consistent, high-quality execution across all arms.

```mermaid
graph LR
    subgraph Skills["📚 P1 Skill Registry — 10 Skills"]
        CLASSIFY[Classification<br/>IntentClassification]
        SCORE[Scoring<br/>ConfidenceScoring]
        SELECT[Selection<br/>AdvisorSelection, CouncilComposition]
        ROUTE[Routing<br/>RequestDecomposition, RoutingExecution, FallbackManagement]
        CONTEXT[Context<br/>ContextPreparation]
        OPT[Optimization<br/>CostOptimization]
        FEEDBACK[Feedback<br/>FeedbackCollection]
    end
```

---

## 2. Classification Skills

### SKILL-01: `IntentClassification`

| Field | Value |
|-------|-------|
| **Skill Name** | `IntentClassification` |
| **Description** | Classify customer intent into structured taxonomy with domain classification, sub-domain identification, complexity assessment, urgency scoring, and constraint extraction. Produces a structured IntentClassification that drives downstream advisor selection, council composition, and request routing. |
| **Owner** | P1 The Router |
| **Trigger** | Every incoming request (REST, WebSocket, CLI, File, Kafka, Scheduler) |
| **Input** | `{request_id: string, customer_id: string, request_payload: object, request_type: enum [text, voice, image, structured, multimodal], context: object, constraints: object, extraction_depth: enum [standard, deep, comprehensive]}` |
| **Output** | `{intent_classification: {primary_domain: string, secondary_domains: array, tertiary_domains: array, sub_domains: array, complexity: enum [simple, medium, high, critical], urgency: enum [low, medium, high, critical], constraints: object, required_capabilities: array}, confidence: float, confidence_source: string, processing_time_ms: int, ledger_hash: string}` |
| **Procedure** | 1. Parse input modality using MultiModalParser. 2. Extract entities and signals using NLU_Engine. 3. Map entities to advisor domain taxonomy using DomainMapper. 4. Assess complexity using ComplexityAssessor. 5. Detect urgency using UrgencyDetector. 6. Extract constraints using ConstraintExtractor. 7. Produce IntentClassification object. 8. Score confidence using ConfidenceScorer. 9. Validate and return. |
| **Quality Gates** | Intent class must map to valid domain in taxonomy. Complexity must be in [simple, medium, high, critical]. Urgency must be in [low, medium, high, critical]. Confidence must be in [0.0, 1.0]. Every claim must have source attribution. |
| **Error Handling** | On parse failure: retry with relaxed parser. On domain mismatch: flag for human review. On low confidence (< 0.50): trigger fallback. On multi-modal failure: fallback to text extraction. On timeout: return partial classification with warning. |
| **Evidence** | Classification hash recorded in P2 ledger. Input/output embeddings stored in STM. |
| **Example** | Input: "Migrate monolith to microservices, HIPAA-compliant, ship by Q3" → Output: primary_domain: G7, secondary_domains: [D9, D2], sub_domains: [architecture_migration, microservices, security_compliance, hipaa], complexity: HIGH, urgency: HIGH, confidence: 0.91 |

---

## 3. Scoring Skills

### SKILL-02: `ConfidenceScoring`

| Field | Value |
|-------|-------|
| **Skill Name** | `ConfidenceScoring` |
| **Description** | Calculate comprehensive confidence scores for routing decisions using Bayesian, frequentist, and ML-based methods with ensemble combination and calibration. Every score includes source attribution, calibration status, and recommended action. |
| **Owner** | P1 The Router |
| **Trigger** | Post-classification, post-selection, or on-demand via REST/Kafka |
| **Input** | `{request_id: string, routing_decision: object, classification_result: object, historical_context: object, calibration_model: enum [ensemble, bayesian, frequentist, ml, prior]}` |
| **Output** | `{confidence: float, confidence_source: string, calibration_status: enum [well_calibrated, under_confident, over_confident, unknown], calibration_gap: float, source_attribution: array, recommended_action: enum [proceed, caution, review, escalate], processing_time_ms: int}` |
| **Procedure** | 1. Parse routing decision. 2. Calculate Bayesian confidence using Bayesian_Classifier. 3. Calculate frequentist confidence using historical success rates. 4. Predict ML confidence using ML_Router. 5. Ensemble combine with weight optimization. 6. Calibrate final score using Calibration_Tool. 7. Attribute sources. 8. Return score with metadata. |
| **Quality Gates** | Confidence must be in [0.0, 1.0]. Calibration gap must be < 0.10. Source attribution must be complete with model version and weight. ECE must be < 0.05 for well_calibrated status. |
| **Error Handling** | On model failure: exclude model and reweight ensemble. On calibration failure: return uncalibrated score with warning. On timeout: return prior-based conservative score. On all models fail: return 0.30 with "unknown" source. |
| **Evidence** | Score hash, calibration metrics, and source attribution recorded in P2 ledger. |
| **Example** | Input: routing decision for G7+D9+D2 → Output: confidence: 0.90, source: ensemble, calibration_status: well_calibrated, calibration_gap: 0.03, ECE: 0.02 |

---

## 4. Selection Skills

### SKILL-03: `AdvisorSelection`

| Field | Value |
|-------|-------|
| **Skill Name** | `AdvisorSelection` |
| **Description** | Select optimal advisor(s) based on capability match, availability, cost, reliability, and historical success. Returns ranked selection with rationale, cost estimate, and confidence. |
| **Owner** | P1 The Router |
| **Trigger** | Post-classification or on-demand via REST/Kafka |
| **Input** | `{request_id: string, intent_classification: object, context: object, constraints: object, preferred_advisors: array, excluded_advisors: array, max_cost_usd: float, deadline: string}` |
| **Output** | `{selected_advisors: array, council_composition: object, cost_estimate: object, budget_status: string, confidence: float, confidence_source: string, processing_time_ms: int, ledger_hash: string}` |
| **Procedure** | 1. Parse intent classification. 2. Query advisor registry using MDO_Connector. 3. Match required capabilities using AdvisorMatcher. 4. Check availability using AvailabilityChecker. 5. Score reliability using AdvisorReliabilityScorer. 6. Estimate cost using CostEstimator. 7. Apply budget guard using BudgetGuard. 8. Optimize selection using CostOptimizer. 9. Return selection with rationale. |
| **Quality Gates** | Selected advisors must have required capabilities. Cost must be within budget. Availability must be confirmed. Confidence must be in [0.0, 1.0]. Every selection must have rationale. |
| **Error Handling** | On no match: trigger fallback with gap analysis. On budget exceeded: downgrade or escalate to G1. On availability conflict: suggest next-best alternatives. On registry unavailable: use cached registry (max 1h stale). |
| **Evidence** | Selection hash, advisor scores, and cost breakdown recorded in P2 ledger. |
| **Example** | Input: intent for microservices + HIPAA → Output: selected: [G7, D9, D2], council: {primary: [G7, D9, D2], secondary: [G1, D3], advisory: [D1]}, cost: 45000, confidence: 0.92 |

---

### SKILL-04: `CouncilComposition`

| Field | Value |
|-------|-------|
| **Skill Name** | `CouncilComposition` |
| **Description** | Compose optimal council for complex multi-domain requests with primary, secondary, and advisory roles, integration points, and execution sequencing. |
| **Owner** | P1 The Router |
| **Trigger** | When complexity >= HIGH or domains >= 2 |
| **Input** | `{required_domains: array, complexity: enum [simple, medium, high, critical], budget_usd: float, timeline_weeks: float, preferred_advisors: array}` |
| **Output** | `{council_composition: {primary: array, secondary: array, advisory: array, integration_points: array, execution_sequence: array}, total_cost_estimate_usd: float, total_timeline_weeks: float, confidence: float, processing_time_ms: int}` |
| **Procedure** | 1. Identify required domains. 2. Select primary advisors per domain using AdvisorMatcher. 3. Select secondary advisors for cross-cutting concerns. 4. Assign advisory roles for quality and governance. 5. Define integration points and handoff sequences. 6. Estimate total cost and timeline. 7. Validate coverage. 8. Return composition. |
| **Quality Gates** | Council must cover all required domains. Primary advisors must have >= 0.80 confidence. Integration points must be defined. Execution sequence must be acyclic. |
| **Error Handling** | On missing domain coverage: flag gap and suggest expansion. On high cost: suggest phased approach or alternative advisors. On optimization timeout: return greedy solution. |
| **Evidence** | Council composition hash recorded in P2 ledger. |
| **Example** | Input: domains [G7, D9, D2, G1, D3, D1] → Output: primary: [G7, D9, D2], secondary: [G1, D3], advisory: [D1], integration_points: [architecture_approval, security_review, delivery_planning], cost: 45000, weeks: 12 |

---

## 5. Routing Skills

### SKILL-05: `RequestDecomposition`

| Field | Value |
|-------|-------|
| **Skill Name** | `RequestDecomposition` |
| **Description** | Split complex requests into independent sub-tasks with clear boundaries, dependency mapping, and effort estimation. Validates coverage and detects cycles. |
| **Owner** | P1 The Router |
| **Trigger** | When complexity >= HIGH or domains >= 2 |
| **Input** | `{request_id: string, intent_classification: object, context: object, max_sub_tasks: int}` |
| **Output** | `{sub_tasks: array, dependency_graph: {nodes: array, edges: array, execution_order: array}, coverage_validation: enum [complete, partial, gaps], gaps: array, processing_time_ms: int}` |
| **Procedure** | 1. Analyze intent classification. 2. Identify independent domains. 3. Define sub-task boundaries. 4. Map dependencies using DependencyMapper. 5. Detect cycles. 6. Estimate effort per sub-task. 7. Validate decomposition coverage. 8. Return result. |
| **Quality Gates** | All domains must be covered by sub-tasks. Dependencies must be acyclic. Sub-tasks must be independently executable. Each sub-task must have required capabilities. |
| **Error Handling** | On missing domain coverage: flag gap and suggest manual decomposition. On cyclic dependency: break cycle and flag for manual review. On timeout: return single-task decomposition. |
| **Evidence** | Decomposition hash and dependency graph recorded in P2 ledger. |
| **Example** | Input: multi-domain intent → Output: sub_tasks: [t-001 (G7), t-002 (D9), t-003 (D2)], dependencies: {t-001 → t-002, t-001 → t-003}, execution_order: [t-001, t-002, t-003] |

---

### SKILL-06: `RoutingExecution`

| Field | Value |
|-------|-------|
| **Skill Name** | `RoutingExecution` |
| **Description** | Execute routing plan: dispatch sub-tasks to selected advisors, monitor execution, handle failures, re-route if needed, collect responses, and synthesize results. |
| **Owner** | P1 The Router |
| **Trigger** | Post-selection or on-demand via REST/Kafka |
| **Input** | `{request_id: string, sub_tasks: array, advisor_selection: object, routing_mode: enum [parallel, sequential, hybrid], context: object, constraints: object, max_retries: int}` |
| **Output** | `{routing_result: {status: enum [completed, partial, failed], sub_tasks: array, synthesized_response: object, fallback_triggered: boolean, fallback_reason: string, confidence: float, processing_time_ms: int, ledger_hash: string}}` |
| **Procedure** | 1. Initialize state machine using StateManager. 2. Dispatch sub-tasks in execution order using RoutingEngine. 3. Monitor execution using ExecutionMonitor. 4. Detect failures and trigger re-routing using ReRoutingEngine. 5. Collect responses from advisors. 6. Synthesize results using ResponseSynthesizer. 7. Prepare fallback plan using FallbackHandler. 8. Update state and return result. |
| **Quality Gates** | All sub-tasks must complete or fallback. Responses must be collected within SLA. Synthesis must preserve provenance. State transitions must be valid. |
| **Error Handling** | On advisor failure: re-route to alternative using ReRoutingEngine. On all alternatives exhausted: trigger fallback using FallbackHandler. On timeout: partial delivery with status. On synthesis failure: concatenate responses without synthesis. |
| **Evidence** | Routing hash, state transitions, and sub-task outcomes recorded in P2 ledger. |
| **Example** | Input: 3 sub-tasks for G7, D9, D2 → Output: status: completed, all sub-tasks successful, synthesized response delivered, fallback: false, confidence: 0.90 |

---

### SKILL-07: `FallbackManagement`

| Field | Value |
|-------|-------|
| **Skill Name** | `FallbackManagement` |
| **Description** | Generate and execute fallback strategies when routing fails: no advisor matches, low confidence, budget exceeded, all advisors unavailable, or service failures. Returns safe responses with escalation paths. |
| **Owner** | P1 The Router |
| **Trigger** | On routing failure, low confidence, or no match |
| **Input** | `{request_id: string, reason: enum [no_match, low_confidence, budget_exceeded, all_unavailable, service_failure, timeout], intent: string, customer_context: object, language: string}` |
| **Output** | `{fallback_response: string, escalation_path: string, human_handoff_available: boolean, estimated_human_response_time: string, alternatives: array, confidence: float, processing_time_ms: int}` |
| **Procedure** | 1. Assess fallback reason. 2. Select fallback strategy: degrade, safe_default, or human_escalate. 3. Generate safe response using Fallback_Defaults templates. 4. Preserve context for retry. 5. Notify relevant personas (D5, G1). 6. Log fallback decision. 7. Return result. |
| **Quality Gates** | Fallback response must be helpful and safe. Escalation path must be clear. Context must be preserved for retry. Confidence must be conservative (<= 0.50). |
| **Error Handling** | On fallback generation failure: return generic safe response. On escalation failure: alert D5. On template missing: return static fallback. On LLM failure: return minimal safe response. |
| **Evidence** | Fallback hash and escalation record recorded in P2 ledger. |
| **Example** | Input: quantum computing request, no match → Output: "We don't currently have a quantum computing specialist. We can: (1) connect you with a partner network, (2) route to Knowledge Curator for research, (3) add to capability roadmap. Escalation: human specialist within 24h." |

---

## 6. Context Skills

### SKILL-08: `ContextPreparation`

| Field | Value |
|-------|-------|
| **Skill Name** | `ContextPreparation` |
| **Description** | Gather relevant history, previous interactions, knowledge base entries, and constraints from memory layers to enrich classification and routing context. Assembles context packs with provenance validation. |
| **Owner** | P1 The Router |
| **Trigger** | Pre-classification, pre-routing, or on-demand |
| **Input** | `{request_id: string, customer_id: string, query: string, max_results: int, sources: array [stm, ltm, em]}` |
| **Output** | `{context_pack: {history: array, knowledge_entries: array, constraints: object, provenance: array}, freshness_scores: object, processing_time_ms: int}` |
| **Procedure** | 1. Query STM for recent sessions using MemoryFabric. 2. Query LTM for customer history. 3. Query EM for pattern matches. 4. Assemble context pack using Context_Preserver. 5. Validate provenance. 6. Score freshness. 7. Return result. |
| **Quality Gates** | Context must be from verified sources. Provenance tags required for every entry. Freshness must be scored. Sensitive data must be redacted. |
| **Error Handling** | On missing history: proceed with empty context. On stale context: flag freshness. On memory unavailable: use in-memory LRU cache. On PII detected: redact and alert. |
| **Evidence** | Context pack hash and provenance list recorded in P2 ledger. |
| **Example** | Input: customer "cust-001", query "microservices migration" → Output: history: [3 past requests], knowledge_entries: [2 relevant articles], constraints: {budget: 45000, timeline: 12 weeks}, provenance: [source_1, source_2] |

---

## 7. Optimization Skills

### SKILL-09: `CostOptimization`

| Field | Value |
|-------|-------|
| **Skill Name** | `CostOptimization` |
| **Description** | Optimize selection, routing, and scoring pipelines for cost and latency under budget constraints. Selects model tiers, caches frequent results, batches requests, and monitors cost per request. |
| **Owner** | P1 The Router |
| **Trigger** | Pre-execution or on-demand via REST/Kafka |
| **Input** | `{request_id: string, complexity: enum [simple, medium, high, critical], budget_remaining_usd: float, priority: enum [critical, high, normal, low], pipeline: enum [classify, select, score, route]}` |
| **Output** | `{recommended_tier: enum [premium, balanced, economy], estimated_cost_usd: float, latency_estimate_ms: int, cache_hit: boolean, batch_opportunity: boolean, monitoring_enabled: boolean, processing_time_ms: int}` |
| **Procedure** | 1. Check budget guard using BudgetGuard. 2. Select model tier based on complexity and priority. 3. Check cache for frequent requests. 4. Identify batch opportunities. 5. Monitor cost per request. 6. Return optimization plan. |
| **Quality Gates** | Cost per request must not exceed budget. Latency must meet SLA. Model tier must be appropriate for complexity. |
| **Error Handling** | On budget exceeded: downgrade model tier. On latency exceeded: return partial result. On cache corruption: bypass cache. On monitoring failure: continue with warning. |
| **Evidence** | Optimization hash and cost estimate recorded in P2 ledger. |
| **Example** | Input: high complexity, budget remaining 45000, priority: high → Output: tier: balanced, estimated_cost: 45000, latency: 5000ms, cache_hit: false, batch: true |

---

## 8. Feedback Skills

### SKILL-10: `FeedbackCollection`

| Field | Value |
|-------|-------|
| **Skill Name** | `FeedbackCollection` |
| **Description** | Collect and integrate post-routing feedback from customers, advisors, and P3 verification to improve future routing decisions, confidence calibration, and advisor matching. |
| **Owner** | P1 The Router |
| **Trigger** | Post-routing completion or on-demand via REST/Kafka |
| **Input** | `{request_id: string, source: enum [customer, advisor, p3, system], feedback: {rating: int, comment: string, predicted_confidence: float, actual_outcome: enum [success, partial, failure], advisor_fit_score: float}}` |
| **Output** | `{feedback_id: string, status: enum [recorded, queued, failed], learning_queue_position: int, next_retraining_trigger: string, processing_time_ms: int}` |
| **Procedure** | 1. Track routing outcome using OutcomeTracker. 2. Compare predicted vs actual confidence. 3. Compare predicted vs actual advisor fit. 4. Update confidence calibration using Calibration_Tool. 5. Update advisor reliability scores. 6. Write to LTM learning queue. 7. Trigger periodic model retraining if threshold reached. 8. Return result. |
| **Quality Gates** | Feedback must have outcome and request_id. Rating must be in [1, 5]. Predicted confidence must be in [0.0, 1.0]. |
| **Error Handling** | On missing feedback: queue reminder. On outcome mismatch: flag for review. On Kafka failure: write to local disk queue. On retraining trigger failure: schedule retry. |
| **Evidence** | Feedback hash and learning queue entry recorded in P2 ledger. |
| **Example** | Input: customer rating 5, predicted confidence 0.90, actual outcome success → Output: feedback recorded, learning_queue: 42, next_retraining: 2026-06-29T00:00:00Z |

---

## 9. Skill Binding Matrix

| Skill | ARM-01 | ARM-02 | ARM-03 | ARM-04 | Total |
|-------|--------|--------|--------|--------|-------|
| `IntentClassification` | ✅ | — | — | — | 1 |
| `ConfidenceScoring` | ✅ | — | ✅ | — | 2 |
| `AdvisorSelection` | — | ✅ | — | — | 1 |
| `CouncilComposition` | — | ✅ | — | — | 1 |
| `RequestDecomposition` | — | — | — | ✅ | 1 |
| `RoutingExecution` | — | — | — | ✅ | 1 |
| `FallbackManagement` | — | — | — | ✅ | 1 |
| `ContextPreparation` | ✅ | — | — | ✅ | 2 |
| `CostOptimization` | ✅ | ✅ | ✅ | — | 3 |
| `FeedbackCollection` | — | — | ✅ | — | 1 |
| **Total per arm** | **4** | **3** | **2** | **3** | **10** |

---

## 10. Skill Quality Metrics

| Skill | Target Accuracy | Target Latency | Evidence Required | P3 Verification |
|-------|-----------------|---------------|-------------------|-----------------|
| `IntentClassification` | 95% domain accuracy | < 500ms (simple), < 5s (complex) | Classification hash | Yes |
| `ConfidenceScoring` | ECE < 0.05 | < 200ms (cached), < 1000ms (fresh) | Calibration metrics | Yes |
| `AdvisorSelection` | 90% customer satisfaction | < 500ms | Selection rationale | Yes |
| `CouncilComposition` | 100% domain coverage | < 1000ms | Council composition hash | Yes |
| `RequestDecomposition` | 100% acyclic dependencies | < 2000ms (simple), < 5000ms (complex) | Dependency graph | No |
| `RoutingExecution` | 99% dispatch success | < 30s total | State transition log | Yes |
| `FallbackManagement` | 100% safe response | < 2000ms | Fallback hash | No |
| `ContextPreparation` | 95% relevance | < 3000ms | Provenance list | No |
| `CostOptimization` | 100% budget compliance | < 100ms | Cost estimate | No |
| `FeedbackCollection` | 100% record success | < 500ms | Feedback hash | No |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team
**Classification:** Internal — Platform Critical
**Next Review:** 2026-07-28
