This page explains the fix loop behind `/superdev:review` on a live superdev scope. The review checks
the integrated scope branch against the run's Definition of Done and fixes what it finds. It re-reviews
until the verdict is clean or a cap is reached. The same loop shape runs per slice on the full tier.

It also covers the boundary of the loop: which findings leave it as deferred findings, which defects it
records and does not chase, and what guards shipped prose against drift outside any review.

## What the review checks

The review starts with the focused command from `docs/agents/verification.md`, run over the files the
scope changed. It records no suite result. A red result is a Critical finding in its own right. When the
scope changes no file, the repository records no focused command, or the focused command is the same as the
full one, the review runs no test at its entry, says why, and continues. The full suite runs later, once.

It then dispatches `final-reviewer`, with the scope anchor's title and the path to `dod.md`. The
reviewer reads the whole scope branch on every dispatch, each re-review after a fix cycle included. A
full-tier slice re-review reads only its fix cycle's changes, so this review is the one that reads the
whole branch again (ADR 0137). The reviewer
derives acceptance criteria from the title first and only then reads the plan's, which
**How it works: Derived review criteria** covers. It returns a verdict for every `dod.md` line: holds,
broken, or ceiling. It reviews the code adversarially on five axes: correctness, consistency, whole-scope
brevity, security, and performance. The review checklist gives it named lenses: anti-patterns such as a
weakened test net or a drive-by change, design smells, vulnerability classes, a reuse audit, and
consistency across slices. Except on a full-tier scope whose every slice is `behavior`,
`simplicity-reviewer` also runs on the entry review. The controller warrants each cut it recommends only
when the cut honours the rules your repository documents for itself, and names each cut it declines with
the rule the cut would break. Each warranted cut joins the findings as a Minor finding (ADR 0228). A
re-review gets no over-engineering pass, so a cut never starts the next cycle.

Findings are sorted into Critical, Important, and Minor. A `dod.md` line the reviewer calls broken is a
Critical finding, and the controller unticks it with a note before anything is fixed. A line it calls
ceiling is left as it stands: no work on the branch can close it (**How it works: Verification
ceiling**).

## How findings are fixed

An attended review reports first, then asks once, with three options: fix every finding, fix only the
Critical and Important findings, or fix none. Fix every finding includes the warranted cuts, and fix only
the Critical and Important findings leaves them out. A set of warranted cuts alone still asks. When the findings include an unmet criterion, the same
question also offers to accept it as unmet with your reason (**How it works: Definition of Done
ticks**). An unattended review fixes every finding, warranted cuts included, without asking.

Each cycle dispatches one `implementer` with the complete list of findings the chosen option covers, and
hands it the scope checkout as its working directory and the scope's base branch, from which the
implementer computes the scope's range base. A finding that names failing behaviour gets a RED
test that reproduces it first. A finding whose cause is not yet established runs the diagnosis loop
first. A finding that names no failing behaviour, such as style or naming, takes no RED test, and the
re-review verifies it by reading. Inside a cycle, only the focused test command runs, over the commits
that cycle landed. Where those commits change both a test file and another file, the controller also runs a
fail-to-pass run over them. The reviewer finds a cycle's commits through the run trace
(**How it works: Fail-to-pass run**). That run is no suite run and records no suite
result. The re-review then runs over the result.

When the verdict first comes back clean, a clean first verdict included, the full suite runs once. That
run is the scope's one full-suite run and the gate the stage advances on. It reuses a green record the tip
still earns. When the last record is a red whole-repo run, it runs the configured whole-repo command in
place of the full one. A red result there is a Critical finding again. It opens a fix cycle that counts
toward the cap, so the loop needs no bound of its own. A run that never finished leaves the stage where it
was, and the next review runs it again.

The cap is three cycles in total, whatever drove each one. A cycle can also be the controller's own fail-to-pass
run, which answers a Missing fail-to-pass run finding with no implementer dispatched. In `/superdev:review`, that run
and the re-review after it count as one cycle where the run prints `pass-to-pass` and no implementer fix is dispatched
before that re-review. The per-slice loop of the full tier states the same count with no
condition on the outcome the run prints. In both, a fix dispatched before the same re-review joins them in that cycle. At the cap, a remainder of only Minor findings
advances the stage, and the review's report is their only record. A remainder whose only Critical or
Important findings are Missing RED, Pass-to-pass, or Missing fail-to-pass run advances too, and the report
names each. A remaining Critical or Important finding of another kind, a broken criterion, or a red suite
stops the run, even where one of those three findings remains beside it: the review writes an unresolved defect and
leaves the stage where it is. Its last message prints `Blocked:` with `/superdev:review <scope-slug>`, the
command that resumes the run. A declined ask-once with such a finding standing stops the same way. **How it works: Unresolved defects** covers that record and how a later
clean verdict clears it. An unattended run blocks the scope anchor at that point.

