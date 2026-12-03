# Meeting 14 Analysis — AI Rule Recommendation

**Date:** December 2, 2026  
**Project:** AI-Driven Data Quality Rule Recommendation  
**Focus:** Persistent state, asynchronous jobs, recommendation UX, stakeholder alignment and delivery readiness.

## 1. Executive summary

Meeting 14 builds on Meeting 13's whiteboard architecture. The central decision is to persist recommendation state on the backend and associate it with the rule set, rather than relying on browser-local storage. The frontend retrieves the latest job for that rule set and renders its status or results.

| Area | Outcome |
|---|---|
| State management | Database-backed persistence |
| Ownership | Shared rule-set level, not individual user level |
| Recovery | Retrieve latest job by rule set ID |
| Persistence | Job and GenerationItem tables planned |
| UI | Grid prototype presented; final layout pending |
| Bulk acceptance | Checkbox selection proposed |
| Editing | Deferred from MVP |
| Deployment | Feature-flagged Dev prototype; PR awaiting additional approval |
| API contract | Not finalized |
| Spark SQL | Initial generation tests promising |
| HLDD | Harmony dependency outstanding |
| Stakeholder demo | Focus on English-to-SQL and English-to-DQDL |

## 2. Persistent recommendation state

The workflow must survive browser closure, refresh, storage clearing, device changes, authentication expiration and access by other authorized users. Local storage can recover a job ID on the same browser but cannot provide authoritative shared state.

```mermaid
flowchart TD
    A[Open saved rule set] --> B[Open Recommendations tab]
    B --> C[GET latest job by ruleSetId]
    C --> D[(Job database)]
    D --> E{Job status}
    E -->|No job| F[Show empty state]
    E -->|Running| G[Show progress and poll]
    E -->|Completed| H[Retrieve persisted recommendations]
    E -->|Failed| I[Show error and retry option]
```

Retrieving or polling an existing job is not another LLM inference request. Only starting a new generation should trigger inference. The browser need not remember the job ID across sessions because the saved rule set ID is sufficient to discover it.

## 3. Separation of state responsibilities

| State | Owner | Examples |
|---|---|---|
| Server state | Backend/database | Jobs, recommendations, committed decisions |
| Client state | React | Selected rows, drawer, search, active tab |
| Cached server state | Frontend query cache | Previously retrieved recommendations |
| Authentication | Authentication service | ADFS token and session |
| Preferences | Browser or backend | Grid density and column visibility |

The teammate's concurrent-user example illustrates cache consistency: User A caches a rule set containing Rule A; User B adds Rule B; User A returns and may see stale results if no server revalidation occurs. Revalidate on navigation, focus and mutations. Review the existing DQ dashboard caching strategy before concluding it has this defect.

## 4. Proposed backend model

The Job table tracks execution, Generation tracks the AI interaction, and GenerationItem tracks individual recommended rules and decisions. Exact foreign keys and cardinalities require agreement.

```mermaid
erDiagram
    RULE_SET ||--o{ RECOMMENDATION_JOB : owns
    RECOMMENDATION_JOB ||--o{ GENERATION : produces
    GENERATION ||--o{ GENERATION_ITEM : contains
    RULE_SET {
        string rule_set_id PK
        string name
        boolean recommend_rules_flag
    }
    RECOMMENDATION_JOB {
        string job_id PK
        string rule_set_id FK
        string status
        datetime created_at
        datetime completed_at
    }
    GENERATION {
        string generation_id PK
        string job_id FK
        string generation_type
        string input_json
        string output_json
    }
    GENERATION_ITEM {
        string generation_item_id PK
        string generation_id FK
        string recommendation_payload
        string decision_status
    }
```

```typescript
interface RecommendationJob {
  id: string;
  ruleSetId: string;
  status: RecommendationJobStatus;
  createdBy: string;
  createdAt: string;
  startedAt: string | null;
  completedAt: string | null;
  errorMessage: string | null;
}

interface Generation {
  id: string;
  jobId: string;
  generationType: "SIMPLE" | "COMPLEX";
  systemPromptId: string;
  input: unknown;
  output: unknown;
  createdAt: string;
}

interface GenerationItem {
  id: string;
  generationId: string;
  columnName: string;
  ruleName: string;
  ruleExpression: string;
  description: string;
  ruleType: "SQL" | "DQDL";
  decisionStatus: "PENDING" | "ACCEPTED" | "DISMISSED";
}
```

For example, one job might produce one generation containing 160 items, with 100 accepted, 40 dismissed and 20 pending. Execution status and individual review status are separate concerns.

