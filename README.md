# AITU Room Booking

A web app that lets AITU students see which study rooms are free and book a time slot in under a minute.

- **Course outcomes:** CLO1 (Project Planning & Chartering), CLO3 (Collaboration, Tooling & Execution Governance)
- **Competition track:** Track B: Engineering Governance & Zero-Defect Challenge
- **Task board:** [AITU Room Booking Board](https://github.com/users/yegizbayevv77/projects/1)
- **Status:** Baseline (`v0.0-baseline`): documents, templates and empty source folders only

## Documents

| Document | What it holds |
| --- | --- |
| [Project Charter](docs/CHARTER.md) | Problem, stakeholders, objectives, scope, success criteria |
| [Agreed MVP](docs/MVP.md) | MoSCoW list with Definition of Done and deferral rationale |
| [Prior-Work Snapshot](docs/PRIOR_WORK.md) | Baseline commit, assets at kickoff, initial risks |
| [Responsibilities (RACI)](docs/RACI.md) | Roles, RACI matrix, backups, continuity rule |
| [QA Checklist](docs/QA_CHECKLIST.md) | Manual test steps for the MVP flows |
| [Traceability](docs/TRACEABILITY.md) | Charter → Issue → Branch → PR → Commit |
| [Data model draft](docs/data-model-draft.md) | Room, Booking, BlockedSlot |
| [Research notes](docs/research-notes.md) | Usability walkthroughs with 5 students |
| [Contributing](CONTRIBUTING.md) | Branch, commit and Pull Request rules |

## Tech Stack

- Frontend: HTML, CSS, JavaScript (`src/client/`)
- Backend: Node.js + Express REST API (`src/server/`)
- Database: SQLite
- Tests: Jest + Supertest (`tests/`)
- CI: GitHub Actions (`.github/workflows/ci.yml`)

## Run Locally

Requires Node.js 24 LTS or newer.

```bash
npm install
npm test      # runs the test suite
npm start     # starts the server (available after issue #7)
```

## Team

This is an individual project.

| Developer | GitHub | Roles |
| --- | --- | --- |
| Shynbergen Yegizbayev | [@yegizbayevv77](https://github.com/yegizbayevv77) | Product owner, frontend, backend & repository, QA / DevOps |

## How We Work

`main` is protected. Every change goes through an issue, a feature branch and a Pull Request with a green CI check and a completed self-review checklist. Details are in [CONTRIBUTING.md](CONTRIBUTING.md).
