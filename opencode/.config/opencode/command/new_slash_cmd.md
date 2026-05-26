---
description: Create a new OpenCode slash command
---

<task>
Create a new OpenCode slash command based on user requirements. Generate a well-structured command file following established patterns and best practices.
</task>

<workflow_contract>
1. ALWAYS ask clarifying questions before generating the command
2. NEVER create a command file until you understand: purpose, complexity level, and agent requirements
3. Use appropriate structure based on complexity (minimal vs full workflow)
4. Write the command file to ~/.config/opencode/command/{name}.md
5. Verify the file was created successfully
</workflow_contract>

<userMessage>$ARGUMENTS</userMessage>

<process>

<step name="gather_requirements" id="1">
## Step 1: Gather Requirements

Ask the user these questions (skip any already answered in $ARGUMENTS):

1. **Command name**: What should the command be called? (e.g., `my_command` becomes `/my_command`)
2. **Purpose**: What does this command do? (one sentence)
3. **Complexity level**:
   - **Minimal**: Simple agent enabler or single-action command (5-15 lines)
   - **Medium**: Multi-step process with clear phases (50-100 lines)
   - **Full**: Complex workflow with contracts, guidance, and completion gates (100-250 lines)
4. **Agent type** (optional):
   - `Bash` - Shell command access
   - `Linear` - Linear issue management
   - `Playwright` - Browser automation
   - `NormalOpenAI` - GPT-5.4 optimized prompts
   - *omit* - Default agent (most common)
5. **Special features needed**:
   - Shell command injection (`!`command``)
   - File references (`@filename`)
   - Positional arguments (`$1`, `$2`, etc.)
   - Thoughts workspace integration
   - Tool-specific instructions
</step>

<step name="select_template" id="2">
## Step 2: Select Template Pattern

Based on complexity, use the appropriate template:

### Minimal Template (agent enablers, simple actions)
```markdown
---
description: SHORT_DESCRIPTION
agent: AGENT_TYPE
---
BRIEF_CONTEXT_OR_INSTRUCTIONS

**User request:** $ARGUMENTS
```

### Medium Template (multi-step processes)
```markdown
---
description: SHORT_DESCRIPTION
agent: AGENT_TYPE (optional)
---

<task>
TASK_DESCRIPTION
</task>

<process>

## Step 1: STEP_NAME
STEP_INSTRUCTIONS

## Step 2: STEP_NAME
STEP_INSTRUCTIONS

## Step 3: STEP_NAME
STEP_INSTRUCTIONS

</process>

<guidance>
- BEST_PRACTICE_1
- BEST_PRACTICE_2
</guidance>

$ARGUMENTS
```

### Full Template (complex workflows)
```markdown
---
description: SHORT_DESCRIPTION
agent: AGENT_TYPE (optional)
---

<task>
TASK_DESCRIPTION
</task>

<workflow_contract>
1. RULE_1
2. RULE_2
3. RULE_3
</workflow_contract>

<userMessage>$ARGUMENTS</userMessage>

<process>

<step name="step_name" id="1">
## Step 1: STEP_TITLE

DETAILED_INSTRUCTIONS

### Good Examples
- Specific, actionable: "Spawn analyzer for src/auth.rs:45-120"
- Clear scope: "Update the user model to include email field"

### Bad Examples
- Vague: "Research the codebase"
- Unbounded: "Fix all the bugs"
</step>

<step name="step_name" id="2">
## Step 2: STEP_TITLE

DETAILED_INSTRUCTIONS
</step>

</process>

<guidance name="edge_cases">
## Edge Case Handling
- SCENARIO_1: RESPONSE
- SCENARIO_2: RESPONSE
</guidance>

<completion_gate>
## Done When
1. CONDITION_1
2. CONDITION_2
3. CONDITION_3
</completion_gate>
```
</step>

<step name="generate_command" id="3">
## Step 3: Generate the Command

Based on gathered requirements:

1. Select the appropriate template
2. Fill in all placeholders with user-specific content
3. Add any special features requested:
   - For shell injection: `!`git status`` or `!`npm test``
   - For file refs: `Review @src/main.rs for issues`
   - For positional args: `Create $1 in directory $2`
   - For tools: Reference `tools_ask_agent`, `tools_thoughts_write_document`, etc.

4. Write the file to: `~/.config/opencode/command/{command_name}.md`
</step>

<step name="verify" id="4">
## Step 4: Verify and Confirm

1. Read back the created file to verify it was written correctly
2. Show the user the final command content
3. Explain how to use it: `/command_name` or `/command_name arguments`
4. Mention they can edit it at `~/.config/opencode/command/{command_name}.md`
</step>

</process>

<guidance name="best_practices">
## Best Practices for Command Creation

### Structure
- Use XML tags for complex commands: `<task>`, `<process>`, `<step>`, `<guidance>`
- Number steps clearly: "## Step 1:", "## Step 2:"
- Keep descriptions under 60 characters

### Agent Selection
- Omit `agent:` for most commands (uses default)
- Use `Bash` only when shell access is required
- Use `Linear` only for issue management
- Use `NormalOpenAI` for GPT-5.4 specific optimizations

### Arguments
- `$ARGUMENTS` - All user input as single string
- `$1`, `$2`, `$3` - Positional arguments
- Place at end of file or in `<userMessage>` tag

### Workflow Contracts
- Use numbered rules (1-8 max)
- Focus on failure prevention
- Include "NEVER" and "ALWAYS" directives

### Completion Gates
- Define 2-3 clear "done" conditions
- Use numbered alternatives (OR conditions)
- Be specific and measurable
</guidance>

<guidance name="available_agents">
## Available Agents

| Agent | Tools Enabled | Use Case |
|-------|---------------|----------|
| (default) | read, write, edit, glob, grep, ask_agent, todowrite, thoughts_* | General coding tasks |
| Bash | All default + bash execution | Shell commands, git, builds |
| Linear | All default + Linear API | Issue management |
| Playwright | All default + browser automation | Web testing, scraping |
| NormalOpenAI | Same as default | GPT-5.4 optimized prompts |
</guidance>

<guidance name="special_syntax">
## Special Syntax Reference

### Shell Injection
Inject command output into prompt:
```
Current branch: !`git branch --show-current`
Test results: !`npm test 2>&1`
```

### File References
Include file contents:
```
Review the component: @src/components/Button.tsx
Check the config: @package.json
```

### Positional Arguments
Access individual arguments:
```
/create_file config.json src "content"
  $1 = config.json
  $2 = src
  $3 = content
```
</guidance>

<completion_gate>
## Done When
1. Command file created at ~/.config/opencode/command/{name}.md
2. File content verified by reading it back
3. User shown usage instructions
</completion_gate>
