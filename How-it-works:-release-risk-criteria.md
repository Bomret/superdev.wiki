Every plan `/superdev:plan` writes covers the risk of releasing the feature, and writes the answers into
its Definition of Done as criteria led by `Release risk:`.

## Why it exists

The reviewers read the diff. A diff does not show who consumes a changed surface or how a release is
undone. Those answers are decisions about intent, so plan pins them while the intent is still being
decided. A criterion that every plan carries also leaves a visible gap when it is missing. A step that
runs only when plan judges it relevant does not.

## What it covers

The categories are rollback path, deploy-window data compatibility, consumer compatibility, and production visibility. Three of them depend on a deploy: rollback, data compatibility, and production visibility. Each applies only to a **deploying feature**. That is a feature whose deploy answer lists a recorded deploy target. In a repository with no recorded deploy posture, it is also a feature that reaches a running production system, by your answer to plan's question. Every other feature answers those three with `none` and the reason.

- **Rollback path.** For every deploying feature: what undoing the release requires,
  and that undoing it restores the previous behavior.
- **Deploy-window data compatibility.** For a deploying feature that changes persisted data or its schema:
  the previous release keeps working against the changed data while the deploy runs.
- **Consumer compatibility.** For a feature that changes a name, format, or behavior whose consumer the
  same merge does not update: existing consumers keep working, or the break and the migration they need
  are named. Consumers include external users, other repositories, data an older release wrote, and a
  separately installed part of the same repository. This category applies under every deploy posture.
- **Production visibility.** For a deploying feature that adds a production path (code a deploy target
  runs on a request, an event, or a schedule): a failure on that path reaches the operator through a
  named signal. The signal is one the repository already has, or one a slice of the plan adds.

Each criterion states a requirement the feature meets. It names no command, and `/superdev:ship` and
`/superdev:verify-ship` never run an undo.

## Where you meet it

The step runs in the plan interview, after the deploy question, on every plan: a new feature, an extension,
a repair, and a single-slice feature. Plan answers each category from the code where the code shows the
answer, and asks you only what the code cannot show, each time with a recommended answer.

Each category appears once in the Definition of Done. It is either its own criterion or part of one line
that names every category that does not apply, each with its reason:

```
- [ ] Release risk: consumer compatibility — the `v1` export format stays readable; the new field is optional for existing importers
- [ ] Release risk: none — rollback, deploy-window data compatibility, production visibility: nothing deploys (posture `none`)
```

Categories that share one reason may share it, as in `none — rollback, production visibility: nothing deploys`. A `none` reason never ends in a segment shaped like a tag, such as ` — scope` or ` — 02`.

The final reviewer judges these lines like every other criterion. A `Release risk:` criterion that only a deployed system can show stays in the Definition of Done, unticked, until `/superdev:verify-ship` observes it after the deploy. Plan does not offer to move it out of the Definition of Done, as it does for other criteria that only a live system can show.

## How to configure it

Record a deploy posture with `/superdev:setup`. With a recorded posture and no deploy target on the
feature, plan answers rollback, deploy-window data compatibility, and production visibility as `none`
without a question. With no recorded posture, plan asks once per plan whether the feature reaches a
running production system.
