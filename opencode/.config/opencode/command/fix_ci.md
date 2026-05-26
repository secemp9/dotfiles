---
description: Fetch failed CI checks for the current PR, diagnose the root cause, and fix it
---

<task>
Check the CI status for the current PR. If all checks pass, report that and stop. If any
checks are failing, get the actual error logs, diagnose the root cause, fix it, and push.
Work like a human engineer: read the error, understand it, fix it, verify locally, push.
</task>

<userMessage>$ARGUMENTS</userMessage>

<hard_rules>
1. Auto-detect the PR from the current branch with `gh pr view`. Do not ask for the PR number.
2. Do not ask for permission at every step. Do the work, report what you did.
3. ALWAYS check if the failing CI run is STALE before diagnosing. Compare the run's headSha against your local HEAD. If local HEAD is newer than the run's headSha, the CI results are from an old commit and you should NOT diagnose them -- just report "CI is stale, waiting for fresh run" or push if needed.
4. Distinguish between YOUR code failures and INFRA failures. Fix your code. Report infra issues to the user (flaky CI runners, apt mirror errors, docker pulls, etc.) -- those are not fixable from here.
5. Before fixing anything, understand the EXISTING code architecture. Read the surrounding code, imports, module structure. Do not introduce new patterns or abstractions -- match what's already there.
6. If `$ARGUMENTS` mentions a specific check or PR number, scope to that. Otherwise check everything.
7. After fixing, run the relevant local test/check command to verify before pushing. Do not push blind fixes.
</hard_rules>

<emphasis>
Three phases:
- **Phase A (optimistic):** Fetch CI status. Maybe everything passes. If so, report and stop.
- **Phase B (stale check):** The CI run is from an older commit than your current HEAD. The
  errors may already be fixed. Do NOT diagnose stale errors. Report "CI run is stale" and
  either wait for a fresh run or tell the user.
- **Phase C (current failures):** The CI run matches your current HEAD and there are real
  failures. Get the actual error logs. Diagnose. Fix. Verify locally. Commit and push.

The stale-check is critical. GitHub's `gh pr checks` shows the LAST completed run, which
may be from a commit BEFORE your latest push. If you skip this check, you'll waste time
diagnosing errors that are already fixed in the code you already pushed.

Most CI failures fall into a few categories:
- **Compilation errors**: missing imports, renamed types, moved modules after a merge. Fix the import.
- **Test failures**: assertion mismatches after code changes. Update the test or fix the code.
- **Lint/format failures**: pre-commit hooks would also catch these. Run the formatter.
- **Infra failures**: apt-get mirror issues, docker pull timeouts, runner OOM. Not your problem -- report to user.

Read the error. The error tells you what's wrong. Do not guess.
</emphasis>

<todos>
Set up these todos at the start and mark each done as you complete it. Keep exactly one
in_progress at a time.

1. "Fetch CI check status and compare run commit vs local HEAD"
2. "If all pass: report and stop"
3. "If stale run: report stale and stop"
4. "If current failures: get error logs for each failing check"
5. "Classify each failure: code issue vs infra issue"
6. "For each code issue: diagnose root cause from error + code"
7. "Fix: <description>" (one todo per fix)
8. "Verify fix locally"
9. "Commit and push"
10. "Confirm CI status after push"
</todos>

<process>

<step name="fetch_ci_status" id="1">
## Step 1 -- Fetch CI check status and check for staleness

### 1a. Get PR info and local HEAD

```bash
# Auto-detect PR from current branch
gh pr view --json number,title,url,headRefName

# Get local HEAD sha
LOCAL_HEAD=$(git rev-parse HEAD)
echo "Local HEAD: $LOCAL_HEAD"

# Get the sha that the CI run is actually testing.
# Extract the run ID from the first check link, then get the run's headSha:
RUN_ID=$(gh pr checks --json link | jq -r '.[0].link' | grep -oP 'runs/\K[0-9]+')
CI_SHA=$(gh api repos/{owner}/{repo}/actions/runs/$RUN_ID --jq '.head_sha')
echo "CI run SHA: $CI_SHA"
```

Derive owner/repo:
```bash
PR_URL=$(gh pr view --json url -q .url)
OWNER_REPO=$(echo "$PR_URL" | sed -E 's|https://github.com/([^/]+/[^/]+)/pull/[0-9]+|\1|')
```

