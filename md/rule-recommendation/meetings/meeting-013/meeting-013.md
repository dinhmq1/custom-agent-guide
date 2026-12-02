# Meeting 13 – AI Rule Recommendation Analysis

**Project:** DQ AI Rule Recommendation  
**Date:** December 1, 2026 (assumed)  
**Focus:** Asynchronous orchestration, ProDQ integration, AI generation persistence, authentication, and release planning.

## 1. Executive summary

Meeting 13 represents an evolution from individual AI features toward a reusable enterprise AI generation platform. The team discussed event-driven Glue and ProDQ profiling, context-enriched RAG recommendations, independently actionable generation outputs, service authentication, and December 18 UAT delivery with phased January production deployment.

The most important architectural decision is to treat rule recommendation as another type of AI generation rather than create a separate persistence system.

## 2. Key decisions

| Area | Decision | Status |
|---|---|---|
| Glue profiling | Trigger profiling if no profile exists | Agreed direction |
| Glue completion | Event bus and Lambda initiate recommendation | Proposed implementation |
| ProDQ profiling | Use native profiling engine | Agreed direction |
| ProDQ completion | Webhook callbacks | Capability identified |
| RAG | Combine multiple metadata sources | Agreed |
| Database | Reuse Generation table | Agreed |
| Generation Items | Add child table for multiple outputs | Agreed |
| Generation structure | Distinguish simple and complex | Agreed |
| Feedback | Retain accepted, rejected and unreviewed items | Agreed |
| Authentication | Protect AI Apps and AI Services | Required |
| Developer access | Investigate existing DQP admin role reuse | Pending |
| UAT | December 18, 2026 | Target |
| Production | Mid-January 2027 | Tentative |

## 3. Asynchronous rule recommendation architecture

### 3.1 Glue workflow

Meeting 12 introduced a recommendation flag on the rule set and triggering profiling from the UI. Meeting 13 builds on that approach.

```mermaid
flowchart TD
    A[Rule Authoring UI] --> B[Recommendation API]
    B --> C{Profile exists?}
    C -->|No| D[Trigger Glue profiling job]
    D --> E[Completion event on event bus]
    E --> F[AWS Lambda]
    F --> G[Recommendation service]
    C -->|Yes| G
    G --> H[Retrieve metadata and RAG context]
    H --> I[LLM generates DQDL rules]
    I --> J[Persist recommendations]
    J --> K[UI review and feedback]
```

Exact API and event contracts remain to be defined.

### 3.2 ProDQ workflow

Glue may not have access to datasets accessible by ProDQ. ProDQ supports callback URLs when creating profiling jobs. Existing rule-execution webhook integration in ProDQ Service can serve as a reference. Profiling results are not currently stored there, so the service can retrieve them through the ProDQ API after completion.

```mermaid
flowchart TD
    A[Rule Authoring application] --> B[ProDQ Service]
    B --> C[Create profiling job with callback URL]
    C --> D[ProDQ Engine executes profiling]
    D --> E[Webhook callback]
    E --> F[Retrieve profiling results through API]
    F --> G[AI recommendation service]
    G --> H[Generate SQL recommendations]
    H --> I[Persist Generation and Generation Items]
```

| Capability | Glue | ProDQ |
|---|---|---|
| Engine | AWS Glue | ProDQ Engine |
| Completion | Event bus | Webhook |
| Handler | Lambda | ProDQ Service |
| Profile retrieval | Existing profiling infrastructure | ProDQ API |
| Rule format | DQDL | SQL |
| Processing | Asynchronous | Asynchronous |

### 3.3 Evolution from Meeting 8

| Previous approach | Current approach |
|---|---|
| User manually runs profiling | System initiates missing profiling |
| User waits for profiling | Event-driven completion |
| User separately requests recommendations | Recommendations follow automatically |
| User manages multiple steps | System manages workflow |

This improves UX but introduces workflow persistence, failure recovery and status tracking requirements.

## 4. ProDQ profiling performance

| Metric | Reported benchmark |
|---|---|
| Records | Approximately 22 million |
| Columns | 89 |
| Partitions | 10 |
| Execution time | Under 4 minutes |
| Cancellation threshold | Approximately 10 minutes |

Performance depends on data volume, columns, partitions, distribution and computation. The UI must support failures, timeouts, cancellation and retries. The transcript inconsistently references 20, 22 and 220 million records; confirm the benchmark before formal documentation.

