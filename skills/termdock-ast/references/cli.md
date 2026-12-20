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

For a named function, method or class, use `termdock_impact` directly for callers, change impact or tracing back to injection or registration. Check `callers`, `upstreamCallers`, `inheritedBy` and `constructedAt`. Use `termdock_callers` for direct callers only. Pass `{"symbol":"render"}` with an optional `filePath`, or `{"id":"<id>"}`. Do not mix targets. The aliases `sid` and `symbolId` also work for `id`. For a graph, match each edge's `source` and `target` to node IDs.

To see what a symbol calls or follow a request or event forward, pass the starting symbol or ID directly to `termdock_callees` with `depth` (1 to 15), without a cursor. Only if the start is unknown, find it first with `termdock_context` or `termdock_search`. Follow `edges` by ID and check the numbered `sources`. With space left, numbered sources can also show literal tool calls to a registered handler and construction sites for classes on the path. These lines do not prove execution order. A `dispatchCandidates` link with a target or a `receiverCandidates` name match can lead to more calls, but neither proves that the request reached them. Check `truncated` for omitted sites or lines. Omit `depth` for the direct, paged result.

A dispatch step shows `via` (ipc, tool, worker, napi, callback, registration or argument), `key` and `registration` (file, line and column). Check the use at `callSite` or the impact row's `line` and `column`. A step with `via: "argument"` infers an implementation. Check the injection site in `registration` and the interface method in `key`. A step with `via: "registration"` links a tool or literal event to its handler. It does not mean the handler ran. A renderer call with a literal tool name can reach a unique handler through `via: "tool"`. Search counts direct calls only. Callback steps can follow a local function argument or a Rust closure with a known receiver type. Cross-crate lookup requires a local Cargo path dependency. For IPC, match `invoke` to `handle` and `send` to `on`. Check `dispatchCandidates` on callers and callees and `match: "dispatch"` on impact candidates. A missing key or a second registration cannot prove a path.

Use `termdock_trace_path` with `from` and `to` for a shortest indexed chain (default depth 6, maximum 15). Use `termdock_outline` with `filePath` for names and IDs in source order. For `termdock_impact`, check `callers`, `implementations`, `impactedFiles` and `inheritedBy`. To count call sites, read `directCallSites` (callers at depth 1) and `upstreamCallers` (deeper callers). Both are full counts, not the page length. `definitionKind` tells `function`, `method`, `interface-method` (a structural signature) or `property`. Each caller gives the call site in `line` and `column`. If present, `definitionLine` is the first line of the caller definition. Verify `candidates` against the source. Name and structural matches do not count toward the totals. See the [API reference](api.md) for limits.

For TS/JS, `constructedAt` lists indexed `new` sites for classes that own direct callers or candidates and for classes in `inheritedBy`. The field is absent when no sites are shown. Each entry gives `class`, `classId`, `file`, one-based `line` and `column`, the enclosing function (`by`) and the matching caller ID (`caller`) on this page. Each group shows up to 20 entries outside the page count. Check `constructedTruncated` for omitted sites.

For `termdock_impact` and `termdock_callers`, read `sources` by file. Each file has `sites` and numbered `lines`. A single target has a `root` definition with up to two lines on each side. Resolved calls show the call and caller definition lines. Candidates show only the call line. Check `notShown` for missing lines. If the source hash differs, rebuild the index.

Expect up to 20 impact rows or 20 direct calls per page. The first impact page shows at most five name-only candidates. Pass `sourceNext` as `sourceCursor` with the same inputs to finish the source lines on this page. Then remove `sourceCursor` and pass `next` as `cursor` for more relations.

For `termdock_context`, read `snippets[].lines` for code. With space left, unscoped context snippets can include module constants that a named JavaScript or TypeScript function reads. The defaults are five symbols, two snippets and 6,000 UTF-8 bytes. Check `truncation.reasons` before you raise `maxNodes`, `maxSnippets` or `maxBytes`.

`termdock_search` returns up to seven matches per page by default. Exact matches come first, followed by fuzzy matches on the same page if space remains. Pass `next` as `cursor` for more. Set `maxResults` (1 to 100) to change the page size. Each match has a relevance `score`. Each exact match has an `impact` hint with its ID.

Both `termdock_search` and `termdock_context` return a workspace-relative `relativePath`, a one-based `line` and a `callers` summary per symbol. `count` covers up to 100 indexed call sites. Treat it as a lower bound if `capped` is true. `sites` shows up to three examples. Follow `full` for all indexed sites, passing `next` as `cursor` until no page remains. Unresolved calls may be missing. MCP omits `compatibility` when current.

Use `termdock_status` only if a tool reports an error or `stale: true`. MCP checks the size and modification time of indexed source files. It does not look for new files. A stale result gives `changedFileCount` and up to three paths in `changedFiles`. Open the project in Termdock to rebuild. If the check cannot finish, MCP returns `freshness: "unverified"` without `stale`.

Snapshot-backed AST answers can include `stale` and `generation`. `stale: true` means the data may be out of date. Treat a missing `stale` as unknown. `generation` identifies the data used for that answer; it is not a time or a number to sort. A result that combines different generations can omit it. Check `stale` on the answer even if an index status reports `compatibility.state: current`. Status and file listing do not load the full symbol or call graph. If the minimum query response cannot fit in its reply budget, the query reports `AST_INDEX_TOO_LARGE` instead of returning an empty result. `code:context` and `termdock_context` are the exception: when the given `maxBytes` is too small for a valid result, they fail with the message `code:context maxBytes is too small for a valid result`; retry with a larger `maxBytes`.

Use Termdock 1.30 or later. Set the MCP client command to `termdock` and pass these arguments:

```text
mcp code-graph --path /absolute/path/to/project
```

If the client cannot find the CLI on its PATH, use the absolute path to the bundled CLI. On macOS this is usually `/Applications/Termdock.app/Contents/Resources/cli/termdock`. On Windows use `resources/cli/termdock.exe` from the installed app. On Linux use `resources/cli/termdock` from an extracted AppImage.

The CLI starts the bundled Rust executable `termdock-ast-mcp` as a local stdio server without opening the Termdock UI or calling the Terminal API. Stdout carries only JSON-RPC. Read startup errors on stderr. The server can list tools without an index; to call tools, open the project in Termdock first to build its index. The server reads the SQLite index. It does not build or upgrade it. For `INDEX_NOT_BUILT`, wait for the app to finish indexing and retry. Impact, context and search use `alwaysLoad`; the other tools are loaded on demand. Impact and context are described as the tools to call first.
