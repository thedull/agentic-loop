---
id: 033
title: Add a program-design step for medium and large specs, and run fitness functions as a gate
status: queued
profile: standard
created: 2026-12-12
depends_on: 030
claimed_by:
branch:
pr:
---

# Spec 033 — Add a program-design step for medium and large specs, and run fitness functions as a gate

> Draft from `docs/talk-audit.md` §3.1. Acceptance is a sketch, to be settled through `/agentic-loop:spec` grilling before this reaches `specd`.

## Brief (the delegation contract)

- **objective**: for `medium`/`large` specs, record a short program design in the spec stage (the types, signatures and contracts the change introduces, plus vertical slices for `large`). Run a project-declared `fitness_cmd` (architecture rules) as a gate in build and review.
- **user_intent_verbatim**: "Ok, now that you have access to my Software Factories talk slides, also contrast with it and conduct the same analysis" (2026-12-12). Talk, slides 25 and 43: "Program design is the most under-rated one", and "Fitness functions in CI: guard the architecture automatically".
- **input_paths**: `templates/factory-spec.md`, `skills/spec/SKILL.md`, `skills/build/SKILL.md`, `skills/review/SKILL.md`, `agents/reviewer.md`, `scripts/lib/spec_check.sh`, `scripts/doctor.sh`, `.agentic/config.json`, `evals/cases/design-gate/`
- **boundaries_non_goals**:
  - Does NOT apply to `trivial`/`small` specs (adaptive depth stays).
  - Does NOT ship fitness rules. Projects declare `fitness_cmd` (dependency-cruiser, ArchUnit, import-linter …), and the plugin only runs it.
  - Does NOT make ADRs mandatory. They stay under the three-part test.
- **output_spec**:
  - The spec gains a `## Program design` section. `spec_check` blocks a medium or large spec without it.
  - `fitness_cmd` from `.agentic/config.json` runs after `check_cmd` in build, and again in review. A failure is an `impl` finding.
  - The reviewer gains a **second-risk** dimension: "does this make the next change harder?" (talk slide 61). Its findings are typed `impl` with `severity`.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. Given a `medium` spec without `## Program design`, when it advances to `specd`, then `spec_check` blocks it and names the section.
2. Given a diff that introduces a public signature not declared in the program design, then the spec-fidelity review reports it as a `spec` finding.
3. Given a `fitness_cmd` that fails on the branch, then build does not advance to `built`.
4. Given no `fitness_cmd`, then nothing changes, and `doctor.sh` notes "no fitness functions declared".

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite design-gate
```

## Notes / decisions (append-only)

- Depends on 030 because the program design and the locked acceptance tests are written in the same human-present step.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the talk audit.
- 2026-12-15 articles-review: MODIFIED — for medium/large the AGENT drafts the first program design and the human argues (Rensin: it tests the agent's understanding); the design records rejected alternatives and a per-file rationale; large specs run checks between vertical slices so the line stops at the slice that broke it (dim-factory "stop at the moment of the error"). To confirm in grilling.
