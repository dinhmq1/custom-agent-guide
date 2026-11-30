# Meeting 12 — Rule Recommendation Orchestration and Data Architecture

> **Transcript note:** The supplied Meeting 12 transcript is identical to Meeting 11. No new decisions can be verified. This document captures the implementation-oriented analysis of that same discussion, not a separate set of approvals.

## 1. Executive summary

The proposed asynchronous pipeline begins with rule set creation, triggers profiling from the UI, invokes AI Apps through a Lambda completion handler, persists generated recommendations, and displays the latest run in the Recommendations tab. A single generation can produce multiple independently reviewable rules.

## 2. Decision register

| Decision | Status |
|---|---|
| Add recommendation flag to rule set table and set true for new sets | Agreed |
| UI triggers profiling after save; flag stays on rule set | Agreed |
| Profiling completion triggers Lambda | Agreed direction |
| Lambda invokes recommendation API with rule set UUID | Agreed |
| AI Apps persists recommendations | Agreed |
| UI retrieves latest run and displays processing banner | Agreed direction |
| Rule Authoring schema for recommended rules | Tentative |
| Cross-schema writes | Proposed |
| Separate generation and RAG concepts | Supported direction |
| Flag consumption, execution status and decision ownership | Unresolved |

## 3. Happy-path sequence

```mermaid
sequenceDiagram
    actor User
    participant UI as Rule Authoring UI
    participant RA as Rule Authoring API
    participant DB as Rule Authoring Schema
    participant P as Profiler
    participant L as AWS Lambda
    participant AI as AI Apps
    participant AIDB as AI Apps Schema
    User->>UI: Submit new rule set
    UI->>RA: Create rule set
    RA->>DB: Save recommendRules = true
    RA-->>UI: Return ruleSetUuid
    UI->>P: Trigger profiling(ruleSetUuid)
    P-->>UI: Job initiated
    P->>L: Profiling completed(ruleSetUuid)
    L->>AI: Recommend rules(ruleSetUuid)
    AI->>AI: Retrieve profile and generate recommendations
    AI->>AIDB: Persist generation
    AI->>DB: Persist recommendations (tentative)
    loop Check availability
        UI->>RA: Retrieve latest recommendations
        RA-->>UI: Status and results
    end
    UI-->>User: Display recommendation cards
```

This is the happy path only. The flag eligibility check, failure handling, reset policy and exact retrieval API remain undefined.

## 4. Frontend responsibilities

- Submit rule set with recommendation flag and retrieve UUID.
- Trigger profiling and handle initiation failures.
- Retrieve and poll recommendation status while processing.
- Display recommendations, manage temporary Accept/Dismiss selections and submit decisions.
- Do not invoke AI generation after profiling completion; that responsibility belongs to backend orchestration.

## 5. Recommendation flag semantics

| Candidate meaning | Interpretation |
|---|---|
| `recommendationEnabled` | Persistent feature configuration |
| `recommendationRequested` | One-time request for eligible profile completion |
| `recommendationStatus` | Execution lifecycle |

If recurring recommendations are out of MVP scope, an indefinitely true flag must not cause every scheduled profile to invoke AI. Define consumption and recovery explicitly. Prefer a separate execution record for workflow status.

## 6. One generation, multiple recommendations

One English-to-rule generation typically returns one output; a profile-based generation can return zero or many. Example: ten recommendations, four accepted, three dismissed and three pending. The execution is completed even though review is not.

Execution status and per-output decision status must remain separate.

## 7. Proposed data architecture

```mermaid
erDiagram
    RULE_SET ||--o{ RECOMMENDATION_RUN : initiates
    RECOMMENDATION_RUN o|--o{ AI_GENERATION : invokes
    AI_GENERATION ||--o{ RECOMMENDED_RULE : produces
    RULE_SET ||--o{ DQ_RULE : contains
    RECOMMENDED_RULE o|--o| DQ_RULE : adopted_as
    RULE_SET {
        uuid id PK
        boolean recommend_rules
    }
    RECOMMENDATION_RUN {
        uuid id PK
        uuid rule_set_id FK
        uuid profile_id
        string status
    }
    AI_GENERATION {
        uuid id PK
        uuid recommendation_run_id
        string use_case
        string status
    }
    RECOMMENDED_RULE {
        uuid id PK
        uuid generation_id
        string expression
        string description
        string decision_status
        string reviewed_by
        datetime reviewed_at
    }
    DQ_RULE {
        uuid id PK
        uuid rule_set_id FK
        uuid recommended_rule_id
        boolean is_ai_generated
        string expression
    }
```

### Simplified MVP alternative

| Schema | Table | Key fields |
|---|---|---|
| Rule Authoring | RULE_SET | id, name, recommend_rules |
| Rule Authoring | DQ_RULE | id, rule_set_id, is_ai_generated, recommended_rule_id |
| Rule Authoring | RECOMMENDED_RULE | id, generation_id, rule_set_id, expression, description, decision_status, reviewed_at, reviewed_by |
| AI Apps | AI_GENERATION | id, rule_set_id, profile_execution_id, use_case, execution_status, timestamps, error_message |

In this alternative, AI_GENERATION also tracks workflow execution. It must be created early enough to represent profiling and initiation failures, not just LLM invocation. If that overload is undesirable, retain a dedicated recommendation run table. Table locations are proposed, not approved.

## 8. Database ownership

