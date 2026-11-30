# Meeting 11 — AI Rule Recommendation Architecture

**Topics:** Profiling orchestration, AWS Lambda, recommendation APIs, database ownership, generation relationships and frontend integration.

## 1. Executive summary

Meeting 11 advances the orchestration discussion from Meeting 10 into an event-driven design. The UI saves a new rule set with a recommendation flag and triggers profiling. After completion, Lambda invokes AI Apps using the rule set UUID. AI Apps generates and persists recommendations, which the UI retrieves from the latest run. Database ownership, flag lifecycle and individual decision persistence remain open.

## 2. Decision register

| Topic | Direction | Status |
|---|---|---|
| Recommendation flag | Add to rule set table | Agreed |
| New rule sets | Set flag true | Agreed |
| Profiling initiation | UI triggers after save | Agreed |
| Flag parameter | Persist on rule set; not passed to profiler | Agreed |
| Profiling completion | Lambda-based handling | Agreed direction |
| Recommendation API | Lambda passes rule set UUID | Agreed |
| Persistence | AI Apps writes generated recommendations | Agreed |
| UI retrieval | Latest run; processing banner while waiting | Agreed direction |
| Recommended rules table | Rule Authoring schema favored initially | Tentative |
| Cross-schema writes | AI Apps may write application schemas | Proposed |
| Generations and RAG | Separate concepts/tables | Supported direction |
| One-to-many generation | One generation produces multiple rules | Identified |
| Flag reset and Accept/Dismiss ownership | Undefined | Open |

## 3. End-to-end sequence diagram

```mermaid
sequenceDiagram
    actor User
    participant UI as React UI
    participant RA as Rule Authoring API
    participant DB as Rule Authoring Schema
    participant P as Profiler
    participant L as AWS Lambda
    participant AI as AI Apps API
    participant AIDB as AI Apps Schema
    User->>UI: Submit new rule set
    UI->>RA: Create rule set
    RA->>DB: Save recommendRules = true
    RA-->>UI: Return ruleSetUuid
    UI->>P: Trigger profiling(ruleSetUuid)
    P-->>UI: Job initiated
    Note over UI,P: User may navigate away
    P->>P: Execute profiling
    P->>L: Profiling completion(ruleSetUuid)
    L->>RA: Check recommendation eligibility (proposed)
    RA-->>L: Flag / eligibility
    alt Eligible
        L->>AI: Recommend rules(ruleSetUuid)
        AI->>AI: Retrieve profile and generate rules
        AI->>AIDB: Persist generation
        AI->>DB: Persist recommendations (tentative ownership)
    else Not eligible
        L->>L: Skip recommendation
    end
    User->>UI: Open Recommendations tab
    loop While processing
        UI->>RA: Retrieve latest run and status
        RA-->>UI: Status and available recommendations
    end
    UI-->>User: Display results
```

Flag checking, explicit status retrieval, and table placement shown here are proposals or tentative details, not all confirmed.

## 4. Component responsibilities

| Component | Responsibility |
|---|---|
| React UI | Create rule set, initiate profiling, retrieve status/results, review decisions |
| Rule Authoring API | Manage rule sets and operational rules |
| Profiler | Execute data profiling |
| Lambda | Invoke recommendation API after eligible completion |
| AI Apps | Retrieve profile context, generate recommendations, persist results |
| AI Apps schema | Generation history and AI-specific data |
| Rule Authoring schema | Rule sets, operational rules, potentially recommendation records |

Once the UI triggers profiling, it should not initiate AI generation itself. Processing continues independently of the browser.

## 5. Recommendation flag lifecycle

The flag may mean persistent feature configuration, a one-time recommendation request, or an execution indicator. Those meanings are different. A flag left true could cause subsequent scheduled profiles to trigger unintended inference.

Recommendation: define one-time request consumption and retry behavior, or separate persistent configuration from execution status. Do not use a Boolean alone as a job state machine.

## 6. Execution status and frontend states

Zero recommendation rows do not prove that profiling is still running. The job might be queued, failed, or completed with no results.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Profiling
    Pending --> Failed
    Profiling --> Generating
    Profiling --> Failed
    Generating --> Completed
    Generating --> Failed
    Failed --> Pending: Retry
