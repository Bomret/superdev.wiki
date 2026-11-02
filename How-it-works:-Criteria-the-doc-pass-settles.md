
Some Definition-of-Done criteria describe `AGENTS.md` text: a rule the docs must state, or a section that
must name a new command. On the `full` tier, slice implementers never edit the `AGENTS.md` hierarchy.
The doc pass reconciles it once, after the scope review. superdev therefore tags such a criterion `docs`,
and the doc pass settles it instead of the review.

## What it does

- `/superdev:plan` tags `docs` on every criterion whose deliverable is `AGENTS.md` text that describes
  the scope's code. A criterion that mixes such text with code is split into two criteria. A criterion
  that a `docs` slice delivers as `AGENTS.md` text, such as a restructuring of the hierarchy, keeps that
  slice's tag.
- `/superdev:review` never stops on an unmet `docs` criterion. The reviewer reports it as waiting for the
  doc pass, which is no finding and starts no fix cycle. A `docs` criterion that already holds is ticked.
- `/superdev:document` aims its pass at every `docs` criterion that is neither ticked nor `accepted:`, then
  judges each one. The `lite` tier's inline doc pass takes the same targets. A true criterion is ticked
  with its evidence. A criterion that is still false after one targeted fix round stays unticked with a
  note and blocks the run. The next command is `/superdev:document` again. An `accepted:` criterion stays
  as it is, because only an attended operator writes or removes `accepted:`.
- A review fix that lands commits unticks every ticked `docs` criterion. Before the run reaches
  `documented`, the next doc pass judges it again. At `documented` or `submitted`, no doc pass follows in
  the chain, so the untick also records an unresolved entry and the next command is `/superdev:document`.
- Once the run is `shipped` or `closed`, `/superdev:document` judges no `docs` criterion. It names each
  unticked one in its report, and the run routes as any shipped or closed run does.

## Where you meet it

You see the `docs` tag on the scope anchor's Definition of Done, after the criterion text. The review
report lists a `docs` criterion with the `doc pass` verdict.

## What it does not cover

Knowledge-base criteria keep the `ceiling` verdict. The doc pass only stages pages, and
`/superdev:verify-ship` checks them after `/superdev:publish-kb` publishes them.
