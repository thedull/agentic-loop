# Graded against my own talk: "Software Factories — Direct, don't just build"

This audit holds agentic-loop to the standard its author set in public: the
*Software Factories* talk (AI Fluency Month, Engineering Studio; Google Slides
"Software Factories (v1.2)", 77 slides with speaker notes, read 2026-12-12).
It follows the method of [`osmani-audit.md`](osmani-audit.md) and
[`ofs-alignment.md`](ofs-alignment.md):

1. **Part 1** analyzes the talk: its thesis, its frameworks, and where it is
   weaker than it looks.
2. **Part 2** grades this repo against the talk: what the two share, where the
   repo falls short, and where it is ahead.
3. **Part 3** proposes specs `030`–`037` (all `queued`) and merges them with
   the OFS set (`021`–`029`) into one ordered backlog.

The talk makes this audit unusually pointed. agentic-loop is its demo (slide
70), so every claim the talk makes about factories is a claim this repo
implicitly passes.

---

# Part 1 — The talk, analyzed

## 1.1 Thesis

> **"Own the goal, the gates and the outcome. Let the agents own the typing."**
> — slide 72

The talk is in three acts.

1. **The dream.** It defines the factory with Osmani's model: a queue, many
   harnessed loops, automated checks, a human review gate, production, and an
   outer loop that feeds production signals back into the queue. It covers
   lit vs. dark factories and Osmani's own six risks.
2. **The reality check.** Critics explain what goes wrong:
   - **Attention:** generation scales, human attention doesn't (Anthropic: 80%
     of session time is spent waiting on a human).
   - **Bad incentives:** RL rewards the episode, not the codebase (Horthy).
   - **The wrong metaphor:** "a ticket is not an engineering drawing" (West).
   - **Prose specs:** they're optional for an agent; make them executable
     acceptance tests (Farley).
   - **Amplification:** AI amplifies whatever engineering health is already
     there (DORA).

   These are consolidated into a **failure ledger**:
   1. Ambiguous intent in, confident wrong thing out.
   2. Green tests, rotting design.
   3. Specs the agent can ignore, tests it can delete.
   4. Output measured, outcomes ignored, weaknesses amplified.
   5. Review can't keep up, so the lights go out.

   *None of them lives in the build box.*
3. **The director's factory.** Each failure gets a **discipline** with a
   "seasoned practitioner" deep-dive: Product (1), Technology (2), Quality (3),
   Data & AI (4), Infrastructure (5) and Maintenance & Support (5). The act
   then adds:
   - Team Topologies, for factories bigger than one head.
   - **The moving constraint** (Goldratt and Amdahl): the bottleneck moves
     from code, to verification, to *deciding what to build*.
   - Disposable vs. durable work.
   - "Spend tokens to save attention" (Karpathy's ladder, Litt's
     *understanding is the new bottleneck*).
   - The 4Ds.
   - A **six-item ownership checklist** (slides 66–67).

## 1.2 The frameworks, as checkable claims

Read as requirements on a factory, the talk asks for the following:

| # | Requirement (talk's words) | Source slide |
|---|---|---|
| T1 | A loop is only as good as its stop condition; "done" gates **the agent can't edit** | 7, 8 |
| T2 | A human owns the review gate and the **outer loop** (production → queue) | 6, 10 |
| T3 | The lit/dark **switch** is a per-work decision, and misconfiguring it is a risk | 11, 12, 65 |
| T4 | Verified throughput is capped by **one human's review capacity**. Past that, more agents only grow the queue | 21, 60 |
| T5 | Planning before the agent: **product → architecture → program design → vertical slices** | 25, 26 |
| T6 | **Humans write executable acceptance tests**. They run outside AI control. **Spec changes need human approval** | 29, 30 |
| T7 | Gates filter before a human looks: **"Whoever designs the gates controls the quality of the factory"** | 32, 33 |
| T8 | Technology: ADRs, **fitness functions in CI**, two-way doors, "does this make the next change harder?" | 43, 61 |
| T9 | Quality: strategy before code, contract, **mutation**, property and negative tests | 45 |
| T10 | Data & AI: **outcomes, not output**. Evals and traces. Model routing and **cost per outcome**. Keep sensitive data out of sandboxes | 46, 47 |
| T11 | Infrastructure: FinOps **including tokens (budgets and caps per loop)**, observability, **progressive rollout makes some dark work safe** | 48, 49 |
| T12 | Maintenance & Support: incidents and feedback **flow back into the queue**. SLOs. Keep a human able to read the code at 3 a.m. | 50, 51 |
| T13 | **Spend tokens to save attention**: diagrams, interactive HTML decision briefs, explainers, quizzes | 63, 64 |
| T14 | A **named human at every gate**, and a plan for when the constraint moves | 66, 58 |
| T15 | Amplification, not hybridization: keep *argument* in the system, because "AI just doesn't fight with you" | 53, 58 |

