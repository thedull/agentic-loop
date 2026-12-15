---
id: 034
title: Close the outer loop: an outcome per spec, post-merge signals, and production intake
status: queued
profile: standard
created: 2026-12-12
depends_on: 028
claimed_by:
branch:
pr:
---

# Spec 034 — Close the outer loop: an outcome per spec, post-merge signals, and production intake

> Draft from `docs/talk-audit.md` §3.1. Acceptance is a sketch, to be settled through `/agentic-loop:spec` grilling before this reaches `specd`.

## Brief (the delegation contract)

- **objective**: stop treating `done` as the end of measurement. Each spec declares the outcome it should move. After merge, reconcile reverts, incidents and the outcome signal onto the spec. Production alerts (OpenObserve) and user feedback (OpenProject) enter the queue as `queued` specs.
- **user_intent_verbatim**: "Ok, now that you have access to my Software Factories talk slides, also contrast with it and conduct the same analysis" (2026-12-12). Talk, slides 10, 46 and 50: "Production feeds the queue; a human owns that outer loop", "Measure outcomes, not output", and "Incidents and feedback flow back into the queue as work".
- **input_paths**: `templates/factory-spec.md`, `skills/spec/SKILL.md`, `scripts/lib/tracker.sh`, `scripts/lib/outcomes.sh`, `scripts/lib/intake_openobserve.sh`, `scripts/lib/obs_metrics.jq`, `scripts/observe_metrics.sh`, `templates/observability/dashboards/`, `evals/cases/outer-loop/`
- **boundaries_non_goals**:
  - Does NOT let an alert skip the spec gate. Intake writes `queued`, and the human decides priority (talk slide 50: "Agents draft the fix; you decide the priority").
  - Does NOT add a new status after `done`. Post-merge facts are fields (`reverted_at`, `incidents`, `outcome_observed`), and the edge table stays as it is.
  - Does NOT require an outcome for `trivial` specs.
- **output_spec**:
  - The spec gains `outcome:`, giving the metric, the direction and how to observe it (a query or a manual check), written in the spec stage.
  - `outcomes.sh reconcile` runs from the scout. It stamps `reverted_at` when a later commit reverts the merge. It links incidents whose alert payload names the spec's paths. It records `outcome_observed` when the declared query returns.
  - `intake_openobserve.sh poll` drafts `queued` specs from firing alerts and de-duplicates by alert id.
  - `observe_metrics.sh` reports the revert rate and outcome hit rate per profile and per worker configuration. These are the dark-lane safety signals that `docs/osmani-audit.md` §2.7 says do not exist yet.
- **effort_budget**: large

## Acceptance (behavioral, testable — no implementation details)

1. Given a merged spec whose merge commit is later reverted on the default branch, when reconcile runs, then `reverted_at` is stamped. It is fail-closed: an unverifiable revert changes nothing.
2. Given the same alert delivered twice, then intake creates exactly one queued spec, with the alert payload quoted as data in `user_intent_verbatim`.
3. Alert text SHALL be treated as data (triage.sh scan reports embedded instructions and never executes them).
4. Given a `medium` spec without `outcome:`, then the spec stage asks for one. A stated "none, because …" is accepted. Silence is not.
5. `observe_metrics.sh outcomes` SHALL report the revert rate with its denominator, and never a rate over zero specs.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite outer-loop
```

## Notes / decisions (append-only)

- Depends on 028 for the intake plumbing. The talk demo shows the platform is OpenObserve + OpenProject, and the adapters should target those first.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the talk audit.
- 2026-12-15 articles-review: ADDED — intake captures the regression evidence with the alert (stack, request, trace ids) instead of reconstructing it later, and scrubs PII/credentials before anything enters a spec, prompt, or the event log (Hud pattern, without Hud). To confirm in grilling.
