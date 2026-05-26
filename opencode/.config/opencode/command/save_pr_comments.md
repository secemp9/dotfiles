---
description: Fetch GitHub PR comments to a thoughts artifact, creating or updating
---

<task>
Fetch all review comments from the current PR (or a specified one), normalize them into a readable thread format with code context, and write them to a thoughts artifact. If the artifact already exists, overwrite it with the current state.

This is a capture command — it documents what exists, it does not triage, fix, or reply.
</task>

<workflow_contract>
1. ALWAYS exhaust gh_get_comments pagination before writing — never write a partial capture.
2. ALWAYS overwrite the existing pr_comments artifact if one exists — do not create versioned copies.
3. ALWAYS capture bounded code snapshots for anchored comments using direct `read` calls.
4. NEVER triage, judge severity, draft replies, or recommend fixes — this is a raw capture.
5. NEVER call `tools_ask_agent`, `tools_gh_add_comment_reply`, or any implementation/planning tools.
6. If the PR cannot be determined, ask the user — do not guess.
7. Write the artifact before returning the summary.
</workflow_contract>

<userMessage>
$ARGUMENTS
</userMessage>

<process>

<step name="interpret_scope" id="1">
## Step 1: Determine PR and Scope

1. If the user provided a PR number (e.g., `pr 1458`), use it.
2. Otherwise, call `tools_gh_get_comments` without `pr_number` to attempt autodetection from the current branch.
3. If autodetection fails, call `tools_gh_get_prs` to list open PRs and select the one matching the current branch.
4. If still ambiguous, ask the user to specify.

**Default scope** (unless user overrides):
- `comment_source_type=all` (review + issue comments)
- `include_resolved=false` (unresolved only)

**Supported user modifiers:**
- `pr 123` — explicit PR number
- `include resolved` — include resolved threads
- `all comments` — all comment sources
- `humans only` / `robots only` — filter by author type
</step>

<step name="fetch_comments" id="2">
## Step 2: Exhaust Pagination

1. Call `tools_gh_get_comments` with the chosen PR and scope filters.
2. Repeat while the tool output indicates more results (`has_more=true`).
3. Stop immediately when the tool says the sequence is complete.
4. Do NOT call again after completion — identical calls restart from page 1.
5. If the sequence appears to rewind unexpectedly, restart intentionally from page 1 and note it.
6. Preserve all returned pages in memory until full capture is complete.
7. Record: `owner`, `repo`, `pr_number`, `pr_url`, `shown_threads`, `total_threads`, `has_more`.
8. If no comments exist, continue through artifact writing with an empty-result artifact.
</step>

<step name="normalize_threads" id="3">
## Step 3: Normalize Into Threads

1. Treat comments with no `in_reply_to_id` as thread parents.
2. Use the parent comment's `id` as the thread anchor.
3. Attach replies by `in_reply_to_id`, preserving chronological order.
4. For each thread capture when present:
   - Thread anchor (parent `id`)
   - `path`, `line`, `side`
   - Parent `html_url`
   - Ordered comments: `id`, author, `is_bot`, `body`, `html_url`, timestamps
5. If a field is absent, mark it as unavailable — do not invent values.
</step>

<step name="code_snapshots" id="4">
## Step 4: Capture Code Snapshots

1. Build a unique set of `(path, line)` anchors from threads where both are available.
2. Deduplicate identical anchors and merge overlapping windows in the same file.
3. Use direct `read` calls — roughly 8 lines before and 8 lines after the anchored line.
4. Label every snippet as a **current checkout snapshot**, not the historical state the reviewer saw.
5. If a file is missing or the line is out of range, record `snippet unavailable` with the reason.
6. Do not chase moved code or widen scope beyond the bounded window.
</step>

<step name="write_artifact" id="5">
## Step 5: Write the Artifact

Write with `tools_thoughts_write_document` using `doc_type="artifact"` and filename `pr_comments.md`. This always overwrites any existing capture.

**Structure:**

### Header
```
# PR #{number} — Review Comments Capture
| Field | Value |
|-------|-------|
| **PR** | #{number} — TITLE |
| **URL** | PR_URL |
| **Captured** | TIMESTAMP |
| **Scope** | unresolved only / all / humans only / etc. |
```

### Summary
- Thread count (shown / total)
- Comment count
- File paths represented
- Any pagination or capture caveats

### Threads
For each thread:
```
## Thread: PATH:LINE (or "general" if no anchor)

**Status:** unresolved / resolved
**URL:** PARENT_HTML_URL

### Code Context (current checkout)
\```LANG
LINE_NUMBERS: CODE
\```

### Comments

**AUTHOR** (DATE):
> COMMENT_BODY

**AUTHOR** (DATE):
> REPLY_BODY
```

### Footer
- Suggestions: `run /review_pr_comments`, `run /resolve_pr_comments_openai`
</step>

<step name="return_summary" id="6">
## Step 6: Return Capture Summary

Summarize concisely:
- PR number and title
- Scope used
- Thread count and comment count
- Artifact path written
- Whether this was a fresh capture or an update of an existing one
- Any caveats (pagination restart, missing snippets, autodetection used)
</step>

</process>

<guidance>
- This command is a **data capture tool**, not an analysis tool. Keep judgment out of the artifact.
- If the user says "update" or "refresh", they want the existing artifact overwritten with current state.
- Threads where all comments are from bots (e.g., coderabbitai) should still be captured unless the user explicitly filtered with `humans only`.
- Code snapshots are best-effort — if the branch has changed since the review, snippets may not match what the reviewer saw. Always note this.
- For PRs with many threads (>20), consider noting which files have the most activity in the summary.
</guidance>

<completion_gate>
## Done When
1. You asked a clarification question because the PR could not be identified, OR
2. You exhausted pagination, wrote the artifact (creating or overwriting), and returned the capture summary.
</completion_gate>
