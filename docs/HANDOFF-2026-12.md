# Handoff — specs 021–040 (December 2026)

**Prepared:** 2026-12-15 · **Branch:** `claude/focused-turing-hbywo4` (no PR yet)
**For:** the owner, doing PM homework on 20 queued specs, and any fresh
Claude session picking this work up later.
**State:** analysis is done and the specs are drafted. **Nothing is built.**
All 20 specs are `queued` and none is `specd`.

---

## 1. What happened in this session

Three outside-view audits produced 20 draft specs. All of them pass
`scripts/lib/spec_check.sh`, and `tracker.sh report` resolves their
dependencies.

| Audit | Source | Specs |
|---|---|---|
| [`ofs-alignment.md`](ofs-alignment.md) | Warp's Open Factory Spec v0.1 | 021–029 |
| [`talk-audit.md`](talk-audit.md) | The owner's *Software Factories* talk (deck v1.2) | 030–037 |
| [`articles-2026-12-review.md`](articles-2026-12-review.md) | Rensin/EGM, Hud (sponsored), dim factories (Sonar-sponsored) | 038–040, plus deltas on 025, 028, 030, 032, 033, 034 |

Every source is cited in [`software-factory-analysis.md`](software-factory-analysis.md)
§7, under "Outside views behind specs 021–040". The **current backlog order**
is [`articles-2026-12-review.md`](articles-2026-12-review.md) §5. It replaces
the orders in the two earlier audits.

## 2. What "queued" means for these specs

They are **proposals, not grilled specs**:

- `user_intent_verbatim` quotes the session request, not a decision you made
  about that spec.
- Acceptance criteria are sketches, marked "pending grilling".
- No `check_cmd` suite exists yet. That's expected: the Red Gate needs them
  to fail first.
- Revision-log deltas marked "To confirm in grilling" are suggestions, not
  rulings.

The path for each spec is unchanged: `/agentic-loop:spec` (grill) → the spec
review gate, `spec_check` and the irreversibility gate → `specd` →
`/factory` (build, then review) → you merge.

## 3. PM homework — the decisions each spec needs from you

Recommended order, from the articles review §5. **Bold** marks the decision
that most changes the spec.

| Order | Spec | Decide |
|---|---|---|
| 1 | 030 protected acceptance | **Is the extra test-writing step in your morning worth it** for medium ideas? Is the `trivial` exemption right? Should the acceptance interview be a separate skeptic pass (delta)? |
| 2 | 039 authorized-scope stop | **What `input_paths` means:** files to read (as `agents/planner.md` says) or files the change may touch (as the spec template says)? Or split it into `input_paths` + `write_scope`. Per-commit or end-of-build check? |
| 3 | 031 review-capacity limit | The default capacity (3)? Fixed, or later derived from your actual review rate? |
| 4 | 037 cross-family unattended | **Which local model class** on the models node is good enough to be worth the minutes? Default on or off? |
| 5 | 038 goldfish spec gates | **Should Google's EGM plugin be an optional dependency** (recommended, like `grill deep`) or should native prompts be the only path? |
| 6 | 021 OFS validator | **The first real non-bash dependency:** which JSON Schema engine (`check-jsonschema` or `ajv-cli`) and which YAML parser? |
| 6 | 022 `factory.yaml` | Migrate `.agentic/config.json` flags, or keep both with a precedence rule? The `workerDefaults` harness value? |
| 6 | 036 discipline audit | Where owners live (`config.json` now, `factory.yaml` later)? Is "owned, unenforced" the right tone? |
| 7 | 040 executable drift | Cadence (daily?). What to do with specs whose `check_cmd` no longer runs (`unverifiable`)? |
| 8 | 023 OFS workers | Does per-worker secret scoping belong here or in 029? |
| 8 | 026 benchmarks | Trials per configuration, a budget cap, and **the first two experiments** (haiku vs. sonnet build; native Fable vs. Sol review)? |
| 9 | 032 decision brief | Is the quiz worth it? Blast-radius evidence without OpenObserve, or only with it? |
| 9 | 033 design before build | Which fitness tool per project kind? Does the agent draft the first design (delta)? |
| 10 | 028 automations / intake | **OpenProject first** (delta), or GitHub Issues? |
| 10 | 034 outer loop | Is `outcome:` mandatory for medium and up? Which OpenObserve alerts count as intake? |
| 10 | 035 flags | Flipt as the first provider? Is the dark lane still wanted at all, given that 035 is its prerequisite? |
| 11 | 024 blueprint | **Does `factory.js` interpret the blueprint, or is it generated from it?** This is the largest spec. |
| 11 | 025 scorers | The rubric-to-label mapping. Two agreeing judge runs (delta)? |
| 11 | 027 benchmark-gated changes | The waiver policy for factory-tree PRs |
| 11 | 029 runners and egress | Is "declared-only" acceptable where egress can't be enforced locally? |

