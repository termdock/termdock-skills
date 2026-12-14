# Workspace support

The app builds and updates the local SQLite index. It rebuilds older formats from source. The standalone Code Graph MCP server only reads committed data. SQLite can create `-wal` and `-shm` files. Do not delete them.

AST works on local workspaces only. Use the workspace ID, not a remote path. Queries, index updates, and `GET /api/workspaces/:id` return HTTP `409` with `success: false` and `error.code: "CAPABILITY_UNAVAILABLE"` for known peer and SSH workspaces, even when a peer is offline. Tool Runtime returns the same code in `errorCode`. An unknown ID does not mean remote. Workspace details still return `404 WORKSPACE_NOT_FOUND` for unknown IDs.

In workspace details, `data.statistics.fileSet` is optional. Its `state` is `current`, `stale`, `unavailable`, or `unverified`. `previousIndex` tells you if the service kept the last index. When present, `mode` describes how files were selected and `issue` describes a config problem. A missing field does not confirm that the file set is current.

# Persisted AST index compatibility

Snapshot-backed AST answers can include `stale` and `generation`. `stale: true` means the data may be out of date. Treat a missing `stale` as unknown. `generation` identifies the data used for that answer; it is not a time or a number to sort. A result that combines different generations can omit it. Schema `compatibility: current` does not make a snapshot fresh. Status and file listing do not load symbol definitions or call relations. A query that needs a section beyond the memory limit reports `AST_INDEX_TOO_LARGE` instead of returning an empty result.

Use `code:context` first for a task. Pass `projectPath` and `query` or `task`.
The default limits are 12 symbols, 4 snippets and 20,000 UTF-8 bytes.
The maximum values are 50, 10 and 40,000. Each symbol has a `sid`,
`kind`, `relativePath`, `line`, `endLine` and `score`. Snippets include
numbered `lines` and the original `content`. Check `truncation.reasons` and
`stale` before you cite a result. If the minimum response cannot fit, the tool fails.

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

`ast:index-status` and successful `ast:list-files` may return `compatibility` with `state`, `reason`, `schemaSupported`, and `usable`. `current` means the schema and extraction identity match; it does not mean the workspace files have been verified against disk. `supported-stale` means the schema is readable but the extraction identity is missing, different, or cannot be verified, including an unexpected Rust or supported-grammar fallback during indexing. Normal mode rebuilds schema or fingerprint mismatches through the existing indexing path. Automatic queries and warmup may retry an unverified index once per workspace per AST worker process. After an idle worker is released, the next worker can retry once again. If that attempt fails, later automatic calls in the same process do not retry again. A complete degraded index still in memory can be queried with a `supported-stale` warning; if no usable index is loaded, AST queries report `INDEX_NOT_BUILT` and `ast:search` exposes the error message. Run `termdock tool ast:build-index --workspace-path <path>` to retry explicitly even after the automatic retry is spent. A read-only code-graph MCP can read supported stale data without writing or starting a full rebuild. `unsupported` cannot be loaded, including in read-only mode.

`ast:index-status` can also return `extractorFingerprint`, the running service process identity. If browser-process disk inspection cannot reach the service, the extractor is unverified rather than inferred from the browser process. `ast:search` and AST query metadata may also include `compatibility`. The standalone code-graph MCP adds a separate `content` item to successful queries when compatibility is stale or unknown. Check all `content` items, not only the first. `termdock_status` reports it under `index.compatibility`; `termdock_files` reports it in its result.
