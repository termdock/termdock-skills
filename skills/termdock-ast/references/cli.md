# Discover and call tools

```bash
termdock tool list --json
termdock tool ast:search --workspace-path "$PWD" --input '{"term":"UserService"}' --json
```

Run the example from the project root. The list also accepts `termdock tool --list`. Each `ast:*` and `code:*` entry has a `description` and an `inputSchema` for `--input`. For callers, supply one target. For impact, supply both `projectPath` and `symbolId`.

To find unreachable code, run `termdock tool ast:unreferenced --workspace-path <path> --input '{"scope":"src","languages":["typescript"],"extraEntries":["src/worker.ts"],"limit":50}' --json`. To hide test files from the results, set `includeTests` to false. Test references still count. Add worker files to `extraEntries` if the build creates their paths at run time. See the [API reference](api.md) for scope rules and candidate reasons, including `module-edges-unmodeled` and `ambient-declaration`. Read `coverage.unresolvedImports` even for a narrow scope. If the build supplies a worker path at run time, open each call in `coverage.unresolvedLoadSites`, find the target, and add its source path to `extraEntries`, for example `{"extraEntries":["src/main/workers/ast-worker.ts"]}`.

# Code Graph MCP CLI

Snapshot-backed AST answers can include `stale` and `generation`. `stale: true` means the data may be out of date. Treat a missing `stale` as unknown. `generation` identifies the data used for that answer; it is not a time or a number to sort. A result that combines different generations can omit it. Check `stale` on the answer even if an index status reports `compatibility.state: current`. Status and file listing do not load the full symbol or call graph. If the minimum query response cannot fit in its reply budget, the query reports `AST_INDEX_TOO_LARGE` instead of returning an empty result. `code:context` and `termdock_context` are the exception: when the given `maxBytes` is too small for a valid result, they fail with the message `code:context maxBytes is too small for a valid result`; retry with a larger `maxBytes`.

Use Termdock 1.30 or later. Set the MCP client command to `termdock` and pass these arguments:

```text
mcp code-graph --path /absolute/path/to/project
```

If the client cannot find the CLI on its PATH, use the absolute path to the bundled CLI. On macOS this is usually `/Applications/Termdock.app/Contents/Resources/cli/termdock`. On Windows use `resources/cli/termdock.exe` from the installed app. On Linux use `resources/cli/termdock` from an extracted AppImage.

The CLI starts the bundled Rust executable `termdock-ast-mcp` as a local stdio server without opening the Termdock UI or calling the Terminal API. Stdout carries only JSON-RPC. Read startup errors on stderr. The server can list tools without an index; to call tools, open the project in Termdock first to build its index. The server reads the SQLite index. It does not build or upgrade it. For `INDEX_NOT_BUILT`, wait for the app to finish indexing and retry. Search and context use `alwaysLoad`.
