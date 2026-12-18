# TenderLens implementation plan

**Proposed 14-day build** · [Architecture and workflow](architecture.md) · [Evaluation protocol](evaluation.md)

Budget 70–84 focused hours. Reserve the root README for the finished application, verified setup instructions and actual results. This plan describes intended work.

## Release goal

A supplier uploads a searchable GeM desktop computer tender and one partial amendment. They can verify each material change against the PDF, review affected tasks and apply a revised checklist without losing the original.

Start with deadlines, financial thresholds, required certificates and technical specifications. Add delivery periods, experience and declarations if the initial categories work reliably. Confirm the availability of paired documents on day 1. If desktop examples are scarce, select laptops as the single category before labelling.

## Proposed repository layout

| Directory | Contents |
| --- | --- |
| client/src | React, Vite, Tailwind, comparison views, PDF viewer and checklist |
| server/src/engine | PDF.js extraction, segmentation, normalization, matching, comparison, evidence and impact rules |
| server/src | Express routes, authorization, validation, model adapter and job worker |
| server/prisma | PostgreSQL schema and migrations |
| server/tests | Vitest unit tests and Supertest API tests |
| evaluation | Source manifest, labels, JavaScript scoring script and results |
| .github/workflows | GitHub Actions checks |

## Daily milestones

| Day | Work | Completion check |
| --- | --- | --- |
| 1 | Collect paired public examples, choose category, split dataset, initialize npm workspaces and deploy a skeleton | Hosted client reaches API health endpoint and one real pair is labelled |
| 2 | Implement private upload, validation and page extraction | Each page is traceable and scanned inputs show a clear error |
| 3 | Segment clauses and table rows, normalize INR, dates and units | Equivalent values compare equal and separate lots stay distinct |
| 4 | Extract obligations, validate schemas and verify source quotes | Structured JSON from a real pair includes page evidence |
| 5 | Match amendment clauses and handle ambiguity | An omitted original condition stays active |
| 6 | Classify changes and assign suggested priorities | A changed deadline and new certificate produce distinct actions |
| 7 | Generate baseline tasks, persist review decisions and version checklists | An API test verifies that applying twice creates one revision |
| 8 | Build dashboard, upload form, sample mode and progress display | The user can retry a failed job without duplicate records |
| 9 | Build comparison filters and side-by-side evidence | Both source links open the correct pages |
| 10 | Connect accept, correct, reject and apply actions to checklist history | A completed task reopens and its earlier version remains visible |
| 11 | Freeze matching rules and run held-out evaluation | Publish counts, misses and evidence errors with dataset size |
| 12 | Fix usability issues, add report export and evaluation view if time permits | Complete a sample walkthrough from a fresh session |
| 13 | Verify CI, deployment, migrations, access controls and failure recovery | Production smoke test passes and another session cannot read private files |
| 14 | Rehearse demo, document limitations and record results | Deliver live link, reproducible evaluation and demo recording |

## Delivery and deployment

Use GitHub Actions on pull requests and pushes to main. Install from the lockfile, lint, run unit and API tests against disposable PostgreSQL, check deterministic fixtures and build the client. Mock external AI requests in CI. Keep held-out examples separate from development checks.

Deploy the React client to Vercel and the Node.js service to Render from a passing commit. Use Supabase PostgreSQL and private storage. Verify worker uptime and hosting limits before relying on background processing. Run migrations once per release, restrict CORS to approved client origins and verify the deployed API health endpoint.

Only the API base URL belongs in client configuration. Keep database credentials, storage service credentials and optional model keys in backend secrets. Use a sample-only public deployment if private upload controls are incomplete.

## Scope cuts and demo

If behind schedule, drop charts, export, exact text highlighting and optional AI matching first. Keep source page navigation, review, version history and measured performance. Defer OCR, scraping, multiple amendments, reminders and automatic bid submission.

For the demo, open a labelled pair, show a deadline change and a new document requirement, verify the cited pages, apply the changes and compare checklist versions. Finish with one actual missed or ambiguous case and explain how the supplier can review it.
