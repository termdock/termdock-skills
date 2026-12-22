# Terminal API discovery

Use authenticated `GET /api/tools` on the Terminal API port, not the AST HTTP port. For each `ast:*` and `code:*` tool, read `description` and `inputSchema` (JSON Schema). Send the input as the body of `POST /api/tools/:name`. Supply workspace context separately in the query string. A tool can be listed even if it is unavailable.

To find unreachable code, call `POST /api/tools/ast%3Aunreferenced?workspaceId=<id>` with the input shown in the CLI reference. Read `coverage` and `unknown` first. For the workspace root, omit `scope` or use `""`, not `"."`. For a file or directory, use a workspace-relative path without a trailing slash.

`no-inbound-import` means the index found no path from a known entry. `module-edges-unmodeled` means the index cannot rule out a module link to that file: the language has no module links in the index (see `coverage.languagesWithoutModuleEdges` and items such as `module-edges:rust` in `unknown`), or an uncertain load could reach it. If `unknown` lists `unresolved-imports`, check static directory prefixes and workspace package entries that do not resolve. Loads with no known prefix do not change reasons; they appear in `coverage.unresolvedLoadSites` with the calling file, line and kind. Find each target, add it to `extraEntries`, and run the query again. If `coverage.unresolvedLoadSitesTruncated` is true, see `coverage.unresolvedLoadSitesTotal`. A narrower `scope` filters candidates, not load sites. `Worker`, `SharedWorker`, `child_process.fork` and `utilityProcess.fork` link files only through `new URL(..., import.meta.url)` or `path.join`／`path.resolve` calls from `__dirname` with literal parts. A plain string path depends on the working directory, so the call is listed in `coverage.unresolvedLoadSites` instead. `coverage.unresolvedImports` and `coverage.assetImports` count unresolved and asset loads across the workspace. `ambient-declaration` marks a declaration that can apply without an import. If the index cannot identify the names a literal dynamic import uses, all exports of the target count as used. Resolved calls still count. `test-only` and `script-only` identify paths from tests and scripts. `dynamic-import-possible` warns about a possible dynamic load in the same directory. Check the source before you remove code. If `truncated` is true, narrow `scope` or `languages` to get fewer candidates.

# Workspace support

The app builds and updates the local SQLite index. It rebuilds older formats from source. The standalone Code Graph MCP server only reads committed data. SQLite can create `-wal` and `-shm` files. Do not delete them.

AST works on local workspaces only. Use the workspace ID, not a remote path. Queries, index updates, and `GET /api/workspaces/:id` return HTTP `409` with `success: false` and `error.code: "CAPABILITY_UNAVAILABLE"` for known peer and SSH workspaces, even when a peer is offline. Tool Runtime returns the same code in `errorCode`. An unknown ID does not mean remote. Workspace details still return `404 WORKSPACE_NOT_FOUND` for unknown IDs.

In workspace details, `data.statistics.fileSet` is optional. Its `state` is `current`, `stale`, `unavailable`, or `unverified`. `previousIndex` tells you if the service kept the last index. When present, `mode` describes how files were selected and `issue` describes a config problem. A missing field does not confirm that the file set is current.

# Persisted AST index compatibility

Snapshot-backed AST answers can include `stale` and `generation`. `stale: true` means the data may be out of date. Treat a missing `stale` as unknown. `generation` identifies the data used for that answer; it is not a time or a number to sort. A result that combines different generations can omit it. Check `stale` on the answer even if an index status reports `compatibility.state: current`. Status and file listing do not load the full symbol or call graph. If the minimum query response cannot fit in its reply budget, the query reports `AST_INDEX_TOO_LARGE` instead of returning an empty result. For `code:context`, increase `maxBytes` if the response cannot fit. Explore defaults to 13,000, 18,000 or 24,000 bytes for 1 to 149, 150 to 499 or at least 500 indexed files, respectively. Without `maxBytes`, short definitions can lower this budget when the query names one symbol. Set `maxBytes` for an explicit budget within the tier. The host can lower the ceiling with `TERMDOCK_EXPLORE_MAX_BYTES` (minimum 6,000).

