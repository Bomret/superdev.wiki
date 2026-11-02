
`/superdev:profile [slug]` shows where a scope run's time went and why. Run it after a slow implement,
review, or document pass. Without a slug, it profiles the scope that ran most recently.

It reads the Claude Code transcripts of every session that worked on the scope and prints these views:

- **Phases.** One row for each run of a chain command (implement, review, document, submit-pr, ship),
  with its wall-clock time split into subagent, idle, tool, hook, and model time, plus the time spent
  waiting for you.
- **Repeated commands.** Every command the run's shell calls ran, grouped by command, with how often each
  ran and how long it took in total. `cd x && bun run test | tail` counts as `bun run test`, so a slow test
  command run many times shows up at the top. Each mode of superdev's test runner has its own row, such as
  `scope.js test full` and `scope.js test focused`. A direct run of a command from
  `docs/agents/verification.md` joins the row of its mode. A call that ran several commands shares its time among
  them. Each command's share follows its median duration when it ran alone in the repository's transcripts.
  A command run in the background counts from its launch to its completion, so its row can overlap the
  rows of commands that ran while it did.
- **Dispatches.** One row for each subagent: its type, task, duration, tool calls, and tokens. When
  subagents ran in parallel, the slowest one of each batch is flagged, because that is the one you
  waited for. A dispatch that never ran to completion shows its status instead of a duration — rejected,
  denied, blocked, failed, killed, or not yet notified.
- **Time sinks.** Each cause that held at least 20% of the run's machine time, longest first, with a lever
  you control or the statement that your repository holds none. See
  the page How it works: Time sinks.

Time spent waiting for you, in a question or between turns, is never counted as machine time. Idle time —
the run sitting with nothing running for a reason other than you, such as a peer session's message or a
rate-limit resumption — is counted separately, and is not machine time either. A tool call that never
finished is listed as unfinished and adds nothing to any total.

The skill prints the report as the script writes it, and adds nothing of its own. The profile works only
under Claude Code, and it changes nothing: it only reads the transcripts.
