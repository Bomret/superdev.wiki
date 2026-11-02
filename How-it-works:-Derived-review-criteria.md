
A Definition of Done is written by an interview before the code exists. A reviewer who checks the work
against that same list can only find what the list already thought of. superdev has `final-reviewer`
write its own acceptance criteria from the feature's intent before anyone compares them with the
Definition of Done, at two points: while `/superdev:plan` interviews (ADR 0099, ADR 0158), and when
`/superdev:review` reviews a live scope run (ADR 0020). This page covers both derivations, what happens to
a gap, and the ceiling note.

## Why the order matters

A prompt arrives all at once. Text inlined in a dispatch is already read by the time an instruction asks
the agent to derive first, and no instruction undoes that. At review time, `final-reviewer` therefore
gets the Definition of Done as a path, never as text, and states its own list in its response before it
opens the path. At plan time it gets no Definition of Done at all, and the plan does the comparison.

## At plan time

As soon as the interview has settled the problem, the solution shape, and the files the solution
changes, `/superdev:plan` dispatches `final-reviewer` in derive mode in the background. The dispatch
carries the problem statement and solution shape as text, and the paths of the changed files. It carries
no Definition of Done, and the reviewer reads none by any route (INV-0158). The interview continues while
the dispatch runs: the Definition of Done, "in every configuration?", reachability, deploy targets, and
release risk.

The reviewer writes the criteria the feature ought to have, including the failure and boundary cases the
intent implies, and names the failure-mode classes in the changed code. Each item carries a one-line
reason and a lean: `criterion` when the feature is incomplete without it, `non-goal` when leaving it out
is reasonable.

Once the Definition of Done is final and the result has arrived, the plan compares each item with it:
covered, citing the line; a fold into an existing criterion; a new criterion; or a named non-goal in the
epic, which is an exclusion in the lone slice's `spec` on a single-slice plan. It also fixes any line two
careful readers would verify differently. It shows the whole settlement as one proposal and waits for
your explicit confirmation before it decomposes. You can correct any line, and a corrected gap is settled
again the same way. No plan decomposes while a gap stands unsettled. When nothing is left to settle, the
plan says so in one line.

When the result arrived before the Definition of Done was final, you wait for nothing. When it has not
arrived, the plan waits for the dispatch to end.

A change to the problem or the solution shape after the dispatch started gets a new dispatch, and only
the current dispatch's result is settled. A changed file the interview adds later gets the failure-mode
class pass from the plan itself, for that file only. A dispatch that ends without a result, because it
was denied, failed, was stopped, or was lost to a session end, falls back to the plan deriving inline,
and the plan says so.

Every plan runs this pass: a new feature, a single-slice plan, an append, where the dispatched intent is
the extension and the comparison covers the whole amended Definition of Done, and a repair.

## At review time

On a live scope run, `/superdev:review` hands `final-reviewer` the scope anchor's title as the summary
of what was built, and `<run-root>/dod.md` as a path. A summary derived from the diff would be the
artifact describing itself.

The reviewer reads the title and the ledger's slice list, and nothing else. It writes the criteria a
careful reviewer would demand, states them, and only then opens `dod.md` and the diff.

It reports every criterion on its list the Definition of Done does not cover, at the severity the gap
warrants. A missing security criterion is Critical, and a missing nice-to-have is Minor. One exception
holds: a criterion the integrated code already satisfies is a plan-coverage gap, not a code defect, and
is Minor whatever its topic. The Critical and Important bands are reserved for a derived criterion the
code fails.

## What happens to a gap

Review writes no new line into `dod.md`. A plan-coverage gap is fixed in the review fix loop with the
test or drift pin that proves the behavior. A gap an existing test already proves is reported only. A
derived criterion the code fails becomes a deferred finding with a triage record, because the Definition
of Done cannot change mid-run (**How it works: Triage records for deferred findings**). It enters no fix
loop and holds no stage.

The reviewer's list is not a second Definition of Done. The Definition of Done is what the run is
verified against, and the controller ticks it (**How it works: Definition of Done ticks**). The derived
list exists to show what the Definition of Done left out.

## The ceiling note

A criterion can be satisfied, correctly implemented, and still met shallowly, because the work stopped at
the first thing that passed. The ceiling note is one advisory observation about that. It is not a
finding, and nothing is wrong.

The reviewer writes one only when all four gates hold:

1. It names a Definition of Done criterion this review found satisfied, quoted.
2. It names a concrete consequence: who hits it, doing what, and what happens.
3. There is exactly one, the one that costs the most.
4. The review found nothing Critical and nothing Important. Minor findings do not suppress it.

When any gate fails, the report carries no `### Ceiling` section at all. The note never blocks a merge
and never starts a fix cycle.

## Where it does not apply

An ad-hoc range's own `acceptance` text already states its intent. Deriving criteria from it and diffing
against it proves nothing, so an ad-hoc review skips the derivation and the ceiling note.
