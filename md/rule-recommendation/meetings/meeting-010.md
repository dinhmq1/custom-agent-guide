# Meeting 10 — AI Rule Recommendation

**Date:** November 30, 2026  
**Target delivery:** December 18, 2026  
**Topics:** MVP scope, recommendation UX, orchestration, AI lineage, persistence and future enhancements.

## 1. Executive summary

The team reviewed Delia's proposed UX, reduced the December MVP scope, separated generation tracking from operational rule persistence, and reconsidered automated profiling orchestration. The central architectural debate was whether `isAiGenerated` describes historical origin or the current expression.

## 2. Decision register

| Topic | Direction | Scope |
|---|---|---|
| Recommendations tab | Dedicated tab with vertically listed cards | MVP |
| Accept / Dismiss | Individual selections, consolidated Submit | MVP |
| Description | Replace proposed Why/Source fields | MVP |
| Profiling | Required before profile-based recommendations | MVP |
| Existing rule sets | On-demand Recommend Rules button | MVP direction |
| Progress banner | Allow users to leave and return | Proposed |
| Email notifications | Notify when recommendations are ready | TBD |
| Automated profiling orchestration | Reconsidered | TBD |
| Generation decision API | Separate from generation endpoint | MVP |
| Inline editing | Deferred | Future |
| Confidence scoring | Undefined measurement; deferred | Future |
| Rule reuse / semantic duplicate detection | Deferred | Future |
| Scheduled batch recommendations | Deferred pending cost and trigger analysis | Future |
| Generation ID lineage and user-modified tracking | Discussed, advanced integration deferred | Future |

## 3. MVP UX

Display rule name, description and expression in recommendation cards. Users can accept or dismiss each card and change their selections before a final Submit. Accepted rules become operational rules; dismissed results remain tracked as generation decisions. Whether submitted cards remain visible and whether all cards must be reviewed are unresolved.

```mermaid
flowchart TD
    A[Open Recommendations tab] --> B{Valid profile exists?}
    B -->|No| C[Run profiling]
    C --> D[Wait for completion]
    B -->|Yes| E[Retrieve profile]
    D --> F[Generate recommendations asynchronously]
    E --> F
    F --> G[Persist recommendations]
    G --> H[Display cards]
    H --> I[Accept or dismiss]
    I --> J[Submit decisions]
    J --> K[Create accepted operational rules]
    J --> L[Update AI decision statuses]
```

This diagram is a proposed workflow; the orchestration mechanism remained unresolved in Meeting 10.

### UI states (proposed)

| State | Behavior |
|---|---|
| No profile | Explain prerequisite |
| Profiling | Show progress; allow navigation |
| Generating | Show recommendation progress |
| Completed | Display cards |
| Completed without results | Empty state |
| Failed | Error and retry |
| Submitting | Prevent duplicate submissions |
| Submitted | Confirm results |

## 4. Backend orchestration

Profiling may take approximately five minutes; recommendation latency has not been benchmarked. A blocking request is inappropriate for the combined workflow.

| Consideration | User-driven | Backend orchestration |
|---|---|---|
| Flow | Run profile, then request recommendations | One request coordinates dependent jobs |
| Implementation effort | Lower | Higher |
| UX friction | Higher | Lower |
| Cost control | Explicit user intent | Strong if user-triggered |
| Failure handling | More user-dependent | Centralized |

Recommendation: if necessary for the deadline, ship manual initiation while designing the UI around asynchronous status. Avoid making React the permanent orchestration engine.

## 5. Service ownership

AI Services owns generation identifiers, original output, input context, decisions and generation analytics. Rule Authoring owns operational rules, configuration, expressions, origin indicators and audit history. A generated suggestion is not necessarily an adopted rule.

## 6. AI-generated flag semantics

Two interpretations were discussed:

- Historical origin: the rule originated from adopted AI output; subsequent edits do not erase that fact.
- Current expression integrity: the present expression is still AI-generated; manual edits can invalidate that claim.

The discussion favored preserving origin and deferring advanced edit tracking. Default `isAiGenerated` to false and explicitly set it to true when AI output is adopted and saved. Verify the actual database migration/default.

| Scenario | AI generation decision | Rule Authoring result |
|---|---|---|
| Generate only | Pending | No change |
| Accept and save | Accepted | AI origin true |
| Discard | Rejected | No new rule |
| Discard then save manual rule | Rejected | AI origin false |
| Close without decision | Pending | No change |
| Discard attempt on existing rule | Rejected | Existing rule unchanged |
| Manually edit adopted AI rule | Historical decision retained | Preserve origin under discussed direction |

### Proposed target-state model

