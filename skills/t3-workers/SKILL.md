---
name: t3-workers
description: "Operate a T3 Code worker fleet from an external Codex or Claude Code chief: connect native MCP, read account capacity, dispatch bounded work, retrieve results, and recover threads. Not general T3 runtime/provider repair or service administration."
---

# T3 Workers

Use this from **native Codex or Claude Code**, outside T3, for a named
account, another environment or a worker the user can revisit. A native
subagent may suffice otherwise. Keep the conversation and judgment here;
T3 owns execution and history. No permanent coordinator or thread per
provider. Inside T3 use its own delegation tools: starting delegated tasks,
tracking or cancelling them and initiating environment links require a T3
caller.

For an existing worker or an uncertain call, start with [recovery by ID](references/recovery.md),
not a new launch. For missing tools, grants or expiring links, see
[connection setup](references/setup.md). A commission does not authorize
sign-in, provider repair or broader access.

## Select the worker

1. Discover the exposed tools (host prefixes omitted here). Match the endpoint
   and project. Check `t3_environment_read` for T3 0.1.4 or later. To work
   elsewhere, check `t3_environment_links` for access, status and expiry;
   pass that `environmentId` on every call. Omit it for the connected machine.
   A disabled or expired link needs its owner, not a bypass.
2. Use `orchestrator_capabilities` for the instance, model, options and mode
   constraints. Check `omittedModels` and `search` beyond the shortlist.
   Select `{id, value}`, not the advertised values list. A driver or label
   doesn't verify account identity; a listing doesn't prove entitlement.
3. For capacity, weigh health, active work and all applicable windows with
   their observation dates. Use the [quota reader](references/limits.md)
   with separate read-only authorization or authenticated **Usage → Limits**.
   Prefer the snapshot to `--refresh`. A window listing `modelIds` or
   `providerIds` covers only those models. `resetCredits.availableCount`
   counts manual resets, not spendable credits. Missing, stale or incompatible
   quota is neither zero nor unlimited. Report material uncertainty; it alone
   needn't stop bounded work or justify switching accounts.
4. Page `t3_project_list` and check `t3_project_read`, or use `scratch: true`
   alone for a new nonrepository folder. **Specify `modelSelection` and
   `runtimeMode`.** Omission risks a fallback account or silently narrower
   mode. Respect explicit choices; use discovery and project defaults for
   open ones. Choose a sufficient mode within the connection ceiling and
   inherit interaction mode only deliberately. Modes grant no new authority.
   Warn about possible [human approvals](references/capabilities.md#runtime-modes-and-approvals).

## Commission one outcome

Specify sources, ownership, exclusions, permitted effects, checks and what
to return. Tell workers to preserve others' changes. Omitting `workspaceStrategy`
selects the **project root**, not the chief's checkout. For independent
review of committed work use `{type: "worktree", baseRef: "<branch>", startFromOrigin: false}`.
It excludes uncommitted changes but doesn't isolate credentials, services
or permissions. Sharing a worktree shares writes and prevents normal
retirement.

Before sending, verify the host and account can access the sources and the
**receiving provider account** may receive the material. Readability isn't
authorization. Forwarded calls can't carry attachments; a linked worker
can't use further links. Give an accessible, authorized location, not
partial evidence. Have the worker deliver unique ignored outputs before
[worktree cleanup](references/capabilities.md) can remove them.

## Launch idle, verify, then send

1. **Launch.** Use `t3_thread_launch` with a distinctive title, chosen settings
   and workspace, **no message or attachments**. Keep the preparation state,
   `threadId` and `modelSelection`. Give launch and send separate fresh
   `clientRequestId` values. Track each request's payload and session;
   never copy credentials. Reconcile before an identical retry. Changed
   inputs can replay the first launch silently; a new session can lose
   deduplication.
2. **Verify.** Wait for preparation. Read the idle worker (`t3_thread_read`).
   Check the launch receipt's instance, model and options, then effective
   configuration, both modes, project and workspace. Read `t3_thread_configure`
   with the thread ID and applicable environment only: `modelSelection`
   **writes**. If filtered, use another authorized read or authenticated UI.
   Don't dispatch past a mismatch or claim an unobservable setting was checked.
3. **Send.** Use `t3_thread_send` for the brief. Retain message and run IDs
   and check `delivery`. For follow-ups choose `queue` for another turn,
   `steer` for the running turn, `restart` to interrupt and restart, or
   `auto` for state-dependent routing. In v0.1.16 a live question can block
   steering; a refusal neither queues nor answers. Don't restart to get
   past a question. Check the request below.
   `freshContext: true` drops prior context; it and `outputSchema` each
   force a separate turn even with `steer` or `restart`. Don't substitute
   [CLI send](references/setup.md#local-scripting-is-a-narrower-route):
   it can **answer** the question.
4. **Follow.** Use `t3_thread_wait` with the `runId` and a timeout the host
   supports (v0.1.16: default 30 s, maximum 45 s). Timeout ends the wait,
   **not the work**. For delegates or background work use
   `untilDelegatedWorkSettled` where supported and read `resultRun`.
   For validated data verify target support for both `outputSchema` on send
   and `untilOutput` on wait (v0.1.7 has neither). Supply the schema on
   send and wait for `output`. Prose JSON instructions don't qualify.
   A terminal initial run alone proves neither settlement nor submission.

After **every nonterminal wait**, inspect `pendingRequestCount` and activity.
A running status or empty `t3_pending_request` list doesn't rule out approval:
the list covers only questions. Answer only within authority. After a lost
response reconcile the exact request before answering again (no retry key).
Take user decisions to the user. If the question tool is filtered, locate
the blocking request in activity and direct the user to T3.

For an `approval_request` give the user the worker link, requested action and
what waits. Only a person in T3 can approve. Never answer it as a question,
cancel, relaunch with broader permissions or narrow the task to evade it.
When nothing needs an answer, follow the same run. Idle external chiefs
can't rely on internal wake-ups.

## Read and return the work

Read messages **and relevant activity**. For a full forward read start at
`afterPosition: -1` where supported (omit on v0.1.7), then use
`afterPosition = nextPosition` while `hasMore`. Without a cursor, v0.1.12
and v0.1.16 start at the newest page; go back via `beforePosition = earlierPosition`
even if `hasMore` is false. v0.1.10–11 accept that field but start at the
oldest page: follow the returned cursors. For clipped items read `itemId`
with `textOffset = nextTextOffset` until null (UTF-16 code units).

Check artifacts and consequential claims within authorized access. Report
one result distinguishing verified outcomes, worker reports and gaps.
Leave editable outputs at their owner. Keep environment, project, thread,
run and unresolved effect IDs in the existing work record. Continue the same
thread for history. Before changing a blocked route, retrying, stopping or
handing back unfinished work, use [recovery](references/recovery.md).
