# TenderLens architecture and analysis flow

**Design proposal** · [Implementation plan](implementation-plan.md) · [Evaluation protocol](evaluation.md)

TenderLens helps a supplier answer three questions after a GeM amendment. What changed? Which tasks need attention? Where can I verify each decision?

The first release targets searchable desktop computer tenders with one partial amendment. A partial amendment replaces only the conditions it addresses. **Silence preserves the original requirement.** A complete replacement tender needs a separate comparison mode and is outside this release.

## Components

```mermaid
flowchart TD
    UI[React and Vite on Vercel] -->|HTTPS| API[Express API on Render]
    API -->|Private PDFs| Storage[Supabase Storage]
    API -->|Jobs and checklist versions| DB[(Supabase PostgreSQL)]
    DB -->|Claim queued job| Worker[Node.js worker in Express service]
    Storage --> Worker
    Worker --> Extract[PDF.js page and clause extraction]
    Extract --> Rules[Rules and normalization]
    Extract -->|Ambiguous clauses with consent| AI[Optional model adapter]
    AI --> Validate[Zod and evidence verification]
    Rules --> Validate
    Validate --> Match[Match obligations and classify changes]
    Match --> Impact[Propose checklist updates]
    Impact --> DB
    UI -->|Review and apply| API
```

Use JavaScript throughout a single repository. The React client renders results and source pages with React-PDF. Express owns authorization, analysis and checklist transitions. Prisma manages PostgreSQL migrations and transactions. The worker runs in the same Node.js service as the API so the first release needs no separate queue service.

## Follow one amendment through the system

1. **Upload.** Associate each PDF with a tender and a role. Check size, PDF signature and readability. Hash the bytes for duplicate detection within the workspace. Check bid identifiers when available and flag conflicting identifiers before comparison.
2. **Queue.** Return HTTP 202 and an analysis ID. The client polls for the current processing stage. Claim jobs atomically, expire abandoned leases and limit retries. A retry must reuse the same analysis ID and avoid duplicate results.
3. **Extract.** Keep one-based PDF page numbers, original text and layout coordinates. Build a separate normalized copy for matching. Preserve table row labels, units and lot numbers. Flag pages without usable text so a failed extraction cannot appear as zero changes.
4. **Structure.** Split sections into clauses and clauses into obligations. Parse dates, currency, units and operators with JavaScript rules. Use an optional model for ambiguous language only with permission to send excerpts. Treat PDF text as untrusted data. Validate output with Zod and verify quotes against the cited page. Route uncertain interpretations to review.
5. **Match.** Resolve explicit clause references first. Narrow candidates by lot, category and canonical requirement key. Compare wording and qualifiers within that set. Multiple plausible matches, missing context or conflicting evidence require review. Record the matching reason.
6. **Compare.** Compare normalized values, operators, scope, time periods and mandatory status. Equivalent formatting produces no material change. Require explicit evidence for a new obligation or withdrawal. An unmatched clause alone proves neither.
7. **Review.** Present the original and amended quotes, page links, proposed action and affected tasks. An addition may have only amendment evidence. Save accept, correct and reject decisions with reviewer and timestamp. Corrections must retain a source reference.
8. **Apply.** Once unresolved decisions are cleared, apply accepted changes to a copy of the baseline in one transaction. Check the expected version, prevent duplicate application and preserve prior snapshots. Display the resulting tasks and version history.

## Example obligation

Illustrative data for a single lot. Store the quote verbatim even when its normalized value uses a different format.

```json
{
  "key": "minimum_annual_turnover",
  "category": "FINANCIAL",
  "scope": "lot-1",
  "operator": ">=",
  "value": 1000000,
  "unit": "INR",
  "mandatory": true,
  "source": {
    "documentId": "original-1",
    "page": 4,
    "clause": "4.2",
    "quote": "Minimum annual turnover shall be INR 10 lakh."
  }
}
```

If the amendment raises the minimum to INR 15 lakh, the engine proposes a high-priority modification. The supplier sees both quotes and a request to recheck turnover evidence. The app cannot determine eligibility from the tender alone.

## Checklist transitions

| Evidence and decision | Result in the next version |
| --- | --- |
| Accepted new certificate | Create a pending task with a new logical ID |
| Accepted modification to a completed task | Keep the logical ID and reopen as needs review |
| Accepted modification to a pending task | Update the requirement and keep it pending |
| Accepted explicit withdrawal | Mark withdrawn and retain history |
| Unmentioned, equivalent or rejected change | Carry forward task and status |
| Unresolved interpretation | Hold application until reviewed |

Prioritize new mandatory documents, stricter eligibility, technical upgrades and shorter deadlines. Show extensions as schedule updates. Suggested priority and matching confidence are independent.

## Persistence and API boundaries

| Records | Responsibility |
| --- | --- |
| tenders, documents | Workspace ownership, bid number, document role, hash and private storage key |
| clauses, obligations | Source page, raw quote, normalized requirement and scope |
| analyses, changes | Input document IDs, job state, pipeline version, old and new obligations, evidence and impact |
| review_decisions | Decision history, corrections, actor and timestamp |
| checklist_versions, checklist_items | Parent version, applied analysis, stable task ID, status and change references |

| Proposed endpoint | Purpose |
| --- | --- |
| POST /api/tenders | Create a workspace-owned tender |
| POST /api/tenders/:id/documents | Upload original or amendment |
| POST /api/tenders/:id/analyze | Queue analysis for a document pair |
| GET /api/analyses/:id/status | Fetch stage or actionable failure |
| GET /api/analyses/:id/changes | List proposed changes and affected tasks |
| GET /api/changes/:id/evidence | Return quotes and short-lived source links |
| PATCH /api/changes/:id/review | Record a decision |
| POST /api/analyses/:id/apply | Create the next checklist version once |
| GET /api/tenders/:id/checklists | Retrieve checklist history |
| PATCH /api/checklist-items/:id | Update the current task status |

Enforce ownership on every resource lookup. Keep service keys on the server and raw document text out of logs. Restrict public demos to approved fixtures until upload isolation, deletion and rate limits are verified.
