# Discover and call tools

```bash
termdock tool list --json
termdock tool ast:search --workspace-path "$PWD" --input '{"term":"UserService"}' --json
```

Run the example from the project root. The list also accepts `termdock tool --list`. Each `ast:*` and `code:*` entry has a `description` and an `inputSchema` for `--input`. For callers or impact, supply one target. Use `id` or `symbol` for a detailed impact report. The original `projectPath` and `symbolId` pair returns the original graph.

```bash
termdock tool ast:impact --workspace-path "$PWD" --input '{"symbol":"AIHistoryService.getSession"}' --json
termdock tool ast:trace-path --workspace-path "$PWD" --input '{"from":"AIHistoryService.buildSearchIndex","to":"AIHistoryService.getSession"}' --json
termdock tool ast:outline --workspace-path "$PWD" --input '{"filePath":"src/main/services/ai-history/AIHistoryService.ts"}' --json
```

To find unreachable code, run `termdock tool ast:unreferenced --workspace-path <path> --input '{"scope":"src","languages":["typescript"],"extraEntries":["src/worker.ts"],"limit":50}' --json`. To hide test files from the results, set `includeTests` to false. Test references still count. Add worker files to `extraEntries` if the build creates their paths at run time. See the [API reference](api.md) for scope rules and candidate reasons, including `module-edges-unmodeled` and `ambient-declaration`. Read `coverage.unresolvedImports` even for a narrow scope. If the build supplies a worker path at run time, open each call in `coverage.unresolvedLoadSites`, find the target, and add its source path to `extraEntries`, for example `{"extraEntries":["src/main/workers/ast-worker.ts"]}`.

# Code Graph MCP CLI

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

Use `termdock_callers`, `termdock_callees` (depth 1 to 15) or `termdock_impact` for more graph evidence.

A dispatch step shows `via` (ipc, tool, worker, napi, callback, registration or argument), `key` and `registration` (file, line and column). Check the use at `callSite` or the impact row's `line` and `column`. A step with `via: "argument"` infers an implementation. Check the injection site in `registration` and the interface method in `key`. A step with `via: "registration"` links a tool or literal event to its handler. It does not mean the handler ran. A renderer call with a literal tool name can reach a unique handler through `via: "tool"`. Search counts direct calls only. Callback steps can follow a local function argument or a Rust closure with a known receiver type. Cross-crate lookup requires a local Cargo path dependency. For IPC, match `invoke` to `handle` and `send` to `on`. Check `dispatchCandidates` on callers and callees and `match: "dispatch"` on impact candidates. A missing key or a second registration cannot prove a path.

For TS/JS, `constructedAt` lists indexed `new` sites for classes that own direct callers or candidates and for classes in `inheritedBy`. The field is absent when no sites are shown. Each entry gives `class`, `classId`, `file`, one-based `line` and `column`, the enclosing function (`by`) and the matching caller ID (`caller`) on this page. Each group shows up to 20 entries outside the page count. Check `constructedTruncated` for omitted sites.

For `termdock_impact` and `termdock_callers`, read `sources` by file. Each file has `sites` and numbered `lines`. A single target has a `root` definition with up to two lines on each side. Resolved calls show the call and caller definition lines. Candidates show only the call line. Check `notShown` for missing lines. If the source hash differs, rebuild the index.

Expect up to 20 impact rows or 20 direct calls per page. The first impact page shows at most five name-only candidates. Pass `sourceNext` as `sourceCursor` with the same inputs to finish the source lines on this page. Then remove `sourceCursor` and pass `next` as `cursor` for more relations.

Use `termdock_status` only if a tool reports an error or `stale: true`. MCP checks the size and modification time of indexed source files. Only status also scans for added files. Unknown counts do not mean zero changes. A stale result gives `changedFileCount` and up to three paths in `changedFiles`. Open the project in Termdock to rebuild. If the check cannot finish, MCP returns `freshness: "unverified"` without `stale`.

Snapshot-backed AST answers can include `stale` and `generation`. `stale: true` means the data may be out of date. Treat a missing `stale` as unknown. `generation` identifies the data used for that answer; it is not a time or a number to sort. A result that combines different generations can omit it. Check `stale` on the answer even if an index status reports `compatibility.state: current`. Status and file listing do not load the full symbol or call graph. If the minimum query response cannot fit in its reply budget, the query reports `AST_INDEX_TOO_LARGE` instead of returning an empty result. For `code:context`, increase `maxBytes` if the response cannot fit. Explore defaults to 13,000, 18,000 or 24,000 bytes for 1 to 149, 150 to 499 or at least 500 indexed files, respectively. Without `maxBytes`, short definitions can lower this budget when the query names one symbol. Set `maxBytes` for an explicit budget within the tier. The host can lower the ceiling with `TERMDOCK_EXPLORE_MAX_BYTES` (minimum 6,000).

Use Termdock 1.30 or later. Set the MCP client command to `termdock` and pass these arguments:

```text
mcp code-graph --path /absolute/path/to/project
```

If the client cannot find the CLI on its PATH, use the absolute path to the bundled CLI. On macOS this is usually `/Applications/Termdock.app/Contents/Resources/cli/termdock`. On Windows use `resources/cli/termdock.exe` from the installed app. On Linux use `resources/cli/termdock` from an extracted AppImage.

The CLI starts the bundled Rust executable `termdock-ast-mcp` as a local stdio server without opening the Termdock UI or calling the Terminal API. Stdout carries only JSON-RPC. Read startup errors on stderr. The server can list tools without an index; to call tools, open the project in Termdock first to build its index. The server reads the SQLite index. It does not build or upgrade it. For `INDEX_NOT_BUILT`, wait for the app to finish indexing and retry. Impact, context and search use `alwaysLoad`; the other tools are loaded on demand. Impact and context are described as the tools to call first.
