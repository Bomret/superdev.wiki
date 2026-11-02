
superdev runs on Windows when Claude Code uses Git Bash as its shell.

## What you need

- **Git for Windows.** It provides Git Bash and puts `sh` on the PATH. Claude Code uses Git Bash for its Bash tool when Git for Windows is installed.
- **Node.** Every superdev hook runs under `node`, so `node` must be on the PATH.
- **`jq`**, if your slice store or knowledge-base backend uses it. The Jira, Forgejo, GitHub, and Confluence setups call `jq`. Git for Windows does not ship it.

## What superdev does on Windows

- Your test command, full or focused, runs under `sh` from the PATH, the same shell on every platform. The test runs and the fail-to-pass check therefore run one command one way.
- A knowledge-base backend command runs under `sh` from the PATH.
- When a test run exceeds its time bound or is interrupted, superdev ends the run and every process it started. On Windows a process whose parent already exited can outlive the run.
- A path written the Git Bash way, such as `/c/Users/you/repo`, means the same folder as `C:/Users/you/repo`.

## What is not supported

- Windows without Git Bash, where Claude Code uses PowerShell as its shell.
- Running superdev's own test suite on Windows. That concerns superdev's maintainers only.
