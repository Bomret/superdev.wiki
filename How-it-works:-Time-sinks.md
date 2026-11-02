
`/superdev:profile` shows where a scope run's time went. Its last section, **Time sinks**, names why the run was slow and what you can change so the next run is faster.

## What a time sink is

A time sink is one line of that section. It names a cause that holds at least 20% of the scope's machine time. Machine time is the wall time of the run's phases, less the time the run waited for you (human wait) and the time nothing ran (idle). Sinks are listed longest first.

Each sink states its figures and one of these:

- a lever you control in your own repository or session, or
- the statement that your repository holds no lever for it.

A sink never asks you to change superdev itself.

## The sinks

- **Test runs.** The runs of `scope.js test` and `scope.js fail-to-pass`, and direct runs of the commands in `docs/agents/verification.md`, with the count, total, and median per mode. A direct run is labelled by the mode its own command shows: focused, full, or whole. When focused runs took at least 80% as long as full runs, the focused command in `docs/agents/verification.md` did not narrow the run for that change set: check how it selects suites. Otherwise, run `/superdev:review-tests` to find what makes the suite slow.
- **Permission mode.** Phases that ran in a permission mode that prompts. Their tool time includes the time you spent approving calls. The lever is the permission mode.
- **Model, subagent, and hook time.** Figures only. Stop hooks that run in parallel count once, at the slowest. Your repository holds no lever for these.
- **Other commands.** Any other command that holds 20% or more, with its count and total. A loop that polls a background test run counts toward the test-run sink, not here.
- **Wait.** When human wait and idle together exceed machine time, this sink states both figures. That time was not machine time. When the run has no machine time at all, this is the only sink that can appear.

When no rule fires, the section says that no dominant cause was found. When the report lists unfinished calls or unrecognized transcript entries, the section says its figures exclude them.

## Background commands

A Bash call run in the background counts from its launch to its completion, in the commands table and in the sinks. A long test suite run in the background therefore shows its real duration under its own `scope.js test` row. Each test-runner mode has its own row: `scope.js test full`, `whole`, `focused`, and `--`, and `scope.js fail-to-pass`. A background call whose completion never arrives is listed as unfinished and adds nothing to any total.