## 5. Proposed job state machine

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> PROFILING: Profile required
    QUEUED --> GENERATING: Existing profile available
    PROFILING --> GENERATING
    GENERATING --> VALIDATING
    VALIDATING --> COMPLETED
    QUEUED --> FAILED
    PROFILING --> FAILED
    GENERATING --> FAILED
    VALIDATING --> FAILED
    COMPLETED --> [*]
    FAILED --> [*]
```

| State | UI behavior |
|---|---|
| NO_JOB | Recommend Rules button |
| QUEUED | Waiting message |
| PROFILING | Profiling progress |
| GENERATING | Recommendation generation progress |
| VALIDATING | Validation progress |
| COMPLETED | Recommendation grid |
| FAILED | Error and retry option |

NO_JOB is a derived UI state. Intermediate persisted statuses and whether profiling is automatic remain subject to agreement.

## 6. Proposed API contract

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/rule-sets/{id}/recommendation-jobs` | Start job |
| GET | `/rule-sets/{id}/recommendation-jobs/latest` | Recover latest job |
| GET | `/recommendation-jobs/{id}` | Poll status |
| GET | `/recommendation-jobs/{id}/items` | Retrieve recommendations |
| POST | `/recommendation-jobs/{id}/decisions` | Submit decisions |

```json
{
  "jobId": "job-123",
  "ruleSetId": "ruleset-456",
  "status": "COMPLETED",
  "createdAt": "2026-12-02T16:00:00Z",
  "completedAt": "2026-12-02T16:02:00Z",
  "summary": { "total": 160, "pending": 20, "accepted": 100, "dismissed": 40 }
}
```

The summary can support the tab indicator without fetching every item.

```mermaid
sequenceDiagram
    actor User
    participant UI as React UI
    participant API as Backend API
    participant DB as Database
    participant Worker as AI Worker
    User->>UI: Recommend rules
    UI->>API: Create job
    API->>DB: Persist job
    API-->>UI: Return job ID
    API->>Worker: Execute asynchronously
    User->>UI: Close browser
    Worker->>DB: Persist items and mark completed
    Note over User,UI: User returns later
    User->>UI: Open saved rule set
    UI->>API: Get latest job by rule set ID
    API->>DB: Retrieve job
    DB-->>API: Completed job
    API-->>UI: Job status
    UI->>API: Retrieve items
    API-->>UI: Persisted recommendations
    UI-->>User: Display grid
```

## 7. Frontend implementation recommendation

Illustrative TanStack Query v5-style implementation (not production-ready; service functions and UI components are placeholders).

```tsx
type RecommendationJobStatus =
  | "QUEUED" | "PROFILING" | "GENERATING"
  | "VALIDATING" | "COMPLETED" | "FAILED";

const activeStatuses = new Set<RecommendationJobStatus>([
  "QUEUED", "PROFILING", "GENERATING", "VALIDATING",
]);

function useRecommendationJob(ruleSetId: string) {
  return useQuery({
    queryKey: ["recommendation-job", ruleSetId],
    queryFn: () => getLatestRecommendationJob(ruleSetId),
    enabled: Boolean(ruleSetId),
    refetchOnWindowFocus: true,
    refetchInterval: (query) => {
      const job = query.state.data;
      return job && activeStatuses.has(job.status) ? 5000 : false;
    },
  });
}

function RecommendationTab({ ruleSetId }: { ruleSetId: string }) {
  const { data: job, isPending, isError } = useRecommendationJob(ruleSetId);
  if (isPending) return <RecommendationLoading />;
  if (isError) return <RecommendationError />;
  if (!job) return <RecommendationEmptyState ruleSetId={ruleSetId} />;
  if (activeStatuses.has(job.status)) {
    return <RecommendationProgress status={job.status} />;
  }
  if (job.status === "FAILED") return <RecommendationFailed jobId={job.id} />;
  return <RecommendationGrid jobId={job.id} />;
}
```

Assumes a null response for no job and a five-second polling interval. Authentication, mutations, error recovery, query invalidation and polling policy require implementation.

## 8. UX: Grid versus cards

You advocated grids based on scalability, familiarity, reuse, bulk selection and delivery cost. Teammates raised legitimate concerns about displaying full rule expressions and descriptions.

At 80 columns and two recommendations per column, the interface must accommodate 160 recommendations: 80 column-grouped cards, 160 individual cards or 160 grid rows.

