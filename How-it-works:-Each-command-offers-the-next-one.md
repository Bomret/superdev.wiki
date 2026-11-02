When a superdev command finishes in a conversation, it asks whether to start the next command. You do
not have to type that command yourself.

## What it does

The answers depend on where you run Claude Code.

**In the Claude desktop app**, the question has three answers:

- **Start in a new session** is the recommended answer. It starts the next command in a new session with
  a fresh context, in the same checkout, with the same arguments the command would print. The command you
  just ran ends here, and a link opens the new session.
- **Start** runs the next command now, in this conversation. A command started in place reads everything
  the conversation already holds on every step, and that costs tokens.
- **Stop** prints the next command and starts nothing.

**In the terminal (CLI)**, the question has two answers:

- **Stop** is the recommended answer. It prints the next command. Run `/clear`, then type the printed
  command, to start it with a fresh context.
- **Start** runs the next command now, in this conversation.

Every command reads its state from the scope's run files, so it behaves the same in a new session, after
`/clear`, and in place. A started command keeps every check and every question it has when you type it.
When it finishes, it asks the same question about its own next command.

If the new session cannot start, the command prints the next command instead, as **Stop** does.

## Where you meet it

You meet the question at the end of these commands: `/superdev:brainstorm`, `/superdev:plan`,
`/superdev:implement`, `/superdev:review`, `/superdev:document`, `/superdev:submit-pr`,
`/superdev:ship`, `/superdev:verify-ship`, `/superdev:wrap-up`, `/superdev:sweep`, and
`/superdev:review-tests`.

A command asks only when there is exactly one next command and nothing waits on you first. A blocked
stop, a step you must take by hand, and an unattended run (`--unattended`) print the next command and
ask nothing. A command that names an alternative on the `Or:` line prints it and does not offer it. When
staged knowledge-base pages wait, the message that asks names them, and `/superdev:publish-kb` is the
alternative on that line. `/superdev:verify-ship` asks only once every criterion is settled. `/superdev:ship`
asks only after a clean merge and deploy, and refuses `--unattended`.

`/superdev:submit-pr` offers `/superdev:ship`. The pull request is not reviewed yet at that point. Review
it first, then answer. **Start** merges it now, exactly as typing `/superdev:ship` does. **Start in a new
session** starts `/superdev:ship` there, and it asks you once more before it merges.
`/superdev:verify-ship` and `/superdev:wrap-up` do the same when a new session starts them: each asks
you once before it acts. Your code host's approval rules and branch protection still apply.

## How to configure it

There is nothing to configure. The desktop app shows the new-session answer only when its session tool
is available.