```typescript
type RuleOrigin = 'MANUAL' | 'AI_GENERATED';
type ExpressionSource = 'MANUAL' | 'AI_GENERATED';
type Decision = 'PENDING' | 'ACCEPTED' | 'REJECTED';

interface DataQualityRule {
  id: string;
  ruleSetId: string;
  expression: string;
  origin: RuleOrigin;
  expressionSource: ExpressionSource;
  originalAiGenerationId: string | null;
  latestAiGenerationId: string | null;
  isUserModified: boolean;
}
```

These are illustrative fields, not an approved schema. Historical origin, current expression source, and user modifications measure different facts.

## 7. Generation lineage

```mermaid
flowchart LR
    A[GEN-001: initial recommendation] --> B[Operational rule R-1001]
    B --> C[Manual modification]
    C --> D[GEN-002: AI regeneration]
    D --> E[Update latest generation reference]
    C --> F[Audit history]
    E --> F
```

Preserve immutable original AI output. When a later AI generation is adopted, update the current reference and preserve the previous reference in audit history. Advanced editing and lineage integration were deferred.

## 8. Proposed API contracts

- `POST /api/ai/generations` — generate output.
- `PATCH /api/ai/generations/{generationId}/status` — update decision.
- `POST /api/rule-sets/{ruleSetId}/recommendations/submit` — submit decisions together.

```json
{
  "decisions": [
    {"generationId": "GEN-001", "decision": "ACCEPTED"},
    {"generationId": "GEN-002", "decision": "REJECTED"}
  ]
}
```

These endpoints are proposals. Meetings 11–12 identify the need for individual recommendation IDs when one generation produces multiple outputs.

## 9. Cross-service consistency risk

If AI Services marks a generation accepted but Rule Authoring fails to create the rule, adoption analytics become inaccurate. The reverse failure is also possible.

Proposed safeguards: backend-owned submission, idempotency keys, retries, correlation IDs, per-rule results, transactional outbox and reconciliation as appropriate. Do not require the frontend to coordinate distributed persistence permanently.

## 10. Deferred enhancements

### Confidence scoring

Do not display arbitrary confidence percentages. Define whether confidence measures syntax validity, business relevance, data fit, model certainty or something else before exposing it.

### Semantic duplicate detection

Equivalent rules may have different syntax, such as `IsComplete "customer_id"` and `Completeness "customer_id" = 1.0` (equivalence depends on engine semantics). Proposed layered detection: exact matching, normalization, parser/AST comparisons, candidate retrieval, then LLM-assisted comparison for ambiguous cases.

### Scheduled recommendations

Potential triggers: new partitions, weekly profile completion, filter SQL changes, job frequency and significant profile changes. Automated refresh requires duplicate detection and cost controls.

```mermaid
flowchart TD
    A[Scheduled profiling or data change] --> B{Significant profile change?}
    B -->|No| C[Skip generation]
    B -->|Yes| D[Generate recommendations]
    D --> E[Detect potential duplicates]
    E --> F[Persist new recommendations]
```

Illustrative cost model: monthly inference cost = eligible rule sets × runs per month × cost per generation. Change-triggered generation multiplies this by the fraction of profiles with significant changes. Actual costs are unknown; profiling and infrastructure costs are excluded.

## 11. Action items (suggested ownership)

- [ ] Frontend: finalize recommendation cards and Accept/Dismiss/Submit UX.
- [ ] Frontend: define asynchronous job and error states.
- [ ] AI Services: provide generation decision API.
- [ ] Rule Authoring: verify `isAiGenerated` default and persistence semantics.
- [ ] Backend: benchmark profiling and recommendation latency.
- [ ] Backend: define status, retrieval and batch submission contracts.
- [ ] Engineering: resolve cross-service consistency and retries.
- [ ] Product / Delia: align designs with December 18 scope.
- [ ] Product / Engineering: backlog deferred enhancements.

## 12. Open questions

- Manual or automated profiling orchestration for MVP?
- When exactly does a generation become accepted?
- Who owns distributed submission and recovery?
- Can recommendations remain pending after a partial review?
- How are concurrent reviewers handled?
- Are email notifications in scope?
- What happens when filter SQL changes?
- Has Delia approved the reduced scope?

## 13. Participation and leadership observations

The transcript suggests that the frontend representative challenged confidence scoring, duplicate equivalence, timeline feasibility, and AI attribution integrity. The strongest architectural point is that historical AI origin and current expression integrity are distinct. Define these domain concepts before debating Boolean implementation. Drive a sequence diagram and API contract discussion, including failure paths.

## 14. Final takeaway and limitations

December MVP: **Generate → Review → Accept/Dismiss → Submit → Persist → Track.**

Transcript terminology was normalized. Original design screens, code and database schemas were unavailable. Diagrams, APIs, models, safeguards and ownership assignments are recommendations, not confirmed implementation decisions.
