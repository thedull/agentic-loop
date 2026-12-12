---
id: 036
title: Turn the talk's six-discipline checklist into an audit command with mechanical evidence
status: queued
profile: standard
created: 2026-12-12
claimed_by:
branch:
pr:
---

# Spec 036 — Turn the talk's six-discipline checklist into an audit command with mechanical evidence

> Draft from `docs/talk-audit.md` §3.1. Acceptance is a sketch, to be settled through `/agentic-loop:spec` grilling before this reaches `specd`.

## Brief (the delegation contract)

- **objective**: ship `/agentic-loop:audit`, which reports, for each discipline (Product, Technology, Quality, Data & AI, Infrastructure, Maintenance & Support), its declared owner and the mechanical evidence that its gate exists. It lists the failure-ledger lines left open.
- **user_intent_verbatim**: "Ok, now that you have access to my Software Factories talk slides, also contrast with it and conduct the same analysis" (2026-12-12). Talk, slide 67: "Audit your factory: which disciplines have an owner today? Each missing owner leaves a failure open."
- **input_paths**: `skills/audit/SKILL.md`, `scripts/lib/audit.sh`, `scripts/doctor.sh`, `.agentic/config.json`, `evals/cases/audit/`
- **boundaries_non_goals**:
  - Does NOT accept a name as evidence. An owner without a detected mechanism prints `owned, unenforced`.
  - Does NOT fail `doctor.sh`. It reports, because a lone-wolf project legitimately owns all six.
- **output_spec**:
  - Owners are declared per discipline and per gate (`.agentic/config.json` `.owners`, moving to `factory.yaml` `x-agentic-loop.owners` once 022 lands).
  - Detectors per discipline:
    - Product: `outcome:` coverage (034).
    - Technology: `fitness_cmd`, ADRs.
    - Quality: locked acceptance (030), the Red Gate.
    - Data & AI: observability on, eval suites.
    - Infrastructure: the usage gate, the flag provider (035), the egress state (029).
    - Maintenance & Support: intake on, revert reconciliation (034).
  - Output is a table plus the open failure lines. With `--html`, it renders the slide 67 board.
- **effort_budget**: small

## Acceptance (behavioral, testable — no implementation details)

1. Given a fresh scaffold, then every discipline reports either `unowned` or `owned, unenforced`, and failures 1–5 are listed as open where their detector is absent.
2. Given a detector whose feature is not built yet, then it prints `not available (spec NNN)`, never `ok`.
3. Given an owner and its detector both present, then the discipline prints `enforced` and its failure line is closed.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite audit
```

## Notes / decisions (append-only)

- This makes the talk's closing checklist into "gates, not documentation". Its detectors grow as 030–035 land.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the talk audit.
