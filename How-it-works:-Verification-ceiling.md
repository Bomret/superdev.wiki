## The problem

A Definition of Done is prose an agent reads as an instruction. When a criterion describes something only
a running system shows — an address on an interface after a converge, a file's contents on a host — an
agent told to "verify the items yourself" reads that as authorization to create the conditions that make
it verifiable. On one observed run it did: it deployed the scope branch to production during implement,
during review, and again during ship, all before the pull request existed.

A second cost came from the same place. A criterion naming a test command (`` `./test/run.sh` is green. ``)
made `/superdev:ship` run the whole suite again after `/superdev:review` had run it, on a chain designed to
carry one full-suite run.

Both follow from the Definition of Done doing two jobs at once: describing the feature, and instructing
the chain.

## What superdev does

**Verification observes. It changes no system outside the repository (INV-0006).** Every chain surface
that verifies a Definition-of-Done criterion carries that bound: `final-reviewer` and `implementer`
themselves, the `/superdev:review` and `/superdev:implement` commands that dispatch them,
`/superdev:document`'s own re-check of the ticks its commits could touch, run handoff and its own handoff
pass, and `references/dod-ticks.md`, which states the rule the rest follow. **`/superdev:ship` verifies
nothing** — it ticks nothing, and only copies whatever criterion still sits at the ceiling into the pull
request. An item that needs a deploy, a migration, or any other outward-facing change to verify stays
unticked, with a note naming what it needs.

**A criterion states a requirement, not a procedure.** `/superdev:plan` writes no criterion naming a
command superdev runs to verify it. The `Reachable:` criterion keeps naming a command, because it names
the entrance a user reaches the feature through — never a verification step.

**The interview flags a live-system criterion when you write it.** `/superdev:plan` surfaces a criterion
verifiable only on a running system, names the pre-merge deploy it would force, and offers to keep it out
of the branch-verifiable set.

**The review reads the suite result rather than ship re-running it.** A criterion naming the test suite
is judged at `/superdev:review` against the scope's one full-suite run, the review's exit run — never
re-run at ship.

## What this means for you

A pull request can now arrive with unticked criteria as its normal state, each carrying a note. That is
the honest report of a feature whose acceptance lives partly on a system superdev is not allowed to touch.
Read the note, verify those criteria after merge, and treat an unticked box without a note as the defect.
Any criterion still sitting at the ceiling when `/superdev:ship` runs rides into the pull request as a
post-merge checklist.

If your Definition of Done describes infrastructure, expect `/superdev:plan` to ask about it during the
interview rather than at ship time.
