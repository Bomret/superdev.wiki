An epic's `depends-on` entries form a directed acyclic graph (DAG), and a numbered slice list hides that
shape. `/superdev:plan` may add two markdown sections to the epic that draw it. This page covers both
sections, when the plan writes them, where they render, and the related epic content that records what a
plan leaves out.

## The two sections

**Slice graph.** A `## Slice graph` section holds a mermaid `flowchart LR` of the `depends-on` DAG. Each
slice is one node labelled `<id> · <title>`, and each `depends-on` entry is one edge.

**Touch map.** A `## Touch map` section holds a fenced plain-text tree of the files the plan touches.
Each file names the slices that touch it. A file that two slices able to run in parallel both edit
carries a marker. The map is evidence for the dependency order, not an instruction. No slice `spec`
gains a file path, and an implementer that touches a file the map did not predict has done nothing
wrong.

Both sections are advisory and serve the human reading the epic. `/superdev:implement` never reads them,
no review agent gates on them, and neither adds a lifecycle status.

## When the plan writes them

The gate is the plan's own shape:

- A plan `/superdev:implement` would run at the `lite` tier gets neither section. The floor is the tier
  boundary itself, not a second number to keep in sync.
- Above the floor, the slice graph appears when the graph is not a single chain: a slice has two or more
  dependencies, or two slices have no dependency path between them. A chain of any length is a numbered
  list, and drawing it is noise.
- A plan above the floor with no `depends-on` anywhere still gets the graph. A diagram with no edges
  states that every slice is parallel.
- Above the floor, the touch map appears when slices that can run in parallel edit a common file. With
  no overlap the plan omits it.

The two gates are independent, so a plan can earn one section and not the other. The plan states its
verdict in one line either way, for example "5 slices, straight chain, numbered list is clearer, skipping
both". That line makes the judgment visible, and a word from you overrides it.

When the plan earns a slice graph, it shows the graph during its quiz too. Reviewing the drawn graph is
how a wrong dependency gets caught before it is written. The drawing does not reshape the decomposition,
which the quiz already settled.

A single-slice plan writes no epic, so it carries neither section.

## Where they render

Markdown is what reaches the reader on the code host. Codeberg renders markdown and mermaid in issue
bodies, so the slice graph draws itself in the epic issue. A slice store that renders neither mermaid nor
HTML shows the graph as a fenced code block, legible but unrendered. The touch map is plain text, so it
renders everywhere.

superdev ships no renderer, no stylesheet, and no template. The epic carries no HTML.

## Non-goals and rejected directions

`## Non-goals` is a further optional epic section. It names a thing the plan deliberately does not
build, from the interview's own scoping or from a brainstorm intent. It is advisory in the same way, and
`/superdev:implement` never reads it.

A `/superdev:brainstorm` intent can carry **Rejected directions**: directions explored and dropped, with
the reason each one lost. `/superdev:plan` routes each one to a durable home before it deletes the intent
file. A rejected approach lands in the relevant ADR's `Considered options`. A rejected scope becomes an
epic non-goal. A single-slice plan writes no epic, so a rejected scope there is named in the lone slice's
`spec` as excluded. The plan forwards only what a future reader would plausibly re-propose, and says what
it filtered out.

## Diagrams in an ADR

An ADR that decides how components relate carries a mermaid diagram beside its prose when the relations
are non-trivial. The threshold is roughly three or more components, or an edge a sentence cannot state
plainly. Every node is a component the prose also names. An ADR records a point in time, so its diagram
never goes stale the way a live architecture picture would.

## The design sketch is a different artifact

The epic's visuals serve the reviewer of the plan. The author of the plan holds a design nobody has shown
them, and the design sketch serves that reader (**How it works: Design sketch**, ADR 0036). The sketch
draws the components in a self-contained HTML file outside the epic. The epic sections draw dependency
order and file collisions in markdown.
