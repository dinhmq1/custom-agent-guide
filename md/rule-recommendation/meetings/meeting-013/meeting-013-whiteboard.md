# Meeting 13 – Whiteboard Session Analysis

The whiteboard photographs provide additional architectural details that were not entirely clear from the meeting transcript.

**The most important discovery is that the team has already considered a dedicated table for rule recommendation jobs.** This directly addresses the orchestration gap identified in the previous Meeting 13 analysis.

The whiteboard also identifies several frontend API requirements, including retrieving the latest rule recommendations, starting recommendation jobs, and handling asynchronous completion through polling.

## 1. Whiteboard transcription

| # | Whiteboard item | Purpose |
|---|---|---|
| 1 | Table for recommended rules jobs | Track recommendation workflows |
| 2 | SQL → Spark SQL | SQL dialect translation |
| 3 | HLDD | High-level design documentation |
| 4 | Table for `generation_item` | Persist individual AI-generated outputs |
| 5 | Ingestion pipeline | Populate the RAG knowledge base |
| 6 | Golden dataset evaluation | Evaluate AI output quality |
| 7 | Authentication (SID & FID) | Human and application authentication |
| 8 | System prompt (Profile → DQDL) | Define recommendation instructions |
| 9 | API (Profile → DQDL) | Generate recommended rules |
| 10 | API for complex generation | Accept or dismiss individual items |
| 11 | API to get latest rule recommendations | Retrieve recommendations in the UI |
| 12 | Lambda for profiling | Handle profiling-related orchestration |
| 13 | Rule Authoring recommendation flag | Enable recommendation workflow |
| 14 | UI polling / completion handling | Determine when recommendations are ready |

There are visible checkmarks next to SQL → Spark SQL, HLDD, ingestion pipeline, and golden dataset evaluation. However, these should not necessarily be interpreted as production-ready or fully completed work.

## 2. Most important architectural clarification

The whiteboard appears to establish two distinct persistence requirements:

- **Recommendation job table:** Tracks the asynchronous recommendation process.
- **Generation Item table:** Tracks the actual AI-generated recommendations and individual user decisions.

```mermaid
flowchart TD
    RS[Rule Set: recommendation flag and dataset context] --> RJ[Recommendation Job: workflow progress and profiling status]
    RJ --> G[Generation: LLM input, output and prompt version]
    G --> GI[Generation Items: individual rules and accept or dismiss]
```

| Entity | Responsibility |
|---|---|
| Rule Set | Business ownership and recommendation preference |
| Recommendation Job | Asynchronous workflow execution |
| Generation | AI inference operation |
| Generation Item | Individual recommended rule |
| Data Quality Rule | Final persisted business rule |

This strengthens the proposed architecture considerably. The existence of a recommendation job table is now supported by the whiteboard, although its exact schema and ownership remain unconfirmed.

## 3. Reconstructed rule recommendation workflow

The left side of the whiteboard appears to describe two main operations:

1. Start Rule Recommendation.
2. Recommend Rule using a Job ID.

| Operation | Interpretation |
|---|---|
| Pull profile | Retrieve existing profiling results |
| Pull metadata | Retrieve logical and physical metadata |
| Pull rules | Retrieve relevant existing rules |
| Call LLM | Generate recommendations using assembled context |
| Update generation | Persist AI generation results |
| Update job status | Mark workflow progress or completion |
| Send notification | Notify the user when processing finishes |

### Reconstructed end-to-end flow

```mermaid
flowchart TD
    A[Rule Authoring UI] --> B[Start Rule Recommendation]
    B --> C[Create Recommendation Job]
    C --> D{Profile exists?}
    D -->|No| E[Trigger Profiling]
    E --> F[Profiling Completion Event]
    F --> G[Lambda]
    D -->|Yes| H[Recommend Rules]
    G --> H
    H --> I[Pull Profile]
    I --> J[Pull Metadata]
    J --> K[Retrieve Existing Rules]
    K --> L[Call LLM]
    L --> M[Persist Generation]
    M --> N[Persist Generation Items]
    N --> O[Update Job Status]
    O --> P[Send Notification]
    P --> Q[UI Review]
    Q --> R[Accept or Dismiss]
```

This reconstruction combines the visible whiteboard operations with the Meeting 13 transcript.

