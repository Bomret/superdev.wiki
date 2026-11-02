A ready intent is the plan-ready output of `/superdev:brainstorm`, `/superdev:sweep`, or
`/superdev:review-tests`. superdev keeps it in your slice store as an **intent record**, so it survives
`git clean`, a lost disk, and a fresh clone, and a colleague on another machine can plan from it.

## What an intent record is

An intent record is an ordinary issue in your slice store. It carries the store's `intent` label and no
other label, and it is created unassigned. It is not a slice, a scope anchor, or a triage record, so
`/superdev:implement` never builds it and `/superdev:status` never lists it as untriaged.

## Where you meet it

- **At the handoff.** When brainstorm marks its intent ready, or when sweep or review-tests hand off
  their findings, the command writes the whole intent as the record's body, every section included. It
  confirms the record carries the `intent` label, deletes the local file under `.superdev/brainstorm/`,
  and names the record in its report and its next command.
- **In `/superdev:plan`.** Plan offers every open intent record together with every local ready intent,
  and never picks one for you. You can name a record by its reference or its title. A picked record
  seeds the interview from its whole body and from the comments earlier plans left on it.
- **When plan finishes.** Once the scope is filed, plan asks whether the intent is fully planned. Yes
  closes the record with a comment linking the scope anchor and the feature label. No keeps it open with
  a comment naming what this scope planned, and the next plan offers it again. An unattended plan keeps
  it open. Either way, plan writes an `**Intent:**` line on the scope anchor naming the record, so you
  reach the intent from the anchor as well as the anchor from the intent. A plan from a local intent
  file writes none.
- **In `/superdev:status`.** Every open intent record has its own `intent` row, waiting for
  `/superdev:plan`.

## When it stays a local file

A draft intent never reaches the store. A ready intent stays a local file under
`.superdev/brainstorm/` when the record cannot be written whole: the write failed or was refused, the
record lost its `intent` label, the intent was too large for the store, or your store document
describes no intent record. The report then says the intent exists only in this checkout and names the
cause. A file never overwrites another intent file. Plan still offers it.

## How to configure it

Your `docs/agents/issue-tracker.md` describes the record in its `## Intent record` section: the label,
and the calls that create, list, comment on, and close a record. Its `## Scope anchor` section states the **Record the Intent line** call. The Forgejo, GitHub, and Jira seeds
each carry one. On a Jira project that refuses labels, the record carries an `[intent] ` summary prefix
instead. A store document written before this feature lacks the section: run `/superdev:setup`, which
offers it as a seed gap. Until then, the handoff keeps the local file. A store document without the **Record the Intent line** call gets no Intent line, and plan names
`/superdev:setup`.
