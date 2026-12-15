---
id: 025
title: Score sampled production stage runs with OFS scorers through the cross-family judge
status: queued
profile: standard
created: 2026-12-12
depends_on: 022 024
claimed_by:
branch:
pr:
---

# Spec 025 — Score sampled production stage runs with OFS scorers through the cross-family judge

> Draft from `docs/ofs-alignment.md` §3.2. Acceptance is a sketch, pending grilling.

## Brief (the delegation contract)

- **objective**: run `scorers/<slug>/scorer.md` rubrics over sampled completed stages with `evals/judge.sh`, and log each verdict as an observability `score` event joined to that stage's cost and outcome.
- **user_intent_verbatim**: "Propose a new set of specs to take my SF to the next level and align with OFS" (2026-12-12).
- **input_paths**: `templates/ofs/scorers/`, `evals/judge.sh`, `scripts/lib/obs.sh`, `scripts/lib/obs_metrics.jq`, `scripts/observe_metrics.sh`, `templates/observability/dashboards/`, `templates/workflows/factory.js`, `evals/cases/scorers/`
- **boundaries_non_goals**:
  - Does NOT block or revert work on a failing score. Scores measure. Gates stay mechanical.
  - Does NOT score anything that a deterministic signal already decides (check_cmd, Red Gate). Deterministic signals first, judge last.
  - Does NOT spend metered dollars unattended. The default judge tier is free or subscription. A metered judge needs `--authorize-cost`, the same as any shim.
- **output_spec**:
  - Three starter scorers: `implement-quality` (stage implement), `review-precision` (stage review, using findings that were confirmed against findings that were overturned) and `spec-clarity` (stage spec, measured by downstream re-opens).
  - Each scorer is sampled by `samplingRate` and run after `pr-open`, with the payload kept blind (spec, diff and findings only).
  - Events carry `scorer`, `label`, `score` and `passing`.
  - `observe_metrics.sh scores` reports the pass rate per scorer and per worker configuration.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. A scorer file SHALL validate against OFS (at least 2 labels, one passing and one failing, a non-empty rubric).
2. Given `samplingRate: 0`, then no judge call happens. Given `100`, then every eligible stage is scored exactly once, even on a re-run (idempotent per stage instance).
3. Given a judge output whose label is not declared, then the event records `status: error` and never invents a score.
4. The judge payload SHALL NOT contain the builder's reasoning (a must_not_find on a planted marker).
5. Scores SHALL appear in the existing dashboards next to cost per stage.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite scorers
```

## Notes / decisions (append-only)

- OFS scores are 0–1 classifications, and our rubrics are anchored 1–4. Map them through declared labels (4→1.0, 3→0.67, …) rather than changing the rubrics.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the OFS alignment analysis.
- 2026-12-15 articles-review: ADDED requirement — a production score is recorded only when two independent judge runs agree on the label; otherwise `inconclusive` (sponsored dim-factory piece cites AI-judge verdict flips of 7–17% on identical reruns). To confirm in grilling.
