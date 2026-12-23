# Prior-Work Snapshot: AITU Room Booking

At kickoff the project has planning documents and an empty, configured repository, but no feature code. This snapshot is the reference point that every later change is compared against.

| Field | Value |
| --- | --- |
| Snapshot date | 2026-12-15 |
| Repository | https://github.com/yegizbayevv77/aitu-room-booking |
| Branch | `main` |
| Baseline commit | [`86c53bf`](https://github.com/yegizbayevv77/aitu-room-booking/commit/86c53bfa617cb02518d698e34a03ae050e156617): `chore: initial repository setup (#1)` |
| Baseline tag | [`v0.0-baseline`](https://github.com/yegizbayevv77/aitu-room-booking/releases/tag/v0.0-baseline) |

> The baseline commit is the only commit pushed to `main` directly: it was made before branch protection was switched on (issue #5). The hash above is added afterwards through issue #4, because a commit cannot contain its own hash.

## Assets at Kickoff

| Asset | Status | Location |
| --- | --- | --- |
| Topic and problem hypothesis | Done | [CHARTER.md](CHARTER.md), section 1 |
| Project Charter v0.1 | Draft | [CHARTER.md](CHARTER.md) |
| Agreed MVP v0.1 | Draft | [MVP.md](MVP.md) |
| Data model draft (Room, Booking, BlockedSlot) | Draft | [data-model-draft.md](data-model-draft.md) |
| Tech stack decision: HTML/CSS/JavaScript frontend, Node.js + Express API, SQLite, Jest + Supertest, GitHub Actions | Done | [README.md](../README.md) |
| PR template, issue templates, CODEOWNERS, CI workflow | Ready, not enforced (enforced from issue #5 on) | `.github/` |
| Application code and UI | Not started | `src/` (placeholder folders only) |
| User research: walkthroughs with 5 students | Planned | [research-notes.md](research-notes.md) (Sprint 1) |

## How to Verify the Baseline

```bash
git fetch --tags
git checkout v0.0-baseline
```

Or open the baseline commit on GitHub. It contains only documents, templates and empty source folders.

## Initial Risks at Kickoff

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Concurrency bug lets two students book the same slot | High | Unique constraint in SQLite + transaction; automated parallel-request test (issue #13) |
| Team availability drops during exams and New Year holidays | Medium | WIP limit of 2 tasks per person; a backup owner for every area ([RACI.md](RACI.md)) |
| Merge conflicts in parallel UI work | Medium | Small PRs (under 300 changed lines), one feature branch per issue, rebase before review |
| Team is new to branch protection and CI | Medium | Setup guide in CONTRIBUTING.md; Member 4 owns CI, Member 3 owns repository rules |
| Email-only identification can be faked | Medium (demo only) | Documented as a known limitation; SSO planned for v2 |
| Official room list is not available | Low | Seed data with 10 sample rooms; replaced after the facilities office confirms the list |
