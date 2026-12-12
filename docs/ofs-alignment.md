# Aligning with the Open Factory Spec

Warp's [Open Factory Spec](https://github.com/warpdotdev/open-factory-spec)
(OFS, `v0.1`, read at commit `a2e08ab`, 2026-12-10) is the first public attempt
at a **file format for software factories**. This document does three things:

1. **Part 1** analyzes OFS: what it specifies, how it works, and what it leaves out.
2. **Part 2** maps this factory onto it: what we share, where we fall short,
   and where we are ahead.
3. **Part 3** proposes a set of specs (`factory/specs/021`–`029`, all at
   `queued`). They make this factory expressible in OFS and use OFS's
   measurement model to improve it, without giving up the principles that make
   it trustworthy.

It follows the method of [`osmani-audit.md`](osmani-audit.md): grade ourselves
against an outside rubric, and adopt only what survives our own principles.

Companion: [`talk-audit.md`](talk-audit.md) grades the same factory against
the *Software Factories* talk, adds specs 030–037, and merges both sets into
one ordered backlog (§3.3 there supersedes §3.2's order here).

---

# Part 1 — The spec, analyzed

## 1.1 What it is

OFS describes a factory as a **directory of YAML and Markdown-with-frontmatter
files**. JSON Schema 2020-12 validates each file. A normative `SPEC.md` adds
what a schema cannot express: inheritance, cross-file invariants and blueprint
execution.

```text
factory.yaml                      # repos, forges, secret NAMES, MCP, network, defaults, blueprint
stages/<name>.md                  # stage prompts referenced by the blueprint
workers/<name>/worker.md          # agents; exactly one workerRole: foreman
workers/<name>/skills/**          # worker-scoped SKILL.md
skills/**                         # factory-wide SKILL.md (agentskills format)
automations/<name>/automation.md  # triggers (event | webhook | cron) + run prompt
runners/<name>.yaml               # sandbox: OS, image, shape, setupCommands
webhooks/<name>.yaml              # authenticated inbound sources
scorers/<slug>/scorer.md          # LLM-as-judge rubric + classification labels
benchmarks/<suite>/suite.yaml     # config matrix over workers' model/harness
benchmarks/<suite>/tasks/*.yaml   # prompt + successCriteria, repos pinned to SHAs
```

It is organized around three concerns:

| Concern | Resources | Core idea |
|---|---|---|
| **Execution** | `factory.yaml`, workers, runners, skills | A **foreman** coordinates and delegates to specialist workers. Settings cascade `workerDefaults → worker → automation`. |
| **Flow** | blueprint, stages, automations, webhooks | Optional graph of **stages**, natural-language **transitions** and human **gates**. Work enters through triggers. |
| **Improvement** | scorers, benchmarks | Production runs are **scored** by an LLM judge. Config changes are **benchmarked** on replayed real tasks. |

## 1.2 Mechanics worth understanding

- **Strict core, open extensions.** Every object sets
  `additionalProperties: false` and accepts any `^x-` key. Tools are expected
  to namespace their own configuration (`x-warp: {…}`). This is how a
  runtime like ours can conform without losing anything.
- **Identity.** Workers, automations, runners and webhooks are identified by
  their path. Scorers and suites use a display `name` plus a stable slug.
  Renaming means moving the file.
- **Inheritance.** Omitting a field inherits it. `null` inherits on
  nullable overrides and clears on clearable fields. Lists and maps
  (`secrets`, `mcpServers`) **replace** rather than merge. `requiredRepos`
  is the one additive field. `model` and `harness` are mutually exclusive.
  `workerDefaults` must declare exactly one of them.
- **Blueprint execution.** The worker that owns a scope drives it. A stage
  staffed by the same worker runs **inline**, in the same conversation. A
  stage staffed by a different worker runs as a **child run**, with `inputs`
  passed in and `outputs` read back. Scopes can nest. Stage names are
  globally unique. `end` must be reachable from `start` in every scope.
  Transitions are **ordered lists of `{stage, when}`**, where `when` is
  **natural language judged by the orchestrating worker**. The foreman "can
  still adapt if a request asks to skip a step".
- **Gates are human.** When a gate's `when` holds, the stage pauses until a
  human answer satisfies `outputs`. Later edges can branch on the answer.
- **Scorers** produce one output form, `classification`. They need at least
  2 labels scored 0–1, with at least one passing and one failing. They
  sample a percentage of runs (`samplingRate`). Each scorer targets
  `workers`, `stages` or the whole task tree. Scorers inherit from
  `scorerDefaults`, deliberately separate from worker defaults, so the judge
  is configured independently.
- **Benchmarks** vary only the model or harness per worker
  (`configurations`), across tasks pinned to 40-hex commit SHAs. A built-in
  "correctness scorer" grades each trial against `successCriteria` in prose.

## 1.3 What it does well

1. **The factory as a reviewable artifact.** One tree, diffable in a PR,
   comparable across branches, revertible. This is the infrastructure-as-code
   argument applied to agents, and it holds up.
2. **Flow is separate from execution.** The blueprint says *what happens
   next*. Workers and runners say *who does it, with what, where*. You can
   change a model without touching the flow, and the reverse.
3. **Measurement is first-class.** Scorers and benchmarks are part of the
   factory definition, not an afterthought. "Did this prompt change help?"
   becomes a question you can answer.
4. **Least privilege per role.** Secrets, MCP servers, network policy and
   repos are scoped per worker. Secret *values* never appear in files.
5. **Conformance can be checked.** JSON Schemas plus enumerated cross-file
   invariants mean a validator can be written, and should be.

## 1.4 What it leaves out

Most of these are reasonable omissions for a `v0.1` format. Several happen to
be things this repo learned the hard way.

| # | Omission | Why it matters |
|---|---|---|
| G1 | **Transitions are judged, not checked.** `when` is prose evaluated by an LLM. There is no deterministic exit condition, and the foreman may skip stages. | This contradicts our "gates, not documentation" and "structural triggers, never self-reported confidence". A stage can be judged done without being done. |
| G2 | **No work-item lifecycle.** No task state, claims, dependencies, retries or off-ramps. Those belong to "the runtime". | Two runtimes can't agree on where a task is, and a task can't be moved between them. |
| G3 | **No cost or usage governance.** No budgets, spend caps, metered vs. subscription distinction, or postponement. | This is the failure most often reported from the field ($400 overnight runs). |
| G4 | **Correctness is a judge.** The benchmark correctness scorer grades prose `successCriteria`. Nothing runs a test. | LLM judges share the builder's blind spots. Executable checks don't. |
| G5 | **Gates are human only.** There are no machine gates (Red Gate, spec-consistency, irreversibility). | Most of our gates are mechanical. OFS can't represent them except as prose. |
| G6 | **No autonomy or consequence level.** Nothing like our `profile: standard / hardened / dark`. There is no merge policy. | Whether a factory may merge is its most consequential setting, and OFS has no field for it. |
| G7 | **No telemetry contract.** It defines scorer inputs ("conversations"), but no event schema. | Scores can't be joined to cost, latency or retries in a portable way. |
| G8 | **Providers, events and harness types are runtime-defined strings.** | Automations are only portable between runtimes that agree on names. |
| G9 | **No template distribution.** The spec doesn't say how a shared factory template reaches the projects that use it and keeps them updated. | Our scaffold stamp and region ownership solve this, and OFS has no equivalent. |
| G10 | **Vendor stewardship.** Warp maintains it today, with a stated intent to open it up. | Fine to target, but keep our semantics in `x-` rather than bending core behavior to it. |

**Reading of the spec in one line:** OFS is a strong **declaration format**
and a weak **assurance model**. This repo is the opposite: strong assurance
(enforced edges, mechanical gates, cost gates, fail-closed reconciliation) with
no portable declaration. That makes the two complementary rather than
competing.

---

# Part 2 — agentic-loop, contrasted

## 2.1 Concept map

| OFS concept | agentic-loop equivalent | Fit |
|---|---|---|
| `factory.yaml` | Scattered: `.agentic/config.json` (flags, bench, forge), `.env`/`.env.example` (secrets), `LOOP_POLICY.md` (tier ladder, as prose), scaffold stamp | ◐ the same content, but no single manifest |
| `schemaVersion` + strict schemas | `validate_envelope.jq` (worker output), `spec_check.sh` (specs), `doctor.sh` | ◐ outputs are validated, the configuration isn't |
| `codeForges` / `repositories` | `scripts/lib/forge.sh` (`github`, `gitlab`, `none`, declared rather than probed). One repository per project | ● forges / ○ multi-repo |
| `secrets` (names only) | Named keys (`FABLE_KEY`, `FORGE_TOKEN` …) in `.env`. `doctor.sh` refuses `ANTHROPIC_API_KEY` | ◐ names exist but aren't declared per worker |
| Foreman | The interactive Opus orchestrator (`LOOP_POLICY.md`). Unattended, `factory.js` plays the role | ◐ implicit |
| Workers (`worker.md`, `workerRole`) | `agents/*.md` (planner, worker-cheap, consolidator, reviewer, frontier, reviewer-frontier) plus shim "tiers" (`call_sol/fable/openrouter/ollama.sh`) | ◐ the same file shape (frontmatter + prompt), but no roles and no per-project override |
| `model` / `harness` | Claude Code subagent `model:`. Cross-family models are reached as single-shot shims, not harnesses | ● richer: five model families, with billing surfaces made explicit |
| Skills | `skills/*/SKILL.md` | ● identical format |
| Blueprint stages | spec → build → review (`skills/*` + `templates/workflows/factory.js`) | ● the same shape |
| Transitions | `tracker.sh` edge table, **enforced** (`advance` refuses illegal edges). `depends_on`. Off-ramps | ● stricter than OFS (G1, G2) |
| Gates | Human: the spec interview, the irreversibility override, the merge. Machine: spec review, `spec_check`, Red Gate, profile gate, usage gate | ● a superset of OFS (G5) |
| Automations | `/loop 60m /factory`, Routines and `run_headless.sh`, as documented recipes. No trigger files | ○ gap |
| Webhooks | none (local-first, no ingress) | ○ gap, by design |
| Runners | git worktrees on the local machine. `bench.setup_cmd` | ○ gap: no declared environment, no network policy |
| Scorers | `evals/judge.sh` + `rubrics/`. Anchored 1–4 scores, cross-family, position-bias check. Run only against **the plugin's own eval cases** | ◐ a stronger judge, aimed at the wrong target |
| Benchmarks | `evals/` suites (regression tests for the plugin) and `mine.sh` (failures → cases). No replay of real factory tasks across configurations | ○ gap, but the raw material exists (§2.4) |
| — | Observability: JSONL events, a run tree, cost per stage, cycle time, dashboards | ● OFS has none (G7) |
| — | Usage gate, pre-flight cost estimate, refusing to bill unpriced models | ● OFS has none (G3) |
| — | `profile` (standard / hardened / dark), irreversibility classifier | ● OFS has none (G6) |
| — | Scaffold stamp, `/update`, region ownership | ● OFS has none (G9) |

● strong fit or ahead · ◐ partial · ○ missing

## 2.2 What we have in common

- **The same pipeline.** Intake → spec (with a gate) → implement → review →
  handoff is exactly the sample OFS blueprint. Our `effort_budget` triage
  (trivial ideas skip deep grilling) is their `triage → implement` shortcut.
- **The same packaging.** Agents are Markdown with YAML frontmatter, and
  skills are `SKILL.md`. Moving to `worker.md` is a change of location and
  keys, not a rewrite.
- **The same attitude to secrets.** Secrets are referenced by name, and values
  are never committed.
- **A forge abstraction.** `forge.sh` covers OFS `codeForges`, and it is
  already declared rather than probed.
- **Judges kept separate from builders.** OFS's `scorerDefaults` is separate
  from `workerDefaults`. Our reviewer is blind, and our judge is
  cross-family. Both rest on the same insight.

## 2.3 Gaps (ours, measured against OFS)

1. **No declarative manifest.** The factory's shape is spread across JSON,
   `.env`, prose policy and a JS file. You can't diff "the factory", validate
   it, or run it elsewhere.
2. **Flow is imperative.** `factory.js` hard-codes scout → build → review.
   Adding a stage means writing JS around plugin regions. Nothing renders the
   graph, and nothing checks that the JS matches the tracker's edge table.
3. **Roles aren't per-project.** Customizing what a project's implementer
   does means `PROJECT_BUILD_ADDENDUM` (a JS string), not a worker file with
   its own model, tools and skills.
4. **Production isn't scored.** The observability log records every stage,
   but nothing grades the quality of what they produced. `judge.sh` only
   grades eval cases.
5. **No benchmarking of configurations.** Questions like "is the haiku-first
   build worse than sonnet?" or "does Fable-native review catch what Sol
   catches?" get argued from anecdotes. The Sol field report is good
   evidence, but it was assembled by hand and can't be re-run.
6. **Intake is manual.** Ideas arrive only through `/agentic-loop:spec`.
   There are no triggers on issues, labels, schedules or alerts. The GitHub
   Issues tracker adapter has been "contract final, not written" since v1.
7. **Execution environment is implicit.** Builds run on whatever machine
   hosts the loop. There is no declared image, no setup, and no egress policy
   for unattended stages, even though those stages read untrusted output.
8. **Single repository.**

## 2.4 Strengths (ours, measured against OFS)

1. **Assurance.** Enforced edges, `check_cmd` as the completion signal, Red
   Gate, `spec_check`, the irreversibility split and fail-closed
   reconciliation. These answer G1, G2 and G5, and they are the parts that
   make an unattended run trustworthy.
2. **Economics.** Usage self-gating, pre-flight cost estimates, metered and
   subscription spend kept apart, and never billing an unpriced model. These
   answer G3.
3. **Telemetry.** A defined event schema with `phase` and `spec_id`
   correlation, cost per stage and cycle time. This answers G7, and it is what
   an OFS scorer would need joined to its scores.
4. **Distribution.** The scaffold stamp, drift detection and region ownership
   ("forking loses policy by omission") answer G9.
5. **Cross-family review, with evidence.** 19 of 19 Sol findings confirmed.
   OFS can express a different harness per worker, but it has nothing about
   *why* the reviewer should be another model family.
6. **Benchmark material that OFS lacks.** Every `done` spec has a brief, SHALL
   acceptance criteria, an executable `check_cmd`, a branch, and a merge
   commit that holds the tests. That is an OFS benchmark task with
   **deterministic correctness** included, which answers G4. Twenty specs of
   history make an initial suite.

---

# Part 3 — Proposed specs

## 3.1 Strategy

**Conform at the boundary, keep assurance at the core.**

- **OFS is the declaration. The tracker remains the enforcement.** A
  blueprint *declares* the line. `tracker.sh` *refuses* anything the
  blueprint and its edge table don't allow. Natural-language `when` is used
  only to choose **among edges that are already legal**. It never replaces an
  exit check (G1).
- **All of our semantics go under `x-agentic-loop`.** That includes
  `check_cmd` exit checks, machine gates, profiles, the tier ladder, the usage
  gate and cost thresholds. The tree stays strictly conformant, so it
  validates against Warp's schemas unchanged and loses nothing for us.
- **Validate first, then export, then make it the source.** Being able to
  *check* conformance comes before being *driven* by the manifest. Every step
  is useful on its own.
- **The same rules as the rest of the repo apply.** Each spec gets a
  refusing check rather than prose, reconciliation rather than remembered
  steps, sub-file ownership through `workflow.sh` regions (the engine already
  supports `#` comments, so YAML regions are supported), and evals that fail
  when the check is removed.

## 3.2 The set

| Spec | Title | Phase | Depends on | Size |
|---|---|---|---|---|
| [021](../factory/specs/021-ofs-conformance-kit.md) | OFS conformance kit: vendored schemas + `ofs.sh validate` | Conform | — | M |
| [022](../factory/specs/022-factory-manifest.md) | `factory.yaml` as the project's declarative manifest | Conform | 021 | M |
| [023](../factory/specs/023-ofs-workers.md) | Workers as `worker.md` with roles, a foreman and per-project overrides | Conform | 022 | M |
| [024](../factory/specs/024-blueprint-line.md) | The production line as an OFS blueprint, with machine exit checks | Conform | 022, 023 | L |
| [025](../factory/specs/025-production-scorers.md) | Score production runs with OFS scorers through the cross-family judge | Measure | 022, 024 | M |
| [026](../factory/specs/026-benchmarks-from-history.md) | Benchmarks mined from done specs, graded by held-out tests | Measure | 021, 023 | L |
| [027](../factory/specs/027-improvement-loop.md) | Benchmark-gated factory changes (the audit→insights loop) | Improve | 025, 026 | M |
| [028](../factory/specs/028-automations-intake.md) | Automations: declared triggers compiled to local and cloud loops | Intake | 022 | M |
| [029](../factory/specs/029-runners-and-egress.md) | Runners and egress policy for unattended stages | Execute | 022 | M |

```mermaid
flowchart LR
  021 --> 022 --> 023 --> 024
  022 --> 024
  022 --> 028
  022 --> 029
  024 --> 025
  021 --> 026
  023 --> 026
  025 --> 027
  026 --> 027
```

**Recommended order:** 021 → 022 → 023 → **026** → 024 → 025 → 027, with 028
and 029 when a real project needs them. 026 moves forward because it is the
highest-leverage item. It turns every past spec into a regression benchmark
for the factory, and it doesn't need the blueprint.

## 3.3 Why each one, in a sentence

- **021**: a format we can't validate is a format we'll drift from. The
  validator is the gate everything else stands on.
- **022**: one diffable file says what this factory *is*. `doctor.sh`
  reconciles it against the runtime instead of trusting that it matches.
- **023**: roles become files a project owns (model, skills, secrets,
  addendum), replacing JS-string addenda. Exactly one foreman.
- **024**: the line becomes data. It can be rendered, validated against the
  tracker's edges, and extended by adding a stage rather than editing JS. The
  plugin's policy stages stay plugin-owned regions.
- **025**: closes "production isn't scored". We already have the judge and
  the telemetry, and this connects them.
- **026**: closes "no benchmarking" with deterministic correctness, which is
  the answer to OFS's weakest point (G4). It is our largest advantage.
- **027**: the self-improvement loop that has been on the roadmap since v0.6:
  a change to the factory is benchmarked like any other change before it
  merges.
- **028**: lets work arrive without someone running `/spec`, and finally
  writes the GitHub Issues tracker adapter.
- **029**: declares where unattended stages run and what they may reach, and
  enforces it where the platform allows, because they read attacker-reachable
  output.

## 3.4 Deliberately not proposed

- **Webhooks** (`webhooks/*.yaml`). There is no ingress in a local-first
  runtime. If a cloud runtime (Warp, or Claude Code Routines with `/fire`) is
  used, 028's trigger compilation is the integration point. Revisit then.
- **Multi-repo** (`repositories[]` > 1, `requiredRepos`). 022 declares the
  single repository in the conformant shape. Real multi-repo support (a spec
  touching two repos, two PRs, linked state) waits for a project that needs it.
- **Natural-language-only transitions.** Not adopted for any edge that has a
  checkable condition (see 3.1).
- **Swapping the runtime for Warp.** Conformance makes it *possible* to run
  the tree on Warp Factories. Doing it, and what it does to the subscription
  economics, deserves its own evaluation, as
  [`codex-subscription.md`](codex-subscription.md) did for Sol.

## 3.5 Upstream opportunity

Several of our `x-agentic-loop` extensions fill gaps OFS acknowledges
implicitly: **exit checks on edges** (G1), **machine gates** (G5), **budgets
and usage gates** (G3), **autonomy profile** (G6), **telemetry events** (G7),
and **executable benchmark correctness** (G4). Once 021–026 have run on real
projects, each makes a concrete, evidence-backed proposal for OFS `v0.2`, and
the evidence comes from real runs rather than design argument. OFS states the
intent to open governance, and contributing there would make this factory's
design ideas portable, not only its files.
