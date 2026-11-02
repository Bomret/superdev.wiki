
A scope's Definition of Done is a checklist of acceptance criteria on the epic, gating the pull request.
The checklist fills while the run works. An operator watching implement and review sees which criteria
the run has reached, and an unmet criterion surfaces before review's gate passes.

## Who ticks, and when

A controller ticks each criterion as soon as there is evidence for it, and revisits the checklist at every
later step. The controller is the run's own orchestrating context: the full tier's separate controller, or
the lite tier acting as its own.

- **Tagging.** `/superdev:plan` tags every Definition-of-Done line with the slice id(s) that deliver it,
  or `scope` when no single slice does. The tag decides which criteria a slice's report *can* tick. The
  report decides whether they *do*.
- **Slice merge.** An implementer reads the run's `dod.md`, handed as a path and not inlined. It reports
  each criterion its tag names as met with evidence, not met with a reason, or verifiable only after a
  deploy. The controller ticks a reported-met criterion on both `dod.md` and the anchor's own checklist,
  with the evidence as the note.
- **Run handoff.** The full test suite runs once, and a red result is fixed there before review. The
  controller then settles every scope-level criterion and re-checks the ticks the slices already made.
  It leaves every `docs` criterion unjudged.
- **Review.** Every scope passes `/superdev:review`, whatever its slice types. The final reviewer judges
  every criterion, ticked or not. A broken one is unticked and repaired through the fix loop. A criterion
  a `holds` verdict confirms can be ticked straight from that verdict's own evidence. A `docs` criterion,
  one whose deliverable is `AGENTS.md` text, never holds the review: an unmet one waits for the doc pass.
  A fix cycle that lands commits unticks every ticked `docs` criterion. At `documented` or `submitted`, that untick also records an unresolved entry and sends the run back to `/superdev:document`. At `shipped` or `closed`, it only appears in the review report.
- **Document.** `/superdev:document` re-checks whichever ticks its own commits could touch. It unticks a
  broken one with a note explaining what broke it. It also judges every `docs` criterion that is neither ticked nor `accepted:` after
  its pass, except at `shipped` or `closed`, where it judges none: a true one is ticked with its evidence, and a false one blocks the run until a later doc pass
  makes it true. See [How it works: Criteria the doc pass settles](How-it-works%3A-Criteria-the-doc-pass-settles).
- **Ship and after.** `/superdev:ship` ticks nothing. A criterion still at the verification ceiling, one
  only a deploy can confirm, rides into the pull request as a post-merge checklist.
  `/superdev:verify-ship` then observes the deployed system and ticks those criteria with their
  evidence. `/superdev:wrap-up` refuses to close the anchor while one is neither ticked nor accepted, and
  it closes the anchor once every criterion is settled.

## Why a tick needs a note

A ticked criterion always carries its evidence. An unticked one always carries why it is not met, or
that only a deploy can verify it. A bare tick is invalid. A criterion nobody has judged yet carries no
note at all. The note tells a later reader whether "unticked" means "not reached yet" or "checked and
failed."

## Ticking on every store

Ticking the anchor's own checklist is independent of whatever run-state snapshot a slice-store backend
mirrors. Every backend ticks its anchor's Definition of Done, snapshot-less ones included. Jira publishes no run-state snapshot and ticks its anchor's checklist the same way Codeberg Issues
and GitHub do.

A tick changes the matching checklist line and nothing else in the body. A tick that cannot be written,
because the read fails or no line matches the criterion, leaves the anchor unchanged. The run reports it
once and carries on, because `dod.md` in the run root stays authoritative.

## Why this shape

An implementer's report is the cheapest place to catch an over-claim. The implementer holds the evidence
at the moment it makes the claim. Ticking at plan time from the mapping alone would tick criteria on a
mapping nobody verified. Ticking only at ship would let the review gate pass on an unverified checklist.

