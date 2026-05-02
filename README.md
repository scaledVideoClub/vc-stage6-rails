# vc-stage6-rails

**Scaled Video Club — Stage 6: Ruby on Rails**

Part of the [Scaled Video Club](https://github.com/scaledVideoClub) project.
A video rental system built across 7 stages, each reflecting the tools and practices of its era.

---

## Stage Overview

| Field | Value |
|-------|-------|
| Stage | 6 of 7 |
| Stack | Ruby on Rails |
| Paradigm | Convention over configuration |
| Constraint | Stock (physical copies) |
| Environment | Docker + WSL |

---

## What Is New in This Stage

- Web interface (first stage with HTTP/browser)
- Customer vs. Store user roles (authentication, authorization)
- Trailer support (URL-based video embed)
- In-app notifications
- Basic payment recording
- Movie data enrichment via external API (OMDb or similar)
- Full TDD with CI gating

---

## Development Strategy

This stage reflects modern Rails practice (~2012–2018). Convention over configuration
means less explicit architecture — but spec-driven discipline and TDD remain mandatory.

### Spec-Driven Development
BDD framing: stories are written as user-facing acceptance scenarios before any code.
Tech spec focuses on Rails conventions being followed, not custom architecture decisions.
API contracts (routes, controllers, model validations) documented before implementation.

### Testing
Full TDD. RSpec. Tests written before the code they cover — no exceptions.
Model specs, request specs, and at least one system spec per core flow.
CI runs tests on every push. Merge to `main` blocked if tests fail.

### Code Review
Claude CR via Claude Code CLI (WSL). Scope: convention compliance, spec alignment,
test coverage, and no future-stage concepts.
Developer must resolve or explicitly defer each finding before merge.

### Version Control
Full GitHub flow. Feature branches (`feature/<name>`). PR required to merge to `main`.
CI must pass before merge is allowed. PR template enforced
(see `.github/pull_request_template.md`).
`main` is protected — no direct pushes.

### Docs & Jira
Jira fully integrated: story ID in every commit message, linked in every PR.
`decisions.md` focuses on Rails conventions adopted or deliberately broken, and why.

---

## Repository Structure

```
/specs/
  prd.md
  domain.md
  tech.md
  test_cases.md
/app/
  [standard Rails structure]
/spec/
  [RSpec test files]
/docs/
  setup.md
  run.md
  decisions.md
  retrospective.md
.github/
  pull_request_template.md
  workflows/
    ci.yml
docker-compose.yml
CLAUDE.md
README.md
```

---

## Forbidden Concepts

The following must not appear in this stage, even if they seem natural:

- No concurrent session limits or capacity constraints (Stage 7)
- No async background job patterns from a distributed system perspective (Stage 7)
- No React or SPA frontend (Stage 7)
- No WebSockets or real-time push (Stage 7)
- No Redis (Stage 7)

---

## Definition of Done

- [ ] All PRD flows work end-to-end (demonstrable in browser via Docker)
- [ ] All test cases in `test_cases.md` pass
- [ ] CI green on all feature branches before merge
- [ ] All feature branches merged to `main` via PR with CR resolved
- [ ] `docs/setup.md`, `run.md`, `decisions.md` are complete
- [ ] `docs/retrospective.md` is written

---

*See [vc-project](https://github.com/scaledVideoClub/vc-project) for the master context and full stage map.*
