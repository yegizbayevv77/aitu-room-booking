# Traceability Matrix: Charter → Issue → Branch → PR → Commit

Fill the PR and merge commit columns when each PR is merged. Every merged PR must appear here.

| Charter element | MVP ID | Issue | Branch | PR | Merge commit |
| --- | --- | --- | --- | --- | --- |
| Scope: room catalog | MVP-1 | #7, #8 | `feat/7-rooms-api`, `feat/8-room-list` | | |
| Scope: availability view | MVP-2 | #9, #10 | `feat/9-availability-api`, `feat/10-availability-grid` | | |
| Scope: create booking | MVP-3 | #11, #12 | `feat/11-booking-conflict`, `feat/12-booking-form` | | |
| SC-4: no double booking | MVP-4 | #11, #13 | `feat/11-booking-conflict`, `test/13-parallel-booking` | | |
| Scope: My bookings and cancel | MVP-5 | #14 | `feat/14-my-bookings` | | |
| Scope: room filters | MVP-6 | #15 | `feat/15-room-filters` | | |
| Scope: admin page | MVP-7 | #16 | `feat/16-admin-rooms` | | |
| SC-1: Charter and MVP approval | — | #2, #3 | `docs/2-charter`, `docs/3-mvp` | | |
| SC-6: governance | — | #5, #6, #21 | repository settings; `docs/21-individual-project` | #22 | |
| SC-7: baseline traceability | MVP-9 | #1, #4 | baseline commit, `docs/4-prior-work` | #19 | `904bacf` |
| SC-3, SC-5: QA and usability | MVP-9 | #17 | `test/17-qa-walkthrough` | | |
| Docs: README and demo | MVP-9 | #18 | `docs/18-readme-demo` | | |

## Governance Checklist (peer audit)

- [ ] `main` is protected: PR required, `test` check required, branch up to date, no bypass for admins
- [ ] 0 direct pushes to `main` after the baseline commit: every other commit on `main` is a squash-merged PR
- [ ] Every PR title contains an issue number and its body contains `Closes #N`
- [ ] The PR template checklist is completed on every PR
- [ ] WIP limits are set on In Progress and Review / QA, and no column is over its limit
- [ ] CI is green on every merged PR
- [ ] The manual QA checklist is run and passed before the demo
- [ ] Every merged PR has the self-review checklist completed

Peer audit score: ___ / 8 · Auditor: ______ · Date: ______
