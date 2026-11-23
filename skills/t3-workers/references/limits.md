# Quota reader

<!-- T3-workaround: v0.1.11 · retire on #26439 -->

Use `scripts/t3-limits.mjs` relative to this skill's directory when the chief
needs structured native-provider allowance. It requires **Node.js 22.15+**,
T3's **orchestration protocol 2, RPC-only ticket route and compatible snapshot
fields**, and a caller-supplied
environment bearer session with `orchestration:read`. There are no npm
dependencies or global installation. Replace the example script path below
with this installed skill's directory. This is a narrow client of T3's first-party
RPC, not a documented stable third-party quota API or an MCP wrapper.

## Compatibility, not a release allowlist

The reader checks the descriptor's identity and protocol **before** sending
the bearer. It then uses only `POST /api/auth/websocket-ticket/rpc`. There is
no fallback to the bare ticket route, which also permits media. Older servers
without the RPC-only route, including 0.1.0–0.1.2, are no longer supported by
this reader; use T3's own UI instead. This requirement replaces the former
exact-release allowlist that incorrectly blocked 0.1.7 without testing its
contract.

The authenticated configuration must match the descriptor's environment and
version. Binding, selected instance and consumed snapshot fields are validated
before any refresh. A version is identity/diagnostic data, not a compatibility
decision: additive fields are ignored, while an unsupported protocol or
incompatible consumed shape fails. Protocol 2 alone is not a promise that a
future server will work; its ticket, RPC and response contracts must still match.

