---
id: 023
title: Define factory roles as OFS worker files, with exactly one foreman
status: queued
profile: standard
created: 2026-12-12
depends_on: 022
claimed_by:
branch:
pr:
---

# Spec 023 — Define factory roles as OFS worker files, with exactly one foreman

> Draft from `docs/ofs-alignment.md` §3.2. Acceptance is a sketch, pending grilling.

## Brief (the delegation contract)

- **objective**: give every factory role a project-owned `workers/<name>/worker.md` (an OFS `workerRole`, a model or harness, scoped secrets and skills, and a project addendum as its body) that the stages load instead of JS addenda.
- **user_intent_verbatim**: "Propose a new set of specs to take my SF to the next level and align with OFS" (2026-12-12).
- **input_paths**: `templates/ofs/workers/`, `templates/workflows/factory.js`, `skills/build/SKILL.md`, `skills/review/SKILL.md`, `skills/spec/SKILL.md`, `scripts/lib/ofs.sh`, `scripts/lib/scaffold.sh`, `evals/cases/workers/`, `workers/implement/worker.md`, `scripts/call_fable.sh`
- **boundaries_non_goals**:
  - Does NOT replace the plugin's `agents/*.md`. Claude Code loads those, and they stay plugin-owned. A worker references one through `x-agentic-loop.agent`.
  - Does NOT let a project override plugin safety policy. The worker body is appended, the way `PROJECT_*_ADDENDUM` is today.
  - Does NOT model shims as OFS harnesses. Cross-family tiers stay tools, declared in `x-agentic-loop.tiers` (spec 022).
- **output_spec**:
  - Default workers are scaffolded: `foreman` (the orchestrator, `workerRole: foreman`), `spec`, `implement` (build), `review` and `verify` (browser verification).
  - Each declares `x-agentic-loop.agent` and a model or harness.
  - `factory.js` reads each stage's model, effort and addendum from the worker file. `PROJECT_*_ADDENDUM` still works and is reported as deprecated.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. A scaffolded project SHALL validate with exactly one foreman.
2. Given `workers/implement/worker.md` with `model: haiku`, when the factory runs a build, then the build agent runs on haiku. The observability event records the worker name and `workerRole`.
3. Given a worker body, when a stage runs, then the body appears after the plugin prompt and never replaces it.
   - A body that tries to restate a plugin rule does not remove the plugin rule (marker check).
4. Given a worker that declares `secrets: [FABLE_KEY]` and a stage on another worker, when that stage tries `call_fable.sh`, then the shim refuses with `secret not granted to worker <name>`. This is enforced where the stage environment is built, not by prose.
5. `update` SHALL NOT touch `workers/**`.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite workers
```

## Notes / decisions (append-only)

- Acceptance 4 is the least-privilege half of OFS that is worth having. Grilling should decide whether it belongs here or in 029.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the OFS alignment analysis.
