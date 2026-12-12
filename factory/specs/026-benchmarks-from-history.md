---
id: 026
title: Mine OFS benchmark tasks from done specs and grade trials with held-out tests
status: queued
profile: standard
created: 2026-12-12
depends_on: 021 023
claimed_by:
branch:
pr:
---

# Spec 026 — Mine OFS benchmark tasks from done specs and grade trials with held-out tests

> Draft from `docs/ofs-alignment.md` §3.2 (recommended to run early). Acceptance is a sketch, pending grilling.

## Brief (the delegation contract)

- **objective**: turn each `done` spec into an OFS benchmark task pinned to its pre-build commit. Replay it under each suite configuration, and grade correctness by running the merged PR's own tests (held out from the builder), not by a judge.
- **user_intent_verbatim**: "Propose a new set of specs to take my SF to the next level and align with OFS" (2026-12-12).
- **input_paths**: `scripts/lib/benchmark.sh`, `skills/bench/SKILL.md`, `templates/ofs/benchmarks/`, `scripts/lib/tracker.sh`, `scripts/lib/obs.sh`, `evals/cases/benchmarks/`
- **boundaries_non_goals**:
  - Does NOT run unattended by default. A benchmark is an explicit, cost-previewed, usage-gated command.
  - Does NOT open PRs or touch the real queue. Trials run in throwaway worktrees with forge kind `none`.
  - Does NOT judge correctness with an LLM. A judge may add a quality score (spec 025), never pass/fail.
- **output_spec**:
  - `benchmark.sh mine <spec>` writes `benchmarks/<suite>/tasks/<id>-<slug>.yaml` with these fields:
    - `title` and `prompt` (the brief), `successCriteria` (the SHALLs) and `startingRepoRefs` (the merge-base SHA);
    - `x-agentic-loop.heldOutTests` (the test paths the merged diff added) and `x-agentic-loop.check_cmd`.
  - `benchmark.sh run <suite>` crosses `configurations × tasks × N trials`. It reports the pass rate on the held-out tests, metered $, subscription tokens and wall time per configuration, and logs observability events with `phase: benchmark`.
- **effort_budget**: large

## Acceptance (behavioral, testable — no implementation details)

1. A mined task SHALL validate against OFS and pin a 40-hex SHA that is an ancestor of the spec's merge.
2. Given a trial, the builder SHALL NOT see the held-out test files. They are absent from the worktree until grading.
   - A must_not_find on a held-out test filename in the trial transcript.
3. Given a trial whose implementation passes its own tests but fails the held-out tests, then it is recorded as `fail`.
4. Given a suite whose estimated metered cost is above `FACTORY_COST_THRESHOLD_USD`, when `run` starts, then it refuses without `--authorize-cost`. A usage-gate postpone stops the run between trials, never mid-trial.
5. `benchmark.sh report` SHALL show variance across trials and mark configurations whose difference is within noise as `inconclusive`. This mirrors `judge.sh --compare`.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite benchmarks
```

## Notes / decisions (append-only)

- This is our answer to OFS gap G4: an executable correctness criterion. The repo's 20 specs of history (and every future `done` spec) make the initial suite at no authoring cost.
- First experiments worth running: haiku-first against sonnet for build, and native Fable against Sol for review (the open question from `docs/hardening-2026-08.md` §6, made re-runnable).

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the OFS alignment analysis.