## 5. RAG-based recommendation

### 5.1 Recommendation intelligence

ProDQ's native recommendation API returned 93 rules for a sample dataset. These appeared relatively basic and primarily profile-driven. The proposed system enriches recommendations using multiple sources.

```mermaid
flowchart TD
    A[Data profiling] --> E[Context assembly]
    B[Logical model] --> E
    C[Physical model] --> E
    D[Existing rules via RAG] --> E
    S[Future Sage metadata] -.-> E
    E --> F[LLM]
    F --> G[DQDL recommendations]
    F --> H[SQL recommendations]
```

### 5.2 Why metadata matters

A column may have a declared maximum length of 512 characters while observed data contains at most 300 characters. A profile-only rule limiting length to 300 could reject valid future data; a metadata-aware rule can reflect the declared 512-character constraint.

| Source | Purpose |
|---|---|
| Profiling | Understand current data behavior |
| Logical model | Understand business semantics |
| Physical model | Understand technical constraints |
| Existing rules | Understand established quality expectations |
| Sage | Future semantic enrichment |

**Profiling describes what the data is. Metadata describes what the data is supposed to be.**

## 6. AI Generation architecture

### 6.1 Definition

A generation represents an input passed through an LLM and the resulting output. Reuse the existing Generation model rather than create separate persistence for RAG.

| Use case | Output cardinality |
|---|---|
| English to DQDL | One-to-one |
| English to SQL | One-to-one |
| SQL to Spark SQL | One-to-one |
| Metadata to DQDL | One-to-many |
| Metadata to SQL | One-to-many |
| Knowledge-based Q&A | One-to-one |

### 6.2 Simple versus complex

```mermaid
flowchart LR
    subgraph Simple
        A[Input] --> B[LLM] --> C[Single output]
        C --> D[Generation-level feedback]
    end
    subgraph Complex
        E[Input] --> F[LLM]
        F --> G[Item 1: Accepted]
        F --> H[Item 2: Rejected]
        F --> I[Item 3: Pending]
    end
```

RAG is a retrieval technique, not an output cardinality. A RAG Q&A feature may be simple. Two independent dimensions are needed:

| Dimension | Meaning | Example |
|---|---|---|
| Generation type | Business capability | METADATA_TO_DQDL |
| Generation structure | Output cardinality | COMPLEX |

Exact names are not finalized.

### 6.3 Proposed database schema

```mermaid
erDiagram
    GENERATION ||--o{ GENERATION_ITEM : contains
    GENERATION {
        uuid id PK
        string generation_type
        string generation_structure
        json input
        json output
        string status
        string system_prompt_id FK
        string created_by
        timestamp created_at
    }
    GENERATION_ITEM {
        uuid id PK
        uuid generation_id FK
        json output
        string status
    }
```

Illustrative schema; types, names, constraints and optional item audit fields require confirmation.

### 6.4 Example persisted data

**Generation**

| ID | Type | Structure | Status |
|---|---|---|---|
| G001 | ENGLISH_TO_DQDL | SIMPLE | ACCEPTED |
| G002 | METADATA_TO_DQDL | COMPLEX | TBD |
| G003 | SQL_TO_SPARK_SQL | SIMPLE | REJECTED |

**Generation Item**

| ID | Generation ID | Output | Status |
|---|---|---|---|
| I001 | G002 | Completeness rule | ACCEPTED |
| I002 | G002 | Uniqueness rule | REJECTED |
| I003 | G002 | Range rule | PENDING |
| I004 | G002 | Length rule | ACCEPTED |
| I005 | G002 | Pattern rule | PENDING |

Ten recommended rules produce one generation and ten item records. All recommendations are retained, including ignored ones. In the example, two are accepted, one rejected and two pending; acceptance among reviewed items is 66.7%. Bulk accept and reject should be supported.

### 6.5 Alternatives

```mermaid
flowchart TD
    subgraph A[Option A - Selected direction]
        A1[Generation: input, output, status] --> A2[Generation Item: complex outputs and status]
    end
    subgraph B[Option B - Separate output tables]
        B1[Generation: input and metadata] --> B2[Simple output 1 to 1]
        B1 --> B3[Complex outputs 1 to N]
    end
    subgraph C[Option C - Single JSON]
        C1[Generation: input, output JSON and item statuses]
    end
```

