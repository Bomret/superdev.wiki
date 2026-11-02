A repo names the prose style its doc agents write in. The writing standard is a pointer in
`docs/agents/documentation.md`, and the plugin ships one standard to point at (ADR 0012). This page
covers the three values, what the shipped standard asks of prose, which agents apply and verify it, and
what it leaves alone.

## The pointer

`/superdev:setup` asks for the writing standard during its documentation decision and records the answer
as a `## Writing standard` section in `docs/agents/documentation.md`. The section holds one of three
values:

- `controlled`: the language-neutral rule set the plugin ships, `references/controlled-prose.md`. This is
  the recommended value.
- A repo-relative path, for example `docs/style-guide.md`: the project's own style guide. The agents
  read that file instead.
- `none`: no standard applies. The agents write as they otherwise would.

A style is a property of the repo being documented, not of the agents. The pointer keeps the rules in one
shipped file that upgrades with the plugin, instead of a copy in every consumer repo that freezes at
setup time.

## What `controlled` asks of prose

The shipped standard merges rules that independent catalogues for technical documentation reach from
different languages. Every rule holds in any language, which is what makes the standard usable where a
knowledge base's `Language` is not English.

It has two modes. Strict mode covers procedural and safety text: step lists, runbooks, setup procedures,
warnings, and error messages. It applies every rule and a 20-word sentence limit. Relaxed mode covers
descriptive prose: `AGENTS.md` files, `README.md`, ADR narrative, and knowledge-base pages. It applies
every rule and a 25-word limit. The modes differ in the sentence limit and in the use of the imperative,
and in nothing else.

The rules cover words, verbs, sentences, definitions, procedures, headings, lists, tables, and
punctuation. They ask for one name for one thing, the shorter and more common word, and the active voice.
They forbid hedging, evaluative adjectives, a count of a set the repository can grow, the semicolon, and
the dash as punctuation.

## Declare per language

Some rules cannot be language-neutral. The standard lists them, and each repo answers them once in its
`## Writing standard` section: spelling convention, compound formation, case and possessive forms, number
and date format, quotation marks, and terms left in another language. Every writer after that follows the
same answer. On `controlled`, `/superdev:setup` points you at those questions.

## Who applies it

`doc-writer` reads the named standard before its first edit and applies it to the prose it writes or
rewrites, in the mode that fits the text. It reads its own text against every rule before it commits. The
standard governs the knowledge-base pass too, whatever the knowledge base's `Language` says.

`doc-reader` verifies the same standard in its Pass 3, scoped to the lines the writer's commit range
added. A breach is a `style:` finding, with the standard's section and the corrected text as evidence.
`style:` is the least severe tag the reader returns, so the fix round reaches it last.
`/superdev:document audit` has no preceding writer, so the reader skips Pass 3 there rather than flag
prose nobody touched.

When the section names a file that does not exist, the writer says so in its report and continues without
a standard. A missing style guide does not fail a doc pass.

## What it does not touch

The standard applies to prose: `AGENTS.md` files, `README.md`, ADR text, glossary entries, knowledge-base
pages, and report text. It does not apply to code, identifiers, command syntax, file paths, configuration
keys, fenced blocks, inline code spans, or quoted output. Voiced prose, such as a hero paragraph or a
pitch, needs a voice the standard removes on purpose, so it is exempt too.

The standard binds only prose an agent writes or rewrites in a dispatch. Turning it on rewrites nothing.
Untouched text is never reformatted, so a repo's docs converge on the standard as they are touched, and
files sit in a mixed style during that transition. Converting a whole file is a separate task you ask for
explicitly.

## Checking prose on demand

`/superdev:prose-check` checks one file, a commit range, or pasted text against `controlled-prose.md`,
whatever the repo's pointer says. **Guide: Check prose** covers it.
