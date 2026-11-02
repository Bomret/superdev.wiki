

After `/superdev:ship` merges and deploys a scope, `/superdev:verify-ship` observes the Definition-of-Done
criteria that only the deployed system can show. A criterion it observes false gets a `not met:` note
that records the observation. The scope stays at `shipped`, and `/superdev:wrap-up` refuses to close its
anchor while that note stands.

## Where you meet it

- `/superdev:verify-ship` ends by naming `/superdev:plan` and its repair choice. If the failure was
  transient, for example a service that was briefly down, run `/superdev:verify-ship` again instead.
- `/superdev:status` shows the scope as needing a repair. When a repair is already open, the scope shows
  as awaiting repair, and the row names that repair.

## What a repair is

Run `/superdev:plan` and pick **repair**. The list shows every shipped scope that holds a criterion
observed false. Pick one.

The repair is an ordinary `fix` feature. It has its own scope anchor, label (`fix/<scope>-repair` by
default), branch, and Definition of Done, and the interview starts from the failed observations. Its
anchor carries `**Repairs:** #<original anchor>`, the link back to the scope it repairs. Implement,
review, document, submit-pr, and ship run it like any other feature.

A repair changes nothing on the original scope. When the repair's own `/superdev:wrap-up` closes it, that
command names the original's next step. Run `/superdev:verify-ship` on the original: it observes the
criterion again, and a criterion that now holds is ticked with its evidence. `/superdev:wrap-up` then
closes the original.

## Configure it

The repair needs no configuration of its own. Your slice store's `docs/agents/issue-tracker.md` must
describe the `**Repairs:**` line. When it does not, `/superdev:plan` stops and names `/superdev:setup`,
which offers the missing section.
