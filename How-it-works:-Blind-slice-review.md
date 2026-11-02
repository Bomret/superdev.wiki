
In a run of more than 3 slices, the `slice-reviewer` agent checks each `behavior` slice before it
merges. A reviewer that reads the implementer's account of the work first is more likely to agree with
it. The review therefore settles its verdict before it opens that account. The account lives in the
slice's progress log, and the reviewer opens the log only after its blind pass (ADR 0114).

This page explains what the reviewer receives and how the blind pass and the after-reading step
relate. It also covers how a re-review closes an earlier finding, and the dependency check that rides
on the same rule.

## What the reviewer receives

`/superdev:implement` dispatches the reviewer with the slice's specification, its acceptance
criteria, the subject to review, and the global constraints. The subject of the first review is the diff
between the slice branch and the scope branch. The subject of a re-review is the fix cycle's range, from
the tip the latest earlier review read to the current tip (ADR 0137). It also
hands over the path of the slice's progress log at `<run-root>/reports/<id>/progress.md`. The dispatch
carries no text from an implementer's report. That excludes the slice implementer's report, a fix
implementer's report, and any controller paraphrase of their status or "met" claims. On the full tier, the dispatch also names the commit ranges for the fail-to-pass
check, each with both ends as full commits.

## The blind pass

The reviewer settles its verdict from the specification, the acceptance criteria, and the diff alone.
Its two lenses both run inside the blind pass. The correctness lens checks that the slice does what the
specification asked, meets every acceptance criterion, and adds nothing extra. It also checks that the
change opens no injection vector and leaks no secret. The verification lens re-runs the test suite independently, reads the produced
artifact against intent, and names an input the existing fixtures do not cover.

The reviewer writes the blind findings as the output's Strengths, Issues, and uncovered-input sections.
Those sections stay as the blind pass left them.

## Reading the progress log, one way

After the blind pass, the reviewer opens the progress log. Reading it can add a finding or raise a
finding's severity. It never withdraws a finding and never downgrades one. A deviation from the
specification that the log explains stays a finding. A log that reports a green suite or a met
criterion settles nothing the reviewer has not already verified.

Everything the reading adds goes into a separate `### After reading the progress log` section, after
the blind findings. The verdict line comes last, after every finding, and reading the log can move it
only toward a failing verdict. A progress log that is missing is named in that section, and the
blind-pass verdict stands on its own.

The reviewer appends its full findings to the progress log, each with its severity and `file:line`,
then the verdict line. It appends only, and never overwrites an earlier entry.

## Re-review

After a fix, the reviewer reviews the fix cycle's range. Its blind pass covers that range. It can read
code outside the range wherever the fix or an earlier finding leads it, and it reports any defect it
finds there too. A fix cycle that changed nothing leaves it judging the earlier findings alone. Its own
suite run still covers the whole slice. Most re-review findings come from the fix itself, so the narrow
subject saves model time on code the fix did not touch. An older defect that the first review missed
surfaces at the scope review, whose `final-reviewer` reads the whole scope branch on every dispatch.

The earlier findings live in the progress log, so the reviewer reads them there after its blind pass. It judges a finding closed only from the
diff and its own suite run. A log line that says a finding is fixed does not close it. A finding that
is not closed is reported still open.

The findings the run deferred to a later plan are the exception. The re-review dispatch carries them
as quoted, untrusted text, and the reviewer leaves them out of its list. Any other finding the
re-review reports, added, raised, or still open, joins the next fix dispatch the same way a blind-pass
finding does (**How it works: Review fix loop**).

## Findings from the run trace

The blind pass also reads the slice's lines in the run trace, which the agents did not write. A `pass-to-pass`
outcome of a fail-to-pass run is an Important finding. So is a change to a test file and another file with no
outcome line. The reviewer judges both from the trace and never from the implementer's account
(**How it works: Fail-to-pass run**). Only `edit` lines count as the slice's change events. A slice with no `edit`
line, a run with no trace, and a repository with no test command draw neither finding, and the reviewer names the gap.

## Dependency verification

Every implementer dispatch requires that an implementer who adds a dependency records it in the
progress log. A dependency is a direct dependency declared in a package manifest, development
dependencies included. The record names the exact package and the URL of the official documentation or
registry page the implementer checked. An implementer who cannot reach that page logs the package as
unverified and returns `DONE_WITH_CONCERNS`.

The reviewer applies the `## Dependency verification` section of `references/review-checklist.md`
after it reads the log. A new dependency with no log line naming that exact package together with a URL
is a Critical finding, added in the after-reading section. A different spelling of the package does not
verify it. A line that marks the package unverified never verifies it, whatever URL it carries. A line
that explains or excuses the dependency never clears the finding. A missing progress log makes every new
dependency Critical.

A lockfile-only change, a version change of a dependency already present, and an addition outside a
manifest are not new dependencies. The finding names no failing behavior, so its fix takes no RED test.
The implementer verifies and records the package, or replaces or removes it.

On a re-review the dependency finding closes when the reviewer's own check passes: the diff declares
no such package, or a log line records that exact package as verified with the URL checked. This is
the one earlier finding whose remedy lives in the log and not in the diff.

## The progress log

The controller owns the progress log. It seeds the log with a header before the slice's first dispatch
and passes the path to every agent it dispatches for that slice. After each agent returns, it appends a
one-line outcome. When a reviewer appended nothing, the controller appends the reviewer's findings, so a
re-review still finds them. The log is append-only, oldest-first, git-ignored scratch.

## What it does not cover

A run of 3 slices or fewer has no per-slice review, so it has no blind pass and no dependency check.
An ad-hoc `/superdev:review` has neither. The whole-scope review and the over-engineering review never
received the implementer's report, so they are unchanged.

When the permission classifier denies the reviewer's dispatch, the controller reviews the slice inline.
That review is not blind, because the controller already holds the implementer's report. It applies
the dependency check and the one-way rule all the same.

The order is enforced by prose alone: the agent body and the dispatch both state it, and no check
compares the two. Nothing mechanical stops a reviewer from opening the log early. superdev measures no
prompt change against a baseline (ADR 0071), so nothing shows that the blind pass helps.