By default, only `termdock_explore` is listed. You can still call other tools by name. Set `TERMDOCK_MCP_TOOLS` to a comma-separated list such as `explore,node,search` to list and allow only those tools.

MCP returns Markdown in `content`. For `termdock_explore`, `structuredContent` gives index status by default. Only programs that need the full JSON should set `structured: true`. Each `Read` list gives the exact lines already shown. Batch independent checks in one turn. Read only missing definitions and relevant branches. Correct the input if you see guidance. Only failures set `isError`. The default file view is a tree. Use `format` set to `flat`, `grouped` (by language), or `package` for other views. Use `includeMetadata: false` to hide file details.

Start with `termdock_explore` for a question or a list of symbol and file names. Use `maxFiles` (1 to 20) to limit source files. The default is 4 below 150 indexed files, 5 below 500 and 8 otherwise. The index includes tests outside compiler roots. Check `freshness` in `structuredContent`. If present, use `dispatchRoute` for call and registration locations. It can show alternate branches. Use `bridgeSites` for source matches in importers. A `possible` call is not a proven link. In `indexedCallLines`, `sites` gives resolved direct call lines. If `complete` is true, all such lines in the index are listed for that symbol even if source is partial. Treat `possible` as unconfirmed same-name calls, not edges. This does not cover all text mentions or files outside the index. Cite the numbered source directly. Gap markers give omitted line ranges.

Ask `termdock_explore` for missing definitions by name. If `termdock_node` is available, batch the missing ranges with definitions, or with symbol references and text searches, in one call.

```json
{"ranges":["a.ts:3-9"],"references":["open","save"],"patterns":["literal.text",{"regex":"register|inject","paths":["src"],"globs":["*.ts","!*.generated.ts"]}]}
```

Use `nextReads` for missing ranges. Lines start at 1. Both ends count. Use `path:start` for one line or a path for the first 2,000 lines. In `snippets[].lines`, only the first line of a merged range has a line number. Objects in `ranges` accept `file`, `filePath` or `path` with the single-range fields below. For a number on every line, use `reads: [{file, ranges: [{start,end}]}]` instead. For reads alone, check `omitted`. In mixed results, `n|` starts a read at line n. Each following `|` adds one line.

For a single range, use `file` or `filePath` with `offset` and `limit` (default 1 and 2,000), inclusive `startLine` and `endLine` (also `start` and `end`, or `from` and `to`), or `line` with `context` on each side. Use `file` with `symbolsOnly: true` for a file map and dependents.

Use `symbol` alone for a definition and its call trail. Add `includeCode: true` for the body. Select an overload with `file` and `line`, or pass `symbolId`. Use `symbols: [name]` to read definitions in a batch. Names that are not found are in `missingSymbols`. Do not combine `symbols` with `references` or `patterns`. Use `references` for references. A `?` marks text evidence, not a proven call. A string pattern matches literal text. For alternatives, use a Rust regex. Set `paths` and `globs` on the request or each pattern. Product paths come first, then tests, fixtures and mocks marked `[test]`. Each group is in path order. Search pages hold up to 48,000 UTF-8 bytes. Repeat the request with the returned `cursor` for more.

Direct callers and callees accept `limit` (default 20) and `offset` (default 0). Filter `termdock_files` with `path`, `pattern` and `maxDepth`. Use `termdock_search` for locations only (default 10). Filter by `kind` if needed. For callers, callees and impact, `file` is an alias for `filePath`.

Use `code:context` first to find files for a task or concept. Pass `projectPath` and `query` or `task`.
The default limits are 12 symbols, 4 snippets and 20,000 UTF-8 bytes.
The maximum values are 50, 10 and 40,000. Each symbol has a `sid`,
`kind`, `relativePath`, `line`, `endLine` and `score`. Snippets include
numbered `lines` and the original `content`. Check `truncation.reasons` and
`stale` before you cite a result. If the minimum response cannot fit, the tool fails.

