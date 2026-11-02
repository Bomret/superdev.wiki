superdev records what happened during a run in a file, `<run-root>/trace.log`. Hooks and `scope.js`
write it. No agent does, so a reviewer can trust it as evidence of the order in which work happened,
where the progress log is only the agents' own account.

Each run has its own trace. When a new run starts under a label whose earlier run is closed, `scope.js init`
moves the earlier `trace.log` aside to `trace-closed-<date>.log`, beside the earlier ledger, so a reviewer reads
only the new run's evidence.

## Why it exists

A test-first slice should show a failing test before the implementation that makes it pass. An agent's
own report cannot prove that order. The trace records it from outside the agent.

## What it records

One line per event. Each line names its slice, or `scope`, and its agent.

- **File edits**, through the edit tools or a shell write (redirect, `tee`, `sed -i`, `cp`, `mv`,
  `install`, `git apply`). Each edit is classed as a test or an implementation. Text inside quotes is
  never read as a write target. A write behind a wrapper such as `sudo -E`, `env -i`, `nice -n 5`,
  `command -p`, or `rtk` records as the bare write does, and `sudo -e` records the files it edits. A word
  the shell expands, such as a variable, a glob, or a brace expansion, is never read as a path.
- **Test runs**, with the outcome and the commit. A run through `scope.js test` records the command's own
  exit status, also when it runs in the background or behind a pipe. A run the hook only sees in a Bash
  command records `unknown` when a pipe or a later command hides its exit status, and `unknown` is not a
  failing run. The hook resolves a Bash command's paths from the directory the command started in, so a
  leading `cd` counts once. A command that only reads test files, such as `grep`, `sort`, `tr`, or a `for`
  loop over them, records no run. A run lists only paths that name an existing file or directory; a
  runner node id such as `tests/a.py::test_x` counts by its file part.
- **Fail-to-pass outcomes.** `scope.js fail-to-pass` appends one line with the range, the outcome, and a
  reason. The line is no test run, so it satisfies no Missing RED step (**How it works: Fail-to-pass run**).
- **Reverts and restores** of files.
- **Subagent dispatches** and their ends, in the foreground and the background. Every dispatch gets
  exactly one end, which names how it ended: `completed`, `failed`, `denied` (refused in auto mode),
  `stopped` (ended with `TaskStop`), `unknown`, or `session-end`. `unknown` means no event reported the
  end, so the trace ends the dispatch at the main session's next turn boundary. `session-end` means the
  session ended while the dispatch ran.
  A `SendMessage` that resumes a finished subagent records a `dispatch-resume` line for the same dispatch, so each run of that dispatch gets its own end.

The trace records no review verdict. A reviewer's verdict stays in its report and in the progress log, and the
fix loops act on the report. A trace kind is written only while a superdev decision or a reviewer rule reads
it (ADR 0197). A trace an older release wrote can still carry `verdict` and `final-verdict` lines, and every
reader tolerates them.
- **Ledger writes** by `scope.js`. Among them is the **step**: the chain command a scope has started
  and not yet completed (`review`, `document`, `submit`, `ship`, `verify-ship`, or `wrap-up`). The stage
  names the last completed step, so a scope whose review is running reads stage `merged`, step `review`.
  Each `/superdev:review` run writes its own step line, which starts a new fix loop. A slice's step is
  its status: `in-review` covers its review, its simplicity pass, and its fix cycles.

## How it is used

- **A note in the moment.** After an implementation edit or a passing run on a `behavior` slice, the
  hook adds a Missing RED note if the latest test edit has no failing run since. The hook never blocks a
  tool call.
- **A finding at review.** The slice review reads the trace. A Missing RED that remains is an Important
  finding. The fix reverts the implementation, records a failing run, restores it, and records a passing
  run. At the 3-cycle fix cap, a slice whose only remaining findings are Missing RED, Pass-to-pass, or Missing
  fail-to-pass run merges, and the review's report names each finding.
- **A second finding from the trace.** The review also reads the `fail-to-pass` lines. A `pass-to-pass`
  outcome is an Important finding. So is a change to a test file and another file with no outcome line
  (**How it works: Fail-to-pass run**). Only the `edit` lines count as a slice's or a cycle's changes. A `run` or
  `ledger` line is no change.
- **Review coverage.** On the full tier, the scope review checks that every merged slice had a slice
  review that ended after its last implementation. Only a `completed` end counts as a finished review.
- **Suite reuse.** A green full-suite record is reused only where the latest recorded run at that commit
  passed on a clean working tree.

## Where you meet it

Run `/superdev:status <scope> --trace` to print a run's trace as a timeline. Add `--slice <id>` for one
slice. `/superdev:status` prints a scope's step beside its stage.

Agents run tests with `node "${CLAUDE_PLUGIN_ROOT}/scripts/scope.js" test full`, `focused`, or `whole`
for the commands `docs/agents/verification.md` configures, or `test -- <command>` for any other test
command.

## How to configure it

The trace classes an edit as a test by the `## Test paths` section of `docs/agents/verification.md`: an
unfenced list of glob patterns. Without the section, the defaults apply: `tests/`, `test/`,
`__tests__/`, and `spec/` directories at any depth, `.Tests` and `.Test` project directories,
`*.test.*`, `*.spec.*`, `*_test.*`, and `test_*.py`. `/superdev:setup` proposes the section for a
repository with a test command.

## Limits

After a `cd` the hook cannot read, such as `cd "$D"` or `cd -`, it resolves the rest of the command
from the directory the command ended in. A command behind a wrapper option that changes directory
(`sudo -D`, `sudo -i`, `env -C`), or behind a `git -C` the hook cannot read, records no edit, run, or
restore, because the hook cannot know where it ran. A `cd` inside a function body moves only that body's later commands, and only in the shell instance the body runs in. A command in a backtick group inside a body resolves against the directory outside the body. A write behind `bash -c` or a variable goes unseen, and so does an edit a script makes (for example a
Python heredoc). An edit outside every run root records nothing. A test run killed before it finishes
records no outcome. A dispatch ended at a turn boundary or at session end carries that moment's time,
not the moment it stopped.