## 4. Service communication architecture

At the top right of the whiteboard, there appears to be a new service communication flow:

```mermaid
flowchart LR
    UI[Rule Authoring UI] <--> RA[Rule Authoring Backend]
    RA <--> AI[DKP AI Apps]
    AI <--> AS[DKP AI Services]
```

| Component | Responsibility |
|---|---|
| Rule Authoring UI | Initiate, monitor, and review recommendations |
| Rule Authoring Backend | Business workflow and rule set management |
| DKP AI Apps | Generation management and AI use-case orchestration |
| DKP AI Services | Shared LLM and AI capabilities |
| Lambda | Asynchronous completion handling |
| RAG Knowledge Base | Retrieval of relevant existing knowledge |

The exact service boundaries for recommendation job ownership still need confirmation.

## 5. Asynchronous completion and polling

The fourth photograph explicitly raises an important question:

> What happens when Profile → DQDL API done? Polling??

This confirms that frontend completion handling was an active design concern during the whiteboard session.

### Recommended interaction sequence

```mermaid
sequenceDiagram
    participant UI as Rule Authoring UI
    participant RA as Rule Authoring API
    participant DB as Recommendation Job DB
    participant AI as AI Apps
    participant P as Profiler
    participant L as Lambda

    UI->>RA: Start recommendation
    RA->>DB: Create job
    RA-->>UI: Return job ID

    alt Profile does not exist
        RA->>P: Start profiling
        P-->>L: Profiling completed
        L->>AI: Generate recommendations
    else Profile exists
        RA->>AI: Generate recommendations
    end

    loop While job is active
        UI->>RA: Get job status
        RA->>DB: Retrieve status
        DB-->>RA: Current status
        RA-->>UI: Job progress
    end

    AI->>AI: Retrieve context and call LLM
    AI->>AI: Persist generation and items
    AI-->>RA: Generation completed
    RA->>DB: Update job status
    RA-->>UI: Available on next poll
    UI->>RA: Get latest recommendations
    RA-->>UI: Recommended rules
```

Polling is how the frontend observes the workflow. It should not be responsible for advancing the workflow. Profiling and recommendation generation should continue even when the user closes the browser.

### Suggested polling configuration

| Configuration | Recommendation |
|---|---|
| Polling interval | 5 seconds initially |
| Polling after navigation | Resume when user returns |
| Successful completion | Stop polling |
| Failed execution | Stop polling and display retry |
| Browser closed | Backend continues processing |
| Notification | Send independently of browser state |

These are implementation recommendations, not finalized meeting decisions.

## 6. Proposed recommendation job schema

```mermaid
erDiagram
    RULE_SET ||--o{ RECOMMENDATION_JOB : initiates
    RECOMMENDATION_JOB ||--o{ GENERATION : produces
    GENERATION ||--o{ GENERATION_ITEM : contains

    RULE_SET {
        uuid id PK
        boolean recommend_rules
    }

    RECOMMENDATION_JOB {
        uuid id PK
        uuid rule_set_id FK
        string profile_job_id
        string status
        string profiling_provider
        string error_message
        timestamp created_at
        timestamp updated_at
        timestamp completed_at
    }

    GENERATION {
        uuid id PK
        string generation_type
        string generation_structure
        json input
        json output
        string status
        uuid system_prompt_id
    }

    GENERATION_ITEM {
        uuid id PK
        uuid generation_id FK
        json output
        string status
    }
```

This is a proposed schema, not a literal transcription of the whiteboard. One recommendation job may reference multiple generations because retries or future multi-stage generation could require multiple LLM invocations.

### Recommended job statuses

| Status | Meaning |
|---|---|
| `PENDING` | Job created |
| `PROFILING` | Profiling in progress |
| `GENERATING` | AI recommendation in progress |
| `COMPLETED` | Recommendations available |
| `FAILED` | Workflow failed |
| `CANCELLED` | Workflow cancelled |

Generation Item statuses should remain independent: `PENDING`, `ACCEPTED`, and `DISMISSED`.

## 7. Frontend API requirements

The whiteboard explicitly mentions an API to retrieve the latest rule recommendations and an API for accepting or dismissing complex generation items.

