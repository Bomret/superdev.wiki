A response shape is a fixed layout for a message a command shows the operator (ADR 0113). One
reference, `references/response-shapes.md`, defines every shape. A skill cites the shape it uses and
restates none of it. Two shapes exist: the Next block, which closes the last message of the chain
commands, and the brainstorm report.

This page explains what each shape holds, where you meet it, and what the shapes do not govern.

## The Next block

Every message that `/superdev:brainstorm`, `/superdev:plan`, `/superdev:implement`,
`/superdev:review`, `/superdev:document`, `/superdev:submit-pr`, `/superdev:ship`,
`/superdev:verify-ship`, or `/superdev:wrap-up` ends on closes with the Next block. The block holds,
in this order:

1. A `### Next` heading, at the level of the message's other section headings.
2. The next command in a fenced code block, with its arguments resolved.
3. One line on what that command does.
4. Optional `Or:` lines, one per alternative command, each with one line on what it does.

Nothing follows the block. The operator finds the next step at the end of every covered command's last
message, instead of inside a paragraph.

The skill keeps its own logic for which command comes next, and the block carries that answer. For
example, `/superdev:document` prints `/superdev:review` when it unticked a Definition of Done criterion,
and `/superdev:submit-pr` otherwise (**How it works: Command chain**).

## Variants

Three stops change the lines around the fence:

- **Blocked.** A blocked stop puts `Blocked: <reason>` on a line before the fence. The fence holds the
  command that resumes the run.
- **Waiting on the operator.** A stop that waits on an action only the operator can take puts
  `First: <action>` on a line before the fence. The fence holds the command that follows the action.
- **No successor.** A command with no next command keeps the heading and writes one line in place of
  the fence and its description, such as "Nothing. Scope `<scope>` is closed."

Each variant keeps the `### Next` heading, so the end of the message reads the same way every time.

## Where the block applies

Every exit ends on the block: a hand-off, a refusal, a blocked stop, an ad-hoc run, and a command with
no successor. An unattended run prints the same block, because the caller that passed `--unattended`
reads the output an operator reads.

Two cases print no block. A command in the chained posture, run as a `/superdev:sweep` leg, returns
its findings to `/superdev:sweep`, which is its reader (**Guide: Sweep a repository**). A turn that
stops on an `AskUserQuestion` call has not ended the command, so the block closes only the message the
command ends on.

## The brainstorm report

`/superdev:brainstorm` closes with a report made of an opening line, section headings, and one-line
bullets. It carries no paragraph of prose. The parts come in this order:

1. One opening line with the verdict, then the path of the intent file. A discovery that wrote no
   intent file gives the verdict alone.
2. `### Settled`, one bullet per settled decision, as `- **<decision>:** <one line>`.
3. `### Rejected`, one bullet per rejected direction, as `- **<direction>:** <one line on why it lost>`.
4. `### Still open`, one bullet per decision left open.
5. `### Findings`, one bullet per fact the discovery found in the code or the docs.
6. The Next block.

A section with no bullet is left out. The Next block is always present.

## Where the shapes are defined

`references/response-shapes.md` is the single owner. Each covered skill states the rule once, near its
top, and cites the reference's section. It restates none of the block's shape. A copy of the template
in each skill was rejected, because copies drift apart and nothing keeps them equal. A `scope.js` verb
that renders the block was rejected too. The next command depends on more than the ledger stage, and
the branching logic would move from prose into code.

The maintainers' `drift-check` fails when a skill cites a `references/` path that does not exist. It
does not check that a covered skill cites the reference at all: review catches a skill that stops
citing it (ADR 0153).

## What it does not do

No test checks the printed message. An agent can still print a message that breaks the shape. The
reference defines no shape for an `AskUserQuestion` call and none for the reports of the other
commands. A later shape goes into the same reference when it is defined. The block decides where the
next command appears, never which command it is.
