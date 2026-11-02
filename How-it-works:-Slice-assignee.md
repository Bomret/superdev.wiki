Every issue a superdev run creates in an issue-backed slice store carries an assignee. Sprint boards,
"assigned to me" filters, and notification routing key on the assignee, not on the creator the store
records. Where a shared or bot token files the issues, the creator says nothing about who is
accountable for the work.

This page explains where the assignee is configured, how `/superdev:plan` resolves and applies it, and
what happens when a store refuses the assignment.

## Where the assignee lives

The assignee is operator configuration, not a field on a slice. It lives in `.superdev/info.json` in
the repository's main checkout, under the `issue-tracker` role key:

```json
{
  "issue-tracker": { "assignee": "<identifier>", "displayName": "<the account's name>" }
}
```

The identifier is store-native: a login on Forgejo or GitHub, an `accountId` on Jira. The file holds
identifiers and their display names, never credentials, so a token stays in its environment variable.

`.superdev/` is git-ignored, so the file is untracked by construction (ADR 0073). One maintainer's
account identifier never reaches a repository several people maintain. The price is that a fresh clone
has no `.superdev/info.json`, so each maintainer configures it per checkout.

`/superdev:setup` writes the file during its slice-store step. It proposes the API token's own identity
as the default, accepts a different account that the store can assign, or accepts `none`
(**Guide: Install and configure**).

## The display name

A login reads poorly and a Jira `accountId` does not read at all, so setup also records the name the
store holds for the account as `displayName`. It looks the account up by its identifier: `full_name` on
Forgejo, `name` on GitHub, `displayName` on Jira. A lookup fails when the store answers with a status
other than 2xx. The Forgejo lookup, `tea api -i /users/<login>`, exits 0 on a 4xx or 5xx answer, so setup
reads the HTTP status from its output instead of the exit code. A store with no name for the account, an
empty name, a failed lookup, or `none` writes no `displayName` and removes one an earlier account left
there. Setup reports a failed lookup in one line and still writes the assignee. A re-run of setup adds a
missing name without a question.

The name is for a person reading the file. No issue-tracker call reads it, so a missing or outdated name
never changes who is assigned. The superdev-view pane shows the name on its assignee line and falls back to the identifier when the name is absent or blank. A renamed account keeps its old name until setup writes the assignee again.

## Resolution

`/superdev:plan` reads the file from the main checkout, never from a path relative to its working
directory. A linked worktree carries no `.superdev/` of its own, so a relative path would find nothing
there. Resolution has two levels:

- The file names an assignee, and that account is used.
- No file, no `issue-tracker` key, or no `assignee` resolves to the API token's own identity through
  the backend's whoami call. On Forgejo that is the matched `tea` login's `user`, on GitHub `GET /user`,
  on Jira `GET /rest/api/3/myself`. Nothing is reported.

`"assignee": "none"` creates every issue unassigned. That is a deliberate choice, so it raises no
warning and no error. A malformed file, or an `assignee` that is present but empty, falls through to the
token's identity and is reported once for the whole run. A typo costs one line of output, never a
completed interview.

## Applied at creation

The assignee goes into the same create call that sends the title, body, and labels, for the epic and
every slice. There is no follow-up pass over issues that already exist. On Forgejo the create passes
`-a <login>` to `tea issues create`. On GitHub it sends a one-element `assignees` array. On Jira it
sends `{"accountId": "<id>"}`, since Jira takes exactly one assignee.

A triage record is the exception. It is created unassigned whatever the configuration names, because
nobody has picked that work up (**How it works: Triage records for deferred findings**).

## When a store refuses

`/superdev:plan` fires every slice create in parallel, so one bad identifier must not fail the batch. A
store refuses an unassignable account in one of two ways, and each has its own recovery:

- **The create is rejected because of the assignee.** The account does not exist, or cannot be assigned
  on this repository or project. The run retries that one create once, without the assignee, so the
  issue still exists. It reports the problem once for the whole run.
- **The create succeeds and the assignment is silently dropped.** The run reads the assignee back from
  the response the create returned. An empty assignee while one was configured is reported once for the
  whole run.

Either way every issue is created, nothing is retried twice, and nothing is rolled back. The stores
differ in which shape they show:

- **Forgejo** shows both. A login that does not exist or is not a collaborator rejects the create with
  `422 Assignee does not exist` or `422 canBeAssigned`. A token without issue-write access drops the
  assignment, and `tea issues <index> -o json` shows `assignees` empty.
- **GitHub** only drops. A token without push access returns `201` with an empty `assignees` array,
  and it drops `labels` and `milestone` with it. The create path therefore checks the returned `labels`
  too, because the feature label is the only way slices are found. GitHub never rejects a create over
  the assignee, so the retry path never triggers there.
- **Jira** only rejects. Assignment is gated on the *Assign Issues* permission, separate from *Edit
  Issues*. A refusal is a `400` naming `assignee`, and the retry path applies.

## A leftover bullet

A repository configured before ADR 0073 carries an `Assignee:` bullet in `docs/agents/issue-tracker.md`,
and nothing reads it. `/superdev:plan` reports it once per run, naming the file and the move to
`.superdev/info.json`, so the committed identifier gets removed.

## Why not a plan field

The assignee names who owns work inside a tracker. That is a property of the store and the run, not of
a slice. Two slices differ in `spec` and `depends-on`, and they do not differ in who owns them. A field
in the slice schema would invite per-slice assignment nobody asked for. A list of assignees would be a
field Jira has to truncate (ADR 0010). The assignee therefore has no row in the slice schema's fields
table in `references/plan-contract.md`.

## What it does not do

The run never re-assigns an issue to the operator when a slice moves to `in-progress`, since that would
undo a configured fixed account. It never assigns more than one account, and it never writes the
identifier into a tracked file.
