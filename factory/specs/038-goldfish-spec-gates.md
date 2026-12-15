---
id: 038
title: Test every non-trivial spec against goldfish readers before it reaches specd
status: queued
profile: standard
created: 2026-12-15
claimed_by:
branch:
pr:
---

# Spec 038 — Test every non-trivial spec against goldfish readers before it reaches specd

> Draft from `docs/articles-2026-12-review.md` §1.4. Acceptance is a sketch, pending grilling.

## Brief (the delegation contract)

- **objective**: add two zero-context reader passes to the spec review gate, both run before the existing critic pass.
  - **Comprehension**: a fresh reader paraphrases the spec's intent. That paraphrase is compared with `user_intent_verbatim`.
  - **Implementation readiness**: a fresh reader lists every decision it would have to make to build the spec, and the list must be empty or answered.
  - When Google's EGM plugin is installed, its reviewer personas are used. A native fallback is always available.
- **user_intent_verbatim**: "More elements to review: … Contrast and suggest elements to adopt or discard for now" (2026-12-15). The user marked the Rensin essay "Important!".
- **input_paths**: `skills/spec/SKILL.md`, `agents/reviewer.md`, `templates/goldfish/comprehension.md`, `templates/goldfish/readiness.md`, `scripts/doctor.sh`, `evals/cases/goldfish/`, `evals/fixtures/goldfish/`
- **boundaries_non_goals**:
  - Does NOT adopt EGM's full design-doc template. The spec stays one file.
  - Does NOT run for `trivial` specs (adaptive depth).
  - Does NOT vendor EGM's prompts. It invokes the installed plugin, the same composition pattern as `grill deep`.
  - Does NOT loop until there are no findings. It keeps the repo's revision cap of 2.
- **output_spec**:
  - The spec stage step 4 becomes: comprehension → readiness → critic.
  - Each pass gets only the spec file and the files it references, never the grilling conversation. It also carries the anti-sycophancy line: "every gap you find makes you more useful".
  - If the comprehension paraphrase diverges from `user_intent_verbatim` on scope, it is a finding for the human.
  - Every open decision from the readiness pass must be answered in the spec or recorded as a stated assumption before `specd`.
  - `doctor.sh` reports `goldfish: egm|native`.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. Given a fixture spec whose objective silently depends on an undefined term, when the comprehension pass runs, then the term is reported (must_find).
2. Given a fixture spec that leaves a storage choice open, when the readiness pass runs, then that decision is listed. The spec cannot advance until it is answered or assumed.
3. The goldfish payload SHALL NOT contain grilling transcript text (must_not_find on a planted marker).
4. Given EGM installed, then its comprehension and implementation-readiness personas are used. Given it absent, then the native prompts run, and the result says which.
5. Given `effort_budget: trivial`, then no goldfish pass runs.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite goldfish
```

## Notes / decisions (append-only)

- Why this matters more here than in EGM's interactive use: the unattended build stage *is* a goldfish that cannot ask questions. Every decision the spec leaves open is made by the builder, alone.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-15 proposal: ADDED from the three-articles review.
