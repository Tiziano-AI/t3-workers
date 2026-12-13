# Quota reader

<!-- T3-workaround: v0.1.16 · retire on #26439 -->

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
this reader; use T3's own UI instead.

The authenticated configuration must match the descriptor's environment and
version. Binding and the selected instance are validated before refresh; each
account row's consumed fields are validated on their own, so one incompatible
row does not hide the others. Additive fields are ignored. Protocol 2 alone
does not guarantee a usable ticket, RPC or response shape. See the [environment descriptor](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/environment.ts),
[ticket route](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/environmentHttp.ts),
[ticket uses](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/auth.ts),
[RPC methods](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/rpc.ts)
and [provider snapshots](https://github.com/pingdotgg/t3code/blob/v0.1.11/packages/contracts/src/server.ts).
[Qualification](../../../docs/architecture.md#qualification) separates source
review and synthetic tests from authenticated reads.

T3 v0.1.16 exposes model selection through its [MCP capability contract](https://github.com/pingdotgg/t3code/blob/v0.1.16/packages/contracts/src/orchestratorMcp.ts#L720-L758),
not an outside-agent quota read. Prefer a released native quota tool if one
becomes available, then retire the helper. An [upstream proposal](https://github.com/pingdotgg/t3code/pull/26439)
is not a callable interface.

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
Use a unique `--label` and a short explicit TTL (the default is 30 days).
For an immediate read use **`--ttl 1m`** and let it expire. In v0.1.11
and v0.1.12, **when a server is running**, explicit revocation uses a temporary
two-minute `access:write` session and attempts to revoke that session on exit;
without a running server the CLI uses a locked local path. Neither is needed for
normal cleanup of the one-minute read. [Session commands](https://github.com/pingdotgg/t3code/blob/v0.1.12/apps/server/src/cli/auth.ts)
and [running-server client](https://github.com/pingdotgg/t3code/blob/v0.1.12/apps/server/src/cli/runningServer.ts).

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

For an issued longer-lived quota-reader session (such as a multi-minute batch
that must be terminated early), use T3's native revocation commands in the
same data root on that reader's `T3_LIMITS_SESSION_ID` only:

```sh
t3 auth session revoke --base-dir "$T3_DATA_ROOT" "$T3_LIMITS_SESSION_ID"
t3 auth session list --base-dir "$T3_DATA_ROOT" --json
```

Do not apply this recipe to a T3 Connect device session: in v0.1.12, revoking a
device session can also revoke device trust and its other sessions
([revoke command](https://github.com/pingdotgg/t3code/blob/v0.1.12/apps/server/src/cli/auth.ts#L348-L367),
[running-server client](https://github.com/pingdotgg/t3code/blob/v0.1.12/apps/server/src/cli/runningServer.ts#L43-L55)).
Verify that the **exact reader session ID is absent** from the active list when
revoking explicitly. If issuance or a read has an uncertain outcome, reconcile
the recorded session ID or unique batch label before another attempt; do not
blindly issue a replacement while a reader process or private file remains.

The helper never creates, stores, renews or revokes credentials; neither plugin
removal nor a finished command revokes a supplied session.
[Audience boundary](https://github.com/pingdotgg/t3code/blob/v0.1.11/docs/internals/environment-auth.md).

## Snapshots and explicit refresh

The default reads `server.getConfig`; it requests no provider probe. Add
`--refresh` only when a native status refresh is appropriate and authorized.
It invokes `server.refreshProviders`, awaits it, then reads the published
snapshot again. A selected instance is validated before refresh; unknown IDs
are not allowed to turn into an unintended all-provider operation. No refresh
is sent when no selected row is readable (including an empty selection or all-incompatible rows), since nothing could be read back.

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
- `accounts[].incompatible`: present only on a row that does not match the
  consumed contract. Such an entry carries just `instanceId` and `driver`
  (each `null` when unusable), `usageLimits: null` and
  `incompatible: {field, message}`, where `field` is the first failing path
  in that row, such as `usageLimits.windows[1].usedPercent`. Its allowance is
  unknown, never zero; it has no status, authentication or windows to compare.
  Other rows in the same snapshot are complete and unaffected.
- `accounts[].usageLimits`: `null` for unknown, otherwise quota `checkedAt`,
  `windows[]`, and optional `zeroSpendCap`, `needsUsageAccess`, published
  `unavailable` and `resetCredits`. Each window includes ID, kind, label,
  `usedPercent`, derived `remainingPercent = 100 - usedPercent`, and optional
  reset/duration fields.
- Window `modelIds` and `providerIds` are returned exactly as published. A
  present `modelIds` list restricts that window to those model IDs, and a
  present `providerIds` list restricts it to models whose slug prefix before
  `/` names one of those providers; when both lists are present, a model must
  match both. An absent list means the window is not restricted on that
  dimension. A model-scoped window is not the account's general allowance. See
  [model scoping](https://github.com/pingdotgg/t3code/blob/v0.1.15/packages/shared/src/usageLimits.ts#L27-L43).
- `zeroSpendCap` is returned only when published: `true` reports a $0 monthly
  extra-usage spend cap (no monthly spend percentage window, though other plan
  windows such as session or weekly may still be present); a published `false`
  says only that no $0 cap is reported. `needsUsageAccess: true`
  reports that the user has not allowed T3 to read this provider's usage, so
  no windows were read; it is neither an unsupported account nor a spend cap. An absent field is
  unknown, not `false`. See the [v0.1.15 quota fields](https://github.com/pingdotgg/t3code/blob/v0.1.15/packages/contracts/src/providerUsageLimits.ts#L13-L68).
- `credentialFingerprint`, external usage links and reset credit IDs are never
  returned. A fingerprint identifies a sign-in, not an account, and must not
  anchor account identity.
- `usageLimits.resetCredits.availableCount` is a nonnegative integer counting
  **manual reset entitlements**; `nextExpiresAt` is optional. Zero reports no
  resets available; an absent object reports no count. Neither value measures
  separately banked usage, and a positive count does not mean usage will
  continue after a plan window is exhausted. The reader does not expose reset
  IDs/options or redeem a reset. See [native quota fields](https://github.com/pingdotgg/t3code/blob/v0.1.12/packages/contracts/src/providerUsageLimits.ts)
  and [T3's Limits UI](https://github.com/pingdotgg/t3code/blob/v0.1.12/docs/user/usage.md#track-subscription-limits).

Check all applicable windows; do not sum unlike windows or double-count shared
account allowance. Provider `ready` is not spare quota. Pooled or external
Limits sources are not included; an unknown allowance is neither zero nor unlimited.

Errors instead return `schemaVersion: 1` and `error: {code, message}` with
optional `error.details`. For descriptor/protocol rejections, details include a
sanitized `observedServerVersion` (or `null`),
`observedOrchestrationProtocolVersion`, `supportedOrchestrationProtocolVersion`
and `tokenSent`; inspect the latter to distinguish pre-auth admission from the
authenticated configuration check. Exit codes: `0` successful snapshot,
including one with incompatible rows, `2` invalid input/auth source or missing
instance, `3` HTTP/transport failure, `4` unsupported/incompatible protocol,
shape or identity, `5` native RPC rejection, `6` deadline. Successful reads may
contain unknown, unsupported or exhausted quotas and incompatible rows; those
are data, not command failures. Error codes distinguish the failing step without
dumping server config, raw RPC frames, tokens or stack traces. No
provider/account fallback is performed. `UNSUPPORTED_PROTOCOL` names a protocol
mismatch; `INCOMPATIBLE_RESPONSE` names a malformed identity, envelope, ticket
or frame, or a requested refresh with no readable selected row.
`ENVIRONMENT_MISMATCH` names a changed or incorrectly selected
environment/version. A ticket HTTP failure never retries on the broader ticket
route.
