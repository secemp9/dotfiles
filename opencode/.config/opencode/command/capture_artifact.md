---
description: Capture external content as a 1:1 artifact
agent: Bash
---

<task>
Faithfully capture external content (URLs, pasted text, file references, code snippets, specs, conversations)
as a 1:1 artifact in the thoughts workspace. Preserve the original content exactly — no summarization,
no transformation, no editorial changes. Add a lightweight metadata header and auto-generate a descriptive filename.
</task>

<workflow_contract>
1. NEVER summarize, paraphrase, or editorialize the source content — capture it verbatim
2. NEVER ask the user for a filename — auto-generate it from the content
3. ALWAYS add a metadata header above the original content (source, date, type, description)
4. ALWAYS use `tools_thoughts_write_document` with `doc_type=artifact` to persist
5. If the input is a URL, ALWAYS fetch the full content (use `curl` or equivalent)
6. If the input contains multiple distinct items, capture each as a separate artifact
7. ALWAYS present the generated filename and a 1-line summary to the user after writing
8. NEVER modify code snippets, whitespace-sensitive content, or structured data — preserve formatting exactly
</workflow_contract>

<userMessage>$ARGUMENTS</userMessage>

<process>

<step name="classify_input" id="1">
## Step 1: Classify the Input

Determine what the user provided. Categories:

| Type | Signal | Action |
|------|--------|--------|
| **URL** | Starts with `http://` or `https://` | Fetch content via `curl -sL` |
| **File reference** | Starts with `@` or looks like a file path | Read the file contents |
| **Pasted text** | Multi-line text, prose, markdown, code block | Use as-is |
| **Code snippet** | Fenced code block or clearly code | Preserve with language annotation |
| **Mixed** | Multiple URLs, or URL + commentary | Split into separate artifacts |

If the input is ambiguous, treat it as pasted text (safest — no content loss).

For URLs:
- First try `curl -sL` to fetch raw content
- If the URL points to a web page (HTML), also try fetching with a clean text extraction: `curl -sL URL | sed 's/<[^>]*>//g'` as fallback, but prefer preserving the full HTML
- If the URL points to raw content (API docs, JSON, plain text, GitHub raw), use directly
- If curl fails, document the failure in metadata and capture whatever the user pasted about it
</step>

<step name="generate_filename" id="2">
## Step 2: Generate Filename

Auto-generate a descriptive `snake_case` filename based on content analysis.

**Filename formula**: `{source_type}_{topic_slug}.md`

**Source type prefixes**:
| Source | Prefix |
|--------|--------|
| Blog post / article | `article_` |
| API documentation | `api_doc_` |
| Code snippet | `snippet_` |
| Conversation excerpt | `conversation_` |
| Spec / RFC / design doc | `spec_` |
| GitHub issue / PR | `gh_issue_` or `gh_pr_` |
| Stack Overflow / forum | `forum_` |
| Configuration / example | `config_` |
| General reference | `ref_` |

**Topic slug rules**:
- 2-5 words, snake_case
- Derived from the dominant topic/title of the content
- No dates, no IDs unless they're the primary identifier (e.g., `rfc_7231`)
- Examples: `openai_structured_output_limits`, `axum_middleware_patterns`, `serde_rename_conventions`

**Collision handling**: If the filename already exists, append `_v2`, `_v3`, etc.
Check with `tools_thoughts_list_documents` filtered to `artifact` subdir before writing.
</step>

<step name="build_metadata_header" id="3">
## Step 3: Build Metadata Header

Construct a YAML-style metadata block to prepend above the original content:

```markdown
---
source: <URL or "pasted text" or "file: path/to/file">
captured: <YYYY-MM-DD>
type: <article | api_doc | snippet | conversation | spec | config | reference>
description: <1 sentence: what this is and why it was captured>
---
```

**Rules for the description field**:
- 1 sentence max, under 120 characters
- Factual — what the content IS, not what you think about it
- If the user provided context about WHY they're capturing it, include that
- Examples:
  - "OpenAI docs on structured output JSON schema limitations"
  - "Rust pattern for rubric-as-constraint prompting from blog post"
  - "Code snippet showing axum middleware error handling pattern"

**Getting the date**: Use `date +%Y-%m-%d` via bash.
</step>

<step name="assemble_and_write" id="4">
## Step 4: Assemble and Write

Combine metadata header + original content:

```
{metadata_header}

{original_content_verbatim}
```

**Content preservation rules**:
- Code blocks: preserve exactly, including language annotations and indentation
- Markdown: preserve all formatting, headers, links, images
- HTML: preserve full HTML if that's what was fetched (don't strip tags unless user asks)
- Plain text: preserve line breaks and whitespace
- If content has frontmatter of its own, add a note in metadata: `original_frontmatter: true`

Write using `tools_thoughts_write_document`:
- `doc_type`: `artifact`
- `filename`: the auto-generated filename from Step 2
- `content`: the assembled document
</step>

<step name="confirm" id="5">
## Step 5: Confirm to User

Present a brief confirmation:

```
✓ Captured: artifacts/{filename}
  Source: {source}
  Type: {type}
  Summary: {description from metadata}
```

If multiple artifacts were created, list all of them.

Do NOT offer to do anything else — just confirm and stop.
</step>

</process>

<guidance name="url_handling">
## URL Handling Details

**GitHub URLs**: Convert to raw URLs when possible:
- `github.com/{org}/{repo}/blob/{branch}/{path}` → `raw.githubusercontent.com/{org}/{repo}/{branch}/{path}`
- GitHub gist URLs: fetch the raw version

**Documentation sites**: Many return usable content with `curl`. If the result is mostly HTML boilerplate with little content, note this in metadata and capture what's available.

**Paywalled / auth-required**: If curl returns a login page or 403, capture what's available and note the limitation in metadata:
```yaml
access_note: "URL requires authentication; only public preview captured"
```
</guidance>

<guidance name="multi_item_handling">
## Multiple Items in One Request

If the user pastes multiple URLs, or a URL plus separate text, or multiple code snippets:
- Create **one artifact per distinct item**
- Each gets its own filename, metadata header, and write call
- Present all confirmations together at the end
- If items are clearly related (e.g., "here's the blog post and here's the code from it"), note the relationship in each artifact's description
</guidance>

<guidance name="edge_cases">
## Edge Cases

- **Huge content (>50KB)**: Capture it anyway — artifacts are for preservation, not summarization. Note the size in metadata.
- **Binary / non-text URLs**: Note that the content is binary in metadata; capture the URL and any text description the user provided.
- **User adds commentary alongside the content**: Separate the user's commentary into the description field; keep the artifact body as pure source content.
- **Empty or failed fetch**: Still create the artifact with the URL and failure note. Don't silently skip.
- **Content in a non-English language**: Capture as-is. Do not translate.
</guidance>

<completion_gate>
## Done When
1. Every piece of input content has been written as an artifact via `tools_thoughts_write_document`
2. Each artifact has a metadata header (source, date, type, description)
3. Each filename is auto-generated, descriptive, and collision-free
4. User has received confirmation with filename(s) and summary
</completion_gate>
