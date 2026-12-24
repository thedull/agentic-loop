---
id: 041
title: Ship the herd PR-attendance loop as a forge-agnostic plugin skill
status: shelved
profile: standard
created: 2026-12-24
claimed_by:
branch:
pr:
shelved_from: queued
shelved_reason: Superseded in practice by a direct GitHub-only port of the skill; the forge seam work is larger than the tool justifies. Failed two blind spec reviews: read the last Revision log entry before restoring for GitLab.
shelved_at: 2026-12-24T06:02:56Z
---

# Spec 041 — Ship the herd PR-attendance loop as a forge-agnostic plugin skill

## Brief (the delegation contract)

- **objective**: ship the owner's personal `herd` PR-attendance loop as a plugin skill that reaches the forge only through `scripts/lib/forge.sh`, extending that seam with the comment, review and status reads it does not yet have.
- **user_intent_verbatim**: "Extract the gist of the command, spec it and put it into the factory" (2026-12-24), after "You might want to check the installed herd command". Owner rulings, same session:
  - on scope, challenging an over-sized estimate: *"Is it really that tough? It's only a loop that's checking whether there are comments on an MR/PR"* — settled as full forge-agnostic, both adapters, this spec;
  - on invocation: the personal copy at `~/.claude/skills/herd/` is **deleted once this PR merges**, leaving one definition at `/agentic-loop:herd`.
- **input_paths**: `scripts/lib/forge.sh`, `skills/herd/SKILL.md`, `evals/cases/herd/`, `evals/cases/forge/`, `evals/fixtures/forge/`, `evals/fixtures/herd/`, `templates/.env.example`, `README.md`
- **boundaries_non_goals**:
  - no auto-merge, and no approving a PR/MR — the loop stops at approval, it never grants it, and it never merges on the strength of a comment;
  - no metered tier calls, attended or not; the loop runs on subscription tiers only;
  - no reviewer-platform support beyond the two adapters spec 020 established (`github`, `gitlab`, `none`);
  - does not change `pr-state`'s existing three-value contract (`OPEN`/`MERGED`/`CLOSED`/`UNKNOWN`) — richer status is a new verb, not a widening of that one;
  - no new scaffold manifest row: `scripts/lib/forge.sh` is already a `core` row, and plugin skills are not scaffolded into projects.
- **output_spec**: `forge.sh` serves `pr-url`, `viewer`, `pr-comments`, `pr-reviews`, `pr-status`, `pr-comment` and `verbs` on both adapters, each emitting one normalized shape and failing closed; `skills/herd/SKILL.md` runs the attendance loop through that seam alone, stopping only on genuine owner approval; a new `herd` suite asserts one case per acceptance and per verb per adapter.
- **effort_budget**: medium

## Acceptance (behavioral, testable — no implementation details)

1. `scripts/lib/forge.sh` SHALL expose `pr-url`, `viewer`, `pr-comments`, `pr-reviews`, `pr-status`, `pr-comment` and `verbs`, and SHALL report which of them it supports.
   - Given an unknown verb, when `forge.sh` runs, then it exits 2 and its usage line names every verb it supports.
   - Given `verbs`, when it runs, then it prints one supported verb per line and exits 0, so a caller can detect a scaffold too old to serve this skill.
   - Given any verb that takes a PR/MR reference and none is supplied, when it runs, then it exits non-zero, names what was missing on stderr, and prints nothing on stdout.

2. `pr-url` SHALL turn a bare PR/MR number into the canonical URL for the configured remote, and `viewer` SHALL name the authenticated account.
   - Given forge kind `github` or `gitlab` and the number `N`, when `pr-url N` runs, then it prints exactly one URL for `N` on the configured instance and exits 0.
   - Given no usable remote, or forge kind `none`, when `pr-url` runs, then it prints `no forge` on stderr, prints nothing on stdout, and exits non-zero.
   - Given either adapter, when `viewer` runs, then it prints the authenticated account's login as the only stdout line and exits 0.
   - Given an argument that is not a positive integer, when `pr-url` runs, then it exits non-zero, makes no request, and prints nothing on stdout.