| Capability | Cards | Grid |
|---|---|---|
| Individual rule readability | Strong | Needs detail view |
| Large volumes | Less compact | Strong |
| Bulk selection | Custom interaction | Existing pattern |
| Sorting and filtering | Additional work | Existing capability |
| Comparison | Moderate | Strong |
| Variable content lengths | Layout challenges | Easier to normalize |
| Application consistency | Lower | Higher |

**Recommendation:** Use the grid for browsing, filtering and decisions, with a detail drawer for full expressions and descriptions. This balances both sides of the discussion. Final layout remains pending feedback.

## 9. Static recommendation UI concept

The previous interactive demo is represented below as a static Markdown mockup. Data is illustrative.

**Customer Data Quality** — Rules | Profiling | Recommendations ●

**Recommended rules — Completed**

Search recommendations… | Filter by status | Accept selected | Dismiss selected

| Select | Rule / Column | Status |
|---|---|---|
| [ ] | Customer ID required / customer_id | Pending |
| [ ] | Unique customer ID / customer_id | Pending |
| [ ] | Email format / email | Pending |
| [ ] | Positive balance / balance | Pending |
| [ ] | Creation date required / created_date | Pending |

**Detail drawer example:**

- Rule name: Customer ID required
- Column: customer_id
- Type: Completeness
- Expression: `IsComplete "customer_id"`
- Description: Ensures each record contains a customer identifier.
- Actions: Accept rule / Dismiss

Footer: Reset | Submit decisions

No actual rules are saved by this mockup. The balance example assumes the business domain permits a nonnegative constraint; AI output must be reviewed.

## 10. Blue dot indicator

The proposed dot should mean recommendations require attention, not merely that historical recommendations exist.

| Condition | Indicator |
|---|---|
| No recommendations | None |
| Job running | Progress status |
| Unreviewed recommendations | Blue dot |
| All reviewed | None |
| Job failed | Error message |

Provide accessible text or a tooltip such as “20 recommendations awaiting review.” Pending-item semantics are a proposal; the meeting described a dot when recommendations exist.

## 11. Editing deferred

MVP: view, accept, dismiss and submit decisions. Bulk selection and details view are proposed. Direct editing is deferred because it adds validation, generation lineage, audit history and analytics complexity. Accepted rules can potentially be edited through the existing authoring workflow. Future scope may include AI refinement, version history and feedback analytics.

## 12. Development progress

| Workstream | Status |
|---|---|
| Job and GenerationItem tables | Planned implementation |
| Evaluation notebook | Work underway |
| Engine testing | Pending |
| Golden dataset | Created |
| RAG ingestion | In progress |
| SQL-to-Spark SQL | Promising initial tests |
| API/orchestration | Upcoming design |
| Authentication | Requires attention |
| HLDD | In progress |
| Harmony | Outstanding dependency |

Spark SQL testing covered Oracle, MySQL and apparently Trino dialects. Separate LLMs were used to assess generated SQL. LLM evaluation does not establish semantic equivalence. Recommended validation: generate, parse, check schema/functions, execute controlled test cases, compare source and target results, and record accuracy and failure categories. Pay particular attention to null handling, casts, date functions and time zones.

## 13. Frontend development status

Real components with mock data are implemented behind a feature flag. The prototype includes the tab, blue dot, grid, search, checkbox selection and experimental Edit action. Joseph approved the PR; Patrick was asked for an additional approval. Deployment was not confirmed in the transcript.

```mermaid
flowchart LR
    A[Frontend mock data] --> B[Grid and interactions] --> C[Feature-flagged Dev]
    D[Database schema] --> E[Job orchestration] --> F[Backend API]
    C --> G[API integration]
    F --> G
```

Parallel development is appropriate, but isolate mocked responses behind a service or adapter to reduce contract divergence.

## 14. Outstanding architecture questions

| Priority | Question |
|---|---|
| P0 | Can multiple users initiate jobs for the same rule set simultaneously? |
| P0 | How do we prevent duplicate inference? |
| P0 | What if two users make conflicting decisions on one item? |
| P0 | Are decisions persisted immediately or only on Submit? |
| P0 | What is the final API contract? |
| P1 | What happens to previous recommendations on regeneration? |
| P1 | Are results tied to a rule-set version or profile snapshot? |
| P1 | How are partial failures handled? |
| P1 | Can recommendations become stale after rule changes? |
| P1 | Are older jobs accessible? |
| P2 | How long is history retained? |
| P2 | Should pending counts accompany rule-set metadata? |

For concurrent decisions, consider conditional updates or optimistic locking and conflict responses. Revalidate frontend state after a conflict. Define whether accepting a recommendation and creating the real rule must occur atomically.

## 15. Stakeholder management

