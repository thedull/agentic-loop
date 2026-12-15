# Three outside views, December 2026: what to adopt, what to discard for now

Third in the series after [`ofs-alignment.md`](ofs-alignment.md) and
[`talk-audit.md`](talk-audit.md). Each source is summarized, contrasted with
agentic-loop, and sorted into **adopt** or **discard for now**. Adopted items
either become new specs (`038`–`040`, all `queued`) or are recorded as revision
deltas on specs already in the queue. §5 gives the updated backlog order.

| # | Source | Kind | Read |
|---|---|---|---|
| R | Dave Rensin (Google DE), ["Elephants, Goldfish and the New Golden Age of Software Engineering"](https://drensin.medium.com/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874), Medium, 2026-04-27 (updated 2026-10-21) + the open-sourced plugin [`google/elephant-goldfish-model`](https://github.com/google/elephant-goldfish-model) @ `2718d15` ([egm.dev](https://egm.dev)) | Practitioner essay + Apache-2.0 plugin for Claude Code, Codex and Antigravity | 2026-12-15 |
| H | J. Stojan, ["How Hud is solving software development's new bottleneck"](https://venturebeat.com/business/how-hud-is-solving-software-developments-new-bottleneck), VentureBeat, 2026-12-08 | **Sponsored** (VentureBeat's newsroom was not involved) | 2026-12-15 |
| D | T. Shaukat, ["Why dim software factories are the way forward"](https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward/), MIT Technology Review, 2026-12-11 | **Sponsored by Sonar** (not MIT TR editorial) | 2026-12-15 |

Two of the three are vendor content. Their *mechanisms* are judged on merit
below. Their *statistics* (NBER 2,450% LOC vs. 30% releases, the Wharton 93% /
80% figures, AI-judge flip rates of 7–17%, benchmarks overstating performance
by 20×) are quoted as the vendors present them and were not traced to the
primary studies.

---

## 1. Rensin: the Elephant-Goldfish Model

### 1.1 What it says

- **Interrogate, don't commission.** Have the model *question you* until the
  problem is fully described. Then run a **separate interview about how you
  will grade the result** (an acceptance rubric) before any work starts.
  Explicitly break sycophancy ("when you agree with me you are not being
  helpful").
- **Design is the new code.** If an AI writes the code, the micro-decisions a
  human used to leave in the code have to "shift left" into a design document.
  Otherwise the system becomes incomprehensible to the human accountable for
  it. `sizeof(docs) << sizeof(code)`: docs are the cheapest context to feed an
  agent.
- **Elephant and Goldfish.**
  - The **Elephant** is a context-rich session that co-designs the feature
    under a strict "no code" rule. The AI proposes the first design, and you
    argue with it.
  - It then writes the design doc in this order: Problem → Technical Plan →
    **Alternatives** (rejected ideas, as guardrails against later
    hallucination) → **Detailed Implementation** (every file created or
    changed, with a rationale).
  - The doc is then tested against **Goldfish** sessions with zero memory:
    - a **comprehension test**: can a fresh reader explain the system from the
      doc alone?
    - a **critic review**: about 30% of its suggestions are valuable; repeat
      until only nits remain;
    - an **implementation-readiness test**: does the doc contain everything
      needed to implement on the first pass?
  - Only then: code, followed by a "mean" code review.
- **Brownfield bootstrap ("peanuts and hay").** Recursive, human-corrected
  `README.md` summaries from the leaves up, so an agent can load a large
  codebase cheaply.
- **Management framing.** Agents are managed like reports: outcomes plus
  guardrails, "how long can you look away", and start with 3–5.

The plugin turns the method into nine skills. The relevant ones here:

- `egm-review` runs five isolated reviewer stages: zoom-out, comprehension,
  critic, intermediate zoom-out and implementation readiness.
- `egm-lite` covers small changes.
- `egm-drift-report` compares design docs with the code.
- `egm-bootstrap` produces the README hierarchy.

Its own README is candid: *"An EGM review does not replace code review or
tests."*

### 1.2 Contrast with agentic-loop

| EGM | agentic-loop | Verdict |
|---|---|---|
| Interrogation before work, anti-sycophancy | `/spec` grilling: one question at a time, greps instead of asking, adaptive depth | **Common.** Ours is lighter by design |
| Separate interview for the grading criteria | Acceptance criteria are written inside the same grilling pass. Spec 030 (queued) adds human-approved executable acceptance | **Gap.** 030 should run acceptance as its own skeptic-persona pass |
| Design doc as the source of truth | One spec file: brief, acceptance, `check_cmd`, notes. Deliberately not a design doc (SpecKit's ceremony was rejected) | **Philosophical tension**, see §1.3 |
| AI proposes the first design, human argues | The human states the idea and the agent asks. Nobody drafts a design | **Gap** for medium and large specs; fits spec 033 |
| An "Alternatives" section as guardrails | ADR-style notes only when the three-part test holds | **Partial.** Rejected alternatives are cheap to record and stop re-litigation by unattended stages |
| Every file listed, with a rationale | `input_paths`: paths only, no rationale | **Partial.** Declared, but **not enforced** on the diff (see §3) |
| Goldfish **comprehension** test | Not present | **Gap.** It is the cheapest way to test that a spec stands alone, and our build stage is a goldfish that *cannot ask questions* |
| Goldfish critic | The spec review gate: one blind `loop-reviewer` pass looking for ambiguity, edge cases, assumptions and a vacuous `check_cmd` | **Common.** Ours runs a single pass with one persona |
| Goldfish **implementation readiness** | Not present as a separate question | **Gap.** "Could you build this without making a design decision?" is exactly the unattended build's precondition |
| Drift report (docs vs. code, by an LLM) | Scaffold drift is checked mechanically. Docs-vs-code drift is not checked | **Gap.** We can do better than an LLM report (§1.4) |
| README bootstrap for brownfield | `init` treats brownfield projects as untouchable and adds only an import block | **Different scope** |
| Persist problem, criteria and output | Spec files, the Revision log, `LEARNINGS.md` and decisions are committed, and done specs are institutional memory | **Strength (ours)** |
| "Mean" code review | Blind adversarial reviewer, severity and typed findings, cross-family Sol on structural triggers | **Strength (ours)**, and stricter |

### 1.3 The tension: "design is the new code" vs. "make the spec executable"

Rensin says the code becomes opaque and the **design doc** is what matters.
Farley (via the talk) says a prose spec is "a prompt with a longer word count"
and the **acceptance test** is what matters. agentic-loop already sits between
the two: one file holding prose intent *and* an executable `check_cmd`. The
synthesis this repo should state explicitly is:

> **Prose for the human's comprehension, tests for the machine's obedience.**
> A design doc is reviewed by goldfish. An acceptance test is enforced by a
> gate. Neither substitutes for the other.

That decides what EGM contributes. Its *review protocol* (fresh-context
readers with distinct personas) is worth adopting. Its *document weight* is
not, except where the spec is large.

### 1.4 Adopt / discard

| Element | Decision | Where |
|---|---|---|
| Goldfish **comprehension** test: a fresh reader paraphrases the spec, and the paraphrase is compared with `user_intent_verbatim` | **Adopt** | New spec **038** |
| Goldfish **implementation-readiness** test: "list every decision you'd have to make to build this" (must be empty) | **Adopt** | **038** |
| Anti-sycophancy instruction in grilling and in goldfish briefs | **Adopt** (prompt text) | **038** |
| Use EGM's own reviewers when the plugin is installed, with a native fallback (the same pattern as `grill deep` and Matt Pocock's skills) | **Adopt** | **038**. Compose, don't fork: EGM is maintained and Apache-2.0 |
| Separate acceptance interview with a skeptical grader persona | **Adopt** | Revision delta on **030** |
| AI drafts the first program design. Rejected alternatives and a per-file rationale are recorded for medium and large specs | **Adopt** | Revision delta on **033** |
| Drift detection | **Adopt, made mechanical.** Re-run every `done` spec's `check_cmd` on main. An executable regression catches drift an LLM drift report can't prove | New spec **040** |
| Full EGM design doc (CUJs, NFRs …) for every spec | **Discard for now.** It reverses the adaptive-depth rule that keeps a trivial idea to one question. For `large` specs, run `/egm-review` directly | — |
| Multi-day Elephant design sessions | **Discard for now.** The factory's morning budget can't hold them. They're for the rare `large` idea, outside the factory | — |
| README "peanuts and hay" bootstrap | **Discard for now** (don't reimplement). For a brownfield project that needs it, run `egm-bootstrap`. Revisit as an `init` hand-off when a large brownfield project arrives | — |
| "Code review becomes a vanishing step" prediction | **Discard for now.** The dark lane stays reserved (§4) | — |

---

## 2. Hud: runtime intelligence (sponsored)

### 2.1 What it says

Agents can't see production, so after merge, people still carry release
safety: review, watching deploys, reading logs. Hud's approach:

- **Production baselines.** A one-line SDK sensor builds a **function-level
  behavioral baseline** in production: calls, callers and traffic.
- **PR risk verdicts.** Each PR gets *safe to merge / review required / high
  risk*, based on the production traffic and dependencies of the functions it
  touches. Low-risk changes skip the review queue.
- **Agentic Rollouts.** The new version is compared against those baselines
  during rollout, and a regression is rolled back automatically (or flagged
  for approval).
- **Evidence for the agent.** The call graph, request details, exceptions and
  stack traces of a regression go to the coding agent through MCP, with PII
  scrubbed.

### 2.2 Contrast

agentic-loop's terminal state is an open PR. It has **no production
visibility at all**, which is the gap the talk audit already named (T12, spec
034). Its risk classification is **static text**:

- `profile`, which the human sets;
- the irreversibility classifier, which matches signals in the spec.

Hud's classification is **empirical**: blast radius measured from production
traffic. Both decide how much review a change gets. Hud's is grounded in how
the code actually runs.

### 2.3 Adopt / discard

| Element | Decision | Where |
|---|---|---|
| **Blast-radius evidence in the PR**, even without Hud: static fan-in of touched functions (callers found by search) and, when OpenObserve is on, their recent traffic or error share | **Adopt** (as evidence for the human, not as a merge verdict) | Revision delta on **032** |
| **Regression evidence handed to the agent:** stack, request and trace captured with the alert, not reconstructed later | **Adopt** | Revision delta on **034** |
| **PII scrubbing** of any production evidence before it enters a spec, a prompt or the event log | **Adopt** | Revision delta on **034** |
| Each rollout informs the next change | **Adopt** (already the point of 034's outcome reconcile) | **034** |
| **Risk verdict lets low-risk PRs skip human review** | **Discard for now.** That is dark merging. The repo's own dark-lane analysis (`osmani-audit.md` §1.4) requires a revert-rate signal and a rollback path first. 034 and 035 build those | — |
| **Automatic rollback during rollout** | **Discard for now.** It needs a progressive-delivery pipeline. 035 records the rollback path. Automating it belongs to the platform (GitLab CI + Flipt), not to this plugin | — |
| **Adopting Hud itself** | **Discard for now.** It's a backend SaaS sensor, which runs against the homelab stance ("steal the riffs, don't rent the orchestra"). OpenObserve already holds the signals for a cheaper first version | — |

---

## 3. Shaukat: dim factories (sponsored by Sonar)

### 3.1 What it says

The argument uses Toyota's shift from inspecting at the end to building
quality in. Lines of code went up 2,450% while releases rose 30% (as cited).
Human review alone fails: people followed AI advice 80% of the time even when
it was wrong (as cited). Between Osmani's light and dark factories sits the
**dim factory**, where people intervene at key stages and quality is built
into everything else. It has three practices:

1. **Explicit stop-the-line triggers** (Toyota's andon cord):
   - a breaking change that affects others;
   - an attempt to modify something the agent isn't authorized to touch;
   - a failed check the agent can't fix.

   Stop at the moment of the error, not at the end, because agent errors
   compound.
2. **Credible checks.**
   - Use deterministic checks for everything a rule can catch. AI judges flip
     7–17% of the time on identical reruns (as cited).
   - Reserve agentic review for intent and business logic, using **a
     different model from the writer**.
   - Keep checks **out of the agent's reach**.
3. **An audit trail for the reviewer.** What was checked, what failed and what
   the agent tried, so the decision takes minutes. It also serves as evidence
   for auditors.

How dim to run depends on the stakes.

### 3.2 Contrast

**agentic-loop is already a dim factory.** It just hasn't used the word.

- **Stop the line:**
  - `blocked` is the andon cord;
  - an irreversible spec can't reach `specd` whole (the breaking-change
    trigger);
  - two failed attempts with triage end in `blocked` (the "can't fix"
    trigger);
  - structural triggers record `needs_escalation`.
- **Credible checks:** `check_cmd`, the Red Gate and the tracker's enforced
  edges are deterministic. The judge protocol is "deterministic first, judge
  last".
- **Stakes-dependent dimness** is the `profile` switch.

The gaps:

- **The authorization trigger is missing.** `input_paths` declares the change's
  scope, and `spec_check` uses it to catch self-contradiction. But **nothing
  compares the build's diff against it.** A builder can edit any file in the
  repo and still reach `built`. This is the article's second trigger, and the
  repo doesn't have it.
- **"Out of the agent's reach"** is open for tests. Spec 030 already covers
  it.
- **"A different model from the writer"** is open for unattended runs. Spec
  037 already covers it.
- **"Stop at the moment of the error":** checks run at stage boundaries.
  Inside a large build, errors can compound across steps. Vertical slices with
  checks between them (spec 033) address this.
- **AI-judge variance** has a direct consequence for spec 025 (scorers). A
  single judge run is not a score.

### 3.3 Adopt / discard

| Element | Decision | Where |
|---|---|---|
| **Authorized-scope stop:** a build diff touching paths outside `input_paths` (plus declared test paths) stops the line as `blocked`, unless a human-approved scope extension is recorded | **Adopt** | New spec **039** |
| Checks out of the agent's reach | **Adopt** (already queued) | **030** |
| A different model for agentic review | **Adopt** (already queued) | **037** |
| Judge variance: a production score needs two agreeing runs, otherwise `inconclusive` | **Adopt** | Revision delta on **025** |
| **Audit trail first, opinions last:** the PR and the `blocked` record lead with the deterministic check ledger (ran, passed, failed, what was tried). LLM verdicts come after, labeled as opinions, to counter automation bias | **Adopt** | Revision delta on **032** |
| Stop inside the stage, not only at the end | **Adopt, scoped:** checks between vertical slices for `large` specs | Revision delta on **033** |
| The "dim" vocabulary | **Adopt in docs only.** `standard` *is* dim. Renaming the profile would churn the evals and specs for no behavior change | — |
| Buying SonarQube | **Discard for now.** It's the advertiser's product. A project that already runs it can put it in `check_cmd` or `fitness_cmd` (033) | — |

---

## 4. Across the three: the convergence

All three sources, and the talk, independently land on the same model:

1. **Humans own intent and criteria up front.** EGM's interviews and the
   dim factory's "decide what the software must do".
2. **Deterministic gates, out of the agent's reach, do the bulk of the
   checking.** Dim factory, Farley via the talk, Rensin's "rigor".
3. **Fresh-context or different-model review covers what rules can't.**
   EGM's goldfish, the dim factory's "different model".
4. **Production evidence closes the loop**, and **only that evidence makes
   darker operation safe.** Hud, and the talk's infrastructure discipline.

agentic-loop is strong on 2, decent on 1 and 3, and absent on 4. That's why
the dark lane stays **discarded for now**. None of the three gives a reason to
merge without a human before 034 (outcomes and reverts) and 035 (flags and
rollback) exist and have produced data.

## 5. Changes to the queue

**New specs:**

- [038](../factory/specs/038-goldfish-spec-gates.md): goldfish comprehension
  and implementation-readiness gates on the spec, using EGM's reviewers when
  installed.
- [039](../factory/specs/039-authorized-scope-stop.md): stop the line when a
  build touches files outside the spec's authorized scope.
- [040](../factory/specs/040-executable-drift.md): re-run done specs' checks on
  main to detect drift mechanically.

**Revision deltas recorded:**

| Spec | Change |
|---|---|
| 025 | Two agreeing judge runs per score |
| 030 | Separate skeptic-persona acceptance interview |
| 032 | Lead with the check ledger, opinions last; blast-radius evidence |
| 033 | The AI drafts the first design; alternatives and per-file rationale; checks between slices |
| 034 | Captured regression evidence; PII scrubbing |

**Updated backlog order** (replaces `talk-audit.md` §3.3):

| Order | Spec | Why here |
|---|---|---|
| 1 | **030** protected acceptance | Checks out of reach (talk, Farley, Shaukat) |
| 2 | **039** authorized-scope stop | Small and deterministic. Closes the dim factory's missing trigger |
| 3 | **031** review-capacity WIP limit | The constraint is the human |
| 4 | **037** cross-family unattended review | "A different model from the writer" |
| 5 | **038** goldfish spec gates | The unattended build is a goldfish that can't ask questions |
| 6 | 021 → 022 → **036** | OFS manifest, then the discipline audit |
| 7 | **040** executable drift | Builds on 030's locked tests |
| 8 | 023 → **026** | Workers, benchmarks graded by held-out tests |
| 9 | **032** → **033** | Review packet, design before build |
| 10 | 028 → **034** → **035** | Outer loop, flags. Prerequisites for any darker lane |
| 11 | 024, 025, 027, 029 | Blueprint, scorers, benchmark-gated changes, runners |