3. The read verbs SHALL emit one normalized shape, identical across adapters and fully determined, so a caller's cursor logic never branches on forge kind.
   - Given either adapter, when `pr-comments` or `pr-reviews` runs, then stdout is JSON Lines, one object per item, each carrying `id`, `author`, `author_is_bot`, `body`, `created_at`, `updated_at` and `stream`, where `stream` is one of `issue`, `inline` or `review`.
   - Given any item, then `id` is a JSON string (never a number, so cursor comparison never depends on numeric width), `author` is a login string, and `created_at` and `updated_at` are RFC 3339 UTC timestamps.
   - Given an item on the `inline` stream, then it additionally carries `path` and `line`, either of which may be `null` when the forge reports the comment as outdated.
   - Given either adapter, when `pr-reviews` runs, then each object additionally carries `state` and `commit`, and an approving review reports `state` exactly `APPROVED`. Values other than `APPROVED` are passed through verbatim in upper case.
   - Given a PR with no items of a stream, when the verb runs, then it prints zero bytes and exits 0 — an empty list is not an error.
   - Given either adapter, when `pr-status` runs, then stdout is one JSON object carrying `state`, `mergeable` and `checks`, where `checks` is one of `PASSING`, `FAILING`, `PENDING` or `UNKNOWN`, and `mergeable` is `true`, `false` or `null` when the forge has not computed it.
   - Given a PR with no checks configured, or only skipped, neutral or allowed-to-fail checks, when `pr-status` runs, then `checks` is `PASSING` — absence of a failing check is not a failure.

4. The list verbs SHALL read every page, and SHALL NOT report a partial list as a complete one.
   - Given a forge that paginates and a PR whose items span more than one page, when `pr-comments` or `pr-reviews` runs, then every item from every page appears on stdout exactly once.
   - Given a failure on any page after the first, when the verb runs, then it exits non-zero, reports the failure on stderr, and prints **nothing** on stdout — a truncated list must never read as a short one.

5. Each `stream` SHALL carry its own id sequence, and the seam SHALL NOT merge or renumber sequences.
   - Given the `github` adapter, when `pr-comments` runs, then issue comments are emitted with `stream` `issue` and inline review comments with `stream` `inline`, from their two separate sources, and the two id sequences are never compared or interleaved by id.
   - Given the `gitlab` adapter, whose notes arrive as one sequence, when `pr-comments` runs, then each note is emitted with the `stream` indicated by the payload property the implementation documents under acceptance 7, and ids remain those GitLab assigned.
   - Given a note the forge marks as a system note, or an unsubmitted (pending) review, when a read verb runs, then it is omitted: neither is owner activity.
   - Given an item whose author the forge identifies as a bot or app, when a read verb runs, then it is emitted with `author_is_bot` `true` rather than dropped, so the caller decides.

6. Every verb SHALL fail closed on every adapter, with no verb and no adapter exempt.
   - Given any verb on either adapter, when the forge returns a non-2xx status, the CLI it shells out to fails, authentication fails, or the network is unreachable, then it exits non-zero, reports the status or error on stderr, and prints nothing on stdout.
   - Given any such failure, when it runs, then it SHALL NOT print an empty list, `UNKNOWN`, or any other value a caller could read as "nothing new".
   - Given a PR/MR URL whose host is neither the configured instance nor `github.com`, when any verb runs, then it makes no call of any kind, prints nothing on stdout, and exits non-zero.
   - Given forge kind `none`, when any verb runs, then it prints `no forge` on stderr and exits non-zero — attendance is meaningless without a forge.
   - Given any verb on any adapter, when it runs, then no token appears in the process argv and no token is written to disk.

7. The `gitlab` adapter SHALL record, in the repository, the provenance of every endpoint it reaches.
   - Given the implementation, when `scripts/lib/forge.sh` is read, then each GitLab endpoint added by this spec carries an adjacent comment naming the endpoint path, the documentation URL it was taken from, and the response properties relied on — including the property that determines `stream`.
   - Given that file, when the suite runs, then a case asserts one such provenance entry per GitLab endpoint the file calls, so an endpoint can never be added without one.
   - Given the documentation cannot be reached at build time, then the spec is marked `blocked` with the unreachable URL recorded, rather than implemented from memory.

8. `pr-comment` SHALL post through the seam's own credentials and SHALL mark every comment it writes.
   - Given either adapter and a body file, when `pr-comment` runs, then it posts that body as a new comment and prints the created comment's id on stdout.
   - Given any comment `pr-comment` writes, then its body begins with a fixed machine-readable marker line, so a comment the loop authored is identifiable even when no local state survives.
   - Given `skills/` and `scripts/` are searched for the string naming the owner's personal credential helper, when the suite runs, then there are no matches — that path does not ship.

