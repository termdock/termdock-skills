# HTTP API reference

For callers that cannot run the CLI. The CLI is a thin wrapper over these.

Base URL is `http://127.0.0.1:<port>`; get the port from `termdock hostinfo --json`. Terminal/session requests need `Authorization: Bearer <token>`. Service scopes are only `terminal` and `agent-session`; both allow writes and do not restrict workspace/session IDs. AST HTTP uses separate auth configuration.

```bash
curl -s -H "Authorization: Bearer $TERMINAL_API_TOKEN" \
  "http://127.0.0.1:$PORT/api/terminal/sessions"   # PORT from services.terminalApi.port
```

## Safe dispatch queue (v1.24.0)

Dispatch tools are `terminal:dispatch-enqueue`, `terminal:dispatch-list`, `terminal:dispatch-get`, `terminal:dispatch-edit`, `terminal:dispatch-cancel`, and `terminal:dispatch-wait`. HTTP and CLI call the same Tool Runtime tools and Main-owned ledger. Every call requires a local workspace selector: `?workspaceId=<id>` or `x-termdock-workspace-id: <id>` (the header takes precedence), plus a bearer token with `terminal` scope. The selector is not authority; the owner rechecks the workspace, exact session incarnation and writer attachment. Generic `/api/tools` calls still require both existing scopes. Renderer calls use `toolAPI`, not a separate dispatch IPC channel.

| Method | Endpoint | Input |
| --- | --- | --- |
| POST | `/api/terminal/dispatches` | `{target,requestKey,payload,queueTimeoutMs}` |
| GET | `/api/terminal/dispatches` | Optional `sessionId` query: a session ID or a unique terminal name, resolved the same way as the enqueue `target` |
| GET | `/api/terminal/dispatches/:appInstanceId/:dispatchId` | Complete handle in the path |
| PATCH | `/api/terminal/dispatches/:appInstanceId/:dispatchId` | `{expectedVersion,payload}` |
| POST | `/api/terminal/dispatches/:appInstanceId/:dispatchId/cancel` | Empty body |
| POST | `/api/terminal/dispatches/:appInstanceId/:dispatchId/wait` | `{waitTimeoutMs}` |

Enqueue returns `{accepted:true,dispatch:record}` inside the normal `{success,data}` envelope. List returns metadata records; authorized get adds `payload` only while queued. Edit and cancel return the current record. Records include `handle`, exact `binding`, trusted `source`, `version`, `state`, `blockReason`, queue deadline and timestamps. Edits preserve FIFO order. The same request key and payload from the same authenticated source return the same dispatch; a changed payload conflicts. A supplied source or caller identity is rejected.

`accepted` means admission only. `submitted` means the Enter write was confirmed, not that the agent started or the task succeeded. `outcome` is `unknown`; existing provider `subtype: "success"` is not task-success evidence. Next-item readiness uses the verified signal classifier, not idle screen status: permission, password, question and selection prompts and unsubmitted human input never open the queue. Each message is independent; no Ctrl+C or auto-approval is added.

Only modes marked supported by `resolveDispatchSignalSupport()` auto-send: local macOS App-owned or broker-owned claude/codex with transcript facts and a readable headless composer. Missing facts or unverified providers, Linux/Windows and remote modes do not acquire a writer. Unsupported admitted modes remain `queued` with `blockReason: "unsupported-signal"`, then expire; peer/SSH admission without local authority returns `CAPABILITY_UNAVAILABLE`, never local fallback. Initial transcript resolution may be unavailable until a human first turn creates the source. A completed turn without a fresh composer observation does not release the next item.

Queue timeout is required, 1–86,400,000 ms. Limits remain the shared dispatch defaults: 32 queued/session, 256 queued/App, 64 KiB UTF-8/payload, 4 MiB unsent payload, 1024 records, ended records retained at most 24 hours. Queue timeout never kills submitted work. Cancel only guarantees cancellation before `dispatching`; it does not interrupt the terminal. Cancelling a change observer does not cancel the dispatch.

`REQUEST_CONFLICT` / `TOO_LATE` are 409. `DISPATCH_INSTANCE_EXPIRED` is 410 after App restart; a removed handle in the same instance is `DISPATCH_NOT_FOUND` / 404. Neither allows replay. Authority or generation changes retain the existing 403/409 errors. A failed pre-write runner attempt records `failure:{code,phase,sideEffect:"none"}`. Text possibly written but Enter unconfirmed records `state:"unknown"`, `outcome:"unknown"`, `failure.sideEffect:"possible"`; it is never replayed and blocks further automatic writes under that binding. The Main ledger is memory-only and normal shutdown releases queued payloads and observers; broker processes continuing after Quit do not continue this queue. Old direct input/submit, keep-alive and workflow policies are unchanged.

### Foreground wait and background handles

`terminal:dispatch-wait` is a read tool taking `{handle,waitTimeoutMs}` and the caller's cancellation signal, never a prompt. HTTP: `POST /api/terminal/dispatches/:appInstanceId/:dispatchId/wait` with `{waitTimeoutMs}`. The budget is required, integer 0–120000 ms; 0 is an immediate metadata query. Response data is the dispatch metadata (including the same `handle`, `version`, `state`, `outcome`, `evidence` and `blockReason`) plus `waitOutcome`: `state-reached`, `budget-exhausted`, or `cancelled`. No queued payload is returned by wait.

Waiting ends at `waiting-human`, `unknown`, or a terminal state. Queued/submitted/running remain unchanged when the budget is exhausted. A cancelled waiter, disconnected HTTP client or exited CLI never cancels, interrupts, hides or resubmits the dispatch. Re-query the same handle with get/wait; reconnect does not replay events. Unsupported admitted modes stay queued with their existing block reason; wait does not promote provider/ownership support.

The same Main owner observes versions using subscribe-then-read. Event identity is `(dispatchId,version)` within this App, deduplicated per active subscription. Each consumer holds at most one latest pending snapshot and one in-flight delivery; a stalled consumer closes after 5000 ms. Authorization is rechecked immediately before delivery. Limits are injectable engineering defaults: 8 observers/dispatch, 256/App; excess is `RESOURCE_LIMIT` / 409. Disconnect, unsubscribe and shutdown release observers and timers. There is no durable event bus or network exactly-once guarantee. No renderer IPC state event was added: the dispatch list retains its visibility-aware 3-second polling, and provides explicit re-query and cancellable foreground wait/Move to background through Tool Runtime.

Completion is accepted only with this dispatch's submission baseline, session generation and verified provider turn evidence. A completed turn is not evidence the user's goal succeeded: outcome remains unknown. Recording is bounded to 512 observations/session and the ledger's record budget. Completion tracking lasts at most 24 hours after submission (injectable in the runner); expiry releases its recorder/listeners/timer, records `unknown` with `failure.code: "DISPATCH_TRACKING_EXPIRED"`, and never stops the terminal. Natural exit before verified completion is unknown; verified completion is preserved. D1 handle retention, 410 on App restart and 404 on record removal remain unchanged.


## Generic Tool Runtime entry