Rule Authoring is a reasonable home for business-facing recommendation records because they are tied to rule sets and operational rule adoption. AI Apps can retain immutable generation data. Prefer explicit service contracts rather than direct cross-schema writes when independent deployment and domain ownership matter. Shared-database access is a possible alternative if deliberately governed.

## 9. Frontend state machine

```mermaid
stateDiagram-v2
    [*] --> NotRequested
    NotRequested --> Pending: Request recommendations
    Pending --> Profiling
    Pending --> Failed: Initiation failure
    Profiling --> Generating: Profile complete
    Profiling --> Failed
    Generating --> Ready: Results available
    Generating --> Empty: Zero results
    Generating --> Failed
    Ready --> Reviewing
    Reviewing --> Submitting
    Submitting --> Submitted: Success
    Submitting --> Reviewing: Failure
    Failed --> Pending: Retry
```

A missing recommendation row is not a valid indicator of processing. Provide explicit status, including completed-empty and failed states. Users should be able to navigate away while jobs run.

## 10. Proposed frontend API contract

`GET /api/rule-sets/{ruleSetUuid}/recommendations/latest`

```typescript
type RecommendationStatus = 'NOT_REQUESTED' | 'PENDING' | 'PROFILING' | 'GENERATING' | 'COMPLETED' | 'FAILED';
type RecommendationDecision = 'PENDING' | 'ACCEPTED' | 'REJECTED';
interface RecommendedRule {
  uuid: string;
  generationUuid: string;
  name: string;
  description: string;
  expression: string;
  decision: RecommendationDecision;
}
interface RecommendationResponse {
  ruleSetUuid: string;
  generationUuid: string | null;
  status: RecommendationStatus;
  recommendations: RecommendedRule[];
  startedAt?: string;
  completedAt?: string;
  errorMessage?: string;
}
```

Processing and completed-empty responses both have `recommendations: []`; only explicit status distinguishes them.

`POST /api/rule-sets/{ruleSetUuid}/recommendations/decisions`

```json
{
  "generationUuid": "GEN-001",
  "decisions": [
    {"recommendationUuid": "REC-001", "decision": "ACCEPTED"},
    {"recommendationUuid": "REC-002", "decision": "REJECTED"}
  ]
}
```

Endpoints and response structures are illustrative, not confirmed contracts.

## 11. Risk register

| Risk | Severity | Mitigation |
|---|---|---|
| Flag never reset/consumed | Critical | Explicit lifecycle |
| No execution status | Critical | Persist workflow state |
| Duplicate Lambda invocation | High | Idempotency key and atomic claim |
| UI fails to trigger profiler | High | Retry or backend-owned dispatch |
| Cross-schema coupling | High | Define service ownership |
| Zero recommendations | High | Explicit completed-empty UI |
| Partial persistence | High | Transaction/recovery strategy |
| Concurrent reviewers | High | Version checks |
| Stale latest run | Medium | Run/profile correlation |
| Excessive polling | Medium | Stop in terminal/inactive states |
| Unintended recurring inference | High | Explicit trigger policy |
| Missing lineage | High | Persist generation/output identifiers |

## 12. Implementation backlog (suggested ownership)

### Rule Authoring Backend

- [ ] Add recommendation flag and define consumption/reset behavior.
- [ ] Implement status and retrieval API.
- [ ] Implement decision submission and operational rule creation.

### Profiling / AWS

- [ ] Extend completion event handling and pass rule set UUID.
- [ ] Invoke recommendation API after eligible completion.
- [ ] Implement duplicate event protection.

### AI Apps

- [ ] Implement recommendation endpoint and profile retrieval.
- [ ] Support multiple outputs per generation.
- [ ] Persist generation history and results through agreed ownership boundary.

### Frontend

- [ ] Update rule set submission and trigger profiling.
- [ ] Implement Recommendations tab and polling.
- [ ] Implement processing, empty, success and failure states.
- [ ] Implement Accept/Dismiss selections and consolidated Submit.
- [ ] Handle errors and retry behavior.

### Architecture

- [ ] Finalize schema ownership and generation relationships.
- [ ] Define cross-service consistency strategy.
- [ ] Document API contracts and sequence diagram.

## 13. Proposed architectural decision records

| ADR | Title | Priority |
|---|---|---|
| ADR-001 | Event-driven recommendation orchestration | High |
| ADR-002 | Recommendation flag semantics | Critical |
| ADR-003 | Execution lifecycle | Critical |
| ADR-004 | One-to-many generation model | High |
| ADR-005 | Recommended rule ownership | High |
| ADR-006 | Decision persistence | High |
| ADR-007 | Consistency and idempotency | High |
| ADR-008 | Frontend polling | Medium |

## 14. Leadership opportunity

Drive alignment around four questions: what initiates the workflow, what tracks execution, what stores AI outputs, and what stores adoption decisions? Document decisions before implementing individual flags and tables. These are domain modeling questions, not merely frontend concerns.

## 15. Final assessment and limitations

Prioritize reliable asynchronous orchestration, explicit execution status, individual decisions, idempotency, and API contracts for the December 18 MVP. Defer semantic duplicate detection, confidence scores, recurring generation, and advanced lineage reporting.

The transcript duplicates Meeting 11. No additional approvals are inferred. Models, endpoints, risk severities, ADRs and backlog ownership are recommendations. Existing source code and database schemas were not available for verification. The key blocker remains the backend execution and persistence contract.