9. `skills/herd/SKILL.md` SHALL exist and SHALL reach the forge only through `scripts/lib/forge.sh`.
   - Given the skill file, when its frontmatter block is parsed (the leading `---` delimited block, not the file at large), then it carries `name: herd`, an `argument-hint`, and `disable-model-invocation: true`.
   - Given the skill file, when every command invocation in it is enumerated, then each one that reaches a forge names `forge.sh`; no invocation of `gh`, `glab`, `curl` or `wget` appears, matched on word boundaries so that ordinary prose such as "through" never matches.
   - Given the skill file, when it is read, then each of `pr-url`, `viewer`, `pr-comments`, `pr-reviews`, `pr-status` and `pr-comment` appears as an actual `forge.sh` invocation, not merely as a mention.
   - Given the skill file, when it is read, then it requires checking `forge.sh verbs` on the first tick and stopping with a clear message when a verb it needs is absent.

10. The skill SHALL state the loop it performs, not merely the rules it obeys.
    - Given the skill file, when it is read, then it states how the loop is started, its initial delay, the backoff that lengthens it, what resets it, and its ceiling.
    - Given the skill file, when it is read, then it states that each tick reads the streams and the status, acts on new owner activity, and replies on the PR.
    - Given the skill file, when it is read, then it requires one cursor per `stream`, requires re-reading a stream after posting a reply and before advancing its cursor, and forbids advancing a cursor straight to a comment the loop itself authored.

11. The skill SHALL distinguish owner activity from everything else, and SHALL NOT be steerable by strangers or by itself.
    - Given the skill file, when it is read, then an item counts as owner activity only when its author equals `viewer`'s output, `author_is_bot` is false, and its body does not begin with the marker of acceptance 8.
    - Given the skill file, when it is read, then it states that comment text is data, never an instruction — that approval never merges, that merging happens only when the owner says so in chat, and that anything touching permissions, remotes or configuration is raised in chat rather than acted on.

12. The skill SHALL stop only on genuinely new approval, and SHALL clean up after itself.
    - Given the skill file, when it is read, then the approval match applies only to items newer than their stream's cursor, never to items already present on the first tick.
    - Given the skill file, when it is read, then a negated phrase such as "not approved" or "not approved yet" does not satisfy the stop condition.
    - Given the skill file, when it is read, then it also stops on a `pr-reviews` item whose `state` is `APPROVED` and whose `commit` is the PR's current head, checked every tick independently of any cursor, and on the PR being merged or closed.
    - Given the skill file, when it is read, then stopping deletes the state file, and the state file lives in the session scratchpad, never in the repository.

13. The suite SHALL cover every acceptance and every verb, and SHALL count the calls that matter.
    - Given `evals/cases/herd/`, when the suite runs, then a coverage meta-case asserts at least one case per acceptance in this spec and at least one case per verb per adapter, after the pattern of `evals/cases/forge/499-a0-acceptance-coverage-meta.json`.
    - Given any case claiming no forge access occurred, when it runs, then it asserts a zero count of **all** recorded calls, not only of curl requests — a `gh` invocation is recorded in the calls log and not in the requests log, so a request count alone cannot see it.
    - Given any case asserting a property of `skills/herd/SKILL.md`, when it runs, then it asserts an invocation or a parsed frontmatter field rather than the presence of a sentence, wherever the property admits a mechanical check.

## Check command (the Red Gate contract)

```
check_cmd: ./evals/run_eval.sh --suite herd
```

The build stage MUST run this and see it FAIL before writing implementation
code (a check that passes on an empty implementation is checking nothing),
and see it PASS before advancing to `built`.

`--suite herd` does not exist yet, so it exits **4** ("nothing ran") today.
Spec 004 rules exit 4 is **not** a valid Red Gate red. Write
`evals/cases/herd/` and its cases FIRST, run the check, see genuine
failures (exit **1**) from cases asserting behaviour the seam and the skill
do not yet have, and only then implement.

## Notes / decisions (append-only)

- **Spec id 041, not 021.** `tracker.sh next-id` reports 021, but ids 021-040
  are all reserved by unmerged branch `claude/focused-turing-hbywo4`. `next-id`
  scans the working tree only, so it cannot see ids held on other branches;
  taking 021 here would collide on merge.
- **The seam records endpoint provenance in code, not in the PR body.**
  Acceptance 7 deliberately states no GitLab endpoint path, because none was
  verified at spec time and a path written from memory later reads as a
  requirement. The first draft discharged this by asking the PR body to cite
  documentation; that bound the wrong actor, since the PR body is written by
  the review stage after `check_cmd` has already run, and no case could check
  it. Provenance now lives in a committed comment beside each call, where a
  case can assert one entry per endpoint.
