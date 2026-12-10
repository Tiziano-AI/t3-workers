---
name: t3-workers
description: "Operate a T3 Code worker fleet from an external Codex or Claude Code chief: connect native MCP, read account capacity, dispatch bounded work, retrieve results, and recover threads. Not general T3 runtime/provider repair or service administration."
---

# T3 Workers

Use this skill **outside T3**, from a native Codex or Claude Code conversation,
when a task benefits from a named account, another environment or a worker the
user can see and return to. A native subagent may suffice otherwise. Keep the
conversation and integration here; T3 owns worker execution and history. Do not
create a permanent coordinator or a thread per provider. Inside a T3 parent,
use its delegation tools instead; `delegate_task`, task status/cancellation
and environment linking require a calling T3 thread.

If a worker already exists or an earlier call may have succeeded, start with
[recovery by thread, run and request ID](references/recovery.md), not another
launch. For a missing connection, grant or expiring link, use
[connection setup](references/setup.md); a commission is not authority to sign
in, repair a provider or grant more access.

## Select the worker

1. Discover the tools actually exposed. Names here omit host-specific prefixes.
   The method requires T3 0.1.4 or later; `t3_environment_read` reports the
   connected release. With multiple connections, match the endpoint and
   project. To reach a linked machine use `t3_environment_links`, check access,
   status and expiry, then pass its `environmentId` on each call. Omit it to
   stay on the connected machine. A disabled or expired link is not permission
   to use another route; a person enables links or pairs the machine again.
2. Use `orchestrator_capabilities` for the provider **instance** (not just
   driver), model, options and permission ceiling. Check `omittedModels` and
   use `search` when the shortlist omits the requested model. A label does not
   verify account identity. Select supported options as `{id, value}`, not the
   advertised list of values. Discovery is not proof of entitlement or quota.
3. If capacity matters, consider health, work in progress and the freshness of
   all applicable windows. [Quota reader](references/limits.md) covers the
   bundled Node command, its separately authorized read-only session and the
   authenticated **Usage → Limits** alternative. Default to the published
   snapshot, not `--refresh`. `resetCredits.availableCount` counts manual resets,
   not spendable banked usage; the reader redeems nothing. A window listing
   `modelIds` or `providerIds` covers only those models. Missing, stale or
   incompatible allowance is neither zero nor unlimited. Report consequential
   uncertainty; it alone need not block bounded work or justify changing
   accounts.
