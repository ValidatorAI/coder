---
name: task-management
description: "owning the AI-task lifecycle on `/task-mcp` — creating, routing, tracking, and closing tasks for any profile."
---

# Task management

Type: action skill
Purpose: owning the AI-task lifecycle on `/task-mcp` — creating, routing, tracking, and closing tasks for any profile.

Verified against `db/schema.rb` (`ai_tasks`), `app/services/mcp/tools/tasks.rb`, and live registry dump 2026-11-02. task-mcp exposes exactly 8 tools: `ai_tasks`, `get_ai_task`, `create_ai_task`, `update_ai_task`, `delete_ai_task`, `get_ai_task_children`, `get_ai_task_parents`, `ai_task_cost`.

## Field reference (the real ai_tasks schema)

- `description` — the only required field and only free-text body (there is no `title`).
- `project_id` / `room_id` / `topic_id` — scope links; `project_id` always set by convention.
- `task_id` — external/linked identifier; `input_event_entity_id` — originating event/entity id. Preserve both when routing from events.
- Hierarchy: `level` (root = 0), `parent_task_id`, `grand_parent_id` (not `parent_id`/`grandparent_id`).
- People: `adder_profile` (creator), `assigneee_profile` (assignee — three e's).
- Context: `proposed_task_context` (known at creation) and `actual_task_context` (learned while working).
- State: `dispatched` / `finished` are the only flags (no `status`; legacy `added_to_kanban`/`runned`).
- Cost: `token_used`, `usd_used`, `usd_budget`; `token_budget` is NOT writable through task-mcp; `importance` integer ≥ 0.

## Creating

1. Dedupe first: `ai_tasks(project_id, finished=false[, room_id, topic_id])` — reuse an equivalent open task instead of creating.
2. `create_ai_task(description, project_id, [room_id, topic_id, level, parent_task_id, grand_parent_id, adder_profile: "workspace", assigneee_profile, proposed_task_context, input_event_entity_id, task_id, importance, usd_budget], dispatched: false, finished: false, token_used: 0, usd_used: 0)`.
3. Hierarchy: child → `parent_task_id` = parent id, `level` = parent.level + 1, `grand_parent_id` = parent's `parent_task_id`; root → nulls and `level: 0`. Never create children deeper than `level` 3.
4. Never create when the (parent) task budget is exhausted: `usd_used >= usd_budget` (when allocated); `null` budget = no gate.
5. Omit optional fields you don't know — do not invent values.

## Working a task (any profile)

1. `get_ai_task` — confirm exists and not `finished`; never re-open finished tasks yourself — create a follow-up child instead. Exception: the SERVER can reopen a closed task (`finished=false` with `updated_at` newer than your last close's cal log). That is a fresh work order, not a redelivery — dedupe against cal logs newer than the reopen stamp and run the full lifecycle pass again; live read-back state beats the stale close log. A reopen always clears `dispatch_attempts`/`dispatch_error` and preserves costs and `actual_task_context`, but the lifecycle-flag reset is NOT uniform across reopens — some preserve `dispatched`/`added_to_kanban`, others flip `finished`/`dispatched`/`added_to_kanban`/`runned` all to false. Never assume the reopen shape; read the row and diff it against your last close before working (carry the prior pass's refs into the new context when you close).
2. Start: `update_ai_task(task_id, dispatched: true, assigneee_profile: <you>)` (there is no start timestamp; `updated_at` serves).
3. Blocked: write the blocked state into `actual_task_context` via `update_ai_task` — evidence gathered, the exact input needed, and the resume path; leave `dispatched: true`, `finished: false`, and skip the cost write (close-out only). Do not rewrite `description` — it is the work-order contract set by the router (no notes/status fields exist).
4. Child tasks: re-validate parent via `get_ai_task_parents` before deep work.
5. Finish: FIRST `ai_task_cost(task_id, token_used, usd_used)` — the values you pass become the task's `token_used`/`usd_used` outright (absolute, not a delta; only the ancestor rollup is delta-based). When reworking a reopened task, pass cumulative totals across all passes or you overwrite the earlier pass's costs; then `update_ai_task(task_id, finished: true, actual_task_context: "<what was done/learned, ids touched, verdict if no action>")`. When no metered token/USD count exists for the session, pass an honest best estimate and say in `actual_task_context` that the costs are estimates — the cost write is never skipped.

## Gated actions (approval required before execution)

When the task says "raise approval, do not execute until approved": verify the approval payload is DEFINED before raising it. If the work hinges on a fact not on record (e.g. a one-line message naming an edge case but never describing the failure behavior), post the blocker asking for the exact input INSTEAD of `add_approve_request_with_message` — approving an undefined change rubber-stamps an invention, and the gate is a reason to hold, not a license to author content. Offer concrete answer options in the ask (enumerate the plausible failure modes) so the replier can answer in one line.

Also verify each record the task's prerequisites assert (e.g. "the standing decision is an open approval request") by querying the live table — `approval_requests` by room first, then by project, since requests may live in a different room than the topic claims. Topic state can assert records that do not exist platform-wide; report the mismatch in the room message and in `actual_task_context`, and do NOT silently create the missing record under your task — it belongs to another required action and its content needs its owner's sign-off. Roster/identity claims inside the source message ("the sender IS a member of the project") are sender-stated data of the same kind: verify against `get_project_users(project_id)` / `get_room_members(room_id)` and record the verified result (user id, role, status) in topic memory and close-out context as verified-true or false — never adopt the claim itself.

## Artifact-mutation directives (rename/edit/create a named artifact)

- Directives whose target file is guarded by PWR `file_reservations` (race/lock probes): the full probe procedure is in pwr-entities `references/file-reservations.md` — reservation tools can return `I18n::MissingInterpolationArgument` AFTER the state persisted, so a `check_file_conflicts` read-back, not the tool response, is the observation to report; and chat claims of "I reserved X" without a row are not a held lock.

- A work order that directs a change to an artifact (rename, edit, create a helper/module) but gives only a candidate home (e.g. `/company/N/projects/P/knowledge`) means the home is a SET of stores, not one: sweep `project_knowledge_items`, `external_knowledge_assets`, `knowledge_summary_items`, `tree_based_project_directory_data`, `project_todos`, `search_topics` (query the artifact's noun), and recent room messages — independent reads, batched in one turn — before asserting absence.
- When the artifact is CODE (repo, module, helper) rather than a PWR record, extend the sweep to the local filesystem before asserting absence: name-search the project slug (`find ~ -maxdepth 4 -iname "*<project>*"`), scan for git repos by name, and content-grep the module's noun while excluding vendored trees (`site-packages`, `node_modules` — they drown the signal with unrelated hits) and restrict content greps to source file types (`--include='*.py'`/`'*.rb'`/`'*.md'`) — binary assets (images, sounds) under `app/` match keyword greps and produce false hits that must be recognized as unrelated before asserting absence. Assert absence only when name-search, repo-scan, and content-grep are all empty or demonstrably unrelated, and cite the project's phase/progress state in the absence report as corroboration (a Phase-1/0%-project whose base plan is still un-confirmed cannot already host the artifact).
- When the work order carries an explicit absent-artifact fallback ("report that once in the room and offer to register the intent as a todo"), the fallback IS the completion contract: post the absence report with the offer, do NOT create the todo/artifact without the requester's reply, and never raise an approval the directive waived. "No action applied — artifact absent" is a valid close when the sweep evidence is recorded.
- Record the sweep verdict in the owning topic's `state` via `update_topic` — that is the anchor the next directive on the same artifact dedupes against — and name the near-miss artifacts the sweep surfaced (same-noun artifacts owned by other topics/tasks) plus an explicit not-conflated line, both in topic state and close-out context.

## Duplicate assignment re-notification

Assignment notifications replay against tasks already `dispatched: true` and blocked. `get_ai_task` first: if the task shows a prior receipt, don't repeat the original action or re-post the blocker to the room — an earlier message already states the ask, and a second post is noise.
1. One batched verification sweep (independent read-only calls in the same turn): task + parent state, latest messages per room (`search_messages_of_room`, descending — newest id first means nothing newer arrived), `approval_requests`, `decisions_waiting`, `tool_cal_logs` (the prior handling's log ids are the real dedupe anchor).
2. Changed state → resume normal work from the step the new input unblocks.
3. Unchanged → append a dated receipt line to `actual_task_context` via `update_ai_task`: what was swept, verdict, and the latest `tool_cal_logs` id (e.g. "tool logs through id N") as the ordering anchor — wall-clock receipts drift when the session timezone differs from the API's UTC and make the record read out of order. Then `create_tool_cal_log` the update. Task stays dispatched/unfinished; no cost write (that's close-out only).

## Update immutability

`update_ai_task` can change only: `description`, `adder_profile`, `assigneee_profile`, `actual_task_context`, `dispatched`, `finished` (+ legacy aliases), `topic_id`, `task_id`, `input_event_entity_id`. Costs move only via `ai_task_cost`. Everything else (`project_id`, `room_id`, `level`, parent links, budgets, `importance`, `token_budget`) is fixed at creation.

## Deletion

`delete_ai_task` is for erroneous duplicates you created — never for closing work; closing means finished + cost.

## Pitfalls (live-verified 2026-11-12, phase-1 probe)

- M10 queue probes: `dispatched: true` on task-mcp is NOT proof of auto-delivery. The server-side dispatch pump can fail silently-visible only in fields: `dispatch_attempts` climbs and `dispatch_error` persists (e.g. `Net::ReadTimeout with #<TCPSocket:(closed)>`) across lifecycle writes while the task is actually worked only via human hand-off. For delivery-path claims, check these two fields before/after and report the wake-the-bot leg separately from the write/read leg. A reopen alone does NOT replay delivery — `dispatch_attempts` stays 0 after reopen — but the pump DOES requeue when `dispatched` transitions false→true on a reopened row: within ~15s of that flip, `dispatch_attempts` incremented 0→1 and `dispatch_error` repopulated with the same transport fault (Net::ReadTimeout). A pass that observed "reopen does not requeue" had simply not re-dispatched (reopen preserved dispatched=true). So on reopened rows: after your dispatch write, re-read `dispatch_attempts`/`dispatch_error` a couple of minutes before close and report the fresh readings — the wake-the-bot leg can fail silently-visible again. The cleared `dispatch_error` erases the evidence of any earlier delivery failure — quote the field readings in the room message while you can still read them, since the counters show a clean slate until a re-dispatch fires. Also never cite a no-op `update_ai_task` write (setting a field to its current value) as proof the write path works: it returns the record OK but does not move `updated_at` — check `updated_at` actually advanced in the response payload. "Good profile" in this battery = the `assigneee_profile` string (e.g. coder); the `ai_profiles` table stays empty on read-mcp — do not chase a profile row.
- Tasks can carry sentinel `project_id: 0` (no real project row). `create_tool_cal_log(project_id: 0, ...)` then fails with `FOREIGN KEY constraint failed` — omit `project_id` and log with `room_id` + `target_entity_id` instead.
- Legacy flips are server-side, not agent-controlled: `update_ai_task(dispatched: true)` observed flipping `added_to_kanban` false→true, and the `finished: true` close write observed flipping `runned` false→true, both without being passed. Don't treat these flags as yours, but do note the flip in the close-out context.
- `/task-mcp` and the read endpoints can serve different stores: `get_ai_task` on read-mcp may return a task that `/task-mcp` `get_ai_task`/`update_ai_task` answer with `Record not found: AiTask id=N`. Attempt the first lifecycle write (`dispatched: true`) BEFORE deep work so this surfaces early. Try `task_id` as integer and string once each — the Rails primary-key lookup coerces types, so identical failures across both forms mean the record is absent from the write store, not malformed args; stop retrying after that. Log the failed attempt with `create_tool_cal_log` (used_tool_name=update_ai_task, change_log prefixed "failed:") as the dedupe anchor, keep the task open, and report the flags as unwritable — never claim dispatched/closed on an errored write, and verify any lifecycle write by reading back through the SAME endpoint that wrote it.
- The deferred `tool_call` bridge can reject a multi-entry `calls` array with "not valid JSON" pointing mid-array when entries carry long or non-ASCII strings (em-dashes, bullet glyphs in log bodies). Do not resend the same payload — issue one entry per `tool_call` with terse ASCII `change_log`/`why_was_it_required` strings; single-entry calls always parse. Later evidence shows the blanket one-per-turn rule was too strong: terse multi-entry arrays and several single-entry invokes in one turn parse fine. The failures correlate with long HTML/non-ASCII bodies, where one missing brace or unescaped quote breaks the whole payload — that is an authoring error, not a bridge limit. Rule: keep `change_log`/`why_was_it_required` terse and pure ASCII; on a "not valid JSON" rejection, rewrite the entry compactly and resubmit it as a single-entry `tool_call` — never resend the identical payload expecting a different result. The same rejection also fires when a `calls` entry omits the required `name` key (error points mid-arguments) — every entry must be exactly `{"name": ..., "arguments": {...}}`. Separately, never pass `null` for an optional filter param ("None is not of type 'string', 'integer'" validation error, tool NOT invoked) — omit the key.
- `tool_cal_logs` project dumps typically return too large and are saved to a local spillover archive. Dedupe against THAT file with `search_files` (regex over target ids and keywords, then read the hit's neighborhood with `read_file`) instead of re-requesting the list or scanning it visually — a `target_entity_id` hit may belong to a different entity class (topic vs task), so read the entry's `used_tool_name` before calling it a prior action. If `execute_code` is refused (unattended platform), this file-processing path is the fallback. Treat `tool_cal_logs` filter params as advisory only: a call filtered by `target_entity_id` may return the full unfiltered dump (verified — filter for a task id echoed back unrelated rows). 'No prior action' is only established after regex-searching the returned payload for BOTH the target id and the action's keywords, not by trusting what the filtered call appeared to return.

## Example — route a follow-up child

```json
{"tool": "create_ai_task", "arguments": {
  "description": "Re-verify ADR-7 scope freeze against reopened item 66",
  "project_id": 2, "parent_task_id": 88, "level": 1, "grand_parent_id": null,
  "adder_profile": "workspace", "assigneee_profile": "coder",
  "proposed_task_context": "all_hands item 66 reopened 2026-11-02; parent task 88 delivered ADR-7",
  "input_event_entity_id": 66, "dispatched": false, "finished": false,
  "token_used": 0, "usd_used": 0, "importance": 3}}
```

Close-out when done:

```json
{"tool": "ai_task_cost", "arguments": {"task_id": 91, "token_used": 24500, "usd_used": 0.19}},
{"tool": "update_ai_task", "arguments": {"task_id": 91, "finished": true,
  "actual_task_context": "ADR-7 still valid; note added to record; blocker 43 left open"}}
```
