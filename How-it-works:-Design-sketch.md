`/superdev:plan` ends its interview holding a design for the feature. The design sketch is a throwaway
HTML page that shows you that design before any slice exists (ADR 0036). This page covers when the plan
offers the sketch, what the page carries, how you correct it, and what the sketch is not.

## Why it exists

A slice specification names domain shapes and interfaces, and leaves their structure out on purpose. The
plan's quiz asks you to approve slice granularity and dependencies. Neither step shows you what the
feature is made of. The sketch closes that gap for one reader: the operator running the interview.

The epic's own visuals serve a later reader, the person reviewing the pull request (**How it works: Plan
visuals**). They draw the dependency order and the files, where the sketch draws the components.

## When the plan offers it

The offer comes in the plan's slicing section, after the grounding step has mapped the existing code and
before decomposition starts. At that point no slice is cut, so a design correction costs nothing. The
plan asks whether you want a sketch.

When you decline, the plan writes no file and loads none of the sketch contract. Decomposition proceeds
as it otherwise would.

When you accept, the plan first runs the grounding pass where it had skipped one. For a small change in
familiar code the plan normally skips that pass. A card marked `changed` needs code the plan has read
rather than guessed, so the sketch requires it. The plan then reads `references/design-sketch.md`, writes
the file, prints its path, and stops.

## What the page carries

The file holds one card per component the plan intends to add, change, or delete. A component is a unit
that acts: a module, a class, a command file, a hook, a service. A domain shape is data the code
declares, and is not a component.

Each card is marked added, changed, or deleted, and a legend at the top of the page states what the
marking means. A card carries these lines:

- The kind, in the implementation language's own word, taken from `docs/agents/toolchain.md`. A
  repository with no recorded language gets a plain word or no kind line, and no invented term.
- The name, in the vocabulary of `CONTEXT.md`. A concept the glossary lacks is reported, not renamed.
- `now` and `after`, on a changed component only: what it does today and what it becomes, stated as
  behavior and never as a diff of the file.
- The interactions with other components, each a short verb phrase with the direction explicit. A card
  lists its own outgoing interactions, so each edge appears once.
- The domain shapes the component introduces, by name, where the language has them.

A group with no components drops its heading. A plan that changes no component gets a page that says so
in one line. The page carries no introduction, no summary, and no recommendation. The cards are the whole
document.

## The wait

After the plan prints the path, you open the file in a browser and read it. A correction from you
rewrites the same file, and the plan presents it again. Decomposition starts only after you approve the
design, and the plan decomposes the design you approved.

## The artifact

The file lives at `.superdev/design/<feature-slug>.html`, where the slug is the feature label's slug.
Re-planning the same feature overwrites the same file instead of leaving a rival beside it. The plan
makes sure `.superdev/` is in the repository's `.gitignore`, and adds it when absent.

The page is pure HTML with an inline style block. It uses no JavaScript, no network request, no external
stylesheet, no build step, and no local server. It opens by double-click, works offline, and survives a
transfer to someone else. superdev ships no renderer and no stylesheet.

## What it does not do

The sketch is throwaway. It never enters the epic, the pull request, or the knowledge base, and
`/superdev:document` never reconciles it. `/superdev:status` scans `.superdev/scopes/*/` only, so it
never sees a sketch. `.superdev/design/` keeps one file per feature slug, and nothing sweeps it.

The page has no layout engine, so it is cards and text rather than a drawn graph with routed edges.
