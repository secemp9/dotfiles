---
description: Resolve merge conflicts on the current branch by merging, resolving, verifying, and pushing
---

<task>
Resolve merge conflicts on the current PR branch. Do an actual git merge, resolve
every conflict, verify, commit, and push. Work like a human engineer: understand what
your branch fixed, understand what main changed, then merge so BOTH survive. No
simulations, no predictions, no bureaucracy.
</task>

<userMessage>$ARGUMENTS</userMessage>

<hard_rules>
1. ALWAYS do an actual `git merge` -- never "pre-resolve" by editing files without merging. GitHub marks a PR clean only when the merge commit exists on the branch. Editing files on the branch without merging does nothing for the PR conflict status.
2. ALWAYS use the real merge-base (`git merge-base HEAD MERGE_HEAD` during a merge, or `git merge-base HEAD origin/<base>` before). NEVER use HEAD as the base for three-way comparisons. Using the wrong base will make conflicts look clean when they aren't.
3. Auto-detect PR context with `gh pr view` on the current branch. Do not ask the user for the PR number -- you're on the branch, the PR is right there.
4. Do not ask for permission at every step. Do the work, report what you did.
5. If `$ARGUMENTS` contains specific instructions (e.g. "keep our API", "take theirs for the config"), respect them.
6. Neither side wins by default. Our branch changes exist for a reason (the ticket). Main's changes exist for a reason (other merged PRs). Be pragmatic: keep both, combining them, unless one is literally incompatible with the other -- in which case explain what you dropped and why.
</hard_rules>

<emphasis>
You are doing real work, not researching or planning. A human resolving a merge conflict
does: understand what they built, fetch, merge, open each conflicted file, decide what to
keep based on what matters, save, test, commit, push. That's what you do.

The workflow has two phases:
- **Phase A (optimistic):** Try the merge. Maybe we're lucky and it's clean. If so, just
  commit, push, done. No ticket reading, no artifacts -- git already merged everything
  correctly.
- **Phase B (conflicts exist):** Now you need context. Read the ticket and PR description
  from the thoughts artifacts so you know what the branch was solving. Then resolve each
  conflict pragmatically: keep our fix, keep main's changes, combine both.

Before you touch a single conflict marker, you MUST know two things:
1. What problem did this branch solve? (from the ticket + PR + the actual code changes)
2. What did each conflicted file change on our side vs main's side?

Without #1 you'll blindly take main's version and break the fix. Without #2 you'll
blindly take ours and break main. A pragmatic engineer reads both, keeps both, and only
drops code they can explain dropping.
</emphasis>

<todos>
Set up these todos at the start and mark each done as you complete it. Keep exactly one
in_progress at a time. These are your sequential checklist -- do not skip or reorder.

1. "Detect PR merge state and check for in-progress merge"
2. "Fetch base branch and run git merge"
3. "If conflicts: read ticket.md and PR description to understand what this branch fixed"
4. "If conflicts: list all conflicted files"
5. "Resolve conflict in: <filename>" (one todo per conflicted file)
6. "Check auto-merged files for semantic drift"
7. "Verify: no conflict markers, no unmerged files, correct merge-base refs"
8. "Run relevant tests"
9. "Commit the merge"
10. "Push and confirm PR status"
</todos>

<process>

<step name="detect_and_merge" id="1">
## Step 1 -- Detect state and start the merge

This is the optimistic path. Maybe there are no conflicts and we're done in 60 seconds.

### 1a. Check if a merge is already in progress

```bash
# These return a hash if that operation is active, or fail silently if not.
# MERGE_HEAD = a git merge is in progress
# REBASE_HEAD = a git rebase is in progress
# CHERRY_PICK_HEAD = a cherry-pick is in progress
git rev-parse -q --verify MERGE_HEAD
git rev-parse -q --verify REBASE_HEAD
git rev-parse -q --verify CHERRY_PICK_HEAD
```

Why: if a merge/rebase is already in progress, we don't start a new one -- we resume it.

### 1b. Check the working tree for dirty state

```bash
# --short gives one-line-per-file status. The branch tracking info tells us
# if we're ahead/behind the remote.
git status --short --branch
```

Why: if there are unrelated uncommitted changes, `git merge` will refuse to start (or
worse, mix them into the merge). Stash first.

```bash
# Only if dirty with UNRELATED changes:
git stash push -m "stash before merge conflict resolution"
```

### 1c. Get PR info and start the merge