| Evaluation | A: Extend existing | B: Separate outputs | C: JSON only |
|---|---|---|---|
| Backward compatibility | High | Low | High |
| Implementation speed | High | Low | High |
| Separation of concerns | Medium | High | Low |
| Item-level querying | Easy | Easy | More difficult |
| Item-level updates | Easy | Easy | More difficult |
| Migration effort | Low | High | Low |
| December UAT suitability | High | Medium–Low | Medium |

Option A is pragmatic given the December 18 deadline and three existing implementations. Define clear domain semantics to avoid accumulating ambiguity.

## 7. Database design concerns

### 7.1 Status semantics

| State dimension | Example values |
|---|---|
| Execution | PENDING, RUNNING, COMPLETED, FAILED |
| User decision | PENDING, ACCEPTED, REJECTED |
| Aggregate review | UNREVIEWED, PARTIALLY_REVIEWED, REVIEWED |

Successful execution is distinct from acceptance. Rejecting all recommendations does not mean generation failed. Keep execution and feedback separate; document legacy status semantics.

### 7.2 Parent output for complex generations

The team has not finalized whether parent output holds the full response, response-level metadata or nothing.

| Data | Responsibility |
|---|---|
| Original LLM response | Immutable audit and troubleshooting |
| Generation metadata | Model, prompt, context and execution |
| Item output | Independently actionable recommendation |
| Item status | User feedback |

If retaining raw and normalized responses, do not modify the original response when decisions change.

### 7.3 Large RAG inputs

Consider storage growth, query performance, inference latency, token costs, sensitive metadata, retention, UI response size and reproducibility. An illustrative estimate of 500 generations/day at 250 KB each yields 182,500 generations and 45.6 GB of raw inputs annually, excluding outputs, indexes, backups, replication and compression.

Consider object storage for large immutable payloads and relational storage for metadata and actionable items. Establish payload limits and retention policies. Model context-window and embedding limits discussed in the meeting are unverified.

## 8. Authentication and authorization

AI Apps and AI Services currently lack intended authentication protections. Address this before production.

```mermaid
flowchart TD
    U[Business user - SID] -->|ADFS| R[Rule Authoring App]
    R -->|C2C / application FID| A[DKP AI Apps]
    A -->|C2C / application FID| S[DKP AI Services]
    D[Developer - SID] -.->|Role TBD| A
    D -.->|Role TBD| S
```

| Identity / concept | Purpose |
|---|---|
| SID | Human or developer identity |
| FID | Application or functional identity |
| C2C | Service-to-service authentication |
| ADFS token | Identity and authorization claims |
| Resource URI | Protected resource identifier |

| Caller | Target | Authentication |
|---|---|---|
| Business user | Rule Authoring | Existing SID access |
| Rule Authoring | AI Apps | FID-based C2C |
| AI Apps | AI Services | FID-based C2C |
| Developer | AI Apps | SID-based access |
| Developer | AI Services | SID-based access |

Outstanding questions include multiple resource URIs per service, existing DQP admin role reuse, separate human/application roles, and propagation of originating user identity through FID calls. The latter matters because `created_by` appears incomplete.

Shared AI services should maintain independent security boundaries rather than depend on Rule Authoring-specific resources. Scope developer production access appropriately.

## 9. Release planning and dependencies

| Milestone | Target |
|---|---|
| Implementation and integration | December 1–17, 2026 (illustrative) |
| UAT | December 18, 2026 |
| Production | Mid-January 2027, tentative |
| ProDQ profile-to-SQL phase | After January 15, 2027, or later |

| Feature | December 18 UAT |
|---|---|
| English to DQDL | Yes |
| English to SQL | Yes |
| SQL to Spark SQL | Yes |
| Profile to DQDL | Yes |
| Profile to SQL | Later |
| ProDQ profiling orchestration | Later |

### ProDQ validation dependency

| Solution | Assessment |
|---|---|
| Minimal ProDQ validation API release to UAT | Preferred direction |
| Feature flag returning mock success | Temporary workaround |
| Duplicate validation in AI Apps | Additional integration and maintenance cost |

Direct validation integration requires connectivity, tenant ID and dataset ID mapping, and possibly access requests. Mock success must never be presented as genuine validation.

## 10. UI/UX implications