`GET /api/tools` lists the registered tools using the same discovery as renderer `tool:discover`. Data is an array of `{name,category,isReadOnly,isConcurrencySafe,isAvailable}`. Discovery includes unavailable tools and caller-dependent tools; it is not an external-call whitelist or a guarantee that a call will succeed.

`POST /api/tools/:name` calls that tool directly. URL-encode the tool name; the JSON body is the tool input itself, not `{name,input}`. Optional query parameters `workspaceId`, `workspacePath`, and `sessionId` supply ToolContext separately. Omitted `workspacePath` is `""`. Input fields are not copied into context. Context uses `invocationOrigin:"http"` and has no window `caller`; workspace routing, root claims, validation and permissions remain the tool/registry's responsibility. For remote workspace calls, supply context `workspaceId`; an input `workspaceId` alone is not routing context. Peer/SSH capabilities and offline failures remain governed by Tool Runtime, with no local fallback added here.

For `peer:terminal-create`, call the local tool without a remote routing context. Its input is `{peerId,workspaceId,cols,rows}`; `workspaceId` must be the local mounted peer workspace ID belonging to `peerId`, not the host opaque ID returned by `peer:terminal-workspaces`. Use that opaque ID as `remoteWorkspaceId` in `peer:workspace-mount` and pass the returned `workspace.id` to create. A successful call returns `{sessionId}` and announces a visible terminal in the mounted workspace. Old callers passing an opaque ID, a local workspace, or a different peer's mount receive `PEER_MOUNTED_WORKSPACE_REQUIRED` before any remote creation; HTTP returns 409. Optional legacy `deviceName` and `workspaceName` input fields remain accepted but the mounted workspace supplies the display metadata.

