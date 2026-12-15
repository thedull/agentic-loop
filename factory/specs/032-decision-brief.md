---
id: 032
title: Give every PR a review packet built for attention: diagram, decision brief, comprehension check
status: queued
profile: standard
created: 2026-12-12
claimed_by:
branch:
pr:
---

# Spec 032 — Give every PR a review packet built for attention: diagram, decision brief, comprehension check

> Draft from `docs/talk-audit.md` §3.1. Acceptance is a sketch, to be settled through `/agentic-loop:spec` grilling before this reaches `specd`.

## Brief (the delegation contract)

- **objective**: extend the review stage's PR body with three things: a Mermaid diagram of the change, a one-screen decision brief (what changed, the decisions it embeds, the risks and the open questions) and a five-question comprehension check with an answer key kept out of the PR. Optionally publish the brief as an interactive HTML page.
- **user_intent_verbatim**: "Ok, now that you have access to my Software Factories talk slides, also contrast with it and conduct the same analysis" (2026-12-12). Talk, slides 63–64: "Spend tokens to save attention", and "Understanding is the new bottleneck".
- **input_paths**: `skills/review/SKILL.md`, `templates/review-packet.md`, `scripts/lib/obs.sh`, `evals/cases/review-packet/`, `evals/rubrics/review-packet.md`
- **boundaries_non_goals**:
  - Does NOT gate the merge on the quiz. Merging stays human, and the quiz is a tool, not a lock.
  - Does NOT produce videos (rung 4 of the ladder).
  - Does NOT add a metered call. The packet is written by the subscription review agent.
- **output_spec**:
  - A PR body section `## Decision brief` (at most 200 words) plus `## Change map` (Mermaid).
  - The comprehension questions go in the PR, and the answers go in `.agentic/artifacts/<id>/quiz-answers.md`.
  - The comprehension proxies from spec 011 gain `brief_words` and `diagram_nodes`.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. Every PR opened by review SHALL contain both sections. A missing section makes the review stage report `caveats`, never a silent skip.
2. The Mermaid block SHALL parse (checked with a local parser where available, and reported as unverified otherwise).
3. Quiz answers SHALL NOT appear in the PR body (must_not_find on a planted answer marker).
4. A judge rubric grades the brief for faithfulness to the diff. Planted misstatements are caught by must_find, not by the judge.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite review-packet
```

## Notes / decisions (append-only)

- Pairs with 031. Once the review queue is capped, the time per PR is what's left to cut.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the talk audit.
- 2026-12-15 articles-review: MODIFIED — (1) the packet leads with the deterministic check ledger (ran / passed / failed / what was tried) and puts LLM verdicts last, labeled as opinions, to counter automation bias; (2) ADDED blast-radius evidence: static fan-in of touched functions, plus recent traffic/error share from OpenObserve when observability stack is on. Evidence for the human, never a merge verdict. To confirm in grilling.
