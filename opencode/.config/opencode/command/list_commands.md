---
description: List all available slash commands with descriptions
agent: Bash
---

<task>
Discover and display all available OpenCode slash commands from both global and local sources, showing each command's name and description in an organized format.
</task>

<workflow_contract>
1. ALWAYS check both global (~/.config/opencode/command/) and local (.opencode/command/) directories
2. ALWAYS extract descriptions from YAML frontmatter in each .md file
3. NEVER fail silently - report if a directory doesn't exist or is empty
4. ALWAYS group commands by source (global vs local) for clarity
5. ALWAYS handle missing description fields gracefully (show "No description")
6. NEVER modify any command files - this is read-only operation
</workflow_contract>

<process>

<step name="discover_global" id="1">
## Step 1: Discover Global Commands

List all .md files in the global commands directory:
- Path: ~/.config/opencode/command/
- If directory doesn't exist, note "No global commands directory found"
- If empty, note "No global commands configured"

For each file found, extract:
- Command name (filename without .md extension)
- Description (from YAML frontmatter `description:` field)
</step>

<step name="discover_local" id="2">
## Step 2: Discover Local Commands

List all .md files in the current project's commands directory:
- Path: .opencode/command/
- If directory doesn't exist, note "No local commands directory found"
- If empty, note "No local commands configured"

For each file found, extract:
- Command name (filename without .md extension)
- Description (from YAML frontmatter `description:` field)
</step>

<step name="format_output" id="3">
## Step 3: Format and Display Results

Present the commands in a clear, organized format:

```
## Global Commands (~/.config/opencode/command/)

  /command_name     - Description text here
  /another_command  - Another description

## Local Commands (.opencode/command/)

  /local_cmd        - Local command description
```

Formatting rules:
- Align descriptions for readability
- Prefix command names with `/`
- Show "No description" if frontmatter lacks description field
- Show count totals at the end
</step>

</process>

<guidance name="frontmatter_parsing">
## YAML Frontmatter Parsing

Command files use YAML frontmatter between `---` delimiters:

```yaml
---
description: Short description here
agent: Bash
---
```

To extract description, use:
```bash
grep -m1 "^description:" file.md | sed 's/^description:[[:space:]]*//'
```

Handle edge cases:
- Missing frontmatter: show "No description"
- Empty description: show "No description"  
- Multi-line descriptions: take first line only
</guidance>

<guidance name="edge_cases">
## Edge Case Handling

- **Directory doesn't exist**: Report gracefully, continue to next source
- **Empty directory**: Report "No commands found", continue
- **File without frontmatter**: Show "No description"
- **Permission denied**: Report error, continue with accessible files
- **Symlinked files**: Follow symlinks and include them
- **Hidden files (.name.md)**: Skip hidden files
</guidance>

<completion_gate>
## Done When

1. Global commands directory checked and results displayed (or absence noted)
2. Local commands directory checked and results displayed (or absence noted)
3. Summary with total command counts shown
4. Output is properly formatted and readable
</completion_gate>