- Raj's prior late UI feedback raised a legitimate scope-creep concern. Separate release-blocking defects from preferences and future enhancements rather than discouraging feedback.
- The 2 PM demonstration was expected to focus on English-to-SQL, English-to-DQDL, golden dataset progress and ingestion. Recommendation UI was to remain outside that particular demo pending alignment.
- James was absent from initial stakeholder discussions while on vacation. His subsequent involvement is unclear. There is insufficient evidence of intentional exclusion; address the communication gap.
- Harmony registration and HLDD work need an explicit owner, deliverable and completion target.

## 16. Personal performance assessment

Subjective ratings based on the transcript, not a formal evaluation:

| Dimension | Score / 10 |
|---|---:|
| Initiative and ownership | 9 |
| UX/product reasoning | 9 |
| Development efficiency | 9 |
| Stakeholder awareness | 8 |
| System design reasoning | 7 |
| Technical communication | 7 |

Strengths: you defended grid reuse using real constraints, presented a working prototype, considered technical leadership alignment and protected MVP scope.

Improvement: the local-storage discussion conflated cache optimization with durable, shared server state. Once the database associates jobs with rule sets, browser storage is unnecessary for correctness.

Suggested response:

> The recommendation job belongs to the rule set, so the backend should be the source of truth. The UI retrieves the latest job whenever the tab opens. Browser caching is an optimization, not a recovery requirement.

When discussing styling effort, avoid framing design work as a waste of time. A stronger argument:

> Given our December 18 target, reusing the grid reduces implementation effort and provides proven bulk selection and filtering. A detail drawer addresses readability without introducing a new layout pattern.

## 17. Action tracker

- [ ] P0 — Document state recovery architecture and add it to acceptance criteria.
- [ ] P0 — Collaborate with backend engineers on the API contract.
- [ ] P0 — Remove Edit from the MVP recommendation grid.
- [ ] P0 — Complete PR approval and feature-flagged Dev deployment.
- [ ] P1 — Implement a detail drawer for full expressions and descriptions.
- [ ] P1 — Define loading, empty, running, completed and failed states.
- [ ] P1 — Define bulk decisions and final submission behavior.
- [ ] P1 — Discuss duplicate jobs and concurrent decisions.
- [ ] P1 — Review existing dashboard cache invalidation.
- [ ] P2 — Document grid-versus-cards rationale.

## 18. Release risk assessment

December 2 is 16 calendar days before the previously discussed December 18 UAT target.

| Risk | Severity | Mitigation |
|---|---|---|
| API contract incomplete | High | Agree immediately |
| Job persistence incomplete | High | Prioritize tables |
| Engine evaluation incomplete | High | Execution-based tests |
| HLDD/Harmony dependency | High | Owner and deadline |
| Authentication | High | Confirm requirements |
| Concurrent decisions | High | Define conflict policy |
| Late stakeholder changes | Medium-high | MVP boundaries |
| Grid/card disagreement | Medium | Evaluate prototype |
| Mock contract divergence | Medium | Domain adapter |
| Editing complexity | Reduced | Defer |

## 19. Project evolution

- Meetings 1–2: AI-assisted rule authoring, parser validation, acceptance tracking and feature flags.
- Meetings 3–6: English-to-SQL, Spark SQL, profiling and orchestration.
- Meetings 7–8: Recommendation model, profile prerequisites and bulk decisions.
- Meetings 9–12: HLDD, Harmony, costs, auditability, scope and profiling triggers.
- Meeting 13: RAG, callbacks, GenerationItems and evaluation.
- Meeting 14: Durable state recovery, shared ownership, grid prototype and alignment.
- Next phase: Contract agreement, integration and end-to-end testing.

## 20. Final assessment

The recommendation feature is evolving into an asynchronous, multi-user enterprise workflow. Take ownership beyond the grid: API contracts, state recovery, lifecycle, concurrency, UX and integration readiness.

**Leadership action for the next meeting:** Bring the proposed API contract and lifecycle diagram to drive frontend/backend agreement before implementation is finalized.

## Analysis limitations

The transcript contains transcription errors, including references interpreted as rule set, cards and SQL dialects. Speaker attribution is inferred from context. The schemas, endpoints, status enum, polling strategy, conflict handling, detail drawer and indicator semantics are recommendations rather than confirmed decisions. Ratings are subjective. The December 18 target is carried forward from previous meetings, not newly confirmed. The original interactive widgets are converted to static Markdown, Mermaid diagrams and a checklist for portability. Mermaid rendering requires a compatible Markdown viewer.
