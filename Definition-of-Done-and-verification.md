A scope's Definition of Done is a checklist of acceptance criteria on the scope anchor. It gates the pull
request, and it fills while the run works: an operator watching implement and review sees which criteria
the run has reached, and an unmet criterion surfaces before review's gate passes. This page covers who ticks
a criterion and when, what a verification step may touch, and the criteria the doc pass settles instead of
the review.

## A criterion states a requirement

A Definition of Done is prose an agent reads as an instruction, so superdev keeps it to describing the
feature. `/superdev:plan` writes no criterion naming a command superdev runs to verify it. The `Reachable:`
criterion still names a command, because it names the entrance a user reaches the feature through, not a
verification step.

`/superdev:plan` tags every criterion with the slice ids that deliver it, `scope` when no single slice does,
or `docs` when its deliverable is `AGENTS.md` text. The tag decides which criteria a slice's report *can*
tick. The report decides whether they *do*. On an epic that several repositories share, a `scope` or `docs`
tag names the owning repository's component, as in `scope (Billing API)`, so each repository settles only
its own lines ([Scope runs](https://github.com/Bomret/superdev/wiki/Scope-runs), *One feature across repositories*).

## Who ticks, and when

A controller ticks a criterion as soon as there is evidence for it, and revisits the checklist at every later
step. The controller is the run's orchestrating context: the full tier's separate controller, or the lite
tier acting as its own. The run root's `dod.md` is authoritative.

- **Slice merge.** An implementer reads the run's `dod.md`, handed as a path. It reports each criterion its
  tag names as met with evidence, not met with a reason, or verifiable only after a deploy. The controller
  ticks a reported-met criterion on `dod.md`, with the evidence as the note. A criterion several slices share
  ticks only when the last of them merges.
- **Run handoff.** The controller settles every `scope` criterion and re-checks the ticks the slices made. It
  leaves every `docs` criterion unjudged, and it runs no test suite.
- **Review.** Every scope passes `/superdev:review`. The review copies the ticks from `dod.md` onto the
  anchor's own checklist, and the final reviewer judges every criterion, ticked or not. A broken one is
  unticked and repaired through the fix loop. A `holds` verdict can tick a criterion straight from its own
  evidence. When the final reviewer's criterion question reaches you, *holds, I checked* writes a `met:` note
  carrying your own observation and the date, as `(operator, <date>)`, and an answer with no observation is asked
  again. Later passes judge such a line as holding unless the branch shows the criterion failing. A criterion that names the test suite is judged without a review run: the review
  starts no full-suite run, and `/superdev:ship` takes the scope's full-suite evidence.
- **Document.** `/superdev:document` re-checks the ticks its own commits could touch, unticks a broken one
  with a note, and settles every open `docs` criterion (see below).
- **Ship and after.** `/superdev:ship` ticks nothing. A criterion still at the verification ceiling rides
  into the pull request as a post-merge checklist. `/superdev:verify-ship` then observes the deployed system
  and ticks those criteria with their evidence. `/superdev:wrap-up` refuses to close the anchor while a
  criterion is still open (see below), and the ledger refuses the `closed` stage over any open line, naming each line
  and `/superdev:verify-ship`. No option overrides the refusal. A run root with no `dod.md` closes on the anchor
  wrap-up already checked.

**Every tick carries a note.** A ticked criterion carries its evidence. An unticked one carries why it is not
met, or that only a deploy can verify it. A criterion nobody has judged yet carries no note. The note tells a
later reader whether "unticked" means "not reached yet" or "checked and failed."

**The note decides whether a criterion is settled, not the checkbox.** A criterion noted `met:` or
`accepted:` is settled. Every other criterion is open: one noted `not met:` or `ceiling:`, and one with no note
at all, a bare `[x]` included. Every command applies this one rule, so `/superdev:verify-ship` observes exactly
the criteria `/superdev:wrap-up` calls open, and the two never send a run back and forth. A box that disagrees
with its note, from a hand edit or an older run, costs one more observation before wrap-up and nothing else.
Before the merge, a `ceiling:` or `accepted:` criterion holds no stage: review, run handoff, and
`/superdev:submit-pr` let the run advance past it, and the `ceiling:` one stays open for `/superdev:verify-ship`.

**Every slice store takes the ticks.** The anchor's checklist is ticked whether or not the store mirrors a
run-state snapshot, so Jira, Codeberg Issues, and GitHub all show the same checklist. A tick changes the
matching checklist line and nothing else in the body. A tick that cannot be written leaves the anchor
unchanged: the run reports it once and carries on, because `dod.md` stays authoritative.

**Why the report decides.** An implementer's report is the cheapest place to catch an over-claim, because the
implementer holds the evidence at the moment it makes the claim. Ticking at plan time from the tags alone
would tick criteria nobody verified. Ticking only at ship would let the review gate pass on an unverified
checklist.

## The verification ceiling

**Verification observes. It changes no system outside the repository (INV-0006).** Every chain step that
verifies a criterion carries that bound: the implementer, the final reviewer, run handoff, and
`/superdev:document`'s re-check. A criterion that needs a deploy, a migration, or any other outward-facing
change to verify stays unticked, with a note naming what it needs. That is its **ceiling** verdict.

The bound exists because an agent told to "verify the items yourself" can read that as permission to create
the conditions that make a criterion verifiable. On one observed run, an agent deployed the scope branch to
production during implement, during review, and again during ship, all before the pull request existed.

**A verify skill's own app instance counts as inside.** When your repository names a verify skill, the
implementer, and a fixer that follows it, starts your app for its own checkout to observe its change. That instance, with the state it alone
owns, is inside the ceiling. State shared with your main checkout or with a third-party service is outside, and
the implementer skips any step that would reach it.

**The interview flags a live-system criterion when you write it.** `/superdev:plan` surfaces a criterion only
a running system can show, names the pre-merge deploy it would force, and offers to keep it out of the
branch-verifiable set.

**What this means for you.** A pull request can arrive with unticked criteria as its normal state, each one
carrying a note. That is the honest report of a feature whose acceptance lives partly on a system superdev
does not touch. Read the note and verify those criteria after the merge, with `/superdev:verify-ship`. An
unticked box without a note is the defect.

## Observing the running app

Green tests do not show that a feature works for its user. A repository can name a **verify skill**: its own
Claude Code skill, conventionally `.claude/skills/verify/SKILL.md`, that states how to start, drive, inspect,
and stop its app. `docs/agents/verification.md`'s `## Verify skill` section records its path, or `none`.

- **Where you meet it.** `/superdev:setup` asks whether your repository has a runnable surface. On a yes it
  drafts the skill from your manifests, marks each step it cannot detect `TODO`, and writes it only once you
  confirm. It replaces an existing skill only after it shows a diff and you confirm, never silently. It warns until you commit the file and land it on the remote base branch before `/superdev:implement`, because a local-only commit never reaches the scopetree. Setup runs no step of
  the skill.
- **What the builder does with it.** On a `behavior` slice, the implementer, or the controller building inline,
  reads the skill by its path and follows it against its own change before it reports. It runs the skill's stop
  step before its start step, so an instance an ended run left in that checkout stops first, and again on every
  exit. It leaves the tracked tree clean, and never prints or commits a secret. Its self-check quotes
  what it observed per acceptance item. An observation that contradicts an item leaves the item uncovered.
- **What a fixer does with it.** The scope review's fix and the Minor sweep's fix follow the same skill when a
  finding's fix is not mechanical and changes code outside the test paths and outside documentation, because that change can outdate what
  the builder observed. The skill's stop step succeeds when no instance runs and acts on its own checkout's
  instance alone.
- **What the reviewer does with it.** The slice reviewer reads those observations as a claim against the diff,
  and flags a missing one. It never runs the app itself.
- **Why a skill, not a section.** The skill stays usable outside superdev: you run it yourself as `/verify`. A repository's `.claude/skills/verify/SKILL.md` replaces Claude Code's bundled `/verify` (Claude Code skills docs, checked 2026-11-23).
  It carries `disable-model-invocation: true`, so no session starts your app unasked.

With `none`, or no section, nothing changes.

## Criteria the doc pass settles

Some criteria describe `AGENTS.md` text: a rule the docs must state, or a section that must name a new
command. On the `full` tier, slice implementers never edit the `AGENTS.md` hierarchy, and the doc pass
reconciles it once, after the scope review. Such a criterion carries the `docs` tag, and the doc pass
settles it instead of the review.

- `/superdev:plan` tags `docs` on every criterion whose deliverable is `AGENTS.md` text that describes the
  scope's code. A criterion that mixes such text with code is split in two. A criterion a `docs` slice
  delivers, such as a restructuring of the hierarchy, keeps that slice's tag.
- `/superdev:review` never stops on an unmet `docs` criterion. The reviewer reports it with the `doc pass`
  verdict, which is no finding and starts no fix cycle. A `docs` criterion that already holds is ticked.
- `/superdev:document` aims its pass at every open `docs` criterion, whatever its box shows, then
  judges each one. The lite tier's inline doc pass takes the same targets. A true criterion is ticked with
  its evidence. A criterion still false after one targeted fix round stays unticked with a note and blocks
  the run, and the next command is `/superdev:document` again. Only an attended operator writes or removes
  `accepted:`.
- A review fix that lands commits unticks every ticked `docs` criterion, because those commits may have made
  the text stale. Before the run reaches `documented`, the next doc pass judges it again. At `documented` or
  `submitted`, no doc pass follows in the chain, so the untick also records an unresolved entry and sends the
  run back to `/superdev:document`.
- Once the run is `shipped` or `closed`, `/superdev:document` judges no `docs` criterion. It names each
  open one in its report.

Knowledge-base criteria keep the `ceiling` verdict: the doc pass only stages pages, and
`/superdev:verify-ship` checks them once `/superdev:publish-kb` has published them.
