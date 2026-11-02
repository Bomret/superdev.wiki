
A passing test proves little when the test could not have failed. superdev checks that the tests a change adds or edits fail when the change is taken away. That check is the **fail-to-pass run**.

## Why it exists

A test-first slice shows a failing run before the implementation that makes it pass, and the run trace records that order (**How it works: The run trace**). The trace accepts a failing run for any reason, though. It never runs the new tests against the code as it stood before the change. A test can pass on the exact regression it was written for, and every reading gate can miss it. The fail-to-pass run closes that gap with a measurement.

## What it does

The `scope.js fail-to-pass <base>..<tip>` verb runs the tests the change's paths select twice. Both runs happen in a throwaway worktree detached at `<tip>`.

1. The first run uses the changed code. The tests must pass.
2. The verb then clears everything the first run left, and puts every changed file outside the test files back as it stood at `<base>`.
3. The second run uses the same command. The tests must fail.

The outcome comes from both runs:

- **`fail-to-pass`.** The tests passed with the change and failed without it. They discriminate.
- **`pass-to-pass`.** The tests passed both times. They do not exercise what the change did.
- **`unknown`.** The run could not judge. Either the tests did not pass against the changed code, or the second run outlasted its bound or ended by a signal, or a run's test command could not start. A run that could not start, for example because its `{paths}` list was past the system's argument size limit, names the failure in its reason as `start-failed:<code>`. The bound is ten times the first run's duration or 10 seconds, whichever is larger, because code that lacks the feature can hang. The floor keeps a test command that finishes in milliseconds from losing its verdict to the delays a busy machine adds. Set `SUPERDEV_FAIL_TO_PASS_FLOOR_MS` to a positive number of milliseconds to change the floor.

The verb reads exit statuses only, and it removes its worktree when it ends. Your working tree is never touched. Inside a run, the verb appends one `fail-to-pass` line to the run trace. That line counts as no test run, so it satisfies no Missing RED step and moves no suite record.

## Where you meet it

The controller runs the verb wherever a change that touches both a test file and another file is complete:

- On the full tier, before `slice-reviewer` reads a `behavior` slice, and after each fix cycle of that slice.
- On the lite tier, before the controller records a `behavior` slice as merged with its commit range.
- After each fix cycle in `/superdev:review`.

A change that touches only test files has nothing to put back. A change whose test-file changes are all deletions, such as a cut that removes code together with its tests, has no test of its own to run. The verb refuses either range, and neither needs a run or draws a finding (ADR 0196).

The reviewer that reads the trace next applies two Important findings:

- **Pass-to-pass.** The latest outcome line reads `pass-to-pass`. A fix that strengthens the test closes the finding once a `fail-to-pass` outcome over a range from the original change's base to the current tip is recorded.
- **Missing fail-to-pass run.** The change touches a test file and another file, and the trace holds no outcome line over its range. The controller answers it by running the verb itself, without dispatching an implementer.

Both findings take the 3-cycle fix cap. At the cap, a remainder of only these findings proceeds, and the final report names each one with its slice. Any of them beside a Critical or Important finding of another kind blocks.

Some Pass-to-pass findings no fix can close. The reviewer marks such a finding **unclosable**, with its case and reason, in exactly three cases:

- **(a)** The change's behavior lies wholly in test files, so the put-back carries none of it.
- **(b)** A test pins existing behavior on purpose, so it passes before the change by design.
- **(c)** The change's edits outside the test files preserve behavior: they restructure or remove code and add none, as a refactor does, or a cut that removes code together with its tests. The reason names, for each such file, what was restructured or removed and why no behavior changed. A file that adds behavior rules the case out.

A mark names exactly one case, and a change whose edits outside the test files only restructure or remove code is case (c), whatever its test's intent.

An unclosable finding stays Important, but it never enters a fix list or the review's question about which findings to fix. The slice or scope proceeds with it at once, before the cap, attended or unattended. No fix cycle runs when nothing else is left to fix. Beside another Critical or Important finding, cycles fix the others only, and at the cap the others decide. The reviewer judges the mark again at every review, so a later change that adds behavior outside the test files makes the finding closable again. A review that continues after a Minor-only fix cycle restates each unclosable finding of its last verdict, so such a cycle never drops one. An implementer's claim of a case is input the reviewer checks, never a verdict it adopts (ADR 0193, ADR 0196).

The controller answers a Missing fail-to-pass run finding by running the verb itself, and the answer dispatches no implementer. Where no implementer fix is dispatched before the re-review after the answer, the full tier counts both as one of the 3 cycles. `/superdev:review` applies the same count only where the run prints `pass-to-pass`. A fix dispatched before the same re-review joins the answer and the re-review in one cycle. A loop of counted answers reaches the cap.

A reviewer reads a fix cycle's change from the run trace, because a fix cycle in `/superdev:review` records no range of its own. The cycle's window runs from its implementer's `dispatch` line to the first `dispatch` line after that implementer ends, whatever the agent type or slice. A dispatch that ends with no `dispatch-end` line, because it was denied, failed, or interrupted, closes its window at the next `dispatch` line. The reviewer takes the cycle's commits from the scope branch's first-parent chain. The base commits a merge brings in belong to no cycle, and neither does the merge commit.

Only `edit` lines count as change events. A slice or a cycle with no `edit` line draws neither finding, and the review report names the gap. A `run` or `ledger` line is no change, even one written after the trace began for a slice whose edits came earlier. A run with no trace and a repository with no test command draw neither finding either.

An `unknown` outcome draws no finding and starts no fix cycle. The review report names it with its reason. The first `unknown` of a scope run that no exemption covers also becomes an observation, a triage record that names the gap, because the verb could not judge that repository's tests in a throwaway worktree. A run killed at its bound can be a timing artifact: a test that waits out a per-test timeout can outlast the bound.

An `unknown` that a failure the scope caused produces earns no observation. A slice cut after a break between two slices inherits the failing test, and its control failure also shows at the slice's base. The observation then goes to the first `unknown` that is not of this kind, whether or not the verb's own message names it the first.

## How to configure it

The verb needs no configuration of its own. It reads `docs/agents/verification.md` at `<tip>`: the test command and the `## Test paths` list that classifies a file as a test.

It runs the focused command over every path the change touched where that command carries `{paths}`. It runs the full command otherwise, because a fixed-subset or self-detecting focused command may not collect the change's tests in a clean worktree. **Guide: Scope the test runs** covers both commands. A suite that outlasts the Bash tool's time limit runs the verb in the background, and the controller waits for its end before it reads the outcome.

## Limits

- The run reads exit statuses only. A test of a symbol the change introduces fails before the change in every language, so it reads `fail-to-pass` whether or not its assertions discriminate. The review checklist's **Tautological test** entry covers that case by reading.
- The grain is the whole change. A weak test beside a discriminating one reads `fail-to-pass`.
- A test that lives inside a production file is not a test-path file, so the run never sees it.
- With no test command configured, the verb runs nothing and exits with status 2.


