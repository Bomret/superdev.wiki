When a superdev command finishes in a conversation, it offers to start the next command. You do not have
to type that command yourself.

## What it does

The offer depends on where you run Claude Code.

**In the Claude desktop app**, the offer is a **New task card**, shown at once with no question:

- **Start** starts the next command in a new session with a fresh context, in the same checkout, with
  the same arguments the command prints.
- **Do it here** runs the next command in this conversation. A command started in place reads everything
  the conversation already holds, and that costs tokens.
- Ignore the card to start nothing. The command prints the next command under `### Next`.

**In the terminal (CLI)**, the command asks one question with two answers:

- **Stop** is the recommended answer. It prints the next command. Run `/clear`, then type the printed
  command, to start it with a fresh context.
- **Start** runs the next command now, in this conversation.

Every command reads its state from the scope's run files, so it behaves the same in a new session, after
`/clear`, and in place. A started command keeps every check and every question it has when you type it.
When it finishes, it offers its own next command.

The offer takes precedence over the desktop app's own guidance to keep a follow-up in the session. A Stop
hook, `offer-guard`, holds a turn once when it ends on a single next command that no offer of that turn
named. The model then makes the offer or names the reason it does not apply. A turn is held at most once.

## Where you meet it

You meet the offer at the end of these commands: `/superdev:brainstorm`, `/superdev:plan`,
`/superdev:implement`, `/superdev:review`, `/superdev:document`, `/superdev:submit-pr`,
`/superdev:ship`, `/superdev:verify-ship`, `/superdev:wrap-up`, `/superdev:sweep`, and
`/superdev:review-tests`.

A command offers only when there is exactly one next command and nothing waits on you first. A blocked
stop, a step you must take by hand, and an unattended run (`--unattended`) print the next command and
offer nothing. A command that names an alternative on the `Or:` line prints it and does not offer it. When
staged knowledge-base pages wait, the message names them, and `/superdev:publish-kb` is the alternative on
that line. When every criterion is settled, `/superdev:verify-ship` starts `/superdev:wrap-up` itself instead of
offering it, and wrap-up's last message carries the offer and the `### Next` block. `/superdev:ship` refuses
`--unattended`.

`/superdev:submit-pr` offers `/superdev:ship`. The pull request is not reviewed yet at that point. Review
it first, then answer. Starting `/superdev:ship` from the offer asks you once more before it merges.
`/superdev:verify-ship` and `/superdev:wrap-up` ask no extra question, however they start. Your code
host's approval rules and branch protection still apply.

## How to configure it

There is nothing to configure. The desktop app shows the card only when its session tool is available.