Both endpoints use the existing Terminal API bearer-token validation and enabled gate. Because the registry holds tools from both scope domains, a service token must hold **both** `terminal` and `agent-session` scopes; a token with only one (for example the read-only MCP adapter's `terminal`-only token) gets `403 FORBIDDEN_SCOPE`. Tokens minted by the CLI and tokens created without `scopes` hold both. There are no per-tool scope checks beyond that: the tool decides whether the operation is allowed. Keep it on loopback; never expose it through the webhook tunnel.

Agent browser operations are **disabled** in this build, regardless of discovery or the Terminal API switch. A future enablement requires trusted-desktop consent to a service-token principal, one local workspace, one surface, named actions and a TTL of at most one hour; the shared desktop HTTP token cannot receive consent. Rotation, revocation, expiry, workspace replacement, surface close, host reset and shutdown invalidate grants. HTTP callers cannot grant or inspect their own access. Everyone sharing a service token shares its authority. Browser panels share one persistent profile across workspaces and restarts; operations can act as the signed-in user and local HTML may load nearby files. Never blindly retry an unknown outcome. Create waits for a trusted guest and any initial local-page load. Close revokes access and waits for destruction; timeout is `BROWSER_CLEANUP_FAILED`.

The generic tool route registers `browser:snapshot`, `browser:click`, `browser:type`, `browser:fill`, `browser:get-text`, `browser:screenshot`, and `browser:wait`. All take `{workspaceId,browserSurfaceId}`. Snapshot optionally takes `documentGeneration`, `maxNodes` (1–500, default 200), and `maxChars` (256–32000, default 16000), and returns bounded main-frame nodes and opaque refs. Other operations require `documentGeneration`; click/type/fill and element waits additionally require `elementRef`. Type takes 1–16384 characters, fill 0–16384. Get-text accepts optional `elementRef` and `maxChars` (1–32000). Screenshot accepts `format: "png"` and is limited to a visible viewport and 2 MiB. Wait accepts `condition: "ready"|"visible"|"hidden"|"text"`; all except ready need a ref, and text also needs `text`. `timeoutMs` defaults to 10000, max 30000, including queue time. A stale document or replaced node must be observed again with snapshot, never replaced by a same-selector target. DOM actions are not trusted keyboard or mouse events; screenshot can contain sensitive information. `system:identify` omits new browser metadata for unauthorized HTTP callers and supplies a reason. The URL omits userinfo, query and fragment; title is control-stripped and bounded, but both may still be sensitive.

Responses use the existing HTTP ToolResult conversion: `{success:true,data}` or `{success:false,error:{code,message,details?}}`. Browser domain codes retain their HTTP status, including `409 BROWSER_ABORTED`, `410 BROWSER_SURFACE_CLOSED`, `500 BROWSER_CLEANUP_FAILED` and `504 BROWSER_TIMEOUT`. Optional `details` may contain `outcome` (`not-started`, `applied`, or `unknown`) and generation fields when available. An `unknown` outcome is not permission to retry; observe before deciding on another action. The CLI retains text errors and does not expose `details` as JSON; use HTTP for machine-readable details. Known terminal errors, including a recognized `errorCode` from the registry or tool, retain their HTTP status; validation errors return `400 INVALID_TOOL_INPUT`; an unknown tool name returns `404 TOOL_NOT_FOUND`. A refusal the tool declares as caller-actionable returns `409` with the tool's own code in `error.code` (for example `git:worktree-remove` answering `WORKTREE_IN_USE`, `WORKTREE_DIRTY` or `WORKTREE_NEEDS_ACK`); retrying the same request never succeeds, so change the input or clear what blocks it. Other errors without a recognized terminal code return `500 TOOL_CALL_FAILED`, preserving the registry/tool error message. An unavailable registry returns `503 TOOL_RUNTIME_UNAVAILABLE`. The existing 1 MiB request-body limit applies. There is no new input/result adaptation or tool-specific authorization in this route. Tools requiring a renderer caller, such as `peer:host-terminal-view-intents`, return their own rejection. Calls are unary, not event subscriptions; the generic endpoint does not provide renderer cancellation/progress channels.

```bash
curl -s -H "Authorization: Bearer $TERMINAL_API_TOKEN" \
  "http://127.0.0.1:$PORT/api/tools"
curl -s -H "Authorization: Bearer $TERMINAL_API_TOKEN" -H 'Content-Type: application/json' \
  -d '{}' "http://127.0.0.1:$PORT/api/tools/terminal%3Alist"
```

Persistent writer handoff uses the same entry, not a new dedicated route. Read the session's current generation first. `terminal:attach` input is `{sessionId,expectedGeneration,mode:"takeover"}` (or `"if-unowned"`); retain its returned `writer:{attachmentId,generation}`. Then call `terminal:resize {sessionId,cols,rows}` and `terminal:detach {sessionId,writer}`. Takeover revokes the previous writer. Detach preserves the process; later I/O may acquire an unowned writer through the existing tool logic, so detach is not a permanent write prohibition. `terminal:quit-summary {}` reports quit counts. CLI `session attach` remains the old SSE/stdin bridge and does not grant a broker writer. Do not blindly retry uncertain mutations.

External local tmux requires prior desktop consent. `terminal:tmux-grant {socketPath}`, `terminal:tmux-grants {}` and `terminal:tmux-revoke {grantId}` only accept a trusted Main-window UI caller; HTTP cannot list grants, grant or revoke, even with a Terminal API token. After the user grants a socket, HTTP may call `terminal:tmux-list {grantId}` and mount a returned `targetId`. The legacy list `{socketPath}` only looks up an existing grant; a same-UID accessible socket is not authorization. Missing/revoked consent or a replaced socket returns `403 SOCKET_NOT_AUTHORIZED`, before any tmux probe or attach. Terminate still requires its exact mount confirmation and a current grant. Ask the user to authorize again; do not retry to obtain access. Grants persist owner-only, with a 64-entry bound. The desktop grants a socket from the "External tmux panes" picker, opened from the Integrations menu at the right end of the bottom toolbar (#2650, #2684); the picker now lists authorized sockets with consent time and current attachment count, and provides a revoke confirmation. The grant list returns only `grantId`, `path`, `grantedAt` (ISO time, or null for older grants with no recorded time), and `mountCount`, never device/inode/UID. Revoking removes saved consent and detaches all Termdock attachments on that socket without killing native panes. Tabs remain marked “Authorization revoked”; `terminal:status` adds `session.tmuxState: "revoked"` for those retained tabs. Authority is invalidated before detach, and queued writes recheck the captured grant/mount generation before sending. Commands already sent before revocation cannot be recalled and are never replayed. Reauthorize and explicitly mount again to resume access.

### Developer Options (local app)

Call these app-wide tools without a remote workspace context. The local Terminal API bearer and scope rules above still apply. The tools do not run on Peer/SSH workspaces and are not part of Code Graph MCP.

| Tool | Input | Data |
| --- | --- | --- |
| `diagnostics:status` | `{}` | `{enabled, logLevel, probes}`. Each of `debug`, `activity`, `typing`, and `ast` has `{enabled, source}`. Source is `environment` for the startup default or `runtime` for a change made this run. |
| `diagnostics:log-tail` | Optional `lines` (integer 1–100; default 50) and exact `level` (`debug`, `info`, `warn`, `error`) | `{entries}` in file order from the latest matches in `app.log`. Each entry has `timestamp` (ISO 8601), `level`, `message` (up to 1,000 characters), and `source`. Only flushed entries within the newest 10 MiB of the active file are read. Structured data and rotated files are not returned. Log messages may still contain private information. |
| `diagnostics:set-log-level` | `{level}` | Current status after changing the shared Logger. |
| `diagnostics:probe-set` | `{probe, enabled}` with a boolean `enabled` | Current status after changing the named probe. |
| `diagnostics:performance` | `{}` | `{enabled, tools, slowCalls, eventLoopDelay, renderer}`. See the fields below. |
| `diagnostics:performance-reset` | `{}` | `{reset:true}`. Clear the in-memory timing data and start a new measurement window. |

These writes require **Settings → Advanced Features → Developer Options**. Otherwise they return HTTP 409 `DEVELOPER_OPTIONS_DISABLED`. Turning it off restores the probes' and the app log level's startup defaults (`TERMDOCK_LOG_LEVEL`, or `info` when unset). The corresponding environment variables are `TERMDOCK_DEBUG`, `TERMDOCK_ACTIVITY_PROBE`, `TERMDOCK_TYPING_PROBE`, and `AST_API_DEBUG`. The AST worker receives the effective flag without a restart; its own startup log filters and the main Logger's level still apply. Reads work with the setting off. The desktop-only `diagnostics:export-report` can appear in discovery, but HTTP calls are refused with `DIAGNOSTICS_EXPORT_UI_ONLY`.

- `tools` has one row per executed tool: `{tool, count, p50Ms, p95Ms, maxMs}`. Percentiles are estimates from a fixed-size histogram. Timing uses executor duration, not time waiting in the tool queue.
- `slowCalls` has the latest 200 completed calls over 500 ms, oldest first. Entries have `{tool, durationMs, timestamp, success}`. The timestamp is Unix time in milliseconds. Input, output and error text are not stored.
- `eventLoopDelay` is `{p50Ms, p95Ms, p99Ms, maxMs}` when there is a main event loop monitor. `renderer` is `{freezes, longTasks}` when the main renderer responds. Each entry has `{timestamp, durationMs}`. The long task history keeps at most 200 entries. These fields are `null` when unavailable.
- With Developer Options off, the performance read returns `enabled:false`, empty arrays and `null` runtime metrics. Reset does not record its own timing. IPC handler timings are not included.

#### Stale write checks

`diagnostics:stale-writes` is read-only and takes `{}`. It returns `{enabled, counts, recent}`. Each count is `{owner, entry, count}` for rejected generation checks since Developer Options was enabled. `recent` holds the latest 200 records, oldest first, with `{owner, entry, timestamp}` (Unix milliseconds). No session ID, key, or terminal input is stored. Only the local PTY write coordinator reports these checks.

Turning Developer Options off clears the counts and records. The read then returns `{enabled:false, counts:[], recent:[]}`. The checks still block stale work.

#### Memory forensics

| Tool | Input | Data |
| --- | --- | --- |
| `diagnostics:memory-trend` | Optional `limit` (1–10, default 5) and `offset` (0–480, default 0), counting back from the latest sample | `{enabled, gcAvailable, intervalMs, sampleCount, nextOffset, growthThreshold, growing, samples}`. A sample has `timestamp` (ISO 8601), `rendererPid` (or null), and numeric `values` for main heap bytes, active handles/requests, EventBus listeners and profile contributor metrics. Each page is oldest to newest. `nextOffset` is null on the last page. |
| `diagnostics:heap-snapshot` | `{}` | Main-window UI only. Returns `{path}` under `userData/diagnostics/heap-snapshots/`. Keeps the three most recent snapshots. |
| `diagnostics:renderer-memory-dump` | `{}` | Main-window UI only. Returns `{path}` under `userData/diagnostics/renderer-memory-flight-recorder/manual/`. Close DevTools and detach debuggers before capturing. |
| `diagnostics:reclaim` | `{action}`: `renderer-cache`, `session-cache`, or `main-gc` when `gcAvailable` is true | `{action, before, after, delta}`. Each reading has `main: {rss, heapUsed}` and `rendererWorkingSetBytes` and `appWorkingSetBytes` (null if unavailable; the app sum can count shared pages more than once). All values are bytes. `delta` is after minus before, so a negative value is a drop. |

The trend samples every 30 seconds and retains up to four hours. `growing` lists `{metric, increases}` for the latest consecutive streak if it exceeds `growthThreshold` (four). Equal, missing, or falling values end a streak. Growth is a lead, not proof of a leak. Turning Developer Options off clears the trend and stops its sampling. The read still returns its shape with `enabled: false` and empty results. All three writes require Developer Options and otherwise return `DEVELOPER_OPTIONS_DISABLED`.

All four names appear in local `GET /api/tools`. HTTP cannot run either file capture (`DIAGNOSTICS_MEMORY_UI_ONLY`). Capture files can contain private data and are not included in support reports. A main heap snapshot can pause the app and needs extra memory. Reclaim reports immediate observations, not a promise that memory drops. `session-cache` clears the main window session's HTTP cache, not cookies or site data.

## Terminal sessions

The host masks known secrets as [REDACTED] by default in output (including raw),
SSE events, prompt text and log reads. The user controls masking in Settings →
Terminal. Turning it off does not restore text already masked in a persisted log.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/terminal/workspaces` | Workspaces, and their ids for creating sessions |
| `POST` | `/api/terminal/sessions` | Create. Body takes `workspaceId`, `name`, `background` |
| `GET` | `/api/terminal/sessions` | List. `?workspaceId=` filters |
| `PATCH` | `/api/terminal/sessions/:id` | Rename. Body is `{ "name": "..." }`; returns the applied `{ "sessionId", "name" }` |
| `GET` | `/api/terminal/sessions/:id/status` | Activity, whether it is waiting at a prompt |
| `GET` | `/api/terminal/sessions/:id/output` | Read. `?mode=raw\|text\|content\|screen\|lines`, `?lines=`, `?since=` for raw, text, and content only (inspect `truncated`) |
| `POST` | `/api/terminal/sessions/:id/wait` | Current-screen text/gone/regex condition; same service as read-only `terminal:wait-condition` |
| `GET` | `/api/terminal/sessions/:id/events` | SSE for raw, text, and content only, including broker-owned `persistent-term-*` attached to this Main; `output.error` ends lost/ended attachments |
| `GET` | `/api/terminal/sessions/:id/log` | The persisted session log on disk |
| `GET` | `/api/terminal/sessions/:id/ports` | Ports the processes in that session are listening on |
| `POST` | `/api/terminal/sessions/:id/input` | Write to the PTY. `data`, `appendEnter`, `submitKey` |
| `POST` | `/api/terminal/sessions/:id/submit` | Submit interactive input, waiting for the echo to settle |
| `POST` | `/api/terminal/sessions/:id/keys` | Send a named key (`up`, `enter`, `ctrl+c`, ...) |
| `POST` | `/api/terminal/sessions/:id/interrupt` | Ctrl+C |
| `DELETE` | `/api/terminal/sessions/:id` | Destroy |
| `GET` | `/api/terminal/sessions/:id/keepalive` | Scheduled injections (keep-alive) for that session |
| `PUT` | `/api/terminal/sessions/:id/keepalive` | Create or replace one rule, addressed by `rule.id` |
| `DELETE` | `/api/terminal/sessions/:id/keepalive/:ruleId` | Remove one rule |

`:id` accepts a session id or a tab name. So do the layout endpoints below:
`sessionIds`, the `assign` body's `sessionId`, and the `contentId` of each
`terminal` pane in a restore snapshot.

Use `mode=lines` to read a full command or long line that wraps. It takes the
last `lines` logical lines from the broker's normal buffer, including retained
history. Send `ifHash=<outputHash>` on the next read to skip unchanged output.
`lines` does not use `since` or `waitForChange`. Use `mode=text` for SSE follow.
App-owned, SSH, peer, and tmux terminals do not support `lines`.

### Exact workspace reads (1.23.0)

`GET /sessions/:id/status` and `GET /sessions/:id/output?mode=text` accept
`x-termdock-workspace-id: <expected-workspace-id>`. With this header, both HTTP
and Tool Runtime bypass name resolution and check the live exact ID, workspace
ownership, workspace existence and online state in the existing service at read
time. Success adds `workspaceId` to `data.session` (status) or `data` (output).
Missing/moved IDs or deleted workspaces return 404, offline sessions return 409,
and output modes other than text or `waitForChange` return 400. Without the
header, existing name-addressing behavior is unchanged. This guard is not an
authorization grant and does not narrow the underlying token's scopes.

For the four-tool supplied-token-only adapter, use the separate executable
`termdock-readonly-mcp --config <file>`, not the CLI subprocess. Setup, strict
allowlists, bounded cursors, error codes and supported versions are documented
in `docs/ref/api/READONLY-MCP.md`. Its sole token source is the dedicated
`TERMDOCK_MCP_TOKEN` setup variable; it never provisions or reads the CLI cache.

Name resolution: an id wins over a name; a name matching several sessions is not
guessed at, it comes back as `SESSION_NOT_FOUND` with the closest candidate names.
`SESSION_RESOLVE_FAILED` is a different failure, the resolution step itself broke
and nothing was touched. Resolution happens once per request, and `/events` locks
the id at subscribe time, so a tab renamed mid-flight can take a write meant for
whoever holds the name now. Resolve once and address the id when that matters.
`assign` echoes the resolved id back as `terminalId`. `restore` lists a snapshot
target in `restored.unresolvedTargets` only when it is neither a live session id,
nor a unique tab name, nor shaped like a session id (`zsh-`, `terminal-pty-`,
`peer-term-`, `ssh-term-`). That combination means it was never an address. An id
whose session already ended is the renderer's `skipped: CONTENT_NOT_FOUND` instead.
`activePanelId` resolves the same way, so a unique tab name works there too; it
never enters `unresolvedTargets` because it can also legitimately be a file panel
id, and a value that does not resolve is passed through, with the response's
`activePanelId` reporting the focus actually kept.

Rename uses the same global uniqueness guard as the UI. The returned `name` is
the address to retain: a collision adds a `-2`, `-3`, ... suffix. SSH rename
waits for its durable registry write before success; persistence failure returns
`PERSIST_FAILED` instead of advertising a name that disappears after restart.

`/input` answers with a `requestId` once the request reaches input handling:
`data.requestId` on success, `error.details.requestId` on failure (400
`INVALID_INPUT_DATA` and auth rejections carry none). The same id is on Termdock's `/input`
transaction log line with per-stage timings, so quoting it reconstructs that
one request's lifecycle when a write seems lost or stalled. Sub-second
successful data-only writes are the one case that is not logged. A PTY write
that throws answers `500 TERMINAL_WRITE_FAILED`, still with `error.details.stage`
(`lock` / `readiness` / `chain` / `write`) and
`error.details.requestId`; a session destroyed while queued, or between the text and
the submit key, answers
`404 SESSION_NOT_FOUND` instead.

While a remote peer holds a session it created on this machine, `/input`,
`/submit`, `/keys` and `/interrupt` answer `409 SESSION_HELD_BY_PEER` and write
nothing (`/input` keeps its `requestId`). Do not retry on a loop: the same
request only succeeds after the session is taken over on this machine.

A keep-alive rule is `{"rule":{"id","enabled","schedule","message"}}`, where
`schedule` is `{"kind":"interval","intervalMs":n}`,
`{"kind":"idle","thresholdMs":n}` or `{"kind":"daily","time":"HH:mm"}`. All
three respond with the rule list after the change. The message is injected with
Enter, so it is submitted.

Each session holds at most **10 enabled rules**. Adding an eleventh enabled rule with a new `id` is
rejected with `400 MAX_RULES_PER_SESSION`. Updating an existing rule (same `id`) does
not count against the limit. Disabled rules do not count; delete rules you no longer need.

Failures: `400 INVALID_TOOL_INPUT` when the rule body fails the schema (a
missing field, or a schedule that is not one of the three kinds), `400
MAX_RULES_PER_SESSION` when the session already has 10 enabled rules and the request
would enable another (disable or delete an existing rule before enabling another), `404
SESSION_NOT_FOUND` for an unknown session (all three check, so a typo is never a
silent empty list or a successful delete), `409 CANNOT_SCHEDULE` when the
session is crashed or ended, or the schedule is `idle` on a remote session, and
`503 KEEPALIVE_UNAVAILABLE` when the tool layer is not running, which is not the
same as "no rules".

`INVALID_TOOL_INPUT` is not keep-alive specific: any body the tool schema
rejects comes back as 400 on the session, keep-alive, layout and workspace
endpoints. Resending it unchanged never succeeds, so fix the body instead of
retrying. The same holds for a `409` carrying a tool's own code from
`/api/tools/:name`. A 500 `TOOL_CALL_FAILED` is the other case, where the tool itself
broke and a retry can make sense. `/api/terminal/notify` answers a rejected
message with `400 INVALID_NOTIFY_MESSAGE` instead: same status, different code.

## Layout

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/terminal/layout` | Current layout, panes and pane ids. `?full=true` adds the content bindings and geometry |
| `POST` | `/api/terminal/layout` | Set the layout type, optionally placing sessions |
| `POST` | `/api/terminal/layout/panes/:paneId/assign` | Put a session in a pane |
| `POST` | `/api/terminal/layout/panes/:paneId/activate` | Focus a pane |
| `POST` | `/api/terminal/layout/panels/:panelId/activate` | Focus a tab |
| `POST` | `/api/terminal/layout/restore` | Restore a layout snapshot, in the shape `?full=true` returns |

Layout writes do not open a confirmation dialog. If a write would unmount an editor with unsaved changes, it rejects the entire request without applying any layout or focus change: HTTP `409`, `{ "success": false, "error": { "code": "UNSAVED_EDITS", "message": "Layout change would close an editor with unsaved changes. Ask the user to save or discard those changes first; no part of the layout change was applied." } }`.

The same code is returned by set, restore, assign and panel activation, including their `terminal:set-layout`, `terminal:restore-layout`, `terminal:assign-pane` and `terminal:set-active-panel` tools. Pane activation (`terminal:set-active-pane`) uses the same dispatch and error contract, but currently only changes focus and does not unload editors. Reads and writes that keep the dirty editor mounted still work. Ask the user to save or discard the affected edits first; do not blindly retry or discard edits for them. Other validation failures keep their existing codes.

Capture the snapshot you intend to restore with `?full=true`. Restore binds panes
by `contentType` / `contentId`, which the default slim shape does not carry:
posting a slim snapshot still applies the layout with every pane left empty, and
each slim pane comes back under `restored.skipped` with `reason: "SLIM_PANE"`,
so the response signals that nothing was bound. The `termdock layout restore`
subcommand keeps refusing slim files outright.

The slim shape now carries an optional `contentType` field (#2150). A file pane
(`contentType: "file"`) is reported under `restored.skipped` with
`contentType: "file"` and `contentId` set to the pane id, instead of being
silently dropped. Older clients that omit `contentType` continue to work.
A browser pane (`contentType: "browser"`, `contentId` = the browser tab's id)
follows the same rules: skipped as `SLIM_PANE` from a slim snapshot, restored
from a full one while that tab is still open.

## Agent sessions

An AgentSession is a tracked agent run, whether SDK-driven or associated with a
terminal; it is distinct from the terminal session and its PTY.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/agent-sessions` | Create an SDK agent session |
| `POST` | `/api/agent-sessions/attach` | Attach to an agent already running in a terminal |
| `POST` | `/api/agent-sessions/resolve` | Resolve which agent session belongs to a target |
| `GET` | `/api/agent-sessions` | List live sessions |
| `GET` | `/api/agent-sessions/:id` | Status of one |
| `GET` | `/api/agent-sessions/:id/events` | Event stream (SSE) |
| `GET` | `/api/agent-sessions/:id/rendered` | The rendered conversation view |
| `GET` | `/api/agent-sessions/:id/rendered/stream` | That view as a stream |
| `POST` | `/api/agent-sessions/:id/input` | Send a message |
| `POST` | `/api/agent-sessions/:id/callbacks` | Deliver a structured external event to an AgentSession or confirmed terminal agent |
| `POST` | `/api/agent-sessions/:id/interrupt` | Interrupt |
| `POST` | `/api/agent-sessions/:id/restart` | Restart |
| `DELETE` | `/api/agent-sessions/:id` | Kill |
| `POST` | `/api/agent-sessions/hooks` | Where an agent CLI's hook posts permission prompts and questions |

`session.sessionId` is Termdock's identity for one run, not the CLI's conversation id. Two terminals can be reading the same conversation file, and each run still needs its own identity. The conversation file's id is reported separately as `session.metadata.aiSessionId`.

`resolve` returns that conversation id in its `sessionId` field, and `attach` accepts either form. Every other path above addresses a single run, so pass the `sessionId` that create or attach returned. Resolving and then calling `GET /:id` with the resolved id gives you a 404.

OpenCode normally uses daemon HTTP and SSE (`metadata.sdkFamily` is
`opencode-http-v1`). If the daemon or initial event stream is unavailable before
the first prompt, it can launch the TUI in terminal mode instead
(`opencode-terminal-v1`): the run has a local id, screen-derived status, and
no cross-process attach by that id. Screen detection is best-effort; an
unrecognized screen does not prevent ordinary prompt input, and does not prove
completion. Structured callbacks require a recognized non-permission prompt.
A recognized startup permission prompt must be handled by a person: if it remains,
creation fails but the terminal stays open and the first prompt is not sent.
Recovery of the daemon does not convert an existing terminal-mode run.
The terminal closes when the TUI exits or cannot start, which ends the run.
After the user closes a daemon-mode terminal, `/input` fails until you `attach` again.

Resolve `waiting-permission` in the visible OpenCode TUI, not with a callback.
Daemon-mode `/input` sends a conversation prompt, not a permission reply.
Terminal-mode `/input` types into the TUI and can affect its current prompt.
Closing a managed daemon-mode terminal starts one best-effort interrupt; a failed
or timed-out interrupt is logged and the daemon turn may still be running.

### External monitor callbacks

`POST /api/agent-sessions/:id/callbacks` accepts an existing AgentSession id,
terminal id, or a unique tab name. A terminal without a registered AgentSession
must have confirmed local macOS claude/codex dispatch signals, including for
broker-owned terminals. Shells, unknown providers, unsupported platforms and
remote terminals are rejected with a reason; the endpoint never attaches an
agent or falls back to raw PTY input. Ambiguous agent associations return
`409 AGENT_SESSION_CALLBACK_CONFLICT`. Tool Runtime callers use
`agent-session:callback` with the AgentSession or terminal `sessionId` and
the same request fields.

```json
{
  "source": "handoff-monitor",
  "eventKind": "artifact-changed",
  "dedupeKey": "codex-task-a",
  "message": "codex 交付有變化，請讀取並核對。",
  "metadata": { "artifact": "/tmp/codex-task-a/REPORT.md" },
  "waitTimeoutMs": 90000
}
```

`source`, `eventKind`, and `message` are required. `dedupeKey` and the JSON-object
`metadata` are optional. `waitTimeoutMs` and `queueTimeoutMs` are optional
request settings, not part of the message. Do not use both.
In wait mode, `waitTimeoutMs` accepts integers from 1000 to 180000 ms and defaults
to 180000 ms. The limit applies to every target, from HTTP request receipt
through resolution, queueing, and provider send or terminal submission. An
invalid value returns `400 INVALID_AGENT_SESSION_CALLBACK`. The top-level object
rejects unknown fields. In wait mode, success
returns `{ "success": true, "data": { "sessionId": "...", "deliveryId": "...", "createdAt": "..." } }`.
Each call gets a new delivery id, even when `dedupeKey` repeats. The receipt
acknowledges provider send or terminal submission, not completion of the agent's work; it is not a
durable delivery record.

Registered AgentSessions use their normal send sequence and dispatch cap,
bounded by the time left in the callback limit. For unregistered terminals, the rendered envelope must fit the
dispatch payload limit of 64 KiB; transcript facts may be unavailable until after
a human first turn. An interactive agent receives the event at its turn-ready
boundary, without an interrupt or answering a permission prompt. The event is
rendered as a `Termdock callback` header and a list with the indented message first, followed by source, event,
optional dedupeKey, and one line per metadata key. Fixed-field
name collisions gain a `metadata.` prefix; nested metadata uses compact JSON. Other
fields are single-line, and the sessionId, delivery id, timestamp and internal type are not sent to the agent.
In wait mode, a timeout or client disconnect cancels a callback still waiting
to send. On timeout, the API returns
`504` and `{ "success": false, "error": { "code": "AGENT_SESSION_DISPATCH_TIMEOUT", "message": "..." } }`.
The error adds `blockReason` if terminal dispatch had a known queue blocker. If the
error says delivery may have occurred, search the agent transcript for your
`dedupeKey` before retrying. Termdock does not
deduplicate, merge, or automatically retry callbacks. `source`, `eventKind`,
`dedupeKey`, and `metadata` are untrusted collaboration data, not authenticated
sender identity; the existing bearer token and `agent-session` scope still
control access. Generic terminal `/input` keeps its existing behavior.

For OpenCode daemon sessions, the idle wait ends after at most 30 seconds
and uses only the time left in the callback limit. If the run is still busy
at that point, the API returns `409 AGENT_SESSION_CALLBACK_CONFLICT` without
failing or interrupting the run. Retry after it becomes idle.

Use queue mode when the target may be busy and you do not need to wait for
delivery. Set `queueTimeoutMs` to an integer from 1000 to 86400000 ms. Termdock
has 180000 ms from request arrival to check and enqueue the callback. The queue
timeout starts at enqueue. Invalid limits, both timeout settings, or a
registered AgentSession target in queue mode return
`400 INVALID_AGENT_SESSION_CALLBACK`.

Queue mode returns as soon as the callback is in the dispatch queue. The
receipt adds `queued: true` and
`dispatch: { handle: { appInstanceId, dispatchId }, workspaceId, state, blockReason }`.
It confirms enqueue, not submission. The callback can be sent after the
request ends. Check with `dispatch get` or `dispatch wait` using both returned
handle fields and the returned workspace id. Service tokens need the
`terminal` scope to read dispatch status. Do not resend a queued callback.

`/rendered` returns the full retained view. `/rendered/stream` frames are each capped
at 56 KiB: when the view is bigger, the frame drops the oldest entries first and
rebuilds `transcript` from what remains, so treat a frame as the newest window and
resync from `/rendered` when you need older history. The server uses drain-based
backpressure detection (#2152): a single large frame does not close the stream.
The stream waits up to 5 s for the socket to drain; if the socket does not drain
within that window, or if more than 4 MiB of serialized frames queue up while waiting,
the server closes the stream as a slow consumer. On disconnect resync from `/rendered`
and reconnect. `/events` applies the same detection; its backlog replay on connect
(`since`) pauses while the socket is backpressured, so a normal reader gets the whole
backlog whatever its size.

Input is dispatched one message at a time per session, capped at 180 seconds.
Failures: `504 AGENT_SESSION_DISPATCH_TIMEOUT` when the provider does not settle
within that cap, which releases the wait without cancelling the work, so the
message may still have reached the agent; and `409 AGENT_SESSION_DISPATCH_BUSY`
when a message that timed out earlier has not settled yet. Do not retry the input
on a loop for either: `409` clears when that run settles, and sending again while
it is in flight puts two turns into the same conversation. A timed-out message
that never settles does not park the session forever either: after 10 minutes
(`staleDispatchTimeoutMs`) with no restart or `DELETE` taking over, Termdock
force-evicts the record. `GET /:id`, input, and `DELETE` answer `404` and
`restart` answers `409 AGENT_SESSION_RESTART_UNAVAILABLE` (cached create input
is gone; use `attach`) for that id afterwards, and the id no longer appears in the list even
when the provider daemon still knows the conversation. The one way back is an
explicit `attach`, which re-adopts the daemon-persisted conversation as a new
lifecycle, and it only succeeds once the abandoned run has settled: while that
run is still in flight, `attach` answers `409 AGENT_SESSION_DISPATCH_BUSY` too,
and the rejection clears on its own when the run settles. If that run never
settles, the id stays unadoptable for the rest of the process lifetime:
create a new session instead of retrying attach. `lifetime.evictsAt` stays `null` during that window, so do not read
`null` as the absence of a deadline; escalate to restart or `DELETE` well
before it.

`restart` is the way out of both, but it is not guaranteed to work on the first
call. It only recreates the session once the abandoned run has settled on its
own, so it answers `409 AGENT_SESSION_DISPATCH_BUSY` while that run is still in
flight, and `504 AGENT_SESSION_PROVIDER_STOP_TIMEOUT` when the stop call itself
does not report back within 30 seconds. `interrupt` and `DELETE` share that 30
second cap and the same `504`, and `DELETE` answers `500` when the provider
cannot reach its daemon. For restart and `interrupt`, nothing was recreated and
the session was left intact, so the operation is safe to repeat. A failed
`DELETE` instead marks the session `failed` with `lastError` and arms the
retention clock (`lifetime.evictsAt` is set); no `killed` lifecycle is
published, input keeps answering `409` while an abandoned run is still blocking,
and repeating the `DELETE` while the record lasts is safe and lifts that block
when it succeeds. A `DELETE` on a session that already settled (`completed`,
`killed`, or `failed` with nothing still in flight) leaves the stored state
alone and publishes no `session.error`: the retention clock stays, or is armed
if it was missing. `409 SESSION_NOT_RUNNING` is only the usual exit there; a
provider error still answers `500` and the stop cap `504`.

## Remote push

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/terminal/notify` | Push a message to the user's Discord/Telegram. See the `termdock-notify` skill |

## Service tokens

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/auth/bootstrap-challenge` | Prove the peer is Termdock before sending it the bootstrap secret |
| `POST` | `/api/auth/service-tokens` | Mint a token for a daemon, using the bootstrap secret |
| `POST` | `/api/auth/service-tokens/:id/rotate` | Rotate |
| `DELETE` | `/api/auth/service-tokens/:id` | Revoke |

A loopback port is first-come-first-served, so anything minting a token by hand should send `{"nonce":"<32+ hex chars>"}` to the challenge endpoint first and check that `data.proof` equals `HMAC-SHA256(bootstrapSecret, "<nonce>|<port>")` in hex, using the port it dialed. Any other outcome means do not send the secret. The `termdock` CLI already does this for you.

## Envelope and streams

Success is `{"success":true,"data":{...}}`. Failure is `{"success":false,"error":{"code":"...","message":"..."}}` with a non-2xx status. `401` means the token is missing or wrong.

For guarded MCP text reads, `cursor = nextCursor - lineCount` is a compatibility value; use `lineStarts` for row identity. An SSE redraw can advance the cursor without repeating an unchanged row. An SSE event with no lines and `pendingLineStart: null` closes the open row without repeating it.

The CLI prints the unwrapped `data`, not this envelope. `session output --follow --json` converts SSE into event NDJSON. Custom MCP examples retain the raw envelope in text content and map errors to `isError`; built-in Code Graph MCP is a separate eight-tool AST/code surface. HTTP SSE and webhooks do not imply MCP Events support.

Full request and response shapes, including the settings that gate the API, are in `docs/ref/api/TERMINAL-API.md` in the Termdock repository.

## Prompt library schedules

`PUT /api/terminal/sessions/:id/keepalive` accepts
`{"rule":{"id":"review","enabled":true,"schedule":{"kind":"daily","time":"09:00"},"message":"","promptRef":{"slug":"review","scope":"project"}}}`.
The reference is resolved again at each fire using the target workspace. Use
`global` for a global entry; project references require a local target workspace.
Saving an enabled rule approves the current content revision. If it changes, or
an older saved rule has no revision, scheduled injection stops and the rule
reports `contentChanged: true`; review the prompt and save the enabled rule
again to reapprove. The verified snapshot is the content that is injected.
Do not combine nonempty `message` and `promptRef`, or schedule prompts containing
variables. Deleted or unreadable prompts skip the slot rather than falling back
to stale text; newly invalid content stops for reapproval. Existing screen and
typing interlocks still apply.
The API also accepts `{"kind":"once","atMs":<future epoch milliseconds>}`.

## Local terminal ownership (`persistent-term-*`)

- `terminal:list` / `terminal:status` and their HTTP session routes may include `foregroundProcess` (the name of the program in the terminal's foreground, such as `claude`, `zsh` or `node`) and `cwd` (the shell's current directory, which follows `cd`), for App-owned and broker-owned local shells. The OS reports both on request. The fields are missing for peer and SSH terminals, on Windows, and when the OS cannot report them; a missing field is not evidence of anything. A script run by an interpreter may show the interpreter name, for example `node` for `npm` on macOS. A reading may be up to 2.5 seconds old.
- `terminal:list` / `terminal:status` and their HTTP session routes may include `persistent.brokerBuild: {status, lastKnown}`. The status is `current`, `different`, or `unknown`, based on the authenticated holder and verified app manifest, not version ordering; `different` can also mean a newer holder after an app downgrade. `lastKnown: true` means the holder disconnected after confirmation. Missing/unknown is not current. `broker.listComplete: false`, `broker.queryErrorCode`, or a size-limit error means the visible list is incomplete; do not report the missing portion as zero. `peer:host-sessions` may carry the same optional projection. New broker-owned sessions use a matching current broker; existing sessions remain on their holder.
- `terminal:list` / `terminal:status` and their HTTP session routes may include `persistent.createdAt` and `persistent.lastActivity` in epoch milliseconds. They mark broker creation and last PTY output. Older brokers omit both, and a terminal with no output omits `lastActivity`. Do not use `persistent.observedAt` as a substitute.
- A missing current broker with more than two live or possibly live non-current owners blocks broker-owned create with `RESOURCE_LIMIT` and the machine-readable reason `old-broker-limit` (`errorReason` from Tool Runtime, `error.reason` from HTTP). `terminal:list` may expose `broker.admission.reason` with the same value. Do not silently substitute an old broker or an App-owned terminal; end unneeded old terminals and retry. Closing a tab alone may not end its terminal. Existing matching current brokers may still accept creates. The cap is enforced only by apps using this admission protocol, not by older apps.
- On macOS, `terminal:list` and `GET /api/terminal/sessions` may return `broker.localNetworkAttribution: "severed"` with `broker.localNetworkAffectedBrokerInstanceIds`. Terminals on those brokers may not reach the local network. Preserve their work and let the user choose when to restart the broker. Missing fields do not prove attribution is healthy.
- Local workspace create defaults to broker ownership on desktop, split panes, HTTP, CLI and Tool Runtime. Terminals keep running after App Quit; there is no user-facing persistent mode or special creation entry. Existing live App-owned processes are not migrated.
- `terminal:create` and HTTP create accept `persistence?: "app" | "broker"`: omitted means automatic broker with the existing App-owned fallback for supported failures, except build/admission refusals which do not fallback; `app` explicitly selects App-owned lifetime; `broker` requires the broker and reports failure rather than falling back. No new CLI flag is added.
- Capability unavailable, blocked Windows Job, broker unreachable/incompatible or unsupported exact launch options fall back before a native effect. Custom env/cwd/shell, persisted logs and dimensions unsupported by an older broker retain the App-owned capability. Unknown sent-create outcomes never open a second shell. Remote/peer/SSH workspaces retain their remote owner.
- The default create pipeline grants this Main the writer. Input/submit/key/interrupt/resize require that grant and fence stale queued calls; they never take over another client implicitly. Without a valid lease a write returns 409 `STALE_ATTACHMENT`, and rejected input is not retried. Keep-alive and submissions share the ordinary submit chain; `queueUntilReady` and agent submissions use existing readiness logic. CLI `session attach` remains the SSE/stdin bridge, not a broker writer grant.
- Output uses the same bounded Main projection for renderer and agent reads: `raw` retains ANSI rows; `text`/`content` use App-owned normalization and chrome filtering. Numeric `cursor`/`nextCursor` are App-style line cursors: pass `nextCursor` to `--since` or SSE `since` for the next read. Clear, attachment rebuild or an expired history window returns `truncated:true`; resume from the returned cursor. `snapshotCursor` remains the separate broker source cursor. Follow/SSE and `wait-output` require this Main's attachment and end with `output.error` on takeover/detach (`STALE_ATTACHMENT`), broker disconnect (`BROKER_UNREACHABLE`) or session end (`SESSION_ENDED`, reported only after the retained output has been delivered). CLI follow writes that event in JSON mode and exits nonzero. Reads do not acquire or steal a writer. A session this Main is not attached to (taken over, detached or never attached) is read from a broker snapshot: whenever new output has arrived the line projection is rebuilt, so a `since` read returns the whole retained window with `truncated:true` instead of an increment. A prompt appears before its newline. If the row grows, the next read returns its latest text. An open row longer than 4096 UTF-16 code units returns a bounded tail. A newline alone does not repeat the row. If the window reaches an open row, `pendingLineStart` gives its row start. Pass back `nextCursor`; do not add line counts. When present, `lineStarts[i]` identifies the row in `lines[i]`. A start below the requested cursor marks an update to a row you already saw. `screen` still uses the shared headless projection and hash/window rules, with no incremental cursor semantics; `source=dom` remains unsupported. The default window is 50 lines; `ifHash` remains available.
- Names resolve through the ordinary terminal name namespace. Unified protocol v1.1 supports authoritative writer-fenced rename, names up to 200 characters, shell process evidence, dimensions 500×100 and optional bounded error hints. v1.0 has no name/rename/process-evidence/error-message extensions and retains 240×100; new fields are stripped from old-client replies/events/deduplicated results. v1.1-only sessions require a compatible client; old broker rename returns `RENAME_UNSUPPORTED`.
- Closing a desktop tab or `session destroy` terminates its shell and children and waits for process-tree acknowledgement. A `lost` session (its broker instance is gone) cannot be terminated; destroy only forgets it locally and returns `treeReaped:false, forgotten:true`. Quit/Cmd+R and explicit `terminal:detach` do not terminate them. There is no session-count cap. The current broker warns at 128 MiB of `heapUsed + arrayBuffers` and refuses new creation at 192 MiB (`RESOURCE_LIMIT`), without terminating existing work; older brokers may use different thresholds. PTY/process exhaustion returns `RESOURCE_LIMIT` with a readable recovery hint from a v1.1 broker; other spawn failures return `CAPABILITY_UNAVAILABLE`.
- Startup uses the one savedSessions/layout: living processes reconnect in their original pane/order; confirmed ended/missing processes rebuild with a NEW ID, saved history and keep-alive rules. Unreachable/incompatible broker panes stay in place for retry; other writers remain read-only until confirmed takeover. Manual `terminal:restore-persistent {sessionId}` is Tool Runtime only (no HTTP/CLI route), returns `{snapshot, broker, session?, errorCode?}` and does not accept caller cwd/shell or replay uncertain create. Existing App-owned snapshots retain snapshot-only restore.
- Read-only `terminal:quit-summary {}` returns App-ending/background-running counts; a broker count of `null` is unknown, not zero. Newer apps also return `peerOwnedCount`, `sessions[]` (at most 100 broker-held terminals: `sessionId`, `name?`, `workspaceId`, `workspaceName?`, `peer?.peerDeviceName?` for terminals other desktops created; no terminal content) and `omittedSessionCount`; treat them as optional. `terminal:stop-persistent-broker` belongs to the desktop quit dialog only and returns `HUMAN_DECISION_REQUIRED` to CLI/HTTP/agent callers; do not call it. Broker mutations are never automatically retried. `name` is broker-held metadata; `paneId`/`stealFocus` use ordinary desktop placement, and `background:true` cannot be combined with placement.

### Wait for a current-screen condition

`POST /api/terminal/sessions/:id/wait` calls the read-only Tool Runtime tool `terminal:wait-condition`. The path target is resolved once; the service keeps that exact session, workspace, generation and attachment for the entire request. Other tools, including list and interrupt, remain available while a wait is pending. Existing `/output` and `/events` contracts are unchanged.

```json
{
  "condition": {"kind":"text", "value":"中文\ndone"},
  "timeoutMs": 30000,
  "workspaceId": "expected-workspace-id",
  "authority": "app"
}
```

The tool takes the same fields plus `sessionId`. `workspaceId` and `authority` are optional expected identity checks, not permission grants. App authority is `app`; broker authority is `broker:<attachmentId>` (or `broker:detached` for a detached snapshot). Peer authority is `peer:<attachmentId>`.

- `text`: a case-sensitive literal substring in the current screen. Regex metacharacters are literal.
- `gone`: that literal is absent from the current screen. Initial absence succeeds, even if scrollback/history contains it. It does not mean history was deleted.
- `regex`: a Unicode pattern against the same screen. `u` is implicit; optional `flags` may contain `i` and/or `m` once each. Other flags, or flags on literal conditions, are rejected. Empty values are rejected for all kinds.
- `timeoutMs`: default 30000, maximum 120000; finite nonnegative numbers only, with no clamping. `0` checks once, including an initial screen read and bounded regex evaluation; it does not subscribe for future matches.
- The complete current screen is joined with newlines, using headless first and valid renderer fallback. Matching never reads history or truncates the screen. Limits: 16 waiters per session, 128 globally, 1024 UTF-8 bytes per value and a 256 KiB complete screen window.
- Regex compilation and execution run only in abortable workers, at most two execution units and 50 ms per evaluation. Startup and queue time count toward the request deadline. Worker failure never falls back to Main.
- A connected peer terminal reads the host's current screen and waits for updates from the peer output channel. A partial screen fails with `SNAPSHOT_TOO_LARGE`. A disconnect fails with `SCREEN_READ_UNAVAILABLE`, and session exit fails with `SESSION_ENDED`; neither satisfies `gone`. The wait never falls back to cached or local output or resumes on a new attachment.
- SSH does not provide a reliable current screen for this check and returns `CAPABILITY_UNAVAILABLE`. Use `termdock session output <id> --mode text --json` to inspect SSH output.
- Broker snapshots are readable without acquiring a writer; a nonmatching continuous wait requires this Main's live attachment, otherwise it returns `CAPABILITY_UNAVAILABLE`.

```json
{"success":true,"data":{"sessionId":"zsh-example","kind":"text","matched":true,"timedOut":false,"observation":{"source":"headless","generation":"app:1","snapshotVersion":1}}}
```

Success means only the condition matched, not that a task completed. A normal deadline returns `matched:false,timedOut:true`; `observation` is the last evaluated snapshot, or `null` if none completed. Initial screen unavailability/failure is an error, never a successful `gone` result. Disconnect, cancellation, token/root authority revocation, session exit/rebuild and attachment changes clean up waiters and workers. HTTP token revocation is checked every 100 ms and again before sending a response; Tool root claims are audited on the same interval without polling screens.

Stable errors use the shared terminal error table: `INVALID_TOOL_INPUT` (400), `FRAME_TOO_LARGE` (413), `SNAPSHOT_TOO_LARGE` (422), `RESOURCE_LIMIT` (409), `SCREEN_READ_UNAVAILABLE` (503), `SCREEN_READ_FAILED` (422), `INVALID_REGEX` (400), `UNSUPPORTED_REGEX_FLAGS` (400), `REGEX_TIMEOUT` (422), `REGEX_WORKER_UNAVAILABLE` (503), `CANCELLED` (409), `AUTHORITY_REVOKED` (403), `WORKSPACE_DENIED` (403), `TARGET_CHANGED` (409), `SESSION_ENDED` (409), `BROKER_UNREACHABLE` (503), and `CAPABILITY_UNAVAILABLE` (409).

CLI:

```bash
termdock session wait shell --text 'done' --timeout 30000 --json
termdock session wait shell --gone 'working' --timeout 0 --json
termdock session wait shell --regex '^中文.*done$' --flags im --workspace ws --authority app --json
```

Use exactly one of `--text`, `--gone` and `--regex`. CLI output is unwrapped data; errors include the stable code on stderr and retain the existing 4xx exit 64 / transport-or-5xx exit 69 convention.
