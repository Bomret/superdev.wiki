superdev reads every setting you can change from one file, `.superdev/info.json` in the main working tree of your repository. It reads no environment variable of its own.

## Where you meet it

You meet it in three places:

- A `git push` that takes longer than expected. The message names the bound and the key that sets it.
- A fail-to-pass check that a slow test command ends too early.
- A knowledge-base publish that stops because a command ran past its bound, or because several `tea` logins match the host.

## Why a file

A file shows what is set. It belongs to one repository, and the plugin documents it. An environment variable is invisible: nothing in the repository shows it, and any process can change it. `.superdev/` is git-ignored, so the file also holds values that identify you, such as a login, and no teammate inherits them.

## The keys

Every key is optional. A missing file, section, or key keeps the default. A value that is not a whole number from 1 to 2147483647 counts as absent, and superdev names the key once on stderr.

| Key | Default | What it sets |
|-----|---------|--------------|
| `code-host.pushTimeoutMs` | 60000 | The time bound, in milliseconds, on every network git call that puts a scope branch on the remote. |
| `verification.failToPassFloorMs` | 10000 | The floor, in milliseconds, under the time bound of the fail-to-pass second run. The bound is ten times the first run, or this floor, whichever is larger. |
| `knowledge-base.timeoutMs` | 30000 | The time bound, in milliseconds, on every command of the knowledge-base backend. |
| `knowledge-base.teaLogin` | none | For the Codeberg wiki seed: the name of the `tea` login to use when several match `https://codeberg.org`. |

An example:

```json
{
  "code-host": { "pushTimeoutMs": 120000 },
  "knowledge-base": { "teaLogin": "codeberg-work" }
}
```

`/superdev:setup` writes a key when you ask it to. You can also edit the file by hand at any time.

## What a knowledge-base backend command receives

A knowledge-base backend command takes one argument, `$1`, the path of a JSON file. The file holds the page `title`, the `bodyFile` path (for `create` and `update`), the `find` result's fields under `found`, and the whole `knowledge-base` section of `.superdev/info.json` under `operator` (an empty object when the section is absent). The command reads what it needs with `jq`. The file is private to you and is removed after the command ends, whatever its outcome. No value reaches the command text, so a page title cannot inject shell code.

A command that still names a `SUPERDEV_KB_` variable is refused before any backend call. Re-run `/superdev:setup` to rewrite the commands from the seed.
