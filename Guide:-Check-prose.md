superdev ships a writing standard for documentation, called controlled prose. `/superdev:document`
applies it to the docs a run touched, and only in a repo that opted in. `/superdev:prose-check` applies
the same rules to one piece of prose at any time, in any repo.

## When to use it

Reach for the command when you want a verdict on prose that no run produced:

- A file you wrote by hand.
- The prose that a branch or a commit range added.
- Text you paste into the prompt.

Each of those is one invocation. The command checks one item at a time, so a directory or a glob is
outside it.

## What it checks against

The command reads `references/controlled-prose.md` by name, in every repo. It never reads the
`## Writing standard` pointer in `docs/agents/documentation.md` to decide whether to run (ADR 0057). A
repo that never ran `/superdev:setup` gets the same check as a repo that opted in.

That standard leaves six rules to each repo: spelling convention, compound formation, case and
possessive forms, number and date format, quotation marks, and terms left in another language. The
command reads those answers from `docs/agents/documentation.md` when the file states them. When an
answer is missing, the command skips that one sub-rule and names the gap in its report.

## What the report says

The report opens with the mode the command inferred. Strict mode holds a sentence to 20 words and
expects the imperative, for procedures, warnings, and error text. Relaxed mode holds a sentence to 25
words, for descriptive prose such as an `AGENTS.md` file or an ADR.

The findings follow, grouped under the standard's own section headings, such as `Words`, `Verbs`, and
`Sentences`. Each finding quotes the offending text, names the rule it breaks, and gives the corrected
text. Prose that breaks no rule reports zero findings and changes nothing.

## What it leaves alone

The standard states its own scope, and the command follows it:

- Code, identifiers, command syntax, file paths, and configuration keys.
- Text inside fenced code blocks and inline code spans.
- Quoted output and quoted error strings.
- Voiced prose, such as a README hero paragraph.

A range check narrows the target further. It judges the lines the range added, and leaves untouched
prose in the same file alone.

## Rewriting

The default run reports and edits nothing. A trailing `-- fix` asks for a rewrite instead. For a file or
a range, the command edits the file in place and says which findings it applied. For pasted text it
prints the rewritten text, because no file exists to edit.
