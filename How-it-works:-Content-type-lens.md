The doc agents check whether prose is true and whether it reads to the writing standard. The
content-type lens checks a third thing: what kind of information a document gives its reader (ADR 0014).
This page covers the four content types, the gap the lens reports, where the doc agents apply it, and
why no repo can turn it off.

## The four types

`references/content-types.md` names four kinds of information documentation carries:

- **Interface.** What a part is called: a flag, a field name, a menu item, a config key.
- **Reference.** Data the reader looks up: a field mapping, a status table, a list of options. It
  assumes the reader already knows what to do with the value.
- **Conceptual.** Why the thing exists, when to reach for it, and when not to. It answers whether the
  thing applies to this reader.
- **Procedural.** The steps that perform a task. `references/controlled-prose.md` owns the rules for
  writing a procedure.

The type classifies a passage, not a file. One document carries several types, and a single `AGENTS.md`
section may hold all four.

## The conceptual layer

Reference text answers what. Procedural text answers how. Neither answers whether. A reader who cannot
tell whether a thing applies to them reads the whole document and still cannot act on it. Such a
document passes every grounding check and leaves a newcomer stuck. Conceptual information is the hardest
type to write, because it needs understanding beyond the interface, and it is the type most often absent.

The lens asks one question of every document: does a reader learn why this exists and when to use it?

## When the lens reports a gap

The lens reports an absent conceptual layer only where the gap leaves a reader unable to decide whether
the thing applies to them. That is the whole test. Three cases are exempt:

- A pure lookup table, when a document that links to it carries the why.
- A passage whose surrounding document already answers whether, at the level this reader needs.
- Code, identifiers, command syntax, and fenced blocks, which hold no prose layer that could go missing.

A document that carries only one or two of the four types is not a finding. Most documents legitimately
carry one or two. The finding names an absent decision, never an absent category.

## Where you meet it

Both doc agents read `references/content-types.md` at dispatch.

`doc-writer` applies the lens in every pass it writes: the in-repo docs and the knowledge base. The
knowledge base holds feature specifications and design overviews, which are conceptual content by
definition, so the lens carries at least as much weight there. The writer puts the conceptual layer where
the reader needs it, usually before the steps. Two sentences often carry it: what the thing is for, and
the case it does not cover. The writer does not pad a document to reach all four types.

`doc-reader` checks the lens in Pass 1, its cold, whole-file read. It reports a gap as `conceptual:`,
with evidence: what the document does cover, and the decision a reader still cannot make. The tag is
distinct from `assumes:`, which names an undefined term rather than an absent rationale. Because Pass 1
is whole-file, the reader may report a conceptual gap that predates the writer's edit. The pass runs
unchanged in `/superdev:document audit`.

## How findings are ordered

`doc-reader` returns its findings most-severe-first. A false claim outranks an incomplete one, which
outranks a style breach. `conceptual:` sits with the incomplete findings, above `style:` and below the
tags for a false or unverified claim. `/superdev:document` grants one fix round and hands the findings
over in that order, so the round spends itself on the worst finding first.

## Why it is not configurable

The writing standard is a pointer, and a repo may set it to `none` or to its own style guide (**How it
works: Writing standard**). A repo that declines a prose style still owes its readers the conceptual
layer. Content coverage is a completeness property, not a style, so it lives outside that pointer and
always applies. The lens adds no lifecycle status and no gate.
