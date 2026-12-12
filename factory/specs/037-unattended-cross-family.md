---
id: 037
title: Add a free cross-family second opinion to every unattended review
status: queued
profile: standard
created: 2026-12-12
claimed_by:
branch:
pr:
---

# Spec 037 — Add a free cross-family second opinion to every unattended review

> Draft from `docs/talk-audit.md` §3.1. Acceptance is a sketch, to be settled through `/agentic-loop:spec` grilling before this reaches `specd`.

## Brief (the delegation contract)

- **objective**: after the same-family blind review, have the unattended review stage run a second blind pass on a different model family at $0 (local Ollama/MLX on the models node), with the identical spec-plus-diff payload. Disagreements become typed findings or `needs_escalation`.
- **user_intent_verbatim**: "Ok, now that you have access to my Software Factories talk slides, also contrast with it and conduct the same analysis" (2026-12-12). Talk, slide 53: "AI just doesn't fight with you". Slide 70 says review is "blind, cross-model", which is true today only for interactive runs.
- **input_paths**: `skills/review/SKILL.md`, `scripts/call_ollama.sh`, `templates/LOOP_POLICY.md`, `skills/config/SKILL.md`, `.agentic/config.json`, `evals/cases/cross-family-unattended/`
- **boundaries_non_goals**:
  - Does NOT call metered tiers unattended. Sol stays explicit (record, never spend).
  - Does NOT let the local model's verdict block a PR on its own. A disagreement is routed, not decided, by it.
  - Does NOT replace Sol for structural triggers. A small local model is a second opinion, not the best-of-best adversary.
- **output_spec**:
  - A `cross_family` feature flag (default off; `doctor.sh` suggests it when an Ollama model of the configured class responds).
  - The review stage runs `call_ollama.sh --mode adversary` with the blind payload, and both reviewers' findings are merged by the consolidator.
  - A finding raised only by the cross-family pass is labeled `source: cross-family` in the PR.
  - Observability records the agreement rate between the families, which is evidence for whether the pass earns its time.
- **effort_budget**: small

## Acceptance (behavioral, testable — no implementation details)

1. Given the flag on and a reachable local model, then the review makes exactly one cross-family call per revision round, with no builder reasoning in the payload (must_not_find on a planted marker).
2. Given the flag on and the model unreachable, then review proceeds and the PR states "cross-family pass unavailable". This is never silent.
3. Given a planted defect that only the mocked cross-family response reports, then it appears in the PR findings labeled `source: cross-family`.
4. Given the flag off, then no Ollama call is made.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite cross-family-unattended
```

## Notes / decisions (append-only)

- `docs/hardening-2026-08.md` §6 shows that cross-family review earns its place at Sol quality. Whether a local model earns its place is unknown, so the agreement-rate metric is the point, and spec 026 benchmarks can settle it.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the talk audit.
