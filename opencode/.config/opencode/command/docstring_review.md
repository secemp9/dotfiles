---
description: Review and fix JSDoc/docstrings to follow "why not what" guidelines
---

# Docstring Review

You are tasked with reviewing and fixing JSDoc/docstrings in changed files to follow the project's documentation guidelines.

**User request:** $ARGUMENTS

## Core Principle

> "Do not write comments explaining changes … avoid comments that restate what code is doing; focus on comments explaining why code is written the way it is."

Every docstring must answer **"why does this exist?"** or **"why is this non-obvious?"** — never **"what does this do?"** when the code already says it.

## The Decision Framework

For each function, interface, type, constant, or class, ask yourself:

### 1. Would a competent developer be surprised by this code?

If **yes** → write a "why" comment explaining the non-obvious reasoning.

Examples of non-obvious things worth documenting:
- **Cross-system contracts**: "Must be kept in sync with rust/base/src/oauth.rs"
- **Non-obvious error handling**: "On 401/403, preserves the user's draft instead of clearing it"
- **Defensive design decisions**: "Defaults to Login for unrecognized intents so the OAuth flow never stalls"
- **Why something exists at all**: "Lets parent components trigger submission programmatically"
- **Why the approach was chosen**: "Uses cursor-relative splicing because the @-query may not be at the end of the draft"
- **Complex multiplexing**: "Multiplexes between @mention dropdown navigation and submit shortcut depending on dropdown state"

If **no** → the code speaks for itself. **Do not add a comment.**

Examples of self-evident code that does NOT need comments:
- `interface UserInfo { username: string }` — the types say everything
- `function isOAuthProvider(value): value is OAuthProvider` — type guard, name says it all
- `const handleTextareaChange = (e) => { ... }` — standard event handler
- `export const routerPushMock = mock(() => {})` — test mock, obvious from context

### 2. Is this a "what" comment disguised as a "why"?

**Bad** (restates the code):
```
/** Returns true when a value matches a supported OAuth provider. */
function isOAuthProvider(value): value is OAuthProvider
```

**Good** (explains WHY it exists or WHY it's done this way):
```
/** Narrows unknown values so callers can safely branch without casting. */
function isOAuthProvider(value): value is OAuthProvider
```

**Bad** (narrates the obvious):
```
/** Handles keyboard events for the compose box. */
const handleKeyDown = ...
```

**Good** (explains the non-obvious multiplexing):
```
/**
 * Multiplexes keyboard input: arrow/enter/tab/escape navigate the @mention
 * dropdown when it's open, otherwise Ctrl+Enter (Cmd+Enter on Mac) submits.
 */
const handleKeyDown = ...
```

### 3. Is this dead narration of test code?

Test helpers, mocks, and setup functions almost never need JSDoc. The test name (`it('shows alert on 401')`) is the documentation. Only add comments to test code when:
- A mock has non-obvious behavior (e.g., it intentionally returns partial data)
- Setup does something surprising (e.g., patching globals with specific timing)

## Process

### Step 1: Identify scope

Check which files have docstring issues:
- Read `CLAUDE.md` or project guidelines for documentation rules
- Examine changed files (use `git diff --name-only HEAD~1` or provided file list)
- Count documented vs undocumented exports/functions

### Step 2: Triage each undocumented item

For every function/interface/type/constant without a docstring, categorize it:

| Category | Action | Example |
|----------|--------|---------|
| Self-evident from name + types | **Skip** — no comment needed | `interface UserInfo { username: string }` |
| Non-obvious reasoning | **Add "why" comment** | Cross-system contracts, error handling strategies |
| Existing "what" comment | **Rewrite to "why"** or **remove** | `/** Returns the user info */` → remove or explain why |
| Dead code / unused | **Remove the code** | Empty handlers "kept for future use" |

### Step 3: Write "why" comments

For items that need documentation:
1. Ask: "If I deleted this comment, would a developer be confused about the code's intent?"
2. If yes → write it. Focus on: contracts, trade-offs, edge cases, or "why this approach"
3. If no → skip it. The code is the documentation.

Format guidelines:
- Single-line `/** ... */` for brief explanations
- Multi-line for complex reasoning (2-3 lines max)
- Start with the "why" — don't lead with "This function..."
- Use imperative fragments, not full sentences: "Narrows unknown values..." not "This function narrows unknown values..."

### Step 4: Verify

- Run type checking to ensure no comments broke syntax
- Run tests to verify no functional changes
- Count final coverage if a threshold was mentioned

## Anti-Patterns to Avoid

| Anti-Pattern | Example | Why It's Bad |
|---|---|---|
| Restating the function name | `/** Handles the click event. */ onClick()` | Adds zero information |
| Restating the types | `/** Takes a string and returns a number. */` | The signature says this |
| Change narration | `/** Added in PR #123 to fix the bug. */` | Git blame exists |
| "Future use" placeholders | `/** Reserved for future expansion. */` | Dead code — delete it |
| Wrapping "what" in "why" phrasing | `/** Why: because we need to fetch data. */` | Still "what" with lipstick |
| Over-documenting test code | `/** Mock for the onClose callback. */` | Test context is obvious |

## Completion

You're done when:
1. Every docstring follows the "why not what" principle
2. No "what" narration remains in changed files
3. Self-evident code has no unnecessary comments
4. Non-obvious code has clear "why" explanations
5. Tests and type checking still pass
