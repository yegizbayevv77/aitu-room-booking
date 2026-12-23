# Individual Responsibilities: AITU Room Booking

AITU Room Booking is an individual project. One developer owns every area; the instructor accepts the Charter and MVP, and a peer from another team audits governance.

## Roles and Ownership

| Person | Role | Responsibility | Key artifacts / tasks | CLO |
| --- | --- | --- | --- | --- |
| Shynbergen Yegizbayev (@yegizbayevv77) | Developer: product owner, frontend, backend & repository, QA / DevOps | Plans, builds, tests and documents the whole system; keeps the board and repository rules | CHARTER.md, MVP.md, PRIOR_WORK.md, all issues #1–#18, CI, QA checklist, submission | CLO1, CLO3 |
| Course instructor | Product Owner / assessor | Accepts the Charter and MVP, reviews demos | Acceptance of issues #2 and #3 | CLO1 |
| Peer from another team | Governance auditor | Checks the governance checklist in TRACEABILITY.md | Peer audit score | CLO3 |

## RACI Matrix

R = Responsible (does the work), A = Accountable (approves), C = Consulted, I = Informed.

| Activity | Developer | Instructor | Peer auditor |
| --- | --- | --- | --- |
| Project Charter and scope | R | A | I |
| Agreed MVP prioritization | R | A | I |
| Prior-Work Snapshot | A, R | I | C |
| Repository structure and branch protection | A, R | I | C |
| CI pipeline and required checks | A, R | I | C |
| Task board setup and backlog | A, R | I | C |
| Frontend and backend features (MVP-1–7) | A, R | I | — |
| Pull Request self-review and merge | A, R | — | C |
| Testing and QA checklist | A, R | I | C |
| Usability walkthroughs with 5 students | A, R | I | — |
| Final submission package and demo | R | A | — |

## Working Rules

- Every change goes through an issue, a branch and a PR; nothing is pushed to `main` directly.
- Before merging, the developer completes the self-review checklist in the PR and waits for a green `test` check.
- At most 2 issues in In Progress; the board is updated daily.

## Continuity Rule

If work on an issue stops for more than 24 hours, the developer writes a note on the issue: current state, branch name, next step. Because all work lives in issues and branches, it can be resumed later or handed to a new contributor without loss or duplicated work.