4. Resolve the registered project through `t3_project_list` (page as needed)
   and `t3_project_read`, or use `scratch: true` alone for a new nonrepository
   folder. Pass **`modelSelection` and `runtimeMode` explicitly**. Where the
   commission leaves choices open, use current discovery and applicable project
   defaults. Omission can allow a configured fallback account or a silently
   narrower provider mode; saved defaults are not effective settings. Choose
   a mode within the connection ceiling that permits the commissioned work;
   inherit the interaction mode only deliberately. Warn the user if the worker
   may ask for a human approval. A mode grants no new authority. See
   [provider modes and approvals](references/capabilities.md#runtime-modes-and-approvals).

## Commission one outcome

Name the outcome, relevant sources, files or responsibility the worker owns,
exclusions, permitted effects, checks and what to return. Tell concurrent
writers not to revert others' changes. Specify the checkout: omitting
`workspaceStrategy` selects the **project root**, not the chief's checkout.
A worktree separates tracked writes, not credentials, services or permissions.
For independent review of a committed branch, use a new worktree with
`{type: "worktree", baseRef: "<branch>", startFromOrigin: false}`; it will
not contain uncommitted edits. Sharing the implementer's worktree shares
writes and prevents normal retirement.

Verify before sending the brief that the selected host and account can read
the sources and that the **receiving provider account** is authorized for
the material (shared checkout readability does not establish account
authorization). Forwarded calls cannot carry attachments, and a worker
launched through a link cannot use links itself. Name an accessible,
authorized source location; do not substitute partial coverage. Brief the worker to deliver unique
ignored files (such as renders) to their real owner before the worktree goes
quiet: cleanup can remove them even when the branch and conversation survive.
See [workspace and link boundaries](references/capabilities.md).

## Launch idle, verify, then send

1. **Launch.** Give `t3_thread_launch` a unique title, the chosen settings
   and workspace, and a fresh `clientRequestId` for this logical launch.
   Omit the initial message and attachments. Retain the key, `threadId`,
   returned `modelSelection` and preparation state. A key belongs to one
   authenticated session and one payload: changed inputs can replay the first
   launch without error. Reauthentication can change the namespace.
2. **Verify.** Wait for preparation and read the idle thread with
   `t3_thread_read`. Compare the launch receipt's instance, model and options
   with the commission. Verify the prepared thread's effective configuration,
   both modes, project and workspace before sending any work.
   To read configuration with `t3_thread_configure`, supply the thread ID
   (and remote environment if applicable), **not** `modelSelection`, which
   would change it. If the host filters the tool, use another authorized
   configuration read or the authenticated UI. Do not dispatch past a mismatch
   or imply that an unobservable choice was verified.
3. **Send.** Use `t3_thread_send` with the bounded brief and a separate new
   request key (plus `outputSchema` when the executing target supports
   schema-validated structured output); retain its message and run IDs. Reuse
   keys only for an identical retry after reconciling the effect. For later
   messages choose `queue` for a separate follow-up, `steer` to redirect the
   active turn, or `restart` to interrupt and restart it (`auto` depends on
   worker state); when `outputSchema` is supplied, v0.1.12 queues the message
   instead of steering or restarting, so an active turn keeps running.
4. **Follow the run.** Pass its `runId` to `t3_thread_wait` with a timeout the
   host can sustain (v0.1.12: 30 seconds by default, 45 seconds maximum per
   call). Timeout ends the wait, **not the work**. For delegated/background
   work, use `untilDelegatedWorkSettled` when supported and read the final
   `resultRun`; for structured output requested via `outputSchema` on send when
   the executing target supports both `outputSchema` and `untilOutput` (not
   prose JSON instructions, and not older peers such as v0.1.7 that expose
   neither field), `untilOutput` also waits for that submission. Verify target
   support before promising schema-validated output; a terminal response from a
   target without those fields is not a schema submission. A terminal initial
   turn may not satisfy either wait flag.

After **every nonterminal wait**, read `pendingRequestCount` and recent
activity. The count covers more than questions; `t3_pending_request` lists
questions only. Neither a running status nor an empty question list rules out
an approval. Read and answer questions within your authority; after a lost
response, reconcile the same request before answering again (no retry key).
Take user-owned choices to the user, and if the host filters
`t3_pending_request` while a question is holding the worker, inspect activity
and direct the user to that worker in T3 (another wait alone will not unblock
it). For an `approval_request`, give the user the worker's link, requested
action and what waits on it. Only a person in T3 can grant it. Never answer
it as a question, cancel or relaunch with broader permissions, or narrow the
commission to evade it. If nothing needs an answer, continue following the
same run; internal parent notifications do not wake an idle outside chief.

## Read and return the work

Read messages **and relevant activity**, not just terminal status. For a
complete forward read from the start, pass `afterPosition: -1` where the target
accepts it (or omit the cursor on older supported peers such as v0.1.7, where
`afterPosition: -1` is invalid and a cursorless read starts at the beginning),
then follow `afterPosition = nextPosition` while `hasMore` is true. After a
cursorless `t3_thread_read`, inspect the returned cursors rather than inferring
page order from `beforePosition` support alone (v0.1.12 starts on the newest
page where `hasMore` can be false while older items exist, whereas v0.1.10 and
v0.1.11 accept `beforePosition` yet start an outside chief at the oldest page):
step backwards with `beforePosition = earlierPosition` when the read started on
the newest page, and follow `afterPosition = nextPosition` while `hasMore` when
it started on the oldest page. For truncated text, read the `itemId` with
`textOffset = nextTextOffset` until that offset is null (UTF-16 code units).
Check artifacts and consequential claims through permitted access. Distinguish
verified results from worker reports and partial or failed work.

Keep editable outputs at their project owner and the needed environment,
project, thread, run and pending-effect IDs in the existing work record. Return
one integrated result here; the transcript remains in T3, not the chief's
native memory. Continue the same thread when history matters. Before changing
a blocked route, retrying an uncertain effect, interrupting/stopping a worker
or handing back unfinished work, use [Recovery and continuity](references/recovery.md)
to preserve outstanding coverage, custody and the next actor.
