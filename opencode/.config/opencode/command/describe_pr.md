---
description: Generate a PR Description
agent: Bash
---

# Generate PR Description

You are tasked with generating a comprehensive pull request description following the repository's standard template, and then either creating a new PR or updating an existing one.

**User message (if any):** $ARGUMENTS

## Steps to follow:

1. **Ensure the branch is pushed and detect whether a PR already exists:**

   **First, check if the branch has been pushed to the remote:**
   ```bash
   git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>&1
   ```
   - If this **fails** ("no upstream configured" or similar), the branch has never been pushed.
     Push it now -- do not ask the user, just do it:
     ```bash
     git push -u origin $(git branch --show-current)
     ```
     `gh pr create` requires the branch to exist on the remote. If you skip this, it will
     fail with "you must first push the current branch to a remote." Do not wait for that
     error -- push proactively.

   **Then, check if a PR exists:**
   ```bash
   gh pr view --json number,title,url 2>&1
   ```
   - If the command **succeeds** (exits 0 and returns JSON), a PR already exists. Record the PR number, title, and URL. You will **update** this PR later.
   - If the command **fails** (non-zero exit, e.g. "no pull requests found"), no PR exists yet. You will **create** a new PR later.

2. **Get the PR description template:**
   - Call `tools_thoughts_get_template` with `template=pr_description`
   - Read the template carefully to understand all sections and requirements

3. **Gather comprehensive information about the changes:**
   - If a PR already exists:
     - Get the full PR diff: `gh pr diff {number}`
     - Get commit history: `gh pr view {number} --json commits`
     - Review the base branch: `gh pr view {number} --json baseRefName`
     - Get PR metadata: `gh pr view {number} --json url,title,number,state`
   - If no PR exists yet:
     - Determine the base branch by checking what the default branch is: `gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'` (fall back to `main` if this fails)
     - Get the diff against the base branch: `git diff $(git merge-base HEAD origin/{base_branch})..HEAD`
     - Get the commit history since diverging: `git log $(git merge-base HEAD origin/{base_branch})..HEAD --oneline`
   - If you see the error "No default remote repository has been set", instruct the user to run `gh repo set-default` and select the appropriate repository

4. **Check for existing description (MCP):**
   - If a PR exists, call `tools_thoughts_list_documents` and filter `doc_type = "artifacts"` with filename `pr_{number}_description.md`
   - If found, read it and inform user you'll be updating it
   - Consider what has changed since last description

5. **Analyze the changes thoroughly:** (think deeply about the code changes, their architectural implications, and potential impacts)
   - Read through the entire diff carefully
   - For context, read any files that are referenced but not shown in the diff
   - Understand the purpose and impact of each change
   - Identify user-facing changes vs internal implementation details
   - Look for breaking changes or migration requirements

6. **Handle verification requirements:**
   - Look for any checklist items in the "How to verify it" section of the template
   - For each verification step:
     - If it's a recipe you can run, use the Just MCP tools:
       - Discover available recipes with `tools_cli_just_search` (e.g., search for "check", "test")
       - Execute recipes with `tools_cli_just_execute` (e.g., run the "check" and "test" recipes)
     - If it passes, mark the checkbox as checked: `- [x]`
     - If it fails, keep it unchecked and note what failed: `- [ ]` with explanation
     - If it requires manual testing (UI interactions, external services), leave unchecked and note for user
   - Document any verification steps you couldn't complete

7. **Generate the PR title and description body:**
   - Compose a clear, concise PR **title** summarizing the changes
   - Fill out each section from the template thoroughly:
     - Answer each question/section based on your analysis
     - Be specific about problems solved and changes made
     - Focus on user impact where relevant
     - Include technical details in appropriate sections
     - Write a concise changelog entry
   - Ensure all checklist items are addressed (checked or explained)

8. **Save and sync the description (MCP):**
   - Call `tools_thoughts_write_document`:
     - `doc_type`: "artifact"
     - `filename`: `pr_{number}_description.md` (use a temporary identifier like the branch name if no PR number exists yet)
     - `content`: completed description from template
   - Sync via Just tools: execute the "thoughts_sync" recipe using `tools_cli_just_execute`

9. **Create or update the PR:**
   - **If a PR already exists** (detected in step 1):
     - Update it: `gh pr edit {number} --title "PR TITLE HERE" --body "PR DESCRIPTION BODY HERE"`
     - After thoughts sync, the file will be at a path in thoughts/active/{branch}/artifacts/
     - Execute the "pr-update-autogen" recipe using `tools_cli_just_execute` with the PR number and artifact path as arguments
     - This preserves any human notes outside the autogen markers
     - Confirm update successful
   - **If no PR exists** (detected in step 1):
     - Determine the base branch (use the value found in step 3, defaulting to `main`)
     - Create it: `gh pr create --base {base_branch} --title "PR TITLE HERE" --body "PR DESCRIPTION BODY HERE"`
     - Record the new PR URL from the output
   - If any verification steps remain unchecked, remind the user to complete them before merging

10. **Report the result:**
    - Print the PR URL (either the existing one or the newly created one)
    - Summarize whether the PR was created or updated
    - Note any verification steps that still need manual attention

## Important notes:
- This command works across different repositories - always read the local template
- Be thorough but concise - descriptions should be scannable
- Focus on the "why" as much as the "what"
- Include any breaking changes or migration notes prominently
- If the PR touches multiple components, organize the description accordingly
- Always attempt to run verification commands when possible
- Clearly communicate which verification steps need manual testing