Use `ast:impact` with `id`, `sid` or `symbol` to check a change. With `symbol`, you can add `filePath`.
Use a qualified name such as `Class.method` if names repeat. Set `depth` to 1, 2 or 3 (default 2).
Read `callers`, `implementations` and `impactedFiles`. Each caller gives the call site in `line` and `column`. To count call sites, read `directCallSites` (callers at depth 1) and `upstreamCallers` (deeper callers). Both are full counts, not the page length. `definitionKind` is `function`, `method`, `interface-method` (a structural signature) or `property`, and is left out when the index cannot tell.
If present, `definitionLine` is the first line of the caller definition.
Check `candidates` separately. Name and structural matches do not count toward the totals.
If `candidatesCapped` is true, the index reached a candidate limit. `inheritedBy` lists classes that inherit a caller.
For TS/JS, `constructedAt` lists indexed `new` sites for classes that own direct callers or candidates and for classes in `inheritedBy`. The field is absent when no sites are shown. Each entry gives `class`, `classId`, `file`, one-based `line` and `column`, the enclosing function (`by`) and the matching caller ID (`caller`) on this page. Each group shows up to 20 entries outside the page count. Check `constructedTruncated` for omitted sites.
Use `projectPath` with `symbolId` for the original impact graph. For `ast:query-callers` and
`ast:query-callees`, pass one ID (`id`, `sid` or `symbolId`) or a `symbol` with an optional `filePath`.

A dispatch step shows `via` (ipc, tool, worker, napi, callback, registration or argument), `key` and `registration` (file, line and column). Check the use at `callSite` or the impact row's `line` and `column`. A step with `via: "argument"` infers an implementation. Check the injection site in `registration` and the interface method in `key`. A step with `via: "registration"` links a tool or literal event to its handler. It does not mean the handler ran. A renderer call with a literal tool name can reach a unique handler through `via: "tool"`. Search counts direct calls only. Callback steps can follow a local function argument or a Rust closure with a known receiver type. Cross-crate lookup requires a local Cargo path dependency.

Use `ast:trace-path` with `from` and `to` (IDs or unique exact names) to find one shortest indexed call chain.
Set `depth` to 1 through 15 (default 6). Each `callSite` points to the next step. An empty `path` means
no indexed route within that depth. The tool stops with `AST_INDEX_TOO_LARGE` after 10,000 edges if it needs more.
Use `ast:outline` with `filePath` to list symbol IDs, names, kinds and lines in source order.
For impact and outline, pass `next` as `cursor` to get the next page.

Use `ast:search` for a name, fragment or path. For ranked search,
`maxBytes` limits the native page in UTF-8 bytes. Use `next` as `cursor`
to resume at the first omitted symbol. Pass the returned SID as
`symbolId` to `ast:node`, `ast:impact`, `ast:query-callers` or `ast:query-callees`.
Use `scope: "project"` for calls across files. For batches, `ast:query-callers`
accepts up to 50 `symbolIds`. A truncated page is not the full graph.
Pass `next` as `cursor` with the same query. Restart if the generation changes.
Use `nextOffset` with `snapshot` for the dependency tree. For the `file` and
`importers` views, use `next` as `cursor`. The AST HTTP search and graph
routes accept the same `cursor` query parameter. Check `truncated` and `next`
in the response envelope when the route returns an array.
For `code:get-suggestions`, continue a partial definition list with
`code:list-definitions` using the current file's directory, `query` and `cursor`.

For `ast:index-status` and successful `ast:list-files`, `compatibility` can include `state`, `reason`, `schemaSupported`, and `usable`. Disk inspection reports a readable SQLite index as `supported-stale` with reason `file-state-unverified`. The app can report `current` for a verified generation when no reconciliation work is pending. A recognized legacy format can report `unsupported`; it does not supply query results. Use the app to build or update the SQLite index. To force a rebuild, call `ast:build-index` with `{"force":true}`.

If no index data is available for a query, check the error code. `INDEX_NOT_BUILT` means no usable data was found for that operation. `ast:search` and AST query metadata may also carry `compatibility`. The standalone Code Graph MCP reads committed SQLite data, which can be stale. It does not write or rebuild the index.

Read `structuredContent.compatibility` for a stale MCP result. For `termdock_status`, read `structuredContent.index.compatibility`.