| Operation | Proposed endpoint |
|---|---|
| Start recommendation | `POST /rule-sets/{id}/recommendations` |
| Poll recommendation job | `GET /recommendation-jobs/{jobId}` |
| Retrieve latest recommendations | `GET /rule-sets/{id}/recommendations/latest` |
| Accept or dismiss item | `PATCH /generation-items/{itemId}` |
| Submit bulk decisions | `PATCH /generations/{id}/items` |

### Recommended TypeScript response

```ts
type RecommendationJobStatus =
  | "PENDING"
  | "PROFILING"
  | "GENERATING"
  | "COMPLETED"
  | "FAILED"
  | "CANCELLED";

interface RecommendationJob {
  id: string;
  ruleSetId: string;
  profileJobId?: string;
  generationId?: string;
  status: RecommendationJobStatus;
  errorMessage?: string;
  createdAt: string;
  updatedAt: string;
  completedAt?: string;
}
```

The frontend should consume a consistent response regardless of whether Glue or ProDQ performs the profiling.

## 8. Reconstructed implementation backlog

Whiteboard tasks plus derived integration requirements. Mark items as their completion is confirmed.

### Database

- [ ] Recommendation job table
- [ ] Generation Item table
- [ ] Rule set recommendation flag

### AI / RAG

- [ ] Ingestion pipeline
- [ ] Profile-to-DQDL system prompt
- [ ] Golden dataset evaluation
- [ ] SQL-to-Spark SQL

### Backend

- [ ] Profile-to-DQDL API
- [ ] Start recommendation API
- [ ] Recommendation job status API
- [ ] Latest recommendations API
- [ ] Accept / dismiss API
- [ ] Profiling Lambda

### Security

- [ ] SID authentication
- [ ] FID authentication

### Frontend

- [ ] Recommendation trigger
- [ ] Polling and job recovery
- [ ] Recommendation results grid
- [ ] Accept / dismiss interactions
- [ ] Error and retry handling

### Documentation

- [ ] HLDD

## 9. Remaining architectural questions

| Question | Why it matters |
|---|---|
| Which service owns the recommendation job table? | Defines the source of truth |
| Which service updates job completion? | Prevents inconsistent workflow state |
| How does Lambda obtain the recommendation job ID? | Enables event correlation |
| Does the latest recommendation API return the latest successful or latest attempted generation? | Prevents displaying misleading results |
| What happens to pending recommendations after a rerun? | Defines recommendation versioning |
| When are accepted recommendations persisted as actual rules? | Separates review from rule creation |
| What happens when a recommendation is running and the user requests another? | Prevents duplicate jobs |
| What happens if notification delivery fails? | Prevents notification failures from corrupting job state |

## 10. Updated architectural assessment

| Area | Transcript-only assessment | Updated assessment |
|---|---|---|
| Workflow persistence | Unclear | Job table proposed |
| Generation persistence | Defined direction | Confirmed direction |
| Individual feedback | Defined direction | API identified |
| UI completion handling | Unclear | Polling under consideration |
| Retrieving recommendations | Unclear | Latest recommendation API identified |
| Notifications | Discussed previously | Explicit workflow operation |
| Authentication | Required | Explicit backlog item |
| Workflow ownership | Unresolved | Still unresolved |

## 11. What I recommend you own

As the frontend owner, focus your next technical discussion on four contracts:

1. **Initiation contract:** How the UI starts a recommendation and receives a job ID.
2. **Status contract:** How the UI monitors profiling and recommendation progress.
3. **Retrieval contract:** How users retrieve and resume reviewing recommendations.
4. **Decision contract:** How acceptance, dismissal, bulk decisions, and final rule persistence work.

You do not need to own every backend implementation to drive these decisions. Owning the end-to-end integration contract is a legitimate technical leadership responsibility.

**Conclusion:** The whiteboard session makes Meeting 13 substantially more actionable. The team now appears to have identified most of the necessary architectural building blocks. The next priority should be formalizing the contracts and ownership between those components before implementation progresses too far.

### Analysis limitations

Some handwritten text is faded, obscured by glare, or partially blocked. The legible portions were combined with the meeting transcript to reconstruct the workflow. The exact database schema, API paths, polling intervals, service ownership, task completion statuses, and retry semantics have not been confirmed. The diagrams and TypeScript contracts are proposed designs rather than approved architecture.
