---
id: 021
title: Validate a factory tree against the Open Factory Spec
status: queued
profile: standard
created: 2026-12-12
claimed_by:
branch:
pr:
---

# Spec 021 — Validate a factory tree against the Open Factory Spec

> Draft from `docs/ofs-alignment.md` §3.2. Acceptance is a sketch, to be settled
> through `/agentic-loop:spec` grilling before this reaches `specd`.

## Brief (the delegation contract)

- **objective**: ship `scripts/lib/ofs.sh validate <root>`, which refuses an OFS tree that breaks the v0.1 JSON Schemas or the cross-file invariants in SPEC.md §5.
- **user_intent_verbatim**: "Propose a new set of specs to take my SF to the next level and align with OFS" (2026-12-12).
- **input_paths**: `scripts/lib/ofs.sh`, `templates/ofs/schemas/`, `scripts/doctor.sh`, `scripts/lib/scaffold.sh`, `evals/cases/ofs-conformance/`, `evals/fixtures/ofs/`, `factory.yaml`, `worker.md`, `automation.md`, `scorer.md`
- **boundaries_non_goals**:
  - Does NOT generate or migrate any configuration. That is spec 022.
  - Does NOT interpret natural-language transitions or execute anything.
  - Does NOT track OFS upstream automatically. The schemas are vendored at a pinned commit (MIT, `LICENSE` kept alongside), and bumping them is a deliberate change.
  - Does NOT reject `x-` keys. It validates the contents of `x-agentic-loop` only once later specs define them.
- **output_spec**: a validator that prints one line per violation (`path: rule: message`), exits 0 on a conformant tree and 2 on any violation. It is wired into `doctor.sh` when a `factory.yaml` exists.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. The validator SHALL apply each vendored schema to its resource kind (`factory.yaml`, `worker.md` frontmatter, `automation.md`, `runners/*.yaml`, `webhooks/*.yaml`, `scorer.md`, suites, tasks).
   - Given a `worker.md` with an unknown unprefixed key, when validated, then it exits 2 naming the file and the key.
   - Given the same key prefixed `x-`, then it passes.
2. The validator SHALL enforce the SPEC.md §5 invariants that schemas cannot express: exactly one `workerRole: foreman`; `runner` references resolve; `requiredRepos` match `repositories`; no `spawnableBy` when a blueprint exists; globally unique stage names; `start.to` never `end`; `end` reachable in every scope; acyclic worker containment; scorer/suite targets exist; suite `tasks` ↔ task files form a bijection; SHAs are 40-hex.
   - One planted-violation fixture per invariant, each failing with a distinct message.
3. The validator SHALL reject duplicate YAML keys and frontmatter without a closing fence.
4. The validator SHALL NOT follow symlinks inside the tree.
5. `doctor.sh` SHALL report `ofs: ok|N violations|absent`. A missing validator dependency is a warning, never a pass.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite ofs-conformance
```

## Notes / decisions (append-only)

- Open question for grilling: which JSON Schema 2020-12 engine to use (`check-jsonschema` via pipx, or `ajv-cli` via npx), and how to parse YAML (`yq` vs. python). The repo is bash+jq today, so this adds the first non-trivial dependency. It should be optional and fail closed, like the Ollama tier.
- Pin: `warpdotdev/open-factory-spec@a2e08ab586c0c962b19a74cec89781c8bd6f88fa`.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the OFS alignment analysis.