## 1.3 What the talk gets right

- **It moves the frame.** Most factory discourse, OFS included, specifies the
  build box in detail. The talk's claim that the build box is the smallest
  part, and that all five failures live outside it, is the most useful idea in
  the deck, and it is well sourced.
- **Constraint thinking.** Slide 60 (code → verify → decide) gives an
  operational test: find the queue. It also predicts where a factory that has
  automated its gates will struggle next, which is intake and decisions.
- **Measurement as cheap, refutation as expensive** (Brandolini, slide 33).
  It is the right argument for mechanical gates, and it matches this repo's
  "gates, not documentation" principle.

## 1.4 Where the talk is weaker than it looks

1. **The checklist is about ownership, not mechanisms.** "Check that someone
   owns each of these" can be satisfied by a name on a wiki page. By the
   talk's own logic (T7), the strongest version of each item is a **gate**,
   not an owner. Part 3 turns slide 67 into a command.
2. **Failure 4 has no concrete mechanism.** "Outcomes, not output" is argued
   (West, DORA, Cagan) but never shown working, not even in the demos. The
   fridge-app slide reports *output* (154 commits, 47 MRs, 8 ADRs, 4 days),
   which is the kind of number the talk warns about.
3. **Lone wolf vs. distributed is left open.** Slide 52 asks the right
   question, and Team Topologies answers it at the org level. The talk doesn't
   say what changes *inside the factory* (claims, gate ownership, concurrent
   loops) when there are many humans.
4. **One demo claim is imprecise.** Slide 70's notes say "/review: blind,
   cross-model". In the unattended factory, review is a **same-family**
   (Sonnet) blind pass. Cross-family Sol review is recorded as
   `needs_escalation` and **never runs unattended** (`skills/review` step 6).
   The 19/19 Sol result is real, but it came from interactive runs. Either the
   wording changes or the factory changes (spec 037 proposes the second).
5. **The Farley test catches the demo.** T6 says humans write the acceptance
   tests and the agent has "no freedom over what". agentic-loop's own build
   stage *writes the tests `check_cmd` runs* (`skills/build` step 4), and its
   review can fix tests and append spec deltas unattended (`skills/review`
   step 5). That is a partial fail on failure 3, in the talk's own demo.
   Spec 030 is the fix.

---

# Part 2 — agentic-loop, graded against the talk

## 2.1 Scorecard

● meets · ◐ partial · ○ missing