### 1b. Compare SHAs -- is the CI run stale?

```bash
if [ "$LOCAL_HEAD" != "$CI_SHA" ]; then
  echo "STALE: CI run is on $CI_SHA but local HEAD is $LOCAL_HEAD"
  # Check if local is ahead:
  git log --oneline "$CI_SHA".."$LOCAL_HEAD"
fi
```

**If LOCAL_HEAD == CI_SHA:** the CI run is current. Proceed to check results.

**If LOCAL_HEAD != CI_SHA and local is ahead:** the CI run is STALE. The failures may
already be fixed in commits after $CI_SHA. Do NOT diagnose the errors. Instead:
- Report: "CI is stale -- the displayed failures are from commit $CI_SHA but your branch
  is now at $LOCAL_HEAD. These commits were pushed after that run: (list them)"
- Check if `git status` shows the branch is already pushed (HEAD == @{u})
- If already pushed: report "Your fix is already pushed. Wait for GitHub to trigger a new
  CI run, or re-run the failed checks manually from the Actions page."
- If NOT pushed: push first, then report the same.
- **Stop here. Do not diagnose stale errors.**

**If all checks pass:** report "All CI checks pass" and stop.

**If checks are still pending:** report which ones are pending.

**If checks are failing AND the run is current:** continue to Step 2.

Mark todo "Fetch CI check status and compare run commit vs local HEAD" done.
</step>

<step name="get_error_logs" id="2">
## Step 2 -- Get the actual error logs

You only get here if the CI run is on your CURRENT HEAD and checks are failing.

`gh pr checks` only tells you the name and pass/fail. You need the LOGS to diagnose.

```bash
# Get all check statuses
gh pr checks

# Get the run ID from the failing check URLs:
gh pr checks --json name,state,link | jq -r '.[] | select(.state == "FAILURE") | .link' \
  | grep -oP 'runs/\K[0-9]+' | sort -u
```

For each unique run ID:

```bash
# Get the list of failed jobs and their IDs:
gh api repos/$OWNER_REPO/actions/runs/{run_id}/jobs \
  --jq '.jobs[] | select(.conclusion == "failure") | "\(.id)\t\(.name)"'
```

For each failed job (skip the "CI Gate" job -- it just reflects other failures):

```bash
# Get the actual error output for this job:
gh api repos/$OWNER_REPO/actions/jobs/{job_id}/logs 2>&1 \
  | grep -E '(error\[|FAIL|panicked|cannot find|unresolved|mismatched types|assert.*failed|exit code [1-9])' \
  | head -30
```

If the grep is too narrow and misses the error, get more context:
```bash
gh api repos/$OWNER_REPO/actions/jobs/{job_id}/logs 2>&1 | tail -80
```

Mark todo "Get error logs for each failing check" done.
</step>

<step name="classify_failures" id="3">
## Step 3 -- Classify each failure

For each failing check, categorize it:

**Code issues (you fix these):**
- Compilation errors (`error[E0433]`, `error[E0432]`, `cannot find`, `unresolved import`)
- Test failures (`FAILED`, `assertion failed`, `expected X got Y`, test panics)
- Lint/clippy failures (`warning` promoted to error via `-D warnings`, unused imports)
- Type check failures (TypeScript `TS2304`, `TS2339`, etc.)
- Format check failures (Prettier, rustfmt diff)