**Candidates to shelve during triage.** Use `/agentic-loop:shelve` (reversible)
if the homework says "not now":

- **024, 025, 027:** these pay off only if you'll run on an OFS runtime or
  benchmark regularly.
- **029:** it pays off only with cloud runners.
- **035:** it pays off only if the dark lane stays wanted.

---

## 4. ⏳ Pending owner task — update the *Software Factories* deck

**Trigger:** pick this up **once specs 021–040 have been refined and built**
(or deliberately shelved). The slides should describe what the factory does
then, not what it plans to do.

**Deck:** "Software Factories (v1.2)", Google Slides (owner's Drive). Not
edited in this session. Suggestions only, by slide:

- [ ] **Slide 70 (agentic-loop demo):**
  - fix "/review: blind, cross-model". It's true unattended only once 037 is
    built; otherwise say "cross-model on escalation";
  - refresh the counts: commits (213 at handoff), specs (40, 20 from outside
    audits) and which gates now exist (030 locked tests, 039 scope stop,
    031 review cap).
- [ ] **Slide 11 (lit/dark):** add **"dim"** as the middle of the spectrum
  (Shaukat). Consider "Directors run dim factories" as the line the close
  (66/72) builds to.
- [ ] **Slide 27 (wrong metaphor):** a Toyota counterpoint. The Lexus ball
  bearing and the andon cord: the metaphor is wrong for volume, right for
  building quality in.
- [ ] **After slide 31 (ATDD):** a synthesis slide. Rensin's "design is the new
  code" vs. Farley's "make the spec executable" → *prose for comprehension,
  tests for obedience*.
- [ ] **Slide 53 (hybridization):** Rensin's anti-sycophancy line, "When you
  agree with me you are not being helpful."
- [ ] **Slides 40–41 (Product):** "interrogator, not researcher", plus the
  separate grading-criteria interview.
- [ ] **Slide 64 (understanding):** the goldfish comprehension test as a
  technique.
- [ ] **Slides 21/58/62:** "how long can you look away?" and starting with
  3–5 agents (Rensin).
- [ ] **Slides 16/21/24 (stats):** 2,450% LOC vs. 30% releases (NBER) and
  80% follow-when-wrong (Wharton). **Verify both against the primary studies
  first.** They came via a Sonar-sponsored piece.
- [ ] **Slides 32–33 (gates):** AI-judge flips of 7–17% on reruns. Verify the
  primary study first.
- [ ] **Slide 66 (checklist):** add explicit stop-the-line triggers and an
  audit trail for the reviewer.
- [ ] **Slides 48–50 (Infrastructure / Maintenance):** Hud's agentic
  rollouts as one *labeled vendor example* of rollout evidence → automatic
  rollback → evidence back to the agent. Also "minutes to write, days to
  ship" on slide 60.
- [ ] **Slide 70 (optional):** a two-plugin demo, EGM for design review and
  agentic-loop for the line, if 038 is built.
- [ ] **Slide 74–75 (resources):** add the Rensin essay, egm.dev, the dim
  factories piece (marked sponsored) and the OFS repo.

---

## 5. Where things are

- Analysis: `docs/ofs-alignment.md`, `docs/talk-audit.md`,
  `docs/articles-2026-12-review.md`.
- Specs: `factory/specs/021-*.md` … `040-*.md`.
- Sources: `docs/software-factory-analysis.md` §7.
- Inputs that are not in the repo:
  - the deck (Google Drive, "Software Factories (v1.2)");
  - OFS @ `a2e08ab`;
  - EGM @ `2718d15`.

  The pins are in §7, so a later session can re-read exactly what was
  analyzed.
- A PR for this branch hasn't been opened. Ask for one when you're ready.
