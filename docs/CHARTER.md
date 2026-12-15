# Project Charter: AITU Room Booking

Version 1.0 · Track B: Engineering Governance & Zero-Defect Challenge · CLO1, CLO3

## 1. Problem Statement

AITU students who need a room for team meetings, project work or exam preparation have no single place to see which rooms are free and when. They check rooms floor by floor, ask in group chats or go to the admin office. As a result, students lose time, two groups often arrive at the same room, and some rooms stay empty while others are crowded.

The team will validate this problem with at least 5 students during usability walkthroughs in Sprint 1 and record the results in [research-notes.md](research-notes.md).

## 2. Stakeholders

| Stakeholder | Role / Interest | Influence | Engagement Strategy |
| --- | --- | --- | --- |
| Course instructor (Product Owner / assessor) | Evaluates CLO1/CLO3 alignment, MVP quality, governance evidence | High | Weekly demo and artifact review; accepts Charter and MVP |
| Project team (Members 1–4) | Plan, build, test and document the system | High | Daily async stand-up; shared repository and board |
| AITU students (primary end users) | Need a fast way to find and book a free room | Medium | Usability walkthroughs with 5 students; feedback form |
| Room administrators / facilities office | Own the rooms, set booking rules, block rooms for classes | High | Consulted on booking rules and room list; admin role in v1 |
| Instructors and staff | Scheduled classes must have priority over student bookings | Medium | Informed; class hours entered as blocked slots |
| AITU IT department | Future SSO login and hosting on university infrastructure | Low (v1) | Informed only; integration planned for v2 |

## 3. Objectives

- **Academic objective:** Demonstrate project initiation, MVP scoping, workspace setup and team governance aligned with CLO1 and CLO3.
- **Product objective:** By the end of Sprint 1, deliver a working web prototype where a student finds a free room and books a slot in under 60 seconds, with server-side protection against double booking.
- **Process objective (Track B):** Reach 100% traceability from Charter to board ticket to Pull Request to commit, with zero direct pushes to `main`.

## 4. Scope

### In-scope (included in the project and MVP)

- Room catalog with name, floor, capacity and equipment (projector, whiteboard, PCs)
- Daily availability view in 1-hour slots, 08:00–20:00
- Creating a booking with name, AITU email (`@astanait.edu.kz`) and purpose
- Server-side double-booking prevention
- "My bookings" page with cancellation
- Room filters by capacity, equipment and free time
- Admin page: add and edit rooms, block slots for classes
- Repository with README.md, docs/CHARTER.md, docs/MVP.md, docs/PRIOR_WORK.md, docs/RACI.md, CI and a configured task board

### Out-of-scope (excluded from the current version)

- Login through AITU Microsoft accounts (SSO)
- Email or Telegram reminders
- Integration with the official university timetable
- QR check-in at the room door and no-show penalties
- Usage analytics and reports for the administration
- Native iOS and Android apps (the web app is responsive instead)

## 5. Success Criteria

| # | Criterion | Measure (target) | Evidence |
| --- | --- | --- | --- |
| SC-1 | Charter and MVP approval | Approved by all 4 members and accepted by the instructor; 0 open scope issues | Approval comment on issue #2 and #3; instructor feedback |
| SC-2 | Workspace readiness | Repo and board configured; every member has at least 1 merged PR linked to an issue | Board screenshot; PR list filtered by author |
| SC-3 | Functional MVP flows | 5 core flows (browse, view availability, book, cancel, filter) pass the QA checklist with 0 blocking defects | [QA_CHECKLIST.md](QA_CHECKLIST.md); CI run |
| SC-4 | No double booking | Automated test sends 2 parallel requests for the same slot; exactly 1 succeeds | Passing test `booking.conflict.test.js` in CI |
| SC-5 | Usability | At least 4 of 5 test students book a room in under 60 seconds without help | [research-notes.md](research-notes.md) with timings |
| SC-6 | Governance | 0 direct pushes to `main`; 100% of merged PRs reference an issue, passed CI and have 1 approval | Branch protection screenshot; [TRACEABILITY.md](TRACEABILITY.md) |
| SC-7 | Baseline traceability | PRIOR_WORK.md lists baseline commit hash, date, links and status of every asset | [PRIOR_WORK.md](PRIOR_WORK.md) |

## Approval

| Member | Role | Approved (date) |
| --- | --- | --- |
| Member 1 [Name] | Team Lead / Product | |
| Member 2 [Name] | Frontend Developer | |
| Member 3 [Name] | Backend & Repository Owner | |
| Member 4 [Name] | QA / DevOps & Docs | |
