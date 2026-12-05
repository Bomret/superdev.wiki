`/superdev:plan` and `/superdev:document` write knowledge-base pages, but neither one sends them. Sending
a page is a separate step, `/superdev:publish-kb`, and you run it yourself.

## Why the send is a separate step

A knowledge base is a reader-facing surface. A published page is a claim that a feature exists. `/plan`
and `/document` both run before a feature reaches its readers: `/plan` runs before any of the feature is
built, and `/document` runs while its pull request is still open. A page sent at either point can claim a
feature that no reader can reach yet.

superdev has no way to know when a feature reaches its readers. A merge is not a deploy, and a deploy is
not a release. Only you know which of those, if any, is the moment that matters for your project. So
superdev never sends a page on its own. It stages the page instead, and waits for you.

## Staged pages

For a remote knowledge base (a wiki, Confluence, or anything else reached over an API), `/plan` and
`/document` write each page to a **staging area** in your repository instead of sending it: one file per
page, under `.superdev/kb-pending/<scope>/`. `<scope>` is the feature the pages belong to, or `_adhoc` for
a documentation pass that ran outside a planned feature.

A local `docs/kb/` knowledge base stages nothing. Its pages are files in your repository, so they merge
with the code the moment the pull request does. There is no separate publish step to run.

## Finding out what is waiting

Run `/superdev:status`. It lists every scope that holds staged pages, and how many. `/superdev:ship`
prints the same reminder for the scope it just shipped, once, so you see it at the point a pull request
opens.

Staged pages do not expire. A scope can hold them for as long as you leave them staged, and `/superdev:status`
keeps reporting them until you either publish or remove them.

## Sending the pages

Run `/superdev:publish-kb`, optionally naming the scope. With exactly one scope holding staged pages, you
can leave the scope argument out. With more than one, the command lists them and asks which to send. It
never guesses, because sending the wrong feature's pages to readers is the mistake this whole design
exists to prevent.

Before it sends anything, the command reads the scope's run record, where the chain notes how far the
feature got. A scope the chain recorded as shipped or closed publishes without a question, and so does a
scope whose run record is already cleaned up. A scope at an earlier stage stops: the command names the
stage it found and offers `/superdev:ship <scope>` first, because shipping is the step that records the
merge. The command stops the same way when a run record has no ledger, when the ledger has no stage line,
or when the stage it names is one superdev does not know. Each of these stops is a warning, not a block:
it asks once, and your answer decides. A merge is not always
the signal that matters. A project that releases on a schedule may have merged code no reader can act on
yet, and a project that deploys straight from a branch may have the opposite. You know which is true for
your project. A run record the command cannot read stops the send, and no answer overrides that.

Each staged page is then created, updated, or removed at the backend, matching what `/plan` or `/document`
recorded for it. A page whose send fails stays staged, so a later run retries only the pages that did not
land. An upsert whose body opens with an HTML element stays staged too, because staged bodies are markdown.

## When the base moved past the staged pages

Staged pages describe the code of the scope that wrote them. A squash merge leaves no trace of the scope's
own commits on the base, so `/superdev:ship` records the merge commit as a **merge stamp** beside the
staged pages. Before it sends anything, `/superdev:publish-kb` fetches the base branch from the configured
remote and counts the commits the base holds past that stamp. A scope without a stamp gets no such
check: a scope staged under `_adhoc`, a scope never shipped, and a scope shipped before the stamp existed.

Any commit past the stamp, or a stamp the command cannot compare with the base, stops the run: nothing is
published and every page stays staged. A later merge may have made a claim on a staged page false, and
nothing else would correct it before readers see it. The command then dispatches `doc-reader` over the
staged pages. The reader checks their claims against the code at the base, and the command relays each
finding with its page and line. Then it asks you once:

- **Publish anyway.** The command runs again with `--allow-stale`.
- **Keep the pages staged.** Nothing is published or deleted. You correct the staged pages by hand and run
  `/superdev:publish-kb` again. The base is still past the stamp, so the run stops again, the reader checks
  the corrected pages, and you answer again.

## What this command does not do

`/superdev:publish-kb` writes no page text. The pages were already written and reviewed when `/document`
ran; this command only moves them to the backend. Its one subagent, `doc-reader`, runs only on the stop
above and changes nothing.

No unattended run takes this command. Deciding that a feature has reached its
readers is a human judgment, and superdev makes no attempt to automate it.