### 10.1 Workflow state model

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> CHECKING_PROFILE
    CHECKING_PROFILE --> PROFILING: Profile missing
    CHECKING_PROFILE --> GENERATING: Profile exists
    PROFILING --> GENERATING: Completed
    PROFILING --> FAILED: Failure or timeout
    GENERATING --> FAILED: Generation failure
    GENERATING --> READY_FOR_REVIEW
    READY_FOR_REVIEW --> REVIEWED
    FAILED --> CHECKING_PROFILE: Retry
```

### 10.2 UI concept

| Stage | UI message / action |
|---|---|
| Profiling | Profiling your dataset. No existing profile was available. |
| Generating | Using profiling data, metadata and existing rules. |
| Ready | Display rules with individual and bulk review actions. |
| Failed | Explain failure or timeout and offer retry. |

Users should be able to leave and return without losing progress. Example recommended DQDL expressions:

```text
IsComplete "customer_id"
IsUnique "transaction_id"
ColumnValues "amount" >= 0
```

### 10.3 TypeScript domain model

Illustrative frontend contract, not an agreed backend response.

```ts
type RecommendationJobStatus =
  | "PENDING"
  | "CHECKING_PROFILE"
  | "PROFILING"
  | "GENERATING"
  | "COMPLETED"
  | "FAILED"
  | "CANCELLED";

type ReviewStatus = "PENDING" | "ACCEPTED" | "REJECTED";
type GenerationStructure = "SIMPLE" | "COMPLEX";
type GenerationType =
  | "ENGLISH_TO_DQDL"
  | "ENGLISH_TO_SQL"
  | "SQL_TO_SPARK_SQL"
  | "METADATA_TO_DQDL"
  | "METADATA_TO_SQL";

interface GenerationItem<T> {
  id: string;
  generationId: string;
  output: T;
  reviewStatus: ReviewStatus;
}

interface DqdlRecommendation {
  name: string;
  description: string;
  columnName: string;
  expression: string;
}

interface RecommendationJob<T> {
  id: string;
  ruleSetId: string;
  generationId?: string;
  status: RecommendationJobStatus;
  items: GenerationItem<T>[];
  errorMessage?: string;
  createdAt: string;
  updatedAt: string;
}
```

### 10.4 Proposed API contract

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/rule-sets/{id}/recommendations` | Initiate recommendation |
| GET | `/recommendation-jobs/{id}` | Retrieve workflow status |
| GET | `/generations/{id}/items` | Retrieve rules |
| PATCH | `/generation-items/{id}/decision` | Individual decision |
| PATCH | `/generations/{id}/items/decisions` | Bulk decisions |
| POST | `/recommendation-jobs/{id}/retry` | Retry failed workflow |

Return a persistent identifier on initiation. Polling is likely sufficient for MVP; consider SSE or WebSockets later.

## 11. Missing orchestration layer

The largest architectural gap is the absence of a clearly defined owner of overall recommendation workflow state. If profiling succeeds but LLM generation fails, where is the failure persisted, what does the UI retrieve, and how does retry avoid repeating profiling?

```mermaid
flowchart TD
    J[Recommendation Job: workflow, profile job ID, retries, rule set ID]
    J --> G[Generation: LLM input, model, prompt version]
    G --> I[Generation Items: outputs and feedback]
    I -->|Accepted and persisted| R[Data Quality Rule]
```

| Object | Responsibility |
|---|---|
| Recommendation Job | Business workflow |
| Generation | AI inference operation |
| Generation Item | Individual AI output |
| Data Quality Rule | Persisted business rule |

A new table is not necessarily required if existing job orchestration supports the lifecycle. Establish a clear owner, correlation IDs, idempotency, webhook authentication, retry behavior, profile freshness, concurrent request handling and partial failure recovery. Duplicate completion events must not produce duplicate recommendations.

## 12. Project risks

| Risk | Severity | Mitigation |
|---|---|---|
| Unauthenticated AI endpoints | Critical | Authentication before production |
| Mock validation passing invalid rules | High | Explicit validation state and safeguards |
| Missing workflow owner | High | Persistent orchestration contract |
| Duplicate events | High | Idempotency and correlation IDs |
| December UAT timeline | High | Freeze essential API contracts |
| ProDQ validation readiness | High | Minimal UAT release |
| Ambiguous status | Medium | Separate execution and review |
| Large payloads | Medium | Limits and retention |
| Profiling timeouts | Medium | Retry and failure handling |
| Developer access | Medium | Verify roles and resource URIs |
| Duplicate recommendations | Medium | Define rerun and deduplication |