```

| Status | UI behavior |
|---|---|
| Not requested | Offer recommendation action |
| Pending | Queued message |
| Profiling | Profiling progress |
| Generating | AI generation progress |
| Completed with results | Display cards |
| Completed without results | Empty state |
| Failed | Error and retry |

Polling should stop on terminal states or when the tab is inactive. Five seconds is an illustrative polling interval, not a meeting decision.

## 7. Database ownership

| Consideration | AI Apps ownership | Rule Authoring ownership |
|---|---|---|
| Generation analytics | Natural | Requires correlation |
| Rule set relationship | Cross-domain reference | Natural |
| Operational rule creation | Cross-service | Potentially simpler |
| Reusability | AI-centric | Domain-centric |

Rule Authoring schema was initially favored because recommendations are tied to rule sets, but the discussion reopened ownership when one-to-many generation was recognized.

Direct AI Apps writes into Rule Authoring tables introduce migration coupling, expanded permissions, potential validation bypass and unclear audit responsibilities. Prefer a Rule Authoring API or event-based persistence contract unless shared database ownership is explicitly agreed.

## 8. Generation cardinality

English-to-DQDL/SQL typically produces one rule per generation. Profile-based recommendation produces a collection of rules, possibly zero. A generation can complete successfully while its outputs have different user decisions.

Example: GEN-002 produces five recommendations: two accepted, one rejected, two pending. The generation execution status is COMPLETED; its outputs carry individual decision statuses.

## 9. Proposed logical ERD

```mermaid
erDiagram
    RULE_SET ||--o{ RECOMMENDATION_RUN : requests
    RECOMMENDATION_RUN o|--o{ AI_GENERATION : invokes
    AI_GENERATION ||--o{ GENERATED_RULE : produces
    RULE_SET ||--o{ DQ_RULE : contains
    GENERATED_RULE o|--o| DQ_RULE : adopted_as
    RULE_SET {
        uuid id PK
        boolean recommendation_enabled
    }
    RECOMMENDATION_RUN {
        uuid id PK
        uuid rule_set_id FK
        uuid profile_id
        string execution_status
        datetime created_at
        datetime completed_at
        string error_message
    }
    AI_GENERATION {
        uuid id PK
        uuid recommendation_run_id
        string use_case
        string execution_status
    }
    GENERATED_RULE {
        uuid id PK
        uuid generation_id
        string name
        string description
        string expression
        string decision_status
        string reviewed_by
        datetime reviewed_at
    }
    DQ_RULE {
        uuid id PK
        uuid rule_set_id FK
        uuid generated_rule_id
        boolean is_ai_generated
        string expression
    }
```

This is a proposed logical model, not an approved migration. Cross-schema references may be logical UUIDs rather than physical foreign keys. Standalone English-to-rule generation may have no recommendation run.

## 10. Proposed TypeScript contracts

```typescript
type RunStatus = 'PENDING' | 'PROFILING' | 'GENERATING' | 'COMPLETED' | 'FAILED';
type GenerationStatus = 'PENDING' | 'PROCESSING' | 'COMPLETED' | 'FAILED';
type Decision = 'PENDING' | 'ACCEPTED' | 'REJECTED';
type AiUseCase = 'ENGLISH_TO_DQDL' | 'ENGLISH_TO_SQL' | 'RULE_RECOMMENDATION';
interface RecommendationRun {
  id: string;
  ruleSetUuid: string;
  profileUuid?: string;
  status: RunStatus;
  createdAt: string;
  completedAt?: string;
  errorMessage?: string;
}
interface AiGeneration {
  id: string;
  recommendationRunId?: string;
  useCase: AiUseCase;
  status: GenerationStatus;
}
interface RecommendedRule {
  id: string;
  generationId: string;
  ruleSetUuid: string;
  name: string;
  description: string;
  expression: string;
  ruleType: string;
  decision: Decision;
  reviewedBy?: string;
  reviewedAt?: string;
  acceptedRuleUuid?: string;
}
interface RecommendationRunResponse {
  run: RecommendationRun;
  recommendations: RecommendedRule[];
}
```

## 11. Proposed API contracts

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/rule-sets` | Create rule set with flag |
| POST | `/api/rule-sets/{ruleSetUuid}/profile` | Initiate profiling |
| POST | `/api/ai/recommendations` | Internal generation request |
| GET | `/api/rule-sets/{ruleSetUuid}/recommendations/latest` | Retrieve status and results |
| POST | `/api/recommendation-runs/{runId}/decisions` | Submit decisions |

```json
{
  "ruleSetUuid": "RS-001",
  "profileUuid": "PROFILE-001",
  "recommendationRunId": "RUN-001"
}
```

Only the rule set UUID was explicitly discussed as API input; profile and run IDs are proposed correlation fields.

```json
{
  "decisions": [
    {"recommendedRuleId": "GR-001", "decision": "ACCEPTED"},
    {"recommendedRuleId": "GR-002", "decision": "REJECTED"}
  ]
}
```

## 12. Frontend polling example

Illustrative TanStack Query v5 approach; assumes the types above and proposed API.

```tsx
import { useQuery } from '@tanstack/react-query';
const processing: RunStatus[] = ['PENDING', 'PROFILING', 'GENERATING'];
export function useRuleRecommendations(ruleSetUuid: string, isTabActive: boolean) {
  return useQuery<RecommendationRunResponse>({
    queryKey: ['rule-recommendations', ruleSetUuid],
    queryFn: async ({ signal }) => {
      const response = await fetch(`/api/rule-sets/${ruleSetUuid}/recommendations/latest`, { signal });
      if (!response.ok) throw new Error('Unable to retrieve recommendations');
      return response.json();
    },
    enabled: Boolean(ruleSetUuid) && isTabActive,
    refetchInterval: query => {
      const status = query.state.data?.run.status;
      return isTabActive && status && processing.includes(status) ? 5000 : false;
    },
    refetchIntervalInBackground: false,
    refetchOnWindowFocus: true,
  });
}
```

## 13. Architectural risks

| Risk | Proposed mitigation |
|---|---|
| Flag never consumed | Explicit lifecycle and request identity |
| Zero rows mistaken for processing | Persist execution status |
| Latest run hides earlier results | Distinguish latest execution from latest completed run |
| Duplicate Lambda events | Idempotency using profiling execution/run ID and atomic claim |
| UI saves rule set but fails to start profiling | Retry; longer-term backend-owned dispatch/outbox |
| Cross-schema writes | Explicit ownership and service contracts |
| Partial submission | Backend coordination and recovery |
| Concurrent reviewers | Version checks or optimistic locking |

Idempotency prevents duplicate execution; semantic duplicate detection compares rule meaning and can remain deferred.

## 14. Action items (suggested ownership)

- [ ] Rule Authoring: define flag semantics, default and reset/consumption.
- [ ] Frontend: update rule set payload and initiate profiling after save.
- [ ] Profiling/AWS: define completion event and Lambda integration.
- [ ] AI Apps: implement recommendation endpoint and generation persistence.
- [ ] Architecture: decide recommendation table ownership and relationships.
- [ ] Backend: provide explicit run status, retrieval and decision APIs.
- [ ] Backend: handle idempotency, failures and correlation IDs.
- [ ] Frontend: implement polling, processing, empty and failure states.
- [ ] Engineering: document sequence diagram, ERD and contracts.

## 15. Open questions

1. Is the flag configuration or a one-time request? When is it consumed?
2. Where is execution status recorded?
3. Which schema owns recommendations and decisions?
4. Can AI Apps write directly across schemas?
5. How are generation outputs uniquely identified?
6. How are profiling failure, zero results and duplicate events handled?
7. Which retrieval API provides the latest run?
8. How should a new in-progress run interact with prior results?
9. What are the RAG table requirements?

## 16. Participation and leadership observations

Questions about post-submit UI responsibilities, flag reset, schema ownership, decision persistence and generation cardinality exposed important architectural gaps. Consolidate the discussion around configuration, execution, generation and adoption rather than individual tables in isolation.

## 17. Final takeaway and limitations

The happy-path orchestration is clearer than in Meeting 10, but backend lifecycle and persistence contracts remain blockers. Transcript terms such as London and Rugby were interpreted as Lambda and RAG. The source code, schema and existing Lambda contracts were not verified. All proposed endpoints, models, polling intervals, safeguards and task ownership require team confirmation.