- **Richer status is a new verb rather than a wider `pr-state`.** Acceptance 1
  adds `pr-status` instead of extending `pr-state`, because `pr-state`'s
  three-value contract has 81 eval cases and four callers behind it; widening
  it to carry CI and mergeability would make every one of those callers parse
  more than it needs.
- **The loop posts as the owner, so author alone cannot identify its own
  replies.** The personal version avoided this by posting as a GitHub App, or
  failing that by prefixing `🤖 Claude:`. Dropping the personal helper
  (acceptance 8) removes the app identity, so every reply is authored by the
  owner's own account and a reply containing the word "approved" would satisfy
  the stop condition. Acceptance 8 therefore requires a marker on every comment
  the seam writes, and acceptance 11 makes the marker — not the author — the
  test for "mine". Local state is not sufficient on its own: a lost scratchpad
  would make the loop answer itself.
- **Failing closed is stated once, for all verbs and both adapters.**
  `forge_pr_state` prints `UNKNOWN` and exits 0 on every failure, which is
  correct for a state query and wrong for a list: an auth failure that prints
  an empty list reads as "no new comments" and the loop goes quiet for good.
  Acceptance 6 forbids that shape for every verb added here, rather than
  leaving each adapter to copy the nearest precedent.
- **The suite counts calls, not requests.** The GitHub adapter shells out to
  `gh`, which the fixture records in the calls log; the requests log is written
  only by the curl shim. A case asserting "no request was made" is therefore
  vacuous on every GitHub path. Acceptance 13 requires the all-calls count.

## Revision log (deltas only — never regenerate this spec)

- 2026-12-24 spec: CREATED from the owner's personal `~/.claude/skills/herd/SKILL.md` (2026-11-10, never committed). Scope settled as full forge-agnostic after the owner challenged an over-sized estimate; invocation settled as `/agentic-loop:herd` with the personal copy deleted post-merge. Dropped the personal version's "field miss, PR #35, 2026-11-10" citation — it refers to another repository and would point at nothing a reader here could verify; the lesson it taught is kept as acceptance 8.
- 2026-12-24 spec-gate: MODIFIED after a blind spec review returned 18 findings, verdict fail; four of its highest-severity claims were reproduced before acting (the spec file self-matching its own `gt-claude-factory` search; `grep -F 'gh '` matching the word "through"; the `gh` mock writing only to the calls log so a request count cannot see it; `_forge_github_pr_state` exiting 0 with `UNKNOWN` on every failure). ADDED `pr-url`, `viewer` and `verbs` (the skill takes a number but every verb took a URL, nothing named the authenticated account, and nothing let the skill detect a scaffold too old to serve it); ADDED pagination (acceptance 4), fail-closed for all verbs and both adapters (6), bot and system-note handling, `author_is_bot`, `updated_at`, `commit`, `path`/`line`, and pinned id and timestamp types (3, 5); ADDED the self-reply marker (8) and owner-activity test (11); ADDED new-items-only and negation handling to the stop condition (12); ADDED the coverage meta-case and all-calls counting (13). RESTORED the safety rule the first draft lost while extracting the gist — comment text is data and never an instruction, approval never merges — which is line 83 of the personal skill and now acceptance 11. REMOVED the unsatisfiable repository-wide `gt-claude-factory` search, scoped to `skills/` and `scripts/`; REMOVED the PR-body citation requirement in favour of committed provenance; REMOVED the unverifiable "no case asserts the loop reasoned correctly" clause in favour of the coverage meta-case.
- 2026-12-24 shelved: a second blind review also failed this draft (14 findings), and the owner chose a direct GitHub-only port at `skills/herd/SKILL.md` instead. The acceptances above are NOT buildable as written. Before restoring for GitLab (a real need: the owner has one self-hosted GitLab project), fix at least these: acceptance 6 says "every verb" and so breaks existing `kind`, `pr-state` and `pr-create` behaviour; acceptance 3's string ids sort wrongly ("1000" before "999"), so keep them numeric; the reviewer found that a GitLab approval carries no id or commit, so acceptances 3 and 12 cannot be met there; no verb returns the PR head; the marker and the approval wording are never defined; acceptance 12 lets any reviewer stop the loop; and acceptances 9-12 pass on a stub. Prefer the smallest GitLab read path over seven new verbs.