The contracts below were source-reviewed through **v0.1.11** (initial contract links anchored at `v0.1.7`). That review and the
synthetic tests are not an authenticated live read. Historical live-read
evidence and its limits belong in
[architecture and qualification](../../../docs/architecture.md#qualification).

- [Environment descriptor](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/environment.ts)
- [Ticket routes](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/environmentHttp.ts)
  and [ticket uses](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/auth.ts)
- [Config/refresh RPC](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/rpc.ts)
  and [provider snapshots](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/server.ts)
- [Quota fields](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/providerUsageLimits.ts)

T3 v0.1.11 still has no outside-agent MCP quota read. Prefer a suitable native
MCP tool when a released server exposes one, then retire this helper rather
than maintaining a parallel read path. The
[v0.1.11 capability contract](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/orchestratorMcp.ts)
has no usage field; an [upstream proposal](https://github.com/pingdotgg/t3code/pull/26439)
is not evidence that a release includes it.

## Read the intended environment

```sh
# With T3_WORKERS_TOKEN already supplied privately by its owner:
node "/absolute/path/to/installed/skills/t3-workers/scripts/t3-limits.mjs" \
  --url http://127.0.0.1:3773 --json

# Or one explicit private token file (raw token or native issuance JSON):
node "/absolute/path/to/installed/skills/t3-workers/scripts/t3-limits.mjs" \
  --url http://127.0.0.1:3773 --token-file /absolute/private/session.json --json
```

Use the **environment origin**, not its `/mcp` URL. HTTPS and loopback HTTP are
accepted; URL credentials, paths, queries and fragments are rejected. URL
selection is `--url`, then `T3_WORKERS_URL`, then local
`http://127.0.0.1:3773`. For a remote environment, select it explicitly.
Pin a known identity with `--environment-id ID` or
`T3_WORKERS_ENVIRONMENT_ID`; descriptor identity/protocol is checked **before**
sending the bearer token. HTTPS still relies on normal server trust; an
environment ID is not cryptographic identity proof.

Choose exactly one credential source: `T3_WORKERS_TOKEN`, `--token-file PATH`,
or `--token-stdin`. Stdin/file can contain the raw token or native issuance
JSON's top-level `token`. Ambiguous sources fail rather than silently winning.
There is no secret command-line flag, credential extraction or automatic login.
Output includes account identity and quota metadata: keep it private rather
than copying it into public issues or tracked examples.

`--instance ID` filters by native **instanceId**, not account label or driver.
Omit it to discover all configured native instances. Without `--json`, the
same result is rendered as readable account/window lines.

## A different grant from MCP OAuth

Do not repurpose the chief's MCP OAuth credential: its `mcp-client` audience
is deliberately rejected by the native client API. `orchestration:read` grants
environment-wide reads, not quota-only or project-scoped access. If no normal
session has been supplied, use T3's authenticated UI or obtain authorization
for one; installing the plugin is not that authorization.

For an authorized batch of reads, issue **one temporary native session**, not
a permanent token or a new session per invocation. Use the installed T3 CLI
matching the service and pass its **exact data root** on issue, list and revoke,
even if it looks like the default. Do not rely on inherited `T3CODE_HOME`.

Before running the examples, set `T3_DATA_ROOT` to that root,
`T3_LIMITS_LABEL` to a label unique to this batch, and `PRIVATE_SESSION_JSON`
to a previously unused file in a caller-owned private directory outside
repositories and configuration snapshots. The directory must be accessible
only to its owner. Capture stdout privately: it contains the bearer credential.

**Never omit `--scope`: T3 otherwise grants broad administrative defaults.**
Also pass an explicit unique `--label` and a short `--ttl` appropriate to the
batch — **`--ttl 1m`** (`60s`) is the recommended default on T3 `v0.1.11`+
rather than issuing a longer session and calling `t3 auth session revoke`,
because in `v0.1.11` `t3 auth session revoke` routes through the running server
by minting a temporary 2-minute `access:write` bearer (wider than
`orchestration:read`). Do not omit `--ttl`, which defaults to 30 days.

```sh
(umask 077; set -C; t3 auth session issue \
  --base-dir "$T3_DATA_ROOT" \
  --scope orchestration:read --label "$T3_LIMITS_LABEL" --ttl 1m --json \
  > "$PRIVATE_SESSION_JSON")
```

Keep the returned `sessionId` as `T3_LIMITS_SESSION_ID` without printing its
token. Use `--token-file "$PRIVATE_SESSION_JSON"` for the batch's immediate
read and pin the intended environment ID. Do not invoke the reader with another
credential source still set. The file accepts the native issuance JSON directly.

When the read finishes (on success or failure), wait for **every reader process
to exit and close its connection**, then remove the caller-owned private
credential file and temporary directory and let the `1m` `orchestration:read`
session expire naturally. Do not treat stdout or a timeout as proof that a
reader has exited; close any surviving reader process before cleaning up.

For longer-lived sessions (such as multi-minute batches or 30-day device/client
grants that must be terminated early), use T3's native revocation commands in
the same data root:

```sh
t3 auth session revoke --base-dir "$T3_DATA_ROOT" "$T3_LIMITS_SESSION_ID"
t3 auth session list --base-dir "$T3_DATA_ROOT" --json
```

Verify that the **exact session ID is absent** from the active list when
revoking explicitly. If issuance or a read has an uncertain outcome, reconcile
the recorded session ID or unique batch label before another attempt; do not
blindly issue a replacement while a reader process or private file remains.

The helper never creates, stores, renews or revokes credentials; neither plugin
removal nor a finished command revokes a supplied session.
[Audience boundary](https://github.com/pingdotgg/t3code/blob/v0.1.11/docs/internals/environment-auth.md),
[native session commands](https://github.com/pingdotgg/t3code/blob/v0.1.11/apps/server/src/cli/auth.ts).

## Snapshots and explicit refresh

The default reads `server.getConfig`; it requests no provider probe. Add
`--refresh` only when a native status refresh is appropriate and authorized.
It invokes `server.refreshProviders`, awaits it, then reads the published
snapshot again. A selected instance is validated before refresh; unknown IDs
are not allowed to turn into an unintended all-provider operation.

Native refresh can launch status-probing runtimes/contact providers without an
inference prompt. It respects native caches. The reader never asks T3 to reload
secret references, which in v0.1.6 can prompt the host to unlock a vault. **Completion is not proof of new
quota data**: last-good values and their original `checkedAt` can survive a
failed probe with no newly published failure. `refreshRequested` means only
that the refresh was requested. A timeout or disconnect does not cancel a
server-side refresh; no automatic retry or polling occurs. `--timeout-ms`
(default `15000`, accepted range `1`–`300000`) bounds this command's
network/RPC read, not the provider's underlying work.
[Native refresh](https://github.com/pingdotgg/t3code/blob/v0.1.0/apps/server/src/provider/ProviderRegistry.ts#L705-L787),
[last-good retention](https://github.com/pingdotgg/t3code/blob/v0.1.0/packages/provider-core/src/server/usageLimits.ts#L125-L134).

## Machine result and errors

`--json` writes one JSON object to stdout, with `schemaVersion: 1`:

- `source`: selected origin, environment ID/label, server/protocol version.
- `readAt`: command observation time; **not** the quota observation time.
- `refreshRequested`: whether native refresh was requested.
- `accounts[]`: instance ID, driver, optional display name, enabled/installed,
  version/status, authentication identity/status, provider `checkedAt`, and
  optional availability/message fields.
- `accounts[].usageLimits`: `null` for unknown, or native quota `checkedAt`,
  all `windows[]`, optional published `unavailable` and reset-credit count/expiry.
  Each window preserves ID/kind/label, `usedPercent`, derived
  `remainingPercent = 100 - usedPercent`, and optional reset/duration fields.

Missing limits are neither zero use nor unlimited. Check all applicable windows;
do not sum unlike windows/providers or double-count shared account allowance.
Provider `ready` is not proof of spare quota. External usage hubs/pooled Limits
sources are **not** included. Reset counts are reported, never consumed.
[Native fields](https://github.com/pingdotgg/t3code/blob/v0.1.0/packages/contracts/src/providerUsageLimits.ts#L20-L70).

Errors instead return `schemaVersion: 1` and `error: {code, message}` with
optional `error.details`. For descriptor/protocol rejections, details include a sanitized
`observedServerVersion` (or `null`), `observedOrchestrationProtocolVersion`,
`supportedOrchestrationProtocolVersion` and `tokenSent`; inspect the latter to distinguish
pre-auth admission from the authenticated configuration check. Exit codes:
`0` successful snapshot, `2` invalid input/auth source or missing instance,
`3` HTTP/transport failure, `4` unsupported/incompatible protocol, shape or identity,
`5` native RPC rejection, `6` deadline. Successful reads may contain unknown,
unsupported or exhausted quotas; those are data, not command failures. Error
codes distinguish the failing step without dumping server config, raw RPC
frames, tokens or stack traces. No provider/account fallback is performed.
`UNSUPPORTED_PROTOCOL` names a protocol mismatch; `INCOMPATIBLE_RESPONSE` names
a malformed identity or consumed response. `ENVIRONMENT_MISMATCH` names a
changed or incorrectly selected environment/version. A ticket HTTP failure
never retries on the broader ticket route.