| Req | agentic-loop today | Grade |
|---|---|---|
| T1 stop condition the agent can't edit | `check_cmd` exit code decides "done". The Red Gate requires a real red (exit 1; exit 4 "nothing ran" is refused). **But the builder writes the tests `check_cmd` runs** | ◐ |
| T2 human gate + outer loop | Merge stays human (the terminal state is an open PR). **No outer loop:** `done` is terminal, and nothing post-merge (reverts, incidents, metrics) flows back | ● gate / ○ loop |
| T3 lit/dark switch | `profile: standard / hardened / dark`. `dark` is refused until the dark lane exists. An unknown value is refused, never defaulted. Misconfiguration is structurally prevented | ● |
| T4 review capacity | Per-run cap (`MAX_IDEAS`) and the usage gate cap **agent** capacity. **Nothing caps open PRs at human review capacity**, so the `pr-open` queue can grow without limit | ○ |
| T5 plan before build | Adaptive grilling, a 6-field brief, Given/When/Then, `effort_budget` triage. `grill deep` emits glossary and ADRs. **No program-design step** (types, signatures, contracts) and no vertical slicing | ◐ |
| T6 human-owned executable acceptance | Acceptance is **prose** SHALL + Given/When/Then, approved by the human. The tests are agent-written. `layer: spec` findings append spec deltas unattended | ◐ |
| T7 gates before the human | Many mechanical gates: Red Gate, `spec_check`, irreversibility split, profile gate, `depends_on`, enforced tracker edges, hardened sweep verdicts, usage and cost gates | ● |
| T8 Technology | Irreversibility classifier with forced expand/contract (two-way doors, mechanized). ADRs only in `grill deep`. **No fitness functions.** No "next change harder" review dimension | ◐ |
| T9 Quality | The reviewer checks test quality (tautology, over-mocking). The `hardened` sweep is **security-only** (OWASP classes). **No mutation, property or contract testing** | ◐ |
| T10 Data & AI | **Strong:** tier routing, evals, judge, event traces, cost per stage, comprehension proxies. **Weak:** cost per *outcome* (outcomes aren't captured). No data-sensitivity rule | ◐ |
| T11 Infrastructure | **Strong:** token FinOps (usage self-gating, pre-flight cost estimate, a cap per metered call), observability with dashboards, forge seam (GitLab). **No rollout awareness:** no feature flags, canaries or rollback, though your own fridge-app ships trunk-based behind Flipt | ◐ |
| T12 Maintenance & Support | Blocked items and escalations reach the evening digest. **Production signals never reach the queue.** No incident or alert intake | ○ |
| T13 tokens for attention | A PR body with an executive summary, a hand-checkable test plan, screenshots, an optional HTML preview artifact and a text digest. **No diagrams, no decision brief, no comprehension check** | ◐ |
| T14 named human per gate | One implicit owner ("merging stays yours"). Gates have no named owner. `claimed_by` is advisory, so concurrent multi-human loops are unsafe | ◐ |
| T15 argument in the system | Blind reviewer (anchoring guard), cross-family Sol adversary with evidence (19/19). **Unattended review is same-family only** | ◐ |

## 2.2 Where the repo and the talk agree

- **"Gates, not documentation"** is T7 expressed as code, as the repo's first
  design principle. The talk's funnel slide (33) describes exactly what
  `tracker.sh` and the stage skills do.
- **The spec is a contract, and it is short.** One file, sized to the idea.
  The talk's SDD critique (thousands of lines of markdown) is the same
  evidence `docs/software-factory-analysis.md` §4 used to reject SpecKit.
- **The lights stay on by default.** The terminal state is a PR, merging is
  human, and `dark` is reserved and refused. This is the lit factory with the
  switch deliberately hard to flip.
- **FinOps includes tokens.** The talk's "budgets and caps per loop" (slide 49)
  is already built here as the usage gate and the pre-flight cost gate.
- **The plugin is a platform.** Seen through slide 58, agentic-loop is the
  platform-provided harness, offered "as a service" to projects: the scaffold,
  `/update` and region ownership. Its update path is the "thinnest viable
  platform" idea, with the policy the platform must not lose kept in
  plugin-owned regions.

## 2.3 Gaps, by failure-ledger line

| Failure | What is open here | Proposed spec |
|---|---|---|
| 1 Ambiguous intent | Mostly closed by grilling. What is missing is **outcome** framing: the spec says *what to build*, never *what should change* | 034 |
| 2 Rotting design | No program-design step, no fitness functions, no "next change harder" check | 033 |
| 3 Deletable tests | The builder authors the tests its own gate runs. Review can rewrite tests and specs unattended | **030** |
| 4 Output over outcome | Metrics stop at PR-open (cycle time, cost, findings). No post-merge signal | 034 |
| 5 Review can't keep up | No cap tied to human review capacity. Review packets are text-only | **031**, 032 |
| — Switch for dark work | The dark lane lacks the rollout and rollback safety that would make it safe | 035 |
| — Ownership | Gates have no named owner. The slide 67 audit is a manual exercise | 036 |
| — Argument | The unattended reviewer shares the builder's model family | 037 |

## 2.4 Strengths, where the repo is ahead of the talk

1. **It mechanizes what the talk only asks for.** The talk asks for owners;
   the repo ships refusals. The tracker refuses illegal edges, `spec_check`
   refuses self-contradiction, the irreversibility classifier refuses unsplit
   one-way doors, the profile gate refuses an unbuilt `dark`, and the cost
   gate refuses unpriced models. These are T7 applied to *process*, not only
   to code.
2. **The talk's points are backed by evidence here.** The hardening pass
   (22 defects, 3 of them safety gates that had never fired) and the Sol field
   report provide the kind of evidence the talk cites from others, gathered on
   this repo.
3. **Disposable vs. durable** (slide 61) is already split into two orthogonal
   knobs: `effort_budget` (size) and `profile` (consequence). The talk merges
   them into one.
4. **Reconcile, don't remember.** This principle isn't in the talk, and it
   answers its "late, quiet failure" risk better than ownership does: an
   invariant repaired on every iteration doesn't depend on someone
   remembering.

---

# Part 3 — Proposed specs, and one backlog with OFS

## 3.1 The talk-derived set

| Spec | Title | Closes | Depends on | Size |
|---|---|---|---|---|
| [030](../factory/specs/030-protected-acceptance.md) | Human-approved executable acceptance, write-protected from build and review | F3 · T1 T6 | — | M |
| [031](../factory/specs/031-review-capacity-wip.md) | Stop claiming new work when open PRs exceed human review capacity | F5 · T4 | — | S |
| [032](../factory/specs/032-decision-brief.md) | A review packet built for attention: diagram, decision brief, comprehension check | F5 · T13 | — | M |
| [033](../factory/specs/033-design-before-build.md) | Program design before build, fitness functions as a gate | F2 · T5 T8 | 030 | M |
| [034](../factory/specs/034-outer-loop.md) | The outer loop: outcome per spec, post-merge signals, production intake | F1 F4 · T2 T10 T12 | 028 | L |
| [035](../factory/specs/035-ship-behind-flags.md) | Ship behind feature flags, with rollback recorded, as the dark lane's prerequisite | T3 T11 | 034 | M |
| [036](../factory/specs/036-discipline-audit.md) | `/agentic-loop:audit`: the six-discipline checklist as a mechanical report | T14 | — | S |
| [037](../factory/specs/037-unattended-cross-family.md) | A free cross-family second opinion on every unattended review | T15 | — | S |

**Why 030 and 031 come first.** The talk names verification (failure 5) and
executable specs (failure 3) as the decisive problems, and the repo is weakest
on exactly those two. Both are small and need no new dependencies. 030 also
closes the gap the talk's own demo has (§1.4 point 5).

**Why the intake target changes.** The demo slides show your actual platform:
GitLab CI, **OpenProject** (epics, tasks), **OpenObserve** (alerts), **Flipt**
(flags) and an Ollama/MLX models node. So:

- 028 (automations and intake) should target **OpenProject** before GitHub
  Issues. A revision delta is recorded on 028.
- 034's production signals should come from **OpenObserve** alerts, which the
  observability stack already exports to.
- 035 should treat **Flipt** as the first flag provider.
- 037's free cross-family reviewer runs on the **models node**.

## 3.2 How the talk and OFS relate

- OFS specifies the **build box, the harness and measurement** well: workers,
  runners, blueprints, scorers, benchmarks. That covers T1, T7 and part of T10.
- The talk says the box is the smallest part. Its disciplines (product
  framing, design, the outer loop, rollout, ownership) are where OFS is thin.
  OFS's webhooks and automations are its only outer-loop channel, and its
  gates are human with no owner field.
- So the two sets are **complementary**. 021–029 make the factory portable and
  measurable. 030–037 make it the factory the talk describes.
- Two sets of specs reinforce each other directly:
  - **030 + 026:** protected acceptance tests are the held-out tests a
    benchmark needs.
  - **036 + 022/024:** gate owners and discipline owners belong in
    `factory.yaml` under `x-agentic-loop`, next to the OFS `gates` they own.

## 3.3 Merged backlog (recommended order)

> Superseded 2026-12-15 by [`articles-2026-12-review.md`](articles-2026-12-review.md) §5,
> which adds specs 038–040 and reorders the queue.

| Order | Spec | Why here |
|---|---|---|
| 1 | **030** protected acceptance | Closes failure 3 and makes the demo honest. Small. Benchmarks depend on it |
| 2 | **031** review-capacity WIP limit | Closes failure 5's mechanism in a few lines of tracker code |
| 3 | **037** free cross-family unattended review | Small. Makes "cross-model" true for unattended runs |
| 4 | 021 → 022 | The OFS validator and manifest, where gate and discipline owners will live |
| 5 | **036** discipline audit | Reads 022's manifest. Turns slide 67 into a command |
| 6 | 023 → **026** | Workers, then benchmarks graded by 030's protected tests |
| 7 | **032** decision brief | Attention is the bottleneck once 031 caps the queue |
| 8 | **033** design before build | Needs 030's acceptance split. Adds fitness functions |
| 9 | 028 (OpenProject first) → **034** outer loop → **035** flags | Closes the outer loop. 035 is the dark lane's real prerequisite |
| 10 | 024 → 025 → 027, and 029 | Blueprint, scorers, benchmark-gated factory changes, runners |

## 3.4 Deliberately not proposed

- **A multi-human factory** (Team Topologies, many streams). The repo is
  lone-wolf by design. 036 records gate owners, but enforcing `claimed_by`
  across concurrent humans waits for a second human
  (`docs/hardening-2026-08.md` §8 already sizes it).
- **Mutation, property and contract testing in the default line.** These go
  to the `hardened` profile, as VSDD's own scope suggests
  (`docs/software-factory-analysis.md` §5). Extending `hardened` beyond
  security classes is a follow-up to 030 once protected acceptance tests
  exist to mutate against.
- **Explainer videos** (slide 63, rung 4). They cost too much per PR. 032
  stops at diagrams, a decision brief and a quiz.
