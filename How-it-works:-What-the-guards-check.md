superdev holds a few rules with hooks, because a prompt alone cannot hold them. No hook reads a Bash command into words. Each guard denies by the text of the call, by the file a tool call targets, or it detects a change after the fact.

## What it does

- **merge-guard.** A subagent cannot integrate. The guard checks the Bash call of a subagent only, and the controller's calls pass. It denies a line that holds `git`, `gh`, `tea`, or `scope.js` and, later on that line, `push`, `merge`, `rebase`, or `pull` as a word, or `m` after `tea`, its merge alias. A lead word written after a backslash, such as `\git push`, counts. A word joined by a hyphen is no verb, so `dod-merge` and `merge-guard.js` pass. `gh api -X PUT repos/o/r/pulls/1/merge` is denied through its trailing `/merge`.
- **tree-guard.** A dispatched implementer cannot write with Edit, Write, or NotebookEdit into a checkout of a repository that holds a run, outside that repository's `.superdev/`, and cannot write into the repository's git directory. A call the guard cannot judge passes.
- **Outside edits of a run's ledger or trace.** No hook refuses them. `scope.js` keeps a digest of `ledger.md` and `trace.log` in the run root. A verb that writes to the run compares both files with the digest first. A file that differs prints one warning naming it, appends a `tamper` line to the trace, and the verb goes on.
- **Untraced writes and full-suite runs.** The run trace records a file edit only from a file-tool event, and a test run only from `scope.js test` or `scope.js fail-to-pass`. A path a slice's commits change with no `edit` line is an untraced write, which `scope.js untraced` lists and the review grades. An implementer's full-suite run is a review finding.

## Where you meet it

A merge-guard denial names the rule and the heredoc form that passes. A tree-guard denial names the checkout. A `tamper` warning appears on stderr of the `scope.js` verb that found the edit.

merge-guard denies some ordinary subagent commands that integrate nothing: `git stash push -u -m <tag>`, a command naming a branch that ends in `/merge` or `/push`, and a search for the text, such as `grep -rn "git push" plugin`. A subagent rewrites such a command, and the controller runs it where needed. A commit message passes when it is written through a heredoc and no line of it holds a lead word followed by a verb.

## Limits

The guards cover what a model normally writes. A command built at run time, such as `G=git; $G push`, passes. Airtight isolation of a subagent is the platform's job, and branch protection on the code host is the backstop for a merge.

## How to configure it

Nothing to configure. The hooks run through `hooks/hooks.json` and need only `node`.
