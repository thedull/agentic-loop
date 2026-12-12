---
id: 022
title: Declare each project's factory in an OFS factory.yaml
status: queued
profile: standard
created: 2026-12-12
depends_on: 021
claimed_by:
branch:
pr:
---

# Spec 022 — Declare each project's factory in an OFS factory.yaml

> Draft from `docs/ofs-alignment.md` §3.2. Acceptance is a sketch, pending grilling.

## Brief (the delegation contract)

- **objective**: make a committed, OFS-conformant `factory.yaml` the single declaration of what a project's factory is, with our semantics under `x-agentic-loop`.
- **user_intent_verbatim**: "Propose a new set of specs to take my SF to the next level and align with OFS" (2026-12-12).
- **input_paths**: `templates/factory.yaml`, `skills/init/SKILL.md`, `skills/config/SKILL.md`, `skills/update/SKILL.md`, `scripts/lib/ofs.sh`, `scripts/lib/forge.sh`, `scripts/lib/usage_gate.sh`, `scripts/lib/common.sh`, `scripts/lib/scaffold.sh`, `scripts/doctor.sh`, `templates/.env.example`, `evals/cases/manifest/`, `.agentic/config.json`
- **boundaries_non_goals**:
  - Does NOT move secret values out of `.env`. Only secret names are declared.
  - Does NOT add a blueprint (spec 024) or worker files (spec 023).
  - Does NOT support more than one repository. It declares the one repository in the conformant shape.
  - Does NOT remove `.agentic/config.json` in this spec. Runtime state such as bench paths and observability cursors stays there.
- **output_spec**:
  - `factory.yaml` declares `schemaVersion`, `name`, `codeForges` and `repositories` (from `forge.sh`), `secrets` (names), `workerDefaults` and `scorerDefaults`.
  - It adds `x-agentic-loop` with `tiers`, `usageGate.threshold`, `costThresholdUsd`, `profiles` and `features` (the current flags).
  - `init` writes it, `config` edits it, readers prefer it over `.agentic/config.json`, and `doctor.sh` reconciles the two.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. `init` SHALL emit a `factory.yaml` that passes `ofs.sh validate`.
2. `config <feature> on|off` SHALL write the flag under `x-agentic-loop.features`, and every reader SHALL resolve it as environment, then `factory.yaml`, then legacy `config.json`, then the default.
   - Given a project with only a legacy `config.json`, when any reader runs, then the behavior is unchanged (compatibility). `doctor.sh` suggests migrating.
3. `forge.sh kind` SHALL honor `codeForges` when it holds exactly one entry, below `FORGE` in precedence.
4. `doctor.sh` SHALL flag drift: a secret named in `factory.yaml` that is missing from `.env`, a key in `.env.example` that is undeclared, or a forge mismatch with the remote.
5. `factory.yaml` SHALL be project-owned in the scaffold manifest. `update` never rewrites it outside plugin-owned `#` regions, if any are introduced.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite manifest
```

## Notes / decisions (append-only)

- `workerDefaults` must declare exactly one of `model`/`harness` (OFS §4). Proposed: `harness: {type: claude-code, model: sonnet}`, matching the factory's stage default.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-12 proposal: ADDED from the OFS alignment analysis.
