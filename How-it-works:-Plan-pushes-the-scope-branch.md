`/superdev:plan` puts the scope branch on the remote at the end of every run. A feature you plan on one
machine can then be implemented on another machine, or by another person. There,
`/superdev:implement <feature-label>` adopts the run state from the scope anchor and fetches the branch,
with the glossary terms, ADRs, and invariants the interview captured.

## Where you meet it

The push runs after plan has written the slices and before it asks whether to release the feature. It
runs on every plan run: a new feature and an append, attended and unattended, also when the branch holds
no commit beyond the base branch. Plan pushes before any slice runs, so the branch holds the design
captures only. `/superdev:submit-pr` and `/superdev:ship` push later in the chain. No other command
pushes a scope branch.

## What it does

Plan runs `scope.js push`, which fetches the remote copy of the branch and decides from its tip:

- **The remote holds no such branch, or its tip is behind the local tip.** A plain push, with an
  upstream set.
- **The base branch already holds the remote copy's content.** This happens when an earlier feature used
  the same label, was squash-merged, and its branch stayed on the host. The push overwrites the remote
  copy through a lease on its exact tip, so a push someone made in between makes it fail instead of
  being overwritten.
- **Any other remote copy.** No push. The remote branch holds work the base branch does not, for example
  another person's plan under the same label. Plan lists those commits.

## When the push does not happen

An unreachable remote, a rejected credential, a git call that ran past its time bound, a refusal, or a
push the remote rejected each leaves the branch local. Plan reports the outcome once, with the
`git push -u <remote> <branch>` command to run by hand. It also tells you that implementing on another
machine stops until the branch is on the remote. A refusal never comes with a command that would
overwrite the remote commits. Plan still finishes: it asks the release question, and the run state stays
as it is.

## Configuration

The remote is the **Remote** value in `docs/agents/code-management.md`, and the base is that document's
base branch. With no **Remote** value, plan skips the push with one note and uses no default remote.
