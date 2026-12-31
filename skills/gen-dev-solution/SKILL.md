---
name: gen-dev-solution
description: Regenerate the 'Development Plan' section of a Jira Issue based on code changes (commit/diff). Follows Jira wiki markup format strictly, using REST API to read the original description, locate the anchor point for replacement, PUT the updated content back, and re-read to verify. For scenarios where the user provides a commit hash or issue key and asks to 'generate/re-generate/update the development plan'.
---

# Regenerate Development Plan from Code Changes

This document is distilled from real-world pitfalls. When generating/updating the 'Development Plan' section of a Jira Issue, you must follow the workflow and wiki markup syntax below, or you'll encounter display issues like all list numbers being 1, curly braces being parsed as macros, and paragraph line breaks being incorrect.

## Trigger Conditions

Trigger when the user says any of the following:
- "Generate development plan" / "Re-generate development plan" / "Update development plan"
- Provides a commit hash or Jira issue key and asks to "generate/update the development plan as before"
- Code changes are completed and the development outcome needs to be written back to Jira

## 1. Prerequisite: Obtain Jira Credentials (PAT)

The PAT required for Jira REST API operations is read from the **loaded JiraConflunce MCP configuration** (credentials in `mcpServers.JiraConflunce.env`). Configuration file locations vary by developer/IDE; follow this order to find them:

| IDE / Tool | Common config path |
|------------|--------------|
| Trae | `~/.trae-cn-server/data/Machine/mcp.json` |
| Cursor | `~/.cursor/mcp.json` |
| Claude Code | `~/.claude.json` (top-level `mcpServers` field) |
| Claude Desktop | `~/.config/Claude/claude_desktop_config.json` (Linux) / `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |
| VS Code | `~/.vscode/mcp.json` (user-level) / `.vscode/mcp.json` (project-level) |
| opencode | `~/.config/opencode/opencode.json` (global) / `opencode.json` (project-level) |
| Project-level | `<project-root>/.mcp.json` |

If none of these are found, use `JIRA_PERSONAL_TOKEN` to search globally (this key is unique):

```bash
grep -rl "JIRA_PERSONAL_TOKEN" ~/.trae-cn-server ~/.cursor ~/.claude.json ~/.config/Claude ~/.codeium ~/.vscode ~/.config/opencode . 2>/dev/null | head -5
```

Once found, extract the PAT (replace `<config-file>` with the actual path):

```bash
cat <config-file> | python3 -c "import json,sys; d=json.load(sys.stdin); e=d['mcpServers']['JiraConflunce']['env']; print('JIRA_URL=' + e['JIRA_URL']); print('JIRA_TOKEN=' + e['JIRA_PERSONAL_TOKEN'])"
```

> Note: The `mcpServers.JiraConflunce.env` extraction structure applies to MCP-standard schema IDEs like Trae/Cursor/Claude; VS Code uses top-level `servers`, opencode uses top-level `mcp` (where `env` is written as `environment`). If the above command throws a KeyError, open the matched file and fetch the `JIRA_URL` and `JIRA_PERSONAL_TOKEN` lines directly.

- Authentication: Use header `Authorization: Bearer <PAT>`, **never Basic** (Basic returns 401).
- Environment variables referenced in subsequent commands:
  - `JIRA_BASE_URL` = JIRA_URL (e.g., `https://jira.i.uco.com/`)
  - `JIRA_API_TOKEN` = JIRA_PERSONAL_TOKEN

## 2. Obtain Code Changes and Understand the Logic

- Use `git show <commit>` or `git diff` to view changes; `git log --oneline -8` to locate recent commits.
- Read the relevant source code context to understand the call chain, triggering branches (e.g., early return, filter conditions, fallback branches).
- **Key point**: If the change is a 'method extraction/refactoring', you must understand the new method's position in the call chain and whether it changes execution timing relative to the original logic (e.g., from 'inline within method, unreachable after early return' to 'standalone call, always executed', thus covering new scenarios).

## 3. Read the Original Issue Description (Critical Prerequisite)

- Jira Description is stored as **wiki markup** (e.g., `h2. *Background*`, `# item`, `* item`, `{code:sql}...{code}`), **not** Markdown.
- Reading via `jira_get_issue` (MCP) returns server-side rendered Markdown-like text—**never use this as the original for writing back**.
- **Must use Jira REST API to read the raw field** and then拼接:

```bash
curl -s -H "Authorization: Bearer $JIRA_API_TOKEN" \
  "${JIRA_BASE_URL}rest/api/2/issue/INT-XXXXX?fields=description" \
  -o /tmp/issue.json
```

