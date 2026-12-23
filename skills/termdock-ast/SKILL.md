---
name: termdock-ast
displayName: Termdock AST
description: Queries AST index to find symbol locations, file dependencies, callers, and impact analysis. Use when user asks where is X, who calls X, what depends on X, or before refactoring. Use an outline for a known file.
version: 43
minAppVersion: 1.30.0
---

# Termdock AST API

## Choose the first tool

| Goal | Termdock CLI tool | Code Graph MCP |
|---|---|---|
| Find a symbol by name or fragment | `ast:search` with `term` | `termdock_search` with `query` |
| Find callers or assess impact | Pass `symbol` or `id` to `ast:query-callers` with `scope: "project"` (the default `file` scope skips callers in other files), or to `ast:impact`. | Use `termdock_callers` or `termdock_impact` for details. Pass `symbol` with an optional `filePath`, or pass `id` from search or explore. |
| Trace a call chain | `ast:trace-path` with `from` and `to` | `termdock_explore` with both names |
| List definitions in a file | `ast:outline` with `filePath` | `termdock_node` with `file` and `symbolsOnly: true` |
| Find a file or concept from a task | `code:context` with `projectPath` and `query` | `termdock_explore` with `query` |

Run `termdock tool list --json` to check the purpose and input fields. See [CLI examples](references/cli.md).

## When to Use This Skill

**Use AST API first when:**
- The user asks "where is X", "who calls X", "what does X call", or "what depends on X"
- You need a file path or symbol ownership before editing
- You expect a change to touch multiple files or affect behavior
- You are about to run broad search without a known target

**Skip AST API when:**
- The user gives you the exact code to edit
- The task is doc-only or config-only (SKILL.md, README, settings)
- You only need a literal-string search

**Default rule:** Use AST for discovery and impact; skip it for known-file edits.

**If API is unavailable:** Fall back to `rg`/`rg --files` and note the limitation.

---

## Quick Start for the AST HTTP API

### Step 1: Get Workspace ID (Required First)
```bash
root=$(git rev-parse --show-toplevel)
curl -s 'http://localhost:3033/api/workspaces' | jq -r --arg r "$root" '.data.workspaces[] | select(.projectRoot == $r) | .id'
```
The list is ordered by status and name, not by which project you are in, so pick the entry whose `projectRoot` is your project. Save that ID for all subsequent calls.

### Step 2: Choose Your Query Type

| Goal | API | Example |
|------|-----|---------|
| Find symbol by name | `/api/search` | "Where is UserService?" |
| See file imports/exports | `/api/graph/deps` | "What does this file import?" |
| Find callers | `/api/graph/callers` | "Who calls this function?" |
| Find callees | `/api/graph/calls` | "What does this function call?" |
| Impact analysis | `/api/impact` | "What breaks if I change this?" |

---

## Code Graph MCP

By default, only `termdock_explore` is listed. You can still call other tools by name. Set `TERMDOCK_MCP_TOOLS` to a comma-separated list such as `explore,node,search` to list and allow only those tools.

MCP returns Markdown in `content`. For `termdock_explore`, `structuredContent` gives index status by default. Only programs that need the full JSON should set `structured: true`. Each `Read` list gives the exact lines already shown. Batch independent checks in one turn. Read only missing definitions and relevant branches. Correct the input if you see guidance. Only failures set `isError`. The default file view is a tree. Use `format` set to `flat`, `grouped` (by language), or `package` for other views. Use `includeMetadata: false` to hide file details.

Start with `termdock_explore` for a question or a list of symbol and file names. Use `maxFiles` (1 to 20) to limit source files. The default is 4 below 150 indexed files, 5 below 500 and 8 otherwise. The index includes tests outside compiler roots. Read Flow first. Cite the numbered lines under each file name. Check `freshness` in `structuredContent`. If present, use `dispatchRoute` for call and registration locations. It can show alternate branches. Use `bridgeSites` for source matches in importers. A `possible` call is not a proven link. In `indexedCallLines`, `sites` gives resolved direct call lines. If `complete` is true, all such lines in the index are listed for that symbol even if source is partial. Treat `possible` as unconfirmed same-name calls, not edges. This does not cover all text mentions or files outside the index. Gap markers give omitted line ranges.

