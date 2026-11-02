## What it does

On the full tier, superdev gives each slice its own slicetree, a separate checkout under
`.superdev/scopes/<scope>/slicetrees/`. The slice's implementer must write only there. Your own checkout
stays untouched while the run works.

A guard checks every file the implementer writes with the Edit, Write, or NotebookEdit tool. It refuses a
write that would land in a checkout of your repository outside `.superdev/`, for example in the checkout
you started the run from. The file does not change. The refusal names the path the implementer aimed at,
and gives the same path relative to the checkout, so the implementer writes it under its slicetree
instead. The same refusal covers your repository's Git directory, such as `.git/config`, a linked
worktree's own Git directory, and a submodule's Git directory under `.git/modules/`.

The guard judges where the bytes would land, not how the path is spelled. A relative path, a `..`
segment, a symbolic link, and a path in the wrong letter case all count as the place they lead to. A
symbolic link inside a slicetree that leads into your checkout is refused.

These writes pass:

- a write into a slicetree, or into the run's own files under `.superdev/`;
- a write into a repository that holds no superdev run, such as a temporary test repository;
- a write by you, by the controller, or by any other agent, the doc-writer included.

## Where you meet it

You meet it during `/superdev:implement` on the full tier, when a plan has more than three slices. The
lite tier dispatches no implementer, so the guard has nothing to check there. A refusal appears in the
implementer's own tool output, and the implementer repeats the write at the right path.

## Limits

The guard reads file tools only. A shell command that writes a file, such as `sed -i` or `cat >`, is not
checked. The guard also cannot tell which slicetree an implementer was given, so a write that lands in the
wrong place under `.superdev/` passes.

When the guard cannot work out where a path lands, for example because a Git call fails or takes too
long, it lets the write through. A wrong write shows up in `git status` and is easy to revert, and a
short Git failure must not stop every write in a run.

A Git directory reached by its real path outside `<repo>/.git` passes. Examples are the target of a
symbolic-link `.git` and the directory a `--separate-git-dir` repository names.

## How to configure it

There is nothing to configure. The guard is part of the plugin's hooks and is active whenever superdev is
installed.
