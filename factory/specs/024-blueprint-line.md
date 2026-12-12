---
id: 024
title: Declare the production line as an OFS blueprint whose edges the tracker enforces
status: queued
profile: standard
created: 2026-12-12
depends_on: 022 023
claimed_by:
branch:
pr:
---

# Spec 024 — Declare the production line as an OFS blueprint whose edges the tracker enforces

> Draft from `docs/ofs-alignment.md` §3.2. Acceptance is a sketch, pending grilling.

## Brief (the delegation contract)

- **objective**: move the line's shape (stages, edges, gates) out of `factory.js` into `factory.yaml` → `blueprint`. Make the factory workflow execute that blueprint, and make the tracker refuse any edge the blueprint does not declare.
- **user_intent_verbatim**: "Propose a new set of specs to take my SF to the next level and align with OFS" (2026-12-12).
- **input_paths**: `templates/factory.yaml`, `templates/ofs/stages/`, `templates/workflows/factory.js`, `scripts/lib/tracker.sh`, `scripts/lib/workflow.sh`, `scripts/lib/ofs.sh`, `skills/line/SKILL.md`, `scripts/observe_render.sh`, `docs/factory.md`, `evals/cases/blueprint/`
- **boundaries_non_goals**:
  - Does NOT let natural-language `when` override a machine check. Prose chooses only among edges that are already legal.
  - Does NOT change tracker statuses or the off-ramps.
  - Does NOT implement nested scopes beyond what the current line needs (review's inner revision loop is the candidate).
  - Does NOT make merging automatic. Merge remains a human gate.
- **output_spec**:
  - The default blueprint is `spec → build → review → handoff → end`.
  - Each stage carries `x-agentic-loop.status` (the tracker status it owns), and each edge carries `x-agentic-loop.check`: `check_cmd`, `red_gate`, `spec_check`, `irreversible` or `usage_gate`.
  - Human gates are OFS `gates`: the spec interview sign-off, `irreversible-override` and merge.
  - Plugin-owned stages sit inside `# @agentic-loop:begin region=… owner=plugin` spans, and `/agentic-loop:line` adds project stages around them.
  - `observe_render.sh` draws the blueprint with live counts per stage.
- **effort_budget**: large

## Acceptance (behavioral, testable — no implementation details)

1. `ofs.sh validate` SHALL refuse a blueprint whose edges are not a subset of the tracker's edge table (that is, `x-agentic-loop.status` pairs).
2. Given a project stage inserted between build and review (for example `lint-strict`), when the factory runs, then specs pass through it, and the tracker accepts the transition only because the blueprint declares it.
3. Given a stage whose edge declares `x-agentic-loop.check: check_cmd`, when the check fails, then the edge is not taken, whatever the worker's judgment.
4. Given a hand-edit inside a plugin region of `factory.yaml`, when `update` runs, then it refuses and names the region. This is the same behavior as `factory.js` today.
5. A project with no `blueprint` SHALL behave exactly as today (compatibility).

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite blueprint
```

## Notes / decisions (append-only)

- This is the spec that most needs grilling. Open question: does `factory.js` become a generic blueprint interpreter (preferred, since the line becomes pure data), or is it generated from the blueprint (simpler, but two artifacts to keep in sync)?

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the OFS alignment analysis.
