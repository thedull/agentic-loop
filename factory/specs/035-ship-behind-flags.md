---
id: 035
title: Ship factory changes behind feature flags, with rollback recorded, as the dark lane's prerequisite
status: queued
profile: standard
created: 2026-12-12
depends_on: 034
claimed_by:
branch:
pr:
---

# Spec 035 — Ship factory changes behind feature flags, with rollback recorded, as the dark lane's prerequisite

> Draft from `docs/talk-audit.md` §3.1. Acceptance is a sketch, to be settled through `/agentic-loop:spec` grilling before this reaches `specd`.

## Brief (the delegation contract)

- **objective**: let a spec declare `flag: <key>`. Make build wrap the new behavior behind that flag, through a flag-provider seam (Flipt first, `none` default). Make review's test plan cover the flag on and off, and record the rollback path. Make "flagged plus reversible plus outcome observed" a precondition the dark-lane predicate can read.
- **user_intent_verbatim**: "Ok, now that you have access to my Software Factories talk slides, also contrast with it and conduct the same analysis" (2026-12-12). Talk, slide 48: "Progressive rollout and canaries make some work safe to run dark". Fridge-app ships trunk-based behind Flipt (slide 71).
- **input_paths**: `scripts/lib/flags.sh`, `templates/factory-spec.md`, `skills/build/SKILL.md`, `skills/review/SKILL.md`, `scripts/doctor.sh`, `evals/cases/flags/`, `evals/fixtures/flags/`
- **boundaries_non_goals**:
  - Does NOT build the dark lane (spec 015 stays reserved). This supplies one of its missing safety valves.
  - Does NOT flip flags in production. Rollout stays human or platform-owned.
  - Does NOT hard-depend on Flipt. Like `forge.sh`, the provider is declared, never probed.
- **output_spec**:
  - `flags.sh kind|check|exists <key>` is a seam with `flipt` and `none` adapters.
  - A spec with `flag:` whose diff does not reference the key is a `spec` finding.
  - The PR test plan gains "flag off: old behavior" and "flag on: new behavior" rows.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. Given `flag: new-board` and a diff with no reference to the key, then review reports a `spec`-layer finding.
2. Given provider `flipt` and a key absent from the flag source of truth, then `flags.sh exists` exits non-zero. It is fail-closed: an unreachable provider is `unknown`, never `exists`.
3. Given provider `none`, then `flag:` is refused at `specd` with a message naming the provider setting.
4. The PR body SHALL contain both flag-state rows whenever `flag:` is set.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite flags
```

## Notes / decisions (append-only)

- Depends on 034 because the dark-lane predicate needs both a revert signal and a rollback path. Neither alone is enough.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the talk audit.
