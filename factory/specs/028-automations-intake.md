---
id: 028
title: Declare factory triggers as OFS automations and compile them to loops and intake
status: queued
profile: standard
created: 2026-12-12
depends_on: 022
claimed_by:
branch:
pr:
---

# Spec 028 — Declare factory triggers as OFS automations and compile them to loops and intake

> Draft from `docs/ofs-alignment.md` §3.2. Acceptance is a sketch, pending grilling.

## Brief (the delegation contract)

- **objective**: let work enter the factory from declared `automations/<name>/automation.md` triggers. Schedule triggers compile to `/loop`, CronCreate or Routines. `github issue_labeled` triggers go through a GitHub Issues intake adapter that drafts a queued spec.
- **user_intent_verbatim**: "Propose a new set of specs to take my SF to the next level and align with OFS" (2026-12-12).
- **input_paths**: `templates/ofs/automations/`, `scripts/lib/automations.sh`, `scripts/lib/intake_github.sh`, `scripts/lib/tracker.sh`, `skills/spec/SKILL.md`, `docs/factory.md`, `evals/cases/automations/`
- **boundaries_non_goals**:
  - Does NOT let an external issue skip the spec gate. Intake creates a spec at `queued` with the issue's text as `user_intent_verbatim`, quoted as data, and a human or the spec stage takes it to `specd`.
  - Does NOT ship webhook ingress (deferred, `docs/ofs-alignment.md` §3.4).
  - Does NOT replace the file tracker backend. Intake writes specs, and the issue is linked rather than becoming the source of truth.
- **output_spec**:
  - `automations.sh list|compile` shows each trigger and the local mechanism it maps to.
  - A schedule trigger (UTC cron) compiles to the documented loop recipe.
  - `intake_github.sh poll` drafts queued specs from issues that match the trigger's filter (labels, repos), and links back to them through `forge.sh` without duplicating.
  - Stage-targeted automations (for example "re-run review on PR comment") are the `/autofix-pr` roadmap item.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. Given an issue labeled `factory-ready` and an automation filtering on that label, when intake polls twice, then exactly one queued spec exists, linked to the issue.
2. Issue text SHALL be treated as data. Given an issue body that contains instructions, the spec stage never executes them (triage.sh scan reports them).
3. Given a trigger whose provider/event the local runtime can't serve, then `compile` exits non-zero naming it. It never silently drops the trigger.
4. Automations SHALL validate against OFS (at least one trigger, `schedule` only on `provider: schedule`).

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite automations
```

## Notes / decisions (append-only)

- Provider and event names are runtime-defined in OFS (gap G8). Adopt Warp's documented names where they exist, so the same files work unchanged on Warp Factories.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the OFS alignment analysis.
- 2026-12-12 talk-audit: MODIFIED proposed intake target. The talk demo (slides 69–71) shows the owner's platform is GitLab + OpenProject + OpenObserve, so the first intake adapter should be OpenProject (work packages), with GitHub Issues second. Production alerts are handled by spec 034. To confirm in grilling.
