---
description: Save the current Linear ticket to thoughts workspace
agent: Linear
---

<task>
Save the Linear ticket associated with the current git branch to the thoughts workspace as ticket.md.
Capture ALL available data from Linear including comments, attachments, relations, and history.
</task>

<workflow_contract>
1. ALWAYS fetch comments separately - they are not included in basic issue data
2. ALWAYS include every piece of available information - nothing should be omitted
3. NEVER write ticket.md without first confirming comments were retrieved
4. If comments exist but couldn't be fetched, explicitly note the failure
5. ALWAYS use Linear tools only for ticket data collection and documentation
6. NEVER use Playwright, browser automation, or web browsing tools for this command
7. ONLY capture the ticket associated with the current branch/worktree unless the current ticket itself explicitly references related issues in its own returned data
8. NEVER search for, inspect, or document other potentially related tickets that are not explicitly mentioned on the current ticket
9. ONLY use these two Linear tool calls: read_issue (once) and get_issue_comments (repeat until all fetched). That is it. Do NOT call search_issues, get_metadata, or any other Linear tool. If read_issue does not return a field, write N/A — do NOT go looking for it elsewhere.
10. Do NOT use todowrite for this command — it is simple enough to execute directly
11. Do NOT try to fetch team metadata, workflow states, project details, or any supplementary data beyond what read_issue and get_issue_comments return
</workflow_contract>

<process>

## Step 1: Identify the ticket

Get the current git branch name:
`git branch --show-current`

Extract the ticket identifier from the branch name. Look for patterns like:
- eng-65 or ENG-65 
- gen-123 or GEN-123
- Any XXX-NNN pattern where XXX is a team key and NNN is the issue number

## Step 2: Fetch ticket data from Linear

You have exactly TWO tool calls available. No others. Do not improvise.

### 2a: read_issue(issue: "ENG-XXX")
Call this ONCE. It returns whatever Linear provides — title, description, status, priority, assignee, relations, etc. Whatever fields are present, use them. Whatever fields are missing, write N/A in the artifact. Do NOT make additional calls to fill gaps.

### 2b: get_issue_comments(issue: "ENG-XXX")
Call this ONCE (or repeat if paginated — keep calling until all comments are fetched). This is the only tool you may call more than once, and only to paginate through all comments.

### What you do NOT do:
- Do NOT call search_issues
- Do NOT call get_metadata
- Do NOT call any tool to look up team names, workflow states, project details, or anything else
- Do NOT use ask_agent or sub-agents
- Do NOT use todowrite
- If read_issue returns a field (relations, labels, attachments, etc.), include it. If it doesn't, write N/A. That's it.

## Step 3: Write comprehensive ticket.md

Write to: thoughts/{branch-name}/artifacts/ticket.md

Use this format:

```
# [IDENTIFIER] TITLE

| Field | Value |
|-------|-------|
| **Status** | STATUS_NAME (STATE_TYPE) |
| **Priority** | PRIORITY_NUMBER - PRIORITY_LABEL |
| **Assignee** | USER_NAME or Unassigned |
| **Creator** | USER_NAME |
| **Team** | TEAM_NAME (TEAM_KEY) |
| **Project** | PROJECT_NAME or N/A |
| **Milestone** | MILESTONE_NAME or N/A |
| **Cycle** | CYCLE_NAME or N/A |
| **Due Date** | DATE or N/A |
| **Estimate** | POINTS points or N/A |

| Timestamp | Value |
|-----------|-------|
| **Created** | CREATED_AT |
| **Updated** | UPDATED_AT |
| **Started** | STARTED_AT or N/A |
| **Completed** | COMPLETED_AT or N/A |

**Labels:** label1, label2, label3 (or *None*)

**URL:** LINEAR_URL

---

## Description

FULL_DESCRIPTION_MARKDOWN_CONTENT

(If empty: *No description provided.*)

---

## Comments (X total)

### AUTHOR_NAME
**DATE_TIME** (edited: EDIT_TIME or never)

FULL_COMMENT_BODY_MARKDOWN

---

### AUTHOR_NAME  
**DATE_TIME**

FULL_COMMENT_BODY_MARKDOWN

---

(If no comments: *No comments.*)

---

## Attachments

- [FILENAME](URL) - uploaded by USER on DATE
- [FILENAME](URL)

(If no attachments: *No attachments.*)

---

## Relations

| Type | Issues |
|------|--------|
| **Blocks** | ENG-XX, ENG-YY or *None* |
| **Blocked by** | ENG-ZZ or *None* |
| **Related to** | ENG-AA or *None* |
| **Duplicates** | ENG-BB or *None* |
| **Duplicated by** | ENG-CC or *None* |
| **Parent** | ENG-DD or *N/A (top-level issue)* |

---

## Sub-issues

| Status | ID | Title |
|--------|----|-------|
| ☐ | ENG-66 | Sub-task title |
| ☑ | ENG-67 | Completed sub-task |

(If no sub-issues: *No sub-issues.*)

---

## Activity Log

| Date | Change |
|------|--------|
| DATE | Status changed from X to Y by USER |
| DATE | Assigned to USER by ASSIGNER |
| DATE | Label "LABEL" added by USER |

(If no activity available: *Activity log not available.*)
```

## Step 4: Validate completeness

Before finishing, verify:
- [ ] Comments section populated (or explicitly marked as "No comments" if none exist)
- [ ] All metadata fields filled (use N/A for missing, never leave blank)
- [ ] Description preserved with full markdown
- [ ] Relations section populated
- [ ] File successfully written

</process>

<guidance>
- The ticket.md must be a COMPLETE 1:1 representation of everything in Linear
- Comments are CRITICAL - if the issue has comments, they MUST appear in ticket.md
- Include ALL available information - when in doubt, include it
- Use Linear tools only; this command must never rely on Playwright, browser automation, or manual web browsing
- Stay scoped to the current branch/worktree ticket; do not chase extra tickets unless the current ticket itself explicitly mentions them
- Use markdown tables for structured data
- Preserve description and comment markdown formatting exactly
- If a field is not available or empty, explicitly note N/A or None
- If an API call fails, note the failure explicitly rather than silently omitting data
- The file should be readable as standalone documentation of the full ticket
</guidance>

<completion_gate>
## Done When
1. ticket.md exists at thoughts/{branch-name}/artifacts/ticket.md
2. Comments section is populated (with actual comments OR explicit "No comments" note)
3. All sections from the template are present
</completion_gate>

$ARGUMENTS
