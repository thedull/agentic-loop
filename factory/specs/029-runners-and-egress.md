---
id: 029
title: Declare where unattended stages run and what they may reach
status: queued
profile: standard
created: 2026-12-12
depends_on: 022
claimed_by:
branch:
pr:
---

# Spec 029 — Declare where unattended stages run and what they may reach

> Draft from `docs/ofs-alignment.md` §3.2. Acceptance is a sketch, pending grilling.

## Brief (the delegation contract)

- **objective**: declare execution environments as OFS `runners/<name>.yaml` (image, `setupCommands`) and egress as `networkPolicy`. Make build worktrees and review benches use the runner's setup, and enforce egress for unattended stages where the platform can (Claude Code sandbox / devcontainer settings), reporting it as unenforced where it cannot.
- **user_intent_verbatim**: "Propose a new set of specs to take my SF to the next level and align with OFS" (2026-12-12).
- **input_paths**: `templates/ofs/runners/`, `scripts/lib/bench.sh`, `skills/build/SKILL.md`, `scripts/lib/runner.sh`, `scripts/doctor.sh`, `evals/cases/runners/`
- **boundaries_non_goals**:
  - Does NOT require Docker for local runs. `dockerImage` is honored by cloud runtimes and recorded locally.
  - Does NOT claim enforcement it doesn't have. An unenforceable policy is reported, never implied.
- **output_spec**:
  - A default `runners/local.yaml`. `bench.setup_cmd` migrates to its `setupCommands` (the legacy key still works).
  - `networkPolicy` on `workerDefaults` for unattended stages, defaulting to the forge host plus package registries.
  - `doctor.sh` reports `egress: enforced|declared-only`.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. Given a runner with `setupCommands`, when a bench or build worktree is created, then the commands run once, in order, and a failure is reported without destroying the checkout (matching today's `setup_cmd`).
2. Given a `networkPolicy` and a runtime that cannot enforce it, then `doctor.sh` prints `declared-only` and never `enforced`.
3. A worker's `runner` reference SHALL resolve (spec 021 invariant), and a Linux runner without `dockerImage` SHALL fail validation.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite runners
```

## Notes / decisions (append-only)

- This matters because unattended stages read attacker-reachable output (`triage.sh` exists for that reason). Egress limits are the containment that pairs with "tool output is data".

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the OFS alignment analysis.
