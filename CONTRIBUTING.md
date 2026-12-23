# Contributing

Every change follows one path: **Issue → Branch → Commits → Pull Request → Review + CI → Squash merge**. Nobody pushes to `main` directly.

## 1. Pick an issue

1. Take an issue from **To Do (Sprint)** on the board and assign yourself.
2. Move it to **In Progress**. Keep at most 2 issues in In Progress.

## 2. Create a branch

Name: `type/<issue-number>-<short-name>`

| Type | Use for | Example |
| --- | --- | --- |
| `feat` | New feature | `feat/11-booking-conflict` |
| `fix` | Bug fix | `fix/21-slot-timezone` |
| `docs` | Documentation | `docs/2-charter` |
| `test` | Tests only | `test/13-parallel-booking` |
| `ci` | CI and workflows | `ci/6-test-workflow` |
| `chore` | Setup, config, refactoring | `chore/5-branch-protection` |

```bash
git checkout main
git pull
git checkout -b feat/11-booking-conflict
```

## 3. Commit

Conventional Commits with the issue number at the end:

```
feat(booking): reject overlapping slots (#11)
test(booking): add parallel request test (#13)
docs(charter): add success criteria table (#2)
```

## 4. Open a Pull Request

- Title: same style as commits, with the issue number.
- Body: fill the PR template; it must contain `Closes #<issue>`.
- Keep the PR under 300 changed lines.
- Move the issue to **Review / QA**.

## 5. Self-review and merge

This is an individual project, so no approval is required. Instead, the author reviews the PR as a reviewer would:

- The `test` CI check must be green and the branch up to date with `main`.
- All review conversations resolved.
- Merge with **Squash and merge**, then delete the branch.

## Self-review checklist (copy into the PR before merging)

- [ ] The PR is linked to an issue and stays inside its scope
- [ ] I re-ran the QA steps on this branch after the last commit
- [ ] Tests cover the change and pass
- [ ] No secrets, no debug code, no unrelated files

## Continuity rule

If work on an issue stops for more than 24 hours, write a comment on the issue: current state, branch name, next step. Anyone who continues the work (the developer later, or a new contributor) starts from that note and the same branch. See [docs/RACI.md](docs/RACI.md).
