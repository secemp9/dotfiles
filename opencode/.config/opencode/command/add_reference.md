---
description: Add a git repository as a thoughts reference (uses shell git for reliable cloning)
agent: Bash
---

<task>
Add a git repository as a thoughts reference for the current branch. Uses the `thoughts` CLI (which delegates to shell git for cloning, inheriting system SSH agent, credential helpers, and 1Password) instead of the MCP tool (which uses gitoxide with no credential provider and often fails with "Fetch failed").
</task>

<process>
<step_1>
Parse the input. The user provides a repository identifier which can be:
- A full HTTPS URL: `https://github.com/org/repo`
- A full SSH URL: `git@github.com:org/repo.git`
- A shorthand: `org/repo` (assume GitHub, expand to `https://github.com/org/repo`)

If the input is a shorthand `org/repo` (no protocol prefix, no dots before the slash), expand it to `https://github.com/org/repo`.
</step_1>

<step_2>
Verify the repository is reachable:
```
git ls-remote <url> HEAD
```
If this fails, report the error and stop.
</step_2>

<step_3>
Run the thoughts CLI to add the reference:
```
thoughts references add <url>
```
This command:
- Validates the URL
- Adds it to `.thoughts/config.json`
- Clones the repo using shell git (with full credential support)
- Registers the mapping in `~/.config/agentic/repos.json`
- Mounts the reference
</step_3>

<step_4>
If step 3 fails or the reference was already in config but not cloned, run:
```
thoughts references sync
```
This forces a re-sync of all references using shell git.
</step_4>

<step_5>
Verify the reference is available by running:
```
thoughts references list
```
Confirm the new reference appears and report:
- The reference identifier (org/repo)
- Whether it was cloned and mounted successfully
- The mount path
</step_5>
</process>

<guidance>
- Always prefer the CLI (`thoughts references add`) over the MCP tool (`thoughts_add_reference`) because the CLI uses shell git which inherits system credentials.
- If `thoughts` CLI is not found, fall back to manual steps: add the URL to `.thoughts/config.json` references array, then `git clone <url> ~/.thoughts/clones/github.com/<org>/<repo>`, then `thoughts references sync`.
- The reference will be mounted at `.thoughts-data/references/<org>/<repo>` relative to the main repo root.
</guidance>

<userMessage>$ARGUMENTS</userMessage>