## 13. Action items

| Action | Owner | Status |
|---|---|---|
| Extend Generation schema | Patrick / AI backend (inferred) | Planned |
| Create Generation Item table | Patrick / AI backend (inferred) | Planned |
| Default existing generations to SIMPLE | AI backend | Planned |
| Implement metadata-to-DQDL | AI backend | Pending |
| Integrate Glue completion events | Backend / orchestration | Pending |
| ProDQ profiling webhooks | ProDQ integration | Research completed |
| Confirm ProDQ UAT readiness | ProDQ integration | Pending |
| Authenticate AI Apps and AI Services | Avish / Irish | Assigned |
| Investigate multiple resource URIs | Avish / Irish | Assigned |
| Investigate DQP admin role reuse | Security / backend | Pending |
| Define status API | Frontend / backend | Recommended |
| Implement asynchronous UX | Frontend | Recommended |
| Finalize bulk decision API | Frontend / backend | Recommended |
| Prepare December 18 UAT | All teams | Upcoming |

Speaker identities and some assignments are inferred from the transcription.

## 14. Evolution of architectural decisions

| Meeting | Evolution |
|---|---|
| 1 | Natural-language rule generation, validation and acceptance |
| 6 | Profiling prerequisite |
| 7 | Recommendation persistence and feedback alignment |
| 8 | Review grid, bulk actions, required metadata |
| 12 | Recommendation flag and automated profiling completion |
| 13 | Generalized generation infrastructure, child items, multiple profiling providers and shared security boundaries |

## 15. Leadership opportunity

Drive cross-functional lifecycle design, API contracts, feedback semantics, asynchronous UI behavior and failure recovery instead of waiting for backend specifications.

### Questions for the next meeting

1. What service owns workflow state before a Generation exists?
2. How does the UI retrieve progress after refresh?
3. How are rule sets, profiling jobs and generations correlated?
4. How do we prevent duplicate recommendations from repeated events?
5. How do execution status and acceptance status differ?
6. Does acceptance immediately persist a rule or only mark the recommendation?
7. Can users resume a partially reviewed generation?
8. Can generation retry without repeating successful profiling?
9. How is originating user identity propagated through FID calls?
10. What minimum API contract is required for December 18 UAT?

### Suggested statement

> Based on our latest discussion, I think we should align on the recommendation workflow lifecycle before finalizing the API contracts.
>
> The Generation and Generation Item tables cover AI input, output and user feedback, but the recommendation process itself can begin before a generation exists, particularly when profiling needs to run asynchronously.
>
> We should establish how we persist workflow status, correlate profiling jobs with generations, handle retries, and allow users to resume reviewing recommendations after navigating away.
>
> I'd like to put together a common lifecycle and API contract that can support both Glue and ProDQ so that we maintain a consistent user experience across both recommendation flows.

## 16. Overall assessment

| Area | Assessment |
|---|---|
| RAG strategy | Strong |
| Generation reuse | Strong |
| Backward compatibility | Strong |
| Status semantics | Needs refinement |
| Asynchronous orchestration | Incomplete |
| API contract | Needs definition |
| Authentication | Significant work remaining |
| Release strategy | Pragmatic but aggressive |
| UI workflow | Needs alignment |

The strongest decision is extending the existing Generation model. The weakest area is the lack of a clearly defined end-to-end workflow owner. Formalize the distinction between Recommendation Job, Generation, Generation Item and Data Quality Rule to make the system easier to extend, maintain, troubleshoot, secure and integrate.

### Analysis limitations

The transcript contains speech-to-text inaccuracies. ProDQ, DQDL, RAG, ADFS, FID, SID and Generation were normalized from context. Exact repository names, benchmark figures, database constraints, authentication configurations and production dates require confirmation. The Recommendation Job abstraction, proposed endpoints, TypeScript interfaces, workflow states and UI examples are recommendations, not formally approved decisions.

Markdown conversion note: visual diagrams are represented as Mermaid; interactive examples are represented as static descriptions and illustrative values. This file preserves the substantive analysis rather than the original interactive presentation.
