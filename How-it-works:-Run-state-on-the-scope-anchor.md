
A superdev run keeps its state in a **ledger** inside the git-ignored run root, in the checkout you ran
the command from. The scope anchor is the issue that roots a feature. It carries a **published snapshot**
of that ledger, so the run's state is readable, durable, and portable without your terminal.

## What you see on the anchor

The anchor's body carries a `## Run state` section holding the run's stage, its scope branch, and the
status of every slice. It also lists any degraded pass, unresolved defect, or deferred finding the run
recorded. Forgejo and GitHub render it as a table, so it reads as a progress report.

The section is rewritten after any ledger write the anchor would show. That covers a stage move, a
degraded pass, an unresolved defect, or a deferred finding, not only a completed stage. The anchor is
therefore never more than one write behind the run, and never ahead of it.

The section is machine-owned. The next publish replaces anything inside it, including a subsection you
add yourself. Keep your own notes outside the section.

## The ledger is still in charge

The published snapshot is a mirror. Every decision the chain makes reads the local ledger. A publish that
fails, for example on an expired token or a tracker that is down, leaves the run running normally. Nothing
retries and nothing blocks. Every other tracker write in superdev takes the same posture.

A failed write also leaves the anchor's body as it was. Each write reads the current body into a file,
builds the new body into a second file, and sends it only when every step succeeded and the new body is
not empty. A failed read, a failed step, or an empty result stops before the tracker is called, so a
write never replaces the issue description with an empty or partial body.

Two consequences follow:

- **A run offline stays a run.** No step of the chain waits on the tracker.
- **The snapshot can lag.** It names the stage the run reached at its last successful publish. That is
  the current stage or the one before it.

## Resuming on another machine

Clone the repository, then run `/superdev:implement <feature-label>`. The run finds no local ledger and a
`## Run state` section on the anchor whose stage is neither `shipped` nor `closed`. It rebuilds the run
root from that section and fetches the scope branch, which `/superdev:plan` pushed at the end of its run
(*How it works: Plan pushes the scope branch*). It then re-enters the chain at the stage the
snapshot names.

Slice statuses are reconciled against the branch's own commit history. A slice that merged after the last
publish is recognized as merged and is not built twice.

On a run of more than three slices, the cross-slice interface record is local only. A resumed run
rebuilds it. Everything about which slices shipped comes from the branch.

## The Definition of Done ticks as the run works

A controller ticks a criterion on the anchor as soon as it has evidence, and the anchor keeps the ticked
checklist after the run root is gone. **How it works: Definition of Done ticks** describes who ticks,
when, and on which store.

## Configuring it

Each slice-store backend states where the snapshot lives and how it is written in its own `## Run state`
section, alongside the `## Scope anchor` section that defines the anchor. `/superdev:setup` writes both.
Nothing in the commands is specific to one tracker.

Each backend states that write once, in its **Edit an issue's body** rule, and every section that edits
the anchor's body cites it. A repository configured from an older seed can lack the rule. Its anchor
writes can then blank the description when a step fails, and its Definition-of-Done ticks on Codeberg
Issues fail. Re-run `/superdev:setup`, which offers the rule as a seed gap. A hand-written backend for
another tracker adds the rule itself, following one of the shipped seeds.

Jira carries no snapshot by default, because its anchor's description field cannot hold the
section's markup.

Ticking the Definition of Done is independent of the snapshot. Every backend ticks its anchor's own
checklist through its `## Definition of Done ticks` section, snapshot-less ones included. Jira writes it to the issue's description
field, as Codeberg Issues and GitHub do.