Ask `termdock_explore` for missing definitions by name. If `termdock_node` is available, batch the missing ranges with definitions, or with symbol references and text searches, in one call.

```json
{"ranges":["a.ts:3-9"],"references":["open","save"],"patterns":["literal.text",{"regex":"register|inject","paths":["src"],"globs":["*.ts","!*.generated.ts"]}]}
```

Use `nextReads` for missing ranges. Lines start at 1. Both ends count. Use `path:start` for one line or a path for the first 2,000 lines. In `snippets[].lines`, only the first line of a merged range has a line number. Objects in `ranges` accept `file`, `filePath` or `path` with the single-range fields below. For a number on every line, use `reads: [{file, ranges: [{start,end}]}]` instead. For reads alone, check `omitted`. In mixed results, `n|` starts a read at line n. Each following `|` adds one line.

For a single range, use `file` or `filePath` with `offset` and `limit` (default 1 and 2,000), inclusive `startLine` and `endLine` (also `start` and `end`, or `from` and `to`), or `line` with `context` on each side. Use `file` with `symbolsOnly: true` for a file map and dependents.

Use `symbol` alone for a definition and its call trail. Add `includeCode: true` for the body. Select an overload with `file` and `line`, or pass `symbolId`. Use `symbols: [name]` to read definitions in a batch. Names that are not found are in `missingSymbols`. Do not combine `symbols` with `references` or `patterns`. Use `references` for references. A `?` marks text evidence, not a proven call. A string pattern matches literal text. For alternatives, use a Rust regex. Set `paths` and `globs` on the request or each pattern. Product paths come first, then tests, fixtures and mocks marked `[test]`. Each group is in path order. Search pages hold up to 48,000 UTF-8 bytes. Repeat the request with the returned `cursor` for more.

Direct callers and callees accept `limit` (default 20) and `offset` (default 0). Filter `termdock_files` with `path`, `pattern` and `maxDepth`. Use `termdock_search` for locations only (default 10). Filter by `kind` if needed. For callers, callees and impact, `file` is an alias for `filePath`.

If your MCP client needs to start the built-in read-only server, see [references/cli.md](references/cli.md). This server reads a saved index and does not need the AST HTTP API.

## API Reference

For persisted-index compatibility and read-only behavior, see [references/api.md](references/api.md).

### 1. Search Symbols
```bash
curl 'http://localhost:3033/api/search?q=<name>&workspace=<wsId>&limit=10'
```

**Response fields:**
- `symbolId`: Use for callers/calls queries
- `file`: Absolute path
- `line`: 0-indexed (add 1 for display)
- `column`: 0-indexed indexed-definition start (add 1 for a 1-based editor). It can be the declaration start rather than the name, and non-ASCII text before it can make the source offset unit differ.
- `type`: 5=Class, 6=Method, 11=Interface, 12=Function

### 2. File Dependencies
```bash
curl 'http://localhost:3033/api/graph/deps?file=src/path/to/file.ts&workspace=<wsId>'
```

Returns: imports (what this file uses) and exports (what it provides)

Each import's `spec` is the original module string. `resolvedFile` is the absolute file path from the index's shared module resolver, or `null` when it cannot resolve to a file. Non-relative imports such as aliases can also resolve to a file.

### 3. Who Calls This?
```bash
curl 'http://localhost:3033/api/graph/callers?to=<symbolId>&workspace=<wsId>'
```

### 4. What Does This Call?
```bash
curl 'http://localhost:3033/api/graph/calls?from=<symbolId>&workspace=<wsId>'
```

### 5. Impact Analysis
```bash
curl 'http://localhost:3033/api/impact?symbolId=<id>&depth=2&workspace=<wsId>'
```

Returns all symbols and files affected by changing this symbol.

---

## Common Patterns

### Pattern A: Find and Understand a Class
```bash
# 1. Find it
curl 'http://localhost:3033/api/search?q=TerminalService&workspace=ws_xxx&limit=1'
# Note: symbolId, file

# 2. See dependencies
curl 'http://localhost:3033/api/graph/deps?file=src/main/services/TerminalService.ts&workspace=ws_xxx'

# 3. Now read the file with context
```