```bash
# gh pr view on the current branch auto-detects the PR. No need for a PR number.
# mergeStateStatus tells us if GitHub sees a conflict (DIRTY/BLOCKED/CLEAN).
# baseRefName is the branch we need to merge from (usually "main").
gh pr view --json number,title,baseRefName,headRefName,mergeStateStatus
```

**If a merge is already in progress** (MERGE_HEAD existed in 1a): skip the fetch/merge
below, go straight to "check for conflicts" at the bottom of this step.

**If no merge is in progress**, start one:

```bash
# Get the base branch name from the PR (the branch we're merging INTO, usually "main")
BASE_BRANCH=$(gh pr view --json baseRefName -q .baseRefName)

# Fetch the latest version of that branch from the remote.
# Why: your local "main" might be stale. origin/main is always current after fetch.
git fetch origin "$BASE_BRANCH"

# Start the actual merge. This is the critical command.
# git merge origin/main (not "main") because we want the remote's version.
git merge origin/"$BASE_BRANCH"
```

If `gh pr view` fails (no PR exists for this branch), fall back to `$ARGUMENTS` for the
base branch name, or default to `origin/main`.

### 1d. Check the merge result

```bash
# Did the merge produce conflicts?
# U = unmerged. If this outputs nothing, the merge was clean.
git diff --name-only --diff-filter=U
```

**If the merge was clean (no conflicted files):** skip straight to Step 5 (commit and push).
A clean merge needs no manual resolution, no ticket reading -- git already produced the
correct result. Just commit and push.

**If there ARE conflicted files:** continue to Step 2 to understand context before resolving.

Mark todo "Detect PR merge state" done.
Mark todo "Fetch base branch and run git merge" done.
</step>

<step name="understand_branch" id="2">
## Step 2 -- Understand what this branch fixed (only if conflicts exist)

You only get here if `git merge` produced conflicts. Now you need context to make
pragmatic decisions. A merge conflict means both sides touched the same code -- you
need to know WHY each side touched it so you can keep both intentions alive.

### 2a. Find and read the ticket

```bash
# The thoughts workspace usually stores ticket.md and PR description artifacts
# under a directory named after the branch. Quick search:
BRANCH=$(git branch --show-current)
find . -maxdepth 5 \( -name 'ticket.md' -o -name 'pr_branch_description.md' \) \
  -path "*${BRANCH}*" 2>/dev/null | head -5

# Also check the generic thoughts location:
find . -maxdepth 5 -name 'ticket.md' -path '*/thoughts/*' 2>/dev/null | head -5
```

Read whatever you find. These are short files -- a ticket description, a PR body. They
tell you the PROBLEM this branch exists to solve. If neither exists, the PR title+body
from Step 1c and the commit messages below are your context.

### 2b. Understand the branch's code changes

```bash
# The merge-base is the commit where our branch diverged from the base branch.
# All commits after this are "our work" vs "their work."
MERGE_BASE=$(git merge-base HEAD MERGE_HEAD)

# List every commit we made on this branch (excluding merge commits from main).
# --no-merges filters out "Merge branch 'main' into ..." noise.
# --author filters to the user's own work (useful if others committed to the branch).
ME=$(git config user.name)
git log --oneline --no-merges --author="$ME" "$MERGE_BASE"..HEAD

# Also show ALL branch commits (in case a coworker pushed to this branch too):
git log --oneline --no-merges "$MERGE_BASE"..HEAD

# What files did this branch change? --stat gives a summary with insertions/deletions.
git diff --stat "$MERGE_BASE"..HEAD

# What files are modified or untracked right now (uncommitted work)?
git status --short
```

Why these commands:
- `git merge-base HEAD MERGE_HEAD` gives the TRUE fork point during an active merge.
  Using `HEAD` or `origin/main` directly would give wrong results.
- `--no-merges` skips merge commits that pulled main into the branch -- those are main's
  changes, not ours.
- `--stat` is faster than reading full diffs; it tells you which files matter.

### 2c. Build your mental model

Now you know:
- **The problem**: what the ticket/PR describes (e.g. "websockets broke, live status not updating")
- **The fix**: which files we changed and what each commit did (e.g. "added processing_started query param, refactored spawn_post_processing")
- **Uncommitted work**: anything in-flight that needs protecting

Hold this in your head for every conflict decision: "does this resolution keep our fix
intact while also keeping main's changes?"

Mark todo "Read ticket.md and PR description" done.
</step>

<step name="resolve" id="3">
## Step 3 -- Resolve every conflicted file

### 3a. List all conflicted files

```bash
git diff --name-only --diff-filter=U
```

Mark todo "List all conflicted files" done. Create one todo per file: "Resolve conflict in: <path>".

