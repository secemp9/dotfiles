---
description: Research the codebase grounded in the saved ticket.md (and any PR artifacts)
---

<task>
You are conducting comprehensive codebase research grounded in a saved ticket.md. Your goal is to read the ticket fully, discover where the problem lives in the codebase, understand the root cause, cross-reference any PR artifacts that exist, and document your findings thoroughly for planning. You must respect the existing code abstraction at all times.

**Important**: Focus on verifiable facts with file:line references. Document what exists, where it exists, and how it works. Recommendations come after thorough factual research. Use todowrite to track your progress through the research process.
</task>

**MAKE SURE** you follow ALL 7 steps in the process, EXACTLY as you are instructed to, AND track each of the steps with your todo list to make sure you stay on track.

<userMessage>
$ARGUMENTS
</userMessage>

<process>

<step name="detect_and_load_ticket" id="1">

## Detect and Load Ticket

**Identify the current branch and workspace:**

1. Run `git branch --show-current` to get the current branch name.
2. Derive the thoughts workspace path: `thoughts/{branch-name}/artifacts/`
3. Read the ticket fully: `thoughts/{branch-name}/artifacts/ticket.md` — read the ENTIRE file, no limit/offset. If ticket.md does not exist, tell the user to run `/save_ticket` first and stop.

**Detect PR artifacts:**

4. Check whether these files exist in the same artifacts directory:
   - `thoughts/{branch-name}/artifacts/github_pr.md`
   - `thoughts/{branch-name}/artifacts/pr_comments.md`
5. If either exists, read it fully. These will be cross-referenced against the ticket and the code during research.

**User direction:**

6. If the user provided additional parameters in `<userMessage>`, read all referenced files FULLY (no limit/offset) and treat them as additional focus/direction for the research.
7. If `<userMessage>` is empty, proceed — the ticket.md IS the research directive.

**Thoughts and References:**

8. Call `tools_thoughts_list_documents` to see what else exists in this branch. If relevant artifacts are found (prior research, other saved documents), keep them in mind for potential investigation via `tools_ask_agent` with `location=thoughts` during research — do not read them directly here.
9. Call `tools_thoughts_list_references` to identify which external references may be useful.

**Synthesize the research objective:**

10. From the ticket (title, description, comments, relations) extract the concrete problem or feature request. State it in 2-3 sentences.
11. If PR artifacts exist, note any additional context they provide (reviewer feedback, specific code locations mentioned, failing checks).
12. Combine the ticket objective + PR artifact context + user direction into a single clear research target.

</step>

<step name="decompose_and_plan" id="2">

## Decompose and Plan

Break the research target into sub-areas informed by the ticket content. Consider:
- **Where the problem lives**: files, modules, layers mentioned in the ticket or PR comments
- **What the expected vs actual behavior is**: from the ticket description and comments
- **What the existing abstraction looks like**: interfaces, patterns, conventions already in the codebase
- **Cross-cutting concerns**: configs, tests, related subsystems

Decide on your `tools_ask_agent` strategy:
- Locators (`agent_type=locator`): Find where things live — especially anything named or described in the ticket
- Analyzers (`agent_type=analyzer`): 1-3 for distinct subsystems or components relevant to the ticket
- Reference analysis (`agent_type=analyzer`, `location=references`): Per selected reference
- Thoughts analysis (`agent_type=analyzer`, `location=thoughts`): If Step 1 found relevant existing documents
- Web knowledge (`location=web`): When external docs are needed

**Create Your Todo List:**

Now use `todowrite` to create a detailed research plan. This is your active scratch pad — not generic step tracking. Be specific about what you will actually do:

- **Good example todos:**
  - "Spawn locator to find all files related to {component mentioned in ticket}"
  - "Spawn analyzer for {subsystem} focusing on {behavior described in ticket}"
  - "Spawn analyzer to understand the existing abstraction around {area} before proposing changes"
  - "Cross-reference PR reviewer comments against actual code at {file:line}"
  - "Spawn analyzer on references/org/repo for their approach to {pattern}"
  - "Reflect on agent results, identify gaps, and decide if another iteration of research is necessary"
  - "Write research document"

- **Bad example todos:**
  - "Do step 3"
  - "Research the codebase"
  - "Spawn some agents"

Each todo should be actionable and specific enough that you know exactly what to do when you reach it.

</step>

<step name="parallel_research" id="3">

## Spawn Parallel Agents

Launch agents concurrently (in parallel) using `tools_ask_agent`:

- Start with a locator to map the landscape around the ticket's problem area.
- Spawn 1-3 analyzers for distinct subsystems or layers mentioned in or relevant to the ticket.
- Spawn 1 analyzer per selected reference.
- Use `location=thoughts` only if Step 1 found relevant existing documents.
- If PR artifacts exist, spawn at least one analyzer specifically to verify claims/locations mentioned in PR comments or github_pr.md against the actual code.

**Guidance**:
- Be specific about directories and what to extract. Request file:line references.
- Ground every agent prompt in the ticket context — quote the relevant parts of the ticket description, comments, or PR feedback that the agent should investigate.
- Main agent focuses on orchestration and synthesis; sub-agents do deep, parallel reading.
- Prefer multiple concurrent agents to maximize coverage efficiently.
- **Always ask agents to identify the existing abstraction patterns** in the areas they analyze. This is critical — changes must respect the existing code structure.

</step>

<step name="reflection" id="4">

## Reflection

Review everything returned from your agents. Think critically about what you've learned and what's still missing.

**Assess Coverage:**
- Do you now understand WHERE the problem is in the code (specific files, functions, lines)?
- Do you understand WHY the problem occurs (root cause, not just symptoms)?
- Do you understand the existing abstraction around the problem area well enough to propose changes that respect it?
- If PR artifacts exist: do the reviewer's comments align with what you found? Are there discrepancies?

