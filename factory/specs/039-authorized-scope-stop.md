---
id: 039
title: Stop the line when a build changes files outside the spec's authorized scope
status: queued
profile: standard
created: 2026-12-15
claimed_by:
branch:
pr:
---

# Spec 039 — Stop the line when a build changes files outside the spec's authorized scope

> Draft from `docs/articles-2026-12-review.md` §3.3. Acceptance is a sketch, pending grilling.

## Brief (the delegation contract)

- **objective**: make `input_paths` (plus the declared test paths) the authorized write scope of a spec. Make `tracker.sh advance … built` refuse a branch whose diff against its merge base touches anything outside it, unless a human-approved scope extension is recorded.
- **user_intent_verbatim**: "More elements to review: … Contrast and suggest elements to adopt or discard for now" (2026-12-15). Dim-factory trigger: "an attempt to modify something the agent isn't authorized to touch".
- **input_paths**: `scripts/lib/tracker.sh`, `scripts/lib/scope.sh`, `skills/build/SKILL.md`, `skills/review/SKILL.md`, `templates/factory-spec.md`, `evals/cases/scope-stop/`, `evals/fixtures/scope/`
- **boundaries_non_goals**:
  - Does NOT police reads. Only the diff is checked.
  - Does NOT block lockfiles or generated files listed in a project allowlist (`.agentic/config.json` `.scope.always_allowed`).
  - Does NOT let an unattended stage extend scope. An extension is a Revision-log line naming a human, the same pattern as `irreversible-override`.
- **output_spec**:
  - `scope.sh check <spec> <branch>` prints each out-of-scope path and exits non-zero if there are any.
  - A directory entry in `input_paths` authorizes everything under it.
  - `advance built` and `advance pr-open` call it, and the build stage records `blocked` with the paths listed (stopping the line, not fixing it).
  - Optionally (to be settled in grilling), the build stage runs it after each commit, so the line stops when the stray edit happens rather than at the end.
- **effort_budget**: small

## Acceptance (behavioral, testable — no implementation details)

1. Given `input_paths: scripts/lib/forge.sh` and a branch that also edits `scripts/lib/tracker.sh`, when `advance built` runs, then it refuses and names `tracker.sh`.
2. Given a directory entry `evals/cases/forge/`, then a new file under it is in scope.
3. Given an out-of-scope path plus a Revision-log `scope-extension: <name> — <path> — <why>` line, then the advance proceeds.
4. A scope extension written by a stage with no human name SHALL NOT count (the same rule as the irreversibility override).
5. Given a renamed file, then both the old and the new path must be in scope.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite scope-stop
```

## Notes / decisions (append-only)

- `input_paths` is declared in every spec but enforced nowhere except `spec_check`'s self-consistency check (verified 2026-12-15). Today a builder can edit any file and still reach `built`.
- `agents/planner.md` reads `input_paths` as "files the worker must read". The factory template reads it as "the seams this change touches". Grilling must pick one meaning, or split the field into `input_paths` (read) and `write_scope`.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-15 proposal: ADDED from the three-articles review.