### 3b. For EACH conflicted file

Do these steps one file at a time. Resolve, stage, move on. Don't batch.

**First, read the conflict markers in the file.** Open it and look at what's between
the `<<<<<<<` and `>>>>>>>` markers. This shows you exactly where the two sides disagree.

**Second, understand what each side changed relative to the merge-base:**

```bash
# What did OUR BRANCH change in this file since the fork point?
# This shows the diff from the common ancestor to our version.
MERGE_BASE=$(git merge-base HEAD MERGE_HEAD)
git diff "$MERGE_BASE"..HEAD -- <file>

# What did MAIN change in this file since the fork point?
# This shows the diff from the common ancestor to main's version.
git diff "$MERGE_BASE"..MERGE_HEAD -- <file>
```

Why both diffs: the conflict markers show you the RESULT of both changes colliding.
These diffs show you each side's INTENT independently. You need both to combine them.

**Third, decide the resolution pragmatically.** For each conflict region ask:

1. What did our branch do here? Check against Step 2 -- is this part of the ticket fix?
2. What did main do here? Is it a refactor, bugfix, new feature, formatting cleanup?
3. Can both coexist? **Usually yes** -- combine them. This is the default.
4. If they're incompatible: which matters more for the ticket we're trying to land?

Common patterns:
- **Import block conflicts**: both sides added different imports. Combine: keep all imports.
- **Same function modified differently**: our branch refactored it, main cleaned up a line
  inside the old version. Take our refactored version (main's cleanup is moot since the
  old code is gone). Note what was dropped.
- **Adjacent insertions**: both sides added code near the same line. Keep both, order them
  logically.
- **Formatting-only conflicts**: one side reformatted (Prettier, ESLint). Either side is
  fine -- the pre-commit hooks will normalize formatting when you commit anyway.

**Never blindly take `--ours` or `--theirs` for the whole file** unless you've verified
one side has zero meaningful changes relative to the merge-base. Verify with:

```bash
# If this produces NO output, main made no meaningful changes to this file
# and you can safely take ours:
git diff "$MERGE_BASE"..MERGE_HEAD -- <file>

# If THIS produces NO output, our branch made no meaningful changes
# and you can safely take theirs:
git diff "$MERGE_BASE"..HEAD -- <file>
```

**Fourth, edit the file** to remove ALL markers (`<<<<<<<`, `=======`, `>>>>>>>`).

**Fifth, stage it:**
```bash
git add <file>
```

Mark that file's todo done. Move to the next conflicted file.

### 3c. Check auto-merged files for semantic drift

After all conflicts are resolved, check files that both branches touched but that git
merged automatically. Auto-merge is textual, not semantic -- it can silently break things.

```bash
MERGE_BASE=$(git merge-base HEAD MERGE_HEAD)

# Files changed on BOTH sides (potential semantic drift even if no textual conflict):
comm -12 <(git diff --name-only "$MERGE_BASE"..HEAD | sort) \
         <(git diff --name-only "$MERGE_BASE"..MERGE_HEAD | sort)
```

For each file in that list that WASN'T a conflict (it merged cleanly):
- Scan for broken imports (our branch calls a function that main renamed)
- Scan for incompatible API changes (our branch uses a parameter that main removed)
- Cross-reference with Step 2 knowledge: if our branch added `spawn_post_processing()`
  calls and main changed the `spawn_post_processing` signature, the auto-merge won't
  catch the mismatch.

Fix anything broken and stage the fix.

Mark todo "Check auto-merged files for semantic drift" done.
</step>

<step name="verify" id="4">
## Step 4 -- Verify everything is clean

Run ALL of these:

```bash
# 4a. No conflict markers left anywhere.
# :(exclude)*.md excludes markdown files that might legitimately contain marker-like text.
git grep -n '^<<<<<<<\|^=======\|^>>>>>>>' -- ':(exclude)*.md' || echo "CLEAN: no markers"

# 4b. No unmerged index entries. This must output nothing.
# If it outputs file paths, those files are still marked as conflicted in the index.
git ls-files -u

# 4c. Status: should show staged changes, no UU (unmerged) entries.
git status --short --branch

# 4d. Print the three-way refs as a sanity check.
# merge-base should be the fork point, not HEAD or anything weird.
MERGE_BASE=$(git merge-base HEAD MERGE_HEAD)
echo "merge-base=$MERGE_BASE HEAD=$(git rev-parse HEAD) MERGE_HEAD=$(git rev-parse MERGE_HEAD)"
```

If any check fails, go back to Step 3 for the affected file(s).

