---
description: Save the current GitHub PR description and comments to thoughts workspace
---

<task>
Run `capture_pr_comments.py` to save the current PR's metadata, description, and comments
to `thoughts/{branch}/artifacts/github_pr_comments.md`. Then relay its output.
</task>

<userMessage>$ARGUMENTS</userMessage>

<rules>
1. Run the script. Relay its output. That's the whole job.
2. Do NOT list commands, check tool availability, or inspect the file after. The script prints everything you need.
3. Do NOT read, grep, or verify the artifact -- the script already validates and prints counts.
4. Do NOT summarize, analyze, or triage the PR content. Just relay what the script printed.
5. Do NOT rewrite or inline the script. Just run it.
6. If it fails, read the error and report it. Do not start over with a different approach.
</rules>

<how>
Run this in bash (directly if you have bash access, or via orchestrator bash session):

```bash
capture_pr_comments.py
```

If `$ARGUMENTS` contains a PR number, pass it:

```bash
capture_pr_comments.py 1444
```

The script:
- auto-detects branch and PR
- fetches all data via `gh pr view` and paginated `gh api`
- reconstructs inline review comment threads
- writes `thoughts/{branch}/artifacts/github_pr_comments.md` (always overwrites)
- prints: `Artifact:`, `Reviews:`, `Conversation comments:`, `Inline review comments:`

**Relay those four printed lines as your response. Nothing else.**
</how>
