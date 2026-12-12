---
id: 027
title: Gate changes to the factory itself on a benchmark comparison
status: queued
profile: standard
created: 2026-12-12
depends_on: 025 026
claimed_by:
branch:
pr:
---

# Spec 027 — Gate changes to the factory itself on a benchmark comparison

> Draft from `docs/ofs-alignment.md` §3.2. Acceptance is a sketch, pending grilling.

## Brief (the delegation contract)

- **objective**: close the audit→insights loop from `docs/roadmap.md`. An `insights` pass mines scorer failures and observability hotspots into proposed factory changes, filed as specs. A PR that changes the factory tree (workers, blueprint, stages, policy) must carry a before/after benchmark comparison in its body.
- **user_intent_verbatim**: "Propose a new set of specs to take my SF to the next level and align with OFS" (2026-12-12).
- **input_paths**: `skills/insights/SKILL.md`, `scripts/lib/benchmark.sh`, `skills/review/SKILL.md`, `scripts/observe_metrics.sh`, `evals/mine.sh`, `evals/cases/improvement/`
- **boundaries_non_goals**:
  - Does NOT apply factory changes automatically. Insights *propose* specs at `queued`, and a human grills them.
  - Does NOT require a benchmark for changes outside the factory tree.
- **output_spec**:
  - `/agentic-loop:insights` ranks failure clusters: scorer labels below passing, re-opens, `blocked` reasons, and cost outliers per stage.
  - It drafts at most N queued specs, citing event ids as evidence.
  - The review stage detects a diff that touches the factory tree and requires a `benchmark.sh compare base..head` table in the PR body, or an explicit `benchmark-waived: <reason>` line.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. Given a factory-tree diff and no comparison or waiver in the PR body, when review reaches pr-open, then it records `needs_escalation: benchmark` instead.
2. Every drafted insight spec SHALL cite at least one observability event id, and `spec_check` SHALL refuse one that cites none.
3. Given no failures in the window, then insights drafts nothing and says so.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite improvement
```

## Notes / decisions (append-only)

- This brings the repo's rule "the harness needs the same rigor as the product" (`docs/factory.md`) to the factory definition itself.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the OFS alignment analysis.
