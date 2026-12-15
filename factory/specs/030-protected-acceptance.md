---
id: 030
title: Make acceptance tests human-approved and write-protected from build and review
status: queued
profile: standard
created: 2026-12-12
claimed_by:
branch:
pr:
---

# Spec 030 — Make acceptance tests human-approved and write-protected from build and review

> Draft from `docs/talk-audit.md` §3.1. Acceptance is a sketch, to be settled through `/agentic-loop:spec` grilling before this reaches `specd`.

## Brief (the delegation contract)

- **objective**: during the spec stage, while the human is present, write the acceptance tests that `check_cmd` runs, have the human approve them, and record their paths and checksum in the spec. Then make every unattended stage unable to change them.
- **user_intent_verbatim**: "Ok, now that you have access to my Software Factories talk slides, also contrast with it and conduct the same analysis" (2026-12-12). Talk, slide 30: "Spec changes need human approval: the agent gets freedom over how, none over what."
- **input_paths**: `skills/spec/SKILL.md`, `skills/build/SKILL.md`, `skills/review/SKILL.md`, `scripts/lib/tracker.sh`, `scripts/lib/acceptance.sh`, `templates/factory-spec.md`, `evals/cases/acceptance-lock/`
- **boundaries_non_goals**:
  - Does NOT require a Farley-style four-layer DSL. Any test runnable by `check_cmd` counts. A DSL is project policy.
  - Does NOT stop the builder adding its own unit tests. Only the declared acceptance paths are locked.
  - Does NOT change the Red Gate. The locked tests must still fail first (exit 1) before implementation.
- **output_spec**:
  - The spec frontmatter gains `acceptance_tests:` (paths) and `acceptance_sha:` (a digest of their contents), written in the spec stage after explicit human approval.
  - `acceptance.sh verify <spec> <branch>` compares the branch against `acceptance_sha`.
  - A `layer: spec` or `layer: test` finding that touches a locked path becomes `blocked` with the question recorded. It is never fixed unattended.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. A spec SHALL NOT advance to `specd` without `acceptance_tests` and `acceptance_sha` unless `effort_budget: trivial` (a stated exemption, visible in `tracker.sh report`).
2. Given a build branch that modifies, renames or deletes a locked path, when the build advances to `built`, then `tracker.sh advance` refuses and names the file.
3. Given a review finding with `layer: test` on a locked path, then review marks the spec `blocked` with the finding quoted and edits nothing on that path.
4. Given the locked tests, when the Red Gate runs on the untouched codebase, then it still requires exit 1, as today.
5. Lifting a lock SHALL require a Revision-log line naming a human (`acceptance-change: <name> — <why>`), parallel to `irreversible-override`. Silence is never consent.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite acceptance-lock
```

## Notes / decisions (append-only)

- This closes talk failure 3 ("tests it can delete") in the talk's own demo factory (`docs/talk-audit.md` §1.4 point 5). It also yields the held-out tests that spec 026's benchmarks need for free.
- Open question for grilling: how much does this cost the morning? A medium idea gains a test-writing step while the human is present. The spec stage can draft the tests, but the human's approval is the point.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the talk audit.
- 2026-12-15 articles-review: MODIFIED proposed procedure — run the acceptance tests as a SEPARATE interview after grilling, with the agent in a skeptical-grader persona ("how will we know this is done and correct?"), per Rensin's "Trust but verify" step. To confirm in grilling.
