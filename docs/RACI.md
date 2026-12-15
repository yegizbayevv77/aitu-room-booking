# Individual Responsibilities: AITU Room Booking

Each member owns one area, reviews the work of others and has a named backup, so no area depends on a single person.

## Roles and Ownership

| Member | Role | Primary responsibility | Key artifacts / tasks | Backup for | CLO |
| --- | --- | --- | --- | --- | --- |
| Member 1 [Name] | Team Lead / Product | Charter, scope, MVP alignment, board grooming, timeline | CHARTER.md, MVP.md, sprint board, ticket acceptance (#2, #3) | Member 4 | CLO1, CLO3 |
| Member 2 [Name] | Frontend Developer | All student-facing pages and UI states | Room list, availability grid, booking form, My bookings, filters (#8, #10, #12, #14, #15) | Member 3 | CLO3 |
| Member 3 [Name] | Backend & Repository Owner | API, database, conflict logic, repository rules | Express API, SQLite schema, branch protection, PRIOR_WORK.md (#1, #4, #5, #7, #9, #11, #16) | Member 2 | CLO1, CLO3 |
| Member 4 [Name] | QA / DevOps & Docs | CI, automated and manual testing, README, final evidence package | ci.yml, tests, QA_CHECKLIST.md, README.md, submission (#6, #13, #17, #18) | Member 1 | CLO1, CLO3 |

## RACI Matrix

R = Responsible (does the work), A = Accountable (approves, one per row), C = Consulted, I = Informed.

| Activity | M1 | M2 | M3 | M4 |
| --- | --- | --- | --- | --- |
| Project Charter and scope | A, R | C | C | C |
| Agreed MVP prioritization | A, R | C | C | C |
| Prior-Work Snapshot | A | I | R | C |
| Repository structure and branch protection | I | C | A, R | C |
| CI pipeline and required checks | I | I | C | A, R |
| Task board setup and backlog | A, R | C | C | C |
| Frontend features (MVP-1, 2, 3, 5, 6 UI) | I | A, R | C | C |
| Backend API and conflict logic (MVP-1–5, 7) | I | C | A, R | C |
| Code review of Pull Requests | R | R | R | A |
| Testing and QA checklist | I | C | C | A, R |
| Usability walkthroughs with 5 students | A | C | I | R |
| Final submission package and demo | A | C | C | R |

## Governance Duties for Every Member

- Merge at least 1 Pull Request linked to an issue, and review at least 2 PRs of other members.
- Update your board cards daily and keep at most 2 tasks in In Progress.
- Never push to `main` directly; every change goes through a branch and a PR.

## Continuity Rule

If an owner is blocked or unavailable for more than 24 hours, they (or the Team Lead) write a handoff comment on the issue: current state, branch name, next step. The backup then takes the issue on the board as assignee. Because all work lives in issues and branches, the backup continues the same branch instead of starting a duplicate.