**Evaluate Quality:**
- Do any findings seem "sketchy" — they look right but feel uncertain or unverified?
- Are there conflicting answers from different agents or sources?
- Do any file:line references contradict each other?
- Does the ticket description match what the code actually does, or is the ticket inaccurate?

**Consider Using `tools_ask_reasoning_model`:**
When you encounter uncertainty that agents can't resolve, use the reasoning model for a second opinion:
- Conflicting information from multiple agents
- Findings that look correct but feel suspicious
- Complex cross-cutting concerns spanning multiple subsystems
- You've done 2+ research iterations and gaps persist
- Contradictory file:line references that need disambiguation
- The ticket's description doesn't match what the code does and you need to determine which is correct

When calling, provide all relevant files with concise descriptions of what each contains and why it matters.

**Update Your Todos:**
Based on your reflection, update your todo list with any remaining research work:
- Additional agent calls needed (and to which locations)
- Specific questions for the reasoning model
- Areas ready for synthesis

</step>

<guidance name="using_reasoning_model">

## Using the Reasoning Model Effectively

When you decide to use `tools_ask_reasoning_model`, here's how to get the most value:

**Provide Context Well:**
- Include ALL relevant files, not just the one you're focused on
- For each file/directory, write 1-2 sentences explaining what it contains and why it matters for your question
- Include the ticket.md path — the reasoning model needs the full ticket context

**Frame Your Request:**
- Be specific about what's uncertain and why
- Request file:line references for any code-related claims
- Ask it to enumerate possibilities when multiple explanations exist, with evidence for each
- When PR comments conflict with your findings, ask the reasoning model to adjudicate

**Good Prompts:**
- "The ticket says X but the code at {file:line} does Y. Is the ticket description accurate or has the code changed since the ticket was filed?"
- "These two files seem to contradict each other on X. Can you clarify which is authoritative and why?"
- "I found this pattern in 3 places but I'm not confident I understand the invariant. What constraints does this impose?"
- "Given these interfaces, what are the actual data flow paths and where might Y occur?"
- "The PR reviewer flagged {concern} — is this valid given the existing abstraction at {file:line}?"
- "Based on these findings, what are some targeted vs comprehensive approaches to address this? Include tradeoffs for each."

**After Getting a Response:**
- Cross-validate claims against tests, configs, or usage sites when possible
- If still uncertain, that's useful information — note it as an open gap

</guidance>

<step name="iteration" id="5">

## Iteration

Check your todo list. If there's remaining research work, continue iterating.

**If todos have more research to do:**

Return to the appropriate earlier step based on what's needed:

- **Go to Step 2 (Decompose and Plan)** when:
  - New sub-areas emerged that weren't in your original plan
  - The research question has evolved based on what you learned
  - The ticket description turned out to be misleading and the real problem is elsewhere
  - You need to fundamentally rethink your agent strategy

- **Go to Step 3 (Parallel Research)** when:
  - You just need more agent calls on already-identified areas
  - You're filling in specific gaps with targeted queries
  - You're calling the reasoning model for clarification
  - You need to verify PR reviewer claims against the code

**If research is complete:**

When your reflection shows sufficient coverage and your todos have no remaining research items, proceed to Step 6 (Write Document).

</step>

<step name="write_document" id="6">

## Write Research Document

**Before Writing — Consider Recommendations:**

Think about what recommendations you can offer. Every recommendation MUST respect the existing code abstraction — do not propose changes that break established patterns, interfaces, or conventions unless there is a compelling reason documented with evidence. The research document should include a Recommendations section with:
- **2 Targeted Approaches**: Focused fixes that address the immediate problem with minimal scope. Include tradeoffs (what you gain vs what you defer).
- **2 Comprehensive Approaches**: Broader solutions that address root causes or adjacent concerns. Include tradeoffs (what you gain vs the cost in effort/complexity).

Neither category is inherently better — the right choice depends on context. Present both honestly so the planning stage can make an informed decision.

**Write the Document:**

1. Call `tools_thoughts_get_template` with `template=research` to get the exact structure and tone.

2. Write the document using `tools_thoughts_write_document`:

**Parameters:**
- **doc_type**: "research"
- **filename**: `{readable_topic_name}.md` (A-Z, a-z, 0-9, dot, underscore, hyphen only; no slashes)
- **content**: The completed research per the template, including:
  - Original Request: the ticket identifier, title, and a summary of the problem (reference the ticket.md path)
  - If PR artifacts existed, note what additional context they provided
  - If the user provided additional direction in `<userMessage>`, include it verbatim
  - Factual findings with file:line references
  - Existing abstraction patterns that must be respected
  - Cross-reference notes (ticket vs code vs PR feedback discrepancies, if any)
  - Recommendations (2 targeted + 2 comprehensive approaches, each with tradeoffs)
  - Any iteration comments

3. After writing, sync via the Just MCP tools: execute the "thoughts_sync" recipe with `tools_cli_just_execute`. Do not run shell commands directly.

</step>

<step name="handoff" id="7">

## Handoff

Provide a summary of your research findings to the user:
- The ticket's core problem and where it lives in the code (file:line references for the most important items)
- The existing abstraction patterns that must be respected
- If PR artifacts were cross-referenced, key findings from that comparison
- Any unresolved gaps or areas that need further investigation
- Your recommendations (brief summary of the 2+2 approaches)

Then tell the user:
- "Run `/create_plan_init {path/to/saved/research.md}` to start creating an implementation plan."
- If they have follow-up questions or want more research, wait for their direction.

</step>

</process>
