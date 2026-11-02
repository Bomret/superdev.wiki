
When superdev reviews a scope, it sometimes finds work worth doing that the plan never asked for. Rather
than build it mid-run, the review defers it. A **triage record** is where that deferred work lands, so it
reaches your backlog instead of ending with the conversation that found it.

## What gets deferred

`/superdev:review` draws one line: a fix may change *how* the code meets the Definition of Done, never
*what* it does. A finding whose remedy would add a capability the Definition of Done never named leaves
the fix loop. It blocks nothing — the review still reports the scope as clean — and it is handed to
`/superdev:plan` instead.

## Where the record goes

`/superdev:review` creates the triage record in your configured slice store the moment it defers, in
whatever shape that store speaks:

| Slice store | Triage record |
|---|---|
| Forgejo or Codeberg issues | an issue carrying the `triage` label |
| GitHub issues | an issue carrying the `triage` label |
| Jira | an issue carrying the `triage` label |

The label name is configuration. It sits in `docs/agents/issue-tracker.md` beside `Feature label`, so a
repository that already spends the word `triage` on something else renames it there.

## Why it never gets built by accident

A triage record carries no feature label and no `ready` label. `/superdev:implement` finds work by feature label, so it never selects it. It is a note for a
human, and it stays one until a human runs `/superdev:plan` — the record's own body carries the command,
ready to copy.

## What the record says

The finding, why no Definition of Done criterion covered it, the date, and where it came from: the
feature label, the scope branch, and the scope anchor. It names no pull request, because at the moment a
finding is deferred no pull request exists yet — the review runs before `/superdev:submit-pr` opens one. The
scope anchor leads you to it.

## The other two copies

The record does not replace what superdev already wrote. The run's ledger still carries a `**Deferred:**`
bullet, and `/superdev:submit-pr` still copies that bullet into the pull-request body. Both carry the
triage record's reference, so they link to a live work item.

The difference is what survives. A run root is deleted once its scope ships and goes stale, and the scope
anchor is closed at the same point. The triage record is the copy still standing afterwards — on the issue
tracker, whether or not the scope ever ships, because the create call reaches the tracker directly.

## When the store write fails

Creating the record is best-effort, like every other slice-store call superdev makes. If the store rejects
the write, or the call is denied, the ledger bullet is still written, the review is not blocked, and the
failure is reported once for the run. The ledger remains authoritative.


## When the run fixes it after all

A deferred finding can turn out to be cheaper than it first looked. A later review in the same run may
name a guard-rail remedy for it: a case in an existing test suite, a case or row for an existing drift
check, or a prose fix that makes shipped text agree with a rule the repository already states. Only then
does the finding go back into the fix loop. A remedy that still adds a capability keeps it deferred.

Once a fix cycle lands the remedy and a later re-review no longer lists the finding, the run resolves it:

1. The `**Deferred:**` bullet leaves the ledger, so `/superdev:status` and the run-state snapshot on the
   scope anchor stop listing it.
2. The triage record is closed, with a comment that names the fixing commit.
3. If the pull request is already open, its `## Deferred to a plan` section is rebuilt from the bullets
   that remain, and the heading goes when none remain. Every other section of the body stays as it was.

The store and code-host writes are best-effort. If your slice store's configuration defines no way to
close a triage record, or your code host's defines no way to edit a pull request's body, the run reports
it once and the bullet still leaves the ledger. A re-run of `/superdev:setup` offers both calls to a
repository configured before they existed.

You can also resolve a bullet yourself: pipe its exact text, as `scope.js get deferred` prints it, to
`scope.js deferred resolve -`.
