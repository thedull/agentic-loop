---
id: 040
title: Detect drift by re-running done specs' checks on the default branch
status: queued
profile: standard
created: 2026-12-15
depends_on: 030
claimed_by:
branch:
pr:
---

# Spec 040 — Detect drift by re-running done specs' checks on the default branch

> Draft from `docs/articles-2026-12-review.md` §1.4. Acceptance is a sketch, pending grilling.

## Brief (the delegation contract)

- **objective**: run the `check_cmd` of every `done` spec against the current default branch on a schedule, and report each spec whose own done-condition no longer holds as drifted. This is executable drift detection, in place of EGM's LLM drift report.
- **user_intent_verbatim**: "More elements to review: … Contrast and suggest elements to adopt or discard for now" (2026-12-15). EGM's `egm-drift-report`, made mechanical under "reconcile, don't remember".
- **input_paths**: `scripts/lib/drift.sh`, `scripts/lib/tracker.sh`, `templates/workflows/factory.js`, `scripts/lib/obs.sh`, `evals/cases/drift/`, `evals/fixtures/drift/`
- **boundaries_non_goals**:
  - Does NOT change a spec's status. `done` stays `done`, and drift is a field (`drifted_at`) plus a digest line.
  - Does NOT auto-file fixes. A drifted spec can be turned into a queued spec by the human.
  - Does NOT run in every scout iteration by default. It runs on a cadence (daily), behind the usage gate.
- **output_spec**:
  - `drift.sh run [--since N]` re-runs each `done` spec's `check_cmd` in a clean worktree of the default branch.
  - It stamps `drifted_at` on a failure and clears it on a later pass. It writes "drift: spec NNN no longer passes its own check" to `.agentic/STATUS.md` and logs an observability event.
  - Specs whose `check_cmd` cannot run any more (a removed suite) are reported as `unverifiable`, never as passing.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. Given a done spec whose check passes on main, then nothing is stamped.
2. Given a later commit that breaks it, then `drifted_at` is stamped and the digest names the spec and the first failing check output line.
3. Given a check that exits 4 (nothing ran), then the spec is reported `unverifiable`. It is never treated as passing.
4. Drift runs SHALL use the locked acceptance tests from spec 030 where present, so a later edit to those tests cannot hide drift.
5. Given the usage gate says postpone, then the run stops between specs, never mid-check.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite drift
```

## Notes / decisions (append-only)

- This repo's own history motivates it. Several commits in `docs/hardening-2026-08.md` fixed docs "made stale" by later work. A done spec's `check_cmd` is the cheapest executable record of what was promised.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-15 proposal: ADDED from the three-articles review.
