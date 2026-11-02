

superdev files a **triage record** for every real defect a run meets that the run does not fix: a finding
the review defers, an observation in code no slice covers, or a defect a plan places later. Three
mechanisms keep those records from piling up faster than scopes clear them.

## A plan offers the open records

`/superdev:plan`'s prior-art audit reads every open triage record and offers each one that matches the
intent. You pick which ones the scope absorbs. Each absorbed record is cited by a Definition-of-Done
criterion, and one criterion can cite several records of the same kind. The scope anchor lists them on an
`**Absorbs:**` line.

While that scope is open, `/superdev:status` shows the record in its own `absorbed` bucket, and no other
plan offers it again. When you run `/superdev:wrap-up`, it closes each absorbed record whose criterion was
met, with a comment naming the merge. For a criterion you accepted unmet, it asks whether to close the
record or keep it open.

## A write adds to a matching record

Before any command creates a triage record, it reads the open records. A record that plainly states the
same defect gets a comment with the new finding and where it was met, and no second record is created.
When the match is uncertain, a new record is created: a duplicate is cheaper than a lost finding.

## The plan names failure-mode classes

The plan's derive pass reads the code the feature will change and names its failure-mode classes, such as
every way a path can be spelled. You settle each class as a criterion or a named non-goal. Once the
Definition of Done names a class, a later case of it is fixed inside the run instead of filed as a new
record.

## Configure it

The `**Absorbs:**` line and the comment call come from your store document,
`docs/agents/issue-tracker.md`. A store document written before this feature keeps working: the plan lists
matching records without absorbing them, and names `/superdev:setup`, whose seed-gap pass offers the new
sections.