- Extract the raw field:
  `python3 -c "import json; print(json.load(open('/tmp/issue.json'))['fields']['description'])"`
- Split by the original `h2. *xxx*` anchors. Common INT issue section titles (order): Background / Business Expectation / Product Plan / Development Plan / Notes / Self-test Scenarios / Deployment Operations.

## 4. Locate the 'Development Plan' Section and Replace

```python
import re

start = desc.find('h2. *开发方案*')
if start == -1:
    raise RuntimeError('未找到「开发方案」锚点，停止写入，禁止在无锚点情况下追加/覆盖描述')

# Default end position: next h2 (Notes/Self-test Scenarios/Environment Config vary per issue, locate dynamically, do not hard-code)
m = re.search(r'^h2\.', desc[start + 1:], flags=re.M)
next_h2 = start + 1 + m.start() if m else len(desc)

# If the 'Development Plan' section already contains user-added content (images `!image-...png!` / test order notes),
# replace only up to that content, preserving the user-added content
img_pos = desc.find('!image-', start, next_h2)
end = img_pos if img_pos != -1 else next_h2

prefix, suffix = desc[:start], desc[end:]
new_desc = prefix + NEW_CONTENT.rstrip('\n') + ('\n\n' + suffix if suffix else '\n')
```

- Replace **only** the content between the 'Development Plan' anchor and 'user-added content / next h2'; **never modify other sections in prefix/suffix**.
- **Must abort and error if the start anchor is not found**; do not append/overwrite the description with new content directly at the end.
- The next section title must be located dynamically; if Development Plan is the last section, suffix is empty, retain one trailing newline.
- **If the section already has user-added screenshots/notes (`!image-` prefix), they must be preserved**; set the replacement boundary to before the first `!image-`, do not overwrite.

## 5. Wiki Markup Syntax Essentials (Display errors if not followed)

### 1. Lists/Numbering: Items must be continuous, no blank lines between items ⭐ Core Pitfall

- **Blank line between items in the same list → Jira splits each into independent `<ol>`, each starting from 1 (appears as all 1s).**
- Correct: Within one list block, items are connected by a **single newline**, the marker (`#` or `*`) at the start of the line appears continuously. Blank lines separate 'different list blocks', not 'items within a list'.
  ```
  # On split side: Constant/Split/Dimension adds PRODUCT_TAG=3.
  # MergeRuleType adds DESIGNATED_TAG=3.
  # MergeService modifies canMergeJudgeByProduct.
  ```
  Renders as a single continuous numbered `<ol>` (1, 2, 3).
- `#` (ordered/numbered) and `*` (unordered/dot) **must not be mixed in the same block**; for sub-items/groups, start a new list block with an explanatory sentence.

### 2. Curly Braces Content is Parsed as Jira Macro ⭐ Core Pitfall

- Writing `{1:Product Code,2:Brand}` gets parsed as a macro, causing rendering errors.
- Rewrite as plain text: `Product Code(1), Brand(2)`, `CONTAIN_NOT_MERGE=0 restricts no-merge`, `PRODUCT=1`.
- If literal curly braces are unavoidable, wrap with `{noformat}` or code blocks.

### 3. Line Breaks: Single `\n` only, no double CRLF ⭐ Core Pitfall

- If `content.replace('\n','\r\n')` is called first, then `'\r\n'.join(lines)`, `\r\r\n` is produced, breaking paragraph/list parsing.
- Uniformly use single `\n` to separate lines, let Jira render. The final PUT body is a JSON string, `\n` will be stored correctly.

### 4. Heading Levels

- `h2. *Primary*` (= each major section, existing templates must not be changed), use `h4.` for technical sub-sections.
- Heading text can use `*bold*`, e.g., `h4. *Core Logic*`.
- `Self-test Scenarios` is a template sub-section under 'Development Plan', keep `h3. *Self-test Scenarios*` unchanged.

### 5. Code Blocks

```
{code:sql}
ALTER TABLE `SalesOrderSplitRule` ADD COLUMN `tagSplitType` smallint ...;
{code}
```

- Language types: sql / php / bash, etc. Code block start/end `{code:lang}` and `{code}` each occupy one line.

### 6. Others

- Maintain English half-width punctuation as-is; avoid bare `{` and `}` in the body (prone to escaping).
- Inline emphasis can use `*text*`. Code identifiers (method names/variable names/field names) are written in plain text, do not wrap with `{{}}` or `{}` (prone to macro pitfalls).

### 7. Tables (Specialized for field return descriptions, one of four elements)