### Pattern B: Trace Usage
```bash
# 1. Find function
curl 'http://localhost:3033/api/search?q=createSession&workspace=ws_xxx&limit=5'
# Pick the right symbolId

# 2. Find all callers
curl 'http://localhost:3033/api/graph/callers?to=<symbolId>&workspace=ws_xxx'
```

### Pattern C: Safe Refactoring
```bash
# Before changing a function, check impact
curl 'http://localhost:3033/api/impact?symbolId=<id>&depth=2&workspace=ws_xxx'
# Review impactedFiles before making changes
```

---

## Error Handling

| Error | Cause | Action |
|-------|-------|--------|
| Index not built | The project has no saved index | Open the local project in Termdock and run `termdock tool ast:build-index --workspace-path <project-root>`. |
| AST disabled | Code Analysis is off | In Edit Workspace, turn on Code Analysis. |
| Remote workspace | AST needs local files | Open a local copy in Termdock. |
| `AST_INDEX_TOO_LARGE` | A build or reply exceeds a limit | Check the reported limit. For large source files, lower Max indexed file size (MB) in Settings > Advanced and rebuild. For a reply, narrow the query or increase the supported reply budget. |
| No workspace found | API not running | Start Termdock app |
| Empty search results | Symbol not indexed | Try partial name or rebuild index |
| Empty callers / calls / impact | The symbolId may be stale after a code change; these endpoints return an empty success, not 404, for an unknown ID | Re-search to get a fresh ID before trusting an empty result |

**Rebuild index after code changes:**
```bash
curl -X POST 'http://localhost:3033/api/index/update' -H 'Content-Type: application/json' -d '{"workspace":"<wsId>"}'
```

---

## Response Format

All APIs return:
```json
{
  "success": true|false,
  "data": {...},
  "error": {"code": "...", "message": "..."}
}
```

Always check `success` before using `data`.

---

### Symbol Detail Positions

`/api/symbols/<symbolId>` returns `line` and `column` as 0-indexed values. The `symbols` method of `POST /api/query` exposes the same start as `location.range.start.line` and `.character`. Do not assume `range.end` covers the full declaration: when no top-level end position is available it falls back to the start.

### References Analysis

Use `POST /api/query` with `method: "analyze"`, `params.symbolIds`, and `params.include: ["references"]` for semantic references to TS, TSX, JS, and JSX targets. The TypeScript LSP supplies locations; indexed source symbols supply the IDs. Other languages still return an unsupported warning. `data.analysis.data.references` contains relations and `referenceMap` maps each target ID to distinct source IDs. Mixed includes retain the first analysis and add these fields.

Inspect `referenceStatus` for each target: `status` and `reason` distinguish unavailable requests from successful empty results; `provider`, `language`, `supportedLanguages`, and `scope` identify the source and boundaries. `indexFreshness`, `coverage`, `lspCoverage`, and `completeness` describe what is known, not a guarantee: LSP coverage is currently `unknown`. `unresolved.observed`, `unresolved.reasons`, and `unresolved.locations` describe observed locations that could not be assigned an existing source ID; `unresolved.total` is `null` when total coverage is unknown. `excludedCount` and `excludedReasons` count locations outside the scope. `truncated.output` means the service stopped processing locations, and `truncated.provider: "unknown"` means provider truncation is unknown. `referenceBatch.truncated` and `omitted` disclose targets not analyzed.

The service processes at most 20 targets, 200 locations per target, 64 distinct files per target (including the target file), and 8 MiB of retained snapshot text measured in UTF-8 bytes; `params.maxResults` may lower the location limit. Relation and unresolved-location details also share a 400,000-character response budget; omitted details retain reason counts and set `truncated.output`, with `unresolved.omittedLocations` for omitted locations. These limits do not bound the array already returned by LSP. When there is a warning or truncation, an empty result does not prove the symbol is unreferenced. Tool Runtime `ast:reference-analysis` uses the same query; `ast:find-references` returns locations and may fall back to text search, while callers only cover call sites.

## Key Notes

1. **Line numbers are 0-indexed** - Add 1 when showing to users
2. **Use relative paths** for /api/graph/deps (e.g., `src/main/...`)
3. **Symbol IDs are stable** until code changes
4. **API base**: `http://localhost:3033` (prod) or `:3032` (dev)