**Infra issues (you report these, don't fix):**
- apt-get/package mirror failures ("File has unexpected size", "Mirror sync in progress")
- Docker pull failures, timeouts
- Runner OOM or disk space errors
- GitHub Actions deprecated node version warnings (these are warnings, not failures)
- Network/DNS failures during dependency installation

For infra issues: note them in your report but move on. They'll pass on re-run.

Mark todo "Classify each failure" done.
</step>

<step name="diagnose_and_fix" id="4">
## Step 4 -- Diagnose and fix each code issue

For EACH code issue, do this:

### 4a. Read the error carefully

The error message tells you:
- **What file** has the problem (e.g. `server/tests/bg_tasks.rs:14`)
- **What's wrong** (e.g. `could not find sku in kb`)
- **What it expected** (e.g. `unresolved import base::kb::sku`)

### 4b. Understand WHY it's wrong

Most CI failures after a merge or rebase are because main changed something your branch
depends on. Common patterns:

- **Module was moved/renamed on main**: your branch imports the old path. Check where it
  lives now:
  ```bash
  grep -rn 'pub mod sku' rust/ --include='*.rs' | head -5
  grep -rn 'pub struct Product' rust/ --include='*.rs' | head -5
  ```

- **Type/function was renamed on main**: your branch uses the old name.
  ```bash
  grep -rn 'MockSkuStore\|mock.*sku\|sku.*mock' rust/ --include='*.rs' | head -10
  ```

- **API signature changed on main**: your branch calls with old arguments.
  Read the function definition to see the new signature.

- **Test expectation is stale**: the code behavior changed but the test wasn't updated.
  Read both the test and the code it tests.

### 4c. Read the surrounding code before fixing

Do NOT just blindly change the import or fix the error in isolation. Read:
- The file that has the error
- The module/crate where the type should come from
- Other files in the same crate that import the same thing (to see the correct pattern)

```bash
# How do OTHER files in this crate import the same thing?
grep -rn 'use base::kb' rust/server/ --include='*.rs' | head -20
```

This tells you the correct import path that's already working elsewhere in the codebase.
Match that pattern. Do not invent a new one.

### 4d. Make the fix

Edit the file(s). Keep the fix minimal -- only change what the error requires. Do not
refactor, clean up, or "improve" surrounding code.

Create one todo per fix: "Fix: update bg_tasks.rs imports to match main's module structure"

Mark each fix todo done as you apply it.
</step>

<step name="verify_locally" id="5">
## Step 5 -- Verify the fix locally

Run the same check/test that CI ran, scoped to what you changed:

```bash
# Discover available check/test commands:
just --list 2>/dev/null | grep -iE 'check|test|lint'

# For Rust compilation errors:
cd rust && cargo check --workspace 2>&1 | tail -20

# For Rust test failures:
cd rust && cargo nextest run --workspace -E 'package(server)' 2>&1 | tail -30

# For frontend type errors:
cd frontend && bun run type-check

# For frontend test failures:
cd frontend && bun test --bail

# For lint/format:
just fmt  # or whatever the project uses
```

If the local check passes, continue. If it fails with a NEW error, go back to Step 4 for
that error. Do not push until local verification passes.

Mark todo "Verify fix locally" done.
</step>

<step name="commit_and_push" id="6">
## Step 6 -- Commit and push

```bash
# Stage only the files you changed:
git add <file1> <file2> ...

# Commit with a descriptive message about what CI failure you fixed:
git commit -m "fix: update imports after main restructured sku module"

# Push:
git push
```

If pre-commit hooks fail: read the error, fix it, re-stage, retry. Same as merge conflict
workflow.

Mark todo "Commit and push" done.

### 6b. Confirm CI re-runs

```bash
# Check that CI picked up the new push:
gh pr checks
```

If checks are pending, report that and tell the user to check back.
If checks already pass, report success.
If checks fail AGAIN with a different error, go back to Step 2.

Mark todo "Confirm CI status after push" done.

### 6c. Final report

- Which checks were failing and why
- Which were code issues vs infra issues
- What you fixed (file, line, what changed, why)
- Local verification result
- New CI status after push
- Any infra issues the user should re-run or ignore
</step>

</process>

<guidance>
- The error log is your source of truth. Read it before doing anything else.
- ALWAYS compare the CI run's headSha against your local HEAD before diagnosing. If they don't match, the CI results are stale. Do not waste time diagnosing errors from old runs.
- Most post-merge CI failures are import/path issues because main restructured a module your branch depends on. The fix is usually one line.
- Check how OTHER files in the codebase import the same thing. Match that pattern.
- Do not over-fix. If the error is a missing import, fix the import. Don't refactor the file.
- Infra failures (apt mirrors, docker, runner issues) are not your problem. Report them and move on. They pass on re-run.
- The "CI Gate" job just aggregates other jobs. If it fails, look at the jobs it depends on. The gate itself has no useful error.
- If $ARGUMENTS mentions a specific failing check, focus on that one. Otherwise check everything.
- Verify locally before pushing. Pushing blind fixes wastes CI cycles and the user's time.
</guidance>