Jira wiki markup table syntax (**not** Markdown table): Header row uses double pipe `||Column Name||`, data row uses single pipe `|Value|`, **both ends of each row must have a pipe**; leave one blank line before and after the table block to separate from body text, no blank lines between table rows. Write full table names/database names as `database.table` (OPS / INT / OMS, Trino writes `catalog.schema.table`).

Template 1: File/Field Return to Brand System (describes how intermediate table fields are returned to the brand side, values sourced from specific OMS table fields)

```
h4. *File/Field Return to Brand System*
||Intermediate Table Field||Type/Length||Required||OMS Source Field||Field Description||
|platform_order_id|varchar(64)|Yes|OMS.SalesOrder.platformOrderId|Platform Order ID|
|grand_total|decimal(12,2)|Yes|OMS.SalesOrder.grandTotal|Order Total Amount|
```

Template 2: Data Return to Intermediate Table (describes the target intermediate table's field composition and upstream value sources)

```
h4. *Data Return to Intermediate Table*
||Field Name||Required||Source Intermediate Table Field||Field Description||
|platform_order_id|Yes|platform_order_id|Platform Order ID, part of unique key|
|payload|No|('{}' default)|Extended attributes JSON|
```

- Sub-section title uses `h4. *Title*`, **do not** write as `[File/Field Return to Brand System]` with brackets—bare brackets in Jira may be parsed as page links.
- Do not place bare curly braces inside cells; for enumeration/mapping, use plain text (e.g., `Status: 0 Pending, 1 Success, 2 Failure`).
- Output only these two tables if the requirement truly involves brand return/intermediate table field mapping; do not force them if no field mapping is involved.

## 6. Development Plan Content Structure Template

`NEW_CONTENT` is recommended to be organized in the following structure (sub-sections use `h4`, self-test scenarios use `h3`):

```
h2. *Development Plan*
h4. *Current Logic*
[Logic before change, filter conditions, triggering branches; name abnormal scenarios covered by the new change]

h4. *This Change*
[Change content and steps, numbered with # list]
[Supplementary explanation / rationale for release]

h4. *Scope of Impact*
# Only affects XXX flow; does not modify existing XXX logic
# Scenarios with unchanged behavior: ...
# No database changes, no parameter configuration changes (no need for need-config-update tag)

h3. *Self-test Scenarios*
# Test case 1
# Test case 2
# Regression: ...
```

## 7. Write Back and Verification

- **Updates must go through Jira REST API (PUT), do not use jira MCP tools**:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X PUT \
  -H "Authorization: Bearer $JIRA_API_TOKEN" -H "Content-Type: application/json" \
  --data '{"fields":{"description":"<new_desc>"}}' \
  "${JIRA_BASE_URL}rest/api/2/issue/INT-XXXXX"
```

Success returns 204.

- **After PUT, must re-read to verify rendering result** (list numbers are continuous, macros are not swallowed, user-added content is retained):

```bash
curl -s -H "Authorization: Bearer $JIRA_API_TOKEN" \
  "${JIRA_BASE_URL}rest/api/2/issue/INT-XXXXX?expand=renderedFields&fields=description"
```

- Verification要点:
  - In `renderedFields.description`, items in the same level should be in the same `<ol>` (continuous numbering), `{code:sql}` renders correctly.
  - Heading levels: `h2` (major sections) / `h4` (technical sub-sections) / `h3` (self-test scenarios).
  - Prefix (before Development Plan) and user-added content and suffix (after images/Environment Configuration) should be **byte-identical**.

## 8. Troubleshooting Quick Reference (Check when symptoms appear)

| Symptom | Root Cause | Resolution |
|------|------|------|
| List numbers all 1 | Blank line inserted between items in the same list → Each becomes an independent `<ol>` | Remove blank lines between items, use single `\n` to connect |
| `{1:...}` content renders abnormally/disappears | Parsed as Jira macro | Rewrite as plain text or wrap in `{noformat}`/code block |
| Paragraph/list stuck together or parsing broken | `\r\r\n` produced during拼接 | Use single `\n` throughout |
| Section misaligned/broken after write | Used MCP's rendered Markdown as original | Read original wiki markup via REST then split |
| 401 auth failure | Using Basic instead of Bearer | Use `Authorization: Bearer $JIRA_API_TOKEN` |
| Overwrote user-added screenshots/notes | Replacement boundary extended to next h2 | Set boundary to before the first `!image-` in the section |
| Cannot find PAT | Config file paths vary by IDE, hard-coded single path does not apply | Locate current environment's JiraConflunce config by path table/grep |
