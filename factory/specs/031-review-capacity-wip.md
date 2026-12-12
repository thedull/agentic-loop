---
id: 031
title: Stop claiming new builds when open PRs exceed the human's review capacity
status: queued
profile: standard
created: 2026-12-12
claimed_by:
branch:
pr:
---

# Spec 031 — Stop claiming new builds when open PRs exceed the human's review capacity

> Draft from `docs/talk-audit.md` §3.1. Acceptance is a sketch, to be settled through `/agentic-loop:spec` grilling before this reaches `specd`.

## Brief (the delegation contract)

- **objective**: add a work-in-progress limit at the real constraint. `tracker.sh claim specd building` refuses while the number of specs at `pr-open` (awaiting the human) is at or above `review_capacity`.
- **user_intent_verbatim**: "Ok, now that you have access to my Software Factories talk slides, also contrast with it and conduct the same analysis" (2026-12-12). Talk, slide 21: "Past the human's capacity, more agents only grow the queue, or the pressure to stop reading."
- **input_paths**: `scripts/lib/tracker.sh`, `templates/workflows/factory.js`, `skills/config/SKILL.md`, `scripts/lib/obs.sh`, `.agentic/config.json`, `evals/cases/review-capacity/`
- **boundaries_non_goals**:
  - Does NOT limit review of already-built work. A `built` spec may still reach `pr-open`, which drains rather than grows the backlog.
  - Does NOT infer capacity from history in this spec. The value is declared, with a default of 3.
- **output_spec**:
  - `review_capacity` comes from the environment (`FACTORY_REVIEW_CAPACITY`), else `.agentic/config.json` `.factory.review_capacity`, else 3.
  - The scout reports `gate: review-capacity` and appends "factory waiting on review: N open PRs" to `.agentic/STATUS.md`.
  - An observability event records each refused claim.
- **effort_budget**: small

## Acceptance (behavioral, testable — no implementation details)

1. Given 3 specs at `pr-open` and capacity 3, when `claim specd building` runs, then it exits with a distinct code (not 1, "nothing claimable"), claims nothing, and prints the count.
2. Given 2 at `pr-open` and capacity 3, then the claim proceeds as today.
3. Given a `built` spec, when `claim built reviewing` runs at capacity, then it is NOT refused.
4. Given `review_capacity: 0` or a non-integer, then the value is refused as invalid, never treated as unlimited.
5. `tracker.sh report` SHALL show `review queue: N/capacity`.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite review-capacity
```

## Notes / decisions (append-only)

- Goldratt, slide 60: speeding up a non-constraint only grows a queue. Today the usage gate limits agent capacity, and nothing limits the human's.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the talk audit.
