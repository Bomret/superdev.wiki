superdev fixes every finding its reviewers raise, Minor findings included. On a large plan it fixes the Minor ones in one batch, so a slice does not wait on small fixes before the slices that depend on it can start.

## What it does

- **A slice merges once only Minor findings remain.** On a plan of more than 3 slices, each slice gets its own review. When that review leaves only Minor findings, the slice merges, and its Minors go to the run's Minor queue. A Critical or Important finding still sends the slice back for a fix and a re-review, Minor findings included, as before.
- **One sweep fixes the queue.** After the last slice merges, and before the run's full test-suite run, one fix carries every queued Minor, and one review checks it. The sweep runs at most 3 fix cycles. A Minor still open at that point is named in the run's report. A Critical or Important finding still open blocks the run, and an attended `/superdev:implement` run on the scope reopens the sweep for 3 more cycles.
- **Small fix rounds continue where they left off.** When a fix round carries only Minor findings, in the sweep or in `/superdev:review`, superdev continues the same fixer instead of starting a new one. In `/superdev:review` it also continues the same reviewer, which then reads only what that round changed. The sweep's own review is always a fresh reviewer.

## Where you meet it

- `/superdev:implement` on a plan of more than 3 slices: the queue and the sweep.
- `/superdev:status`: the queued Minors of a run that has not swept yet.
- `/superdev:review` on a live scope: the continued fix rounds.

## How to configure it

Nothing to configure. A plan of 3 or fewer slices has no per-slice review, so it has no queue.