On a clean verdict, the controller re-ticks the criteria the fix implementer reported met, clears any
standing unresolved defect, writes the stage, and prints `/superdev:document`. A fix cycle that landed
commits also clears the lite tier's inline-doc-pass record, so the next doc pass runs the writer again.

## The per-slice loop on the full tier

On the full tier, each `behavior` slice gets its own review before it merges. The over-engineering
review runs beside the slice's first review, over the same tip. Each cut the controller warrants joins
the fix list as a Minor finding, and the controller names each cut it declines with the rule the cut
would break (ADR 0138). A first review with no finding and no warranted cut merges the slice with no
fix cycle. The `slice-reviewer`
checks the slice against its specification and re-runs the suite. It settles its verdict before it reads the
implementer's progress log, and reading the log can only add findings or raise their severity.
**How it works: Blind slice review** covers that order. Any finding outside the deferred ones
starts a fix cycle, with the same one-dispatch, complete-list, and RED-test rules, and the same cap of
three. The controller's own fail-to-pass run counts toward that cap as it does above. This loop never asks. At the cap, a remaining Critical or Important finding marks the slice
`blocked` and escalates, unless the only such findings are Missing RED, Pass-to-pass, or Missing
fail-to-pass run. A remainder of only Minor findings and cuts, or of only those three, lets the slice merge.
No implementer runs on a slice after its last review, so every cut lands in a reviewed fix cycle.

## What leaves the loop

The fix loop changes how the code meets the Definition of Done. A finding whose remedy would add a
capability the Definition of Done never named leaves the loop as a **deferred finding**. The review
creates a triage record in the slice store, writes a ledger bullet carrying the record's reference, and
reports it under `### Deferred to a plan`. **How it works: Triage records for deferred findings** covers
that record. Severity does not move the boundary: a Minor finding with such a remedy is deferred too.

A **guard-rail remedy** stays in the loop (ADR 0097, ADR 0153). It extends what exists, in one of three
shapes:

- A case in an existing test suite.
- A case or row for an existing drift check.
- A prose fix that makes shipped text agree with a rule the repository already states.

A remedy that builds a new scanner, check family, hook, or script verb is still deferred. So is one that
changes what a plugin user can observe. A criterion the reviewer derives that the Definition of Done
lacks, and that the code already meets, is a plan-coverage gap. The loop fixes it with the guard-rail
remedy that proves the behaviour, and writes no new `dod.md` line.

A deferred finding holds no stage and starts no fix cycle. A verdict whose only remaining findings are
deferred counts as clean. The bullet stays on the ledger until `/superdev:submit-pr` copies it into the
pull request body.

An **observation** is a defect the scope did not cause and no slice covers. The controller records it as a
triage record the moment it meets it, and it never joins the fix list. A failing test in the suite run is not an
observation: it is a Critical finding and joins the fix list, even where the scope did not cause it. A triage
record for it may sit beside its fix, never in its place.

## The drift net

A fix loop catches what a review reads. Some drift reaches no review: a fact restated in prose goes stale
when its source changes, and a claim about the Claude Code platform has no source in the repository. The
pieces that catch that class sit outside the loop:

- The documentation convention states a fact once, in its owning place, and every other document links
  there instead of restating it.
- `/superdev:document audit` reads the whole doc tree cold with `doc-reader` before any writer edits, and
  grounds every claim against the repository.
- `doc-reader` verifies a load-bearing platform or third-party claim against official sources, and tags
  one it cannot verify `unverified:`, ranked with the false claims.
- In the superdev repository itself, the maintainer-only `drift-check` runs under `bun run test`. It
  checks mechanical facts, such as a link or section that resolves and an ADR number that is unique, and
  it fails on forbidden forms in shipped prose. It never checks how a clause is worded, so two documents
  that state one rule differently are a finding for review (ADR 0153). The `model-explicit` suite fails
  when a subagent is added without model-guard coverage.

## What is not included

The loop never fixes a defect the scope did not cause. It batches no triage records, carries no reviewer
effort tag, and adds no Definition of Done line during a review. Ceiling notes gate nothing. On an ad-hoc range, with no run behind it, a Critical or Important finding goes to
`/superdev:plan` and then `/superdev:implement`. A remainder of only Minor findings can be fixed inline
instead, after one yes (**How it works: Ad-hoc review fixes Minors inline**).