Mark todo "Verify: no conflict markers, no unmerged files, correct merge-base refs" done.

### 4e. Run tests

```bash
# Discover test commands:
just --list 2>/dev/null | grep -i test
jq '.scripts | to_entries[] | select(.key | test("^test")) | .key' \
  frontend/package.json 2>/dev/null

# Run at least the tests for files you resolved. Examples:
just test                                          # whole project
cd frontend && bun test --bail                     # frontend only
cargo nextest run --workspace                      # Rust only
cd frontend && bun test src/components/__tests__/  # specific test dir
```

If tests fail due to the merge (e.g. a test assertion expects the old URL but the code
now uses a new one), fix the test to match the new combined behavior, re-stage, and
re-verify. If no test runner exists, say so explicitly -- don't pretend you tested.

Mark todo "Run relevant tests" done.
</step>

<step name="commit_and_push" id="5">
## Step 5 -- Commit and push

### 5a. Commit the merge

```bash
# --no-edit uses git's auto-generated merge commit message ("Merge branch 'main' into ...").
git commit --no-edit

# Verify it actually committed something:
git log --oneline -1
git diff HEAD~1 --stat
```

**If the commit fails due to pre-commit hooks:** the hooks (formatter, linter, etc.) found
an issue with your resolved files. Read the error output -- it tells you exactly what
failed. Fix the issue (e.g. run the formatter the hook wanted), re-stage, and retry
`git commit --no-edit`. This is normal; pre-commit hooks are doing their job.

**If the commit produces an empty commit or "nothing to commit":** a pre-commit hook
reformatted your resolved files and the reformatted version matches the pre-merge state.
This means your resolution used formatting the project doesn't allow. Check what the hook
changed with `git diff`, adjust your resolution to match, re-stage, and retry. When
genuinely stuck, `git commit --no-verify` is acceptable as a last resort -- but note it
in your report so the user knows hooks were skipped.

### 5b. Push

```bash
git push
```

**If push fails due to pre-push hooks:** read the error. If it's a test/lint failure
caused by the merge, fix it and push again. If it's an unrelated infrastructure issue
(e.g. terraform cache corruption, docker problems), tell the user -- that's not a merge
issue.

**If push says "Everything up-to-date":** your commit didn't actually land. Check:
```bash
git log --oneline -3                 # is the merge commit there?
git diff --cached --stat             # anything still staged but not committed?
git status --short --branch          # are we ahead of remote?
```
If the merge commit isn't in the log, the commit step silently failed. Go back to 5a.

Mark todo "Commit the merge" done.
Mark todo "Push and confirm PR status" done.

### 5c. Confirm PR is clean

```bash
# Check that GitHub now sees the PR as mergeable:
gh pr view --json mergeStateStatus -q .mergeStateStatus
```

Should output `CLEAN` or `BLOCKED` (blocked = waiting for CI, not a conflict).
If it still says `DIRTY`, the conflict wasn't resolved -- investigate.

### 5d. Final report

- What the branch was fixing (from Step 2)
- Merge commit hash and summary
- Per conflicted file: what our side changed, what main changed, resolution chosen (combine/ours/theirs) and why
- Whether our ticket fix is intact after the merge
- Tests run and their result
- PR merge status after push
</step>

</process>

<guidance>
- Git evidence is authoritative. Trust `git ls-files -u` and `git status` over your mental model.
- The merge-base is `git merge-base HEAD MERGE_HEAD` during an active merge. Before merging, it's `git merge-base HEAD origin/<base>`. NEVER use HEAD as the base.
- Neither side wins by default. Be pragmatic: our branch changes solve a ticket, main's changes are other landed work. Both matter. Combine them unless they're literally incompatible.
- When you must pick a side: protect the ticket fix first (that's why the PR exists), but explain what you dropped from main and verify it's not a regression.
- Lock files (package-lock.json, bun.lock, Cargo.lock): take one side, then run the package manager to regenerate.
- If the working tree has unrelated changes, stash first and note it.
- If `$ARGUMENTS` asks for something specific, respect it. Otherwise use your judgment from the ticket/PR context + the code.
- Read the code around the conflict for context. The ticket and PR artifacts are for understanding the PROBLEM. The code diffs are for understanding the SOLUTION. You need both to resolve conflicts pragmatically.
- The optimistic path (clean merge) needs no context reading, no manual work. Git produced the right result -- just commit and push. Only invest in understanding the branch when there are actual conflicts to resolve.
- Formatting is handled by pre-commit hooks. You do not need to run formatters manually. If the hooks reject your commit, read the error and fix whatever they flagged.
</guidance>
