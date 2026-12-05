Some features only prove themselves once they are deployed: a host configuration, a service, a
release. superdev deploys a feature right after `/superdev:ship` merges its pull request. What it does
there depends on the repository's deploy posture.

## Configure it

Run `/superdev:setup`. Its deployment step writes `docs/agents/deployment.md` with:

- the **posture**: `none`, `manual` (the default), or `auto`,
- a **targets** table: each target's name, the command that deploys it, and how to reach it read-only,
  for example an `ssh` login used only to look.

A repository without the document, or a document with no `Posture:` line, behaves as `none`.

## Plan it

Under `manual` or `auto`, `/superdev:plan` asks what the feature deploys to. It offers the targets from
the table, and writes the answer on the scope anchor:

```
**Deploy:** pve, reverse-proxy
```

or `**Deploy:** none`. The order of the list is the deploy order.

## Ship it

`/superdev:ship` checks the anchor's targets against the table before it merges. It refuses, and merges
nothing, if a target is not in the table. After the merge it does the following:

- **`none`**, or an anchor without a `**Deploy:**` line: it deploys nothing and says so.
- **`manual`**: it prints each target's command and records the target as pending. You run the commands.
- **`auto`**: it runs each target's command, in listed order, against exactly the commit that merged,
  in the foreground, relaying its output as it runs. Your own checkout is never touched.

Then it stops. The scope anchor stays open and the run stays in place. `/superdev:verify-ship` and then
`/superdev:wrap-up` follow.

Wrap-up refuses to close the anchor while a listed target is not recorded as deployed. A `manual` target
you have not yet deployed therefore holds the close back.

## When an auto deploy fails

The merge has already landed, so nothing is undone. `/superdev:ship` stops at the failed target and
records its exit code. It names the targets not yet deployed, and leaves the anchor open and the run in
place. Fix the cause, then run `/superdev:ship` again. It re-reads the merge commit and starts again at the first target
the previous run left undeployed. Once every target has deployed, it hands off to `/superdev:verify-ship`. Run `/superdev:ship` with no scope, or `/superdev:status`, and a
stalled deploy like this one shows up on its own, so you never have to remember the scope's name.

Only you run `/superdev:ship`, so nothing deploys until you do. The one exception is an afk run: under `auto`, a ship that afk consent started deploys only where the repository's deployment document carries `Unattended deploy: allowed`. Without that line, the targets stay pending and the scope waits for you. An unattended run without afk consent stops at the open pull request.
