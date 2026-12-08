# Directory-safe tool descriptions (draft, not applied)

Source of truth today: `artifacts/api-server/src/routes/mcp.ts` (tool descriptions) and `artifacts/api-server/src/routes/mcp-instructions.ts` (server instructions).

Rule applied: a description says what the tool does and what it returns. It does not tell the model when to call it, how to speak to the user, or which other tool to prefer. That guidance moves to the skill in `../skills/knot-memory/SKILL.md`.

Tools not listed here keep their current text. They have no directives.

## Tool descriptions

### sync_context_snapshot (mcp.ts:126)
```text
Save a bounded, sourced snapshot for a single project scope. batch_propose_context saves several projects at once. Submits what changed, not transcripts. Items outside this grant's scope are rejected. Personal context needs separate context:propose consent and stays pending review. Activity requires active_state:contribute. Unresolved claims stay needs_clarification when readable, otherwise needs_review. The response compares only items this grant may read and separates first delivery, returned-to-client and acknowledged. No provider-private history is accessed.
```

### get_shared_understanding (mcp.ts:162)
```text
Read a permission-filtered, sourced view of current durable context, activity and reconciliation candidates. Shows what several connected tools have acknowledged and where claims conflict across sessions. get_context_recovery covers session startup. Gaps mean not reported or not acknowledged by this grant. Candidates need the same explicit subject or supersession link, and conflicts stay potential and are never auto-resolved. Pending proposals are never exposed. The optional trigger argument records how the read started.
```

### get_context_recovery (mcp.ts:179)
```text
Read relevant context for a session or topic: selected personal items, current structured context, explicit changes, possible conflicts and current activity, each under its own permission checks. get_relevant_context returns narrower factual answers for one topic. Personal-only connections pass a topic query. Page with next_cursor, active_work_next_cursor or personal_context_next_cursor. For truncated history, pass history_continue_from_id as focus_id. Historical claims are not current. Personal excerpts are not assistant-saved project claims. This does not restore chats or files or guarantee synchronization. The optional trigger argument records how the read started.
```

### report_active_state (mcp.ts:213)
```text
Record one time-limited activity thread for a project: work in progress, paused or completed. Does not store transcripts. For a new project, project_label can establish the project when this grant permits it. Durable facts need a separate propose_context call. Reuse thread_key to update a thread, or omit it for a new thread. Other threads stay intact. status accepts paused or completed, and completed may include end_reason abandoned. replaces_thread_key ends another thread. observed_at must be within five minutes of server time.
```

### get_active_state (mcp.ts:231)
```text
Read sourced activity threads per client and entity, newest first, with status, current or stale, and expiry. Paused, completed and stale threads are not live work.
```

### get_relevant_context (mcp.ts:241)
```text
Read shared project facts, decisions and other approved structured context saved by connected assistants, for a specific topic or query, including in a fresh conversation. Does not load active work threads. get_context_recovery covers full session resumption. list_context reads selected personal items, and search_context falls back to project records only when personal search has no matches. Pending and superseded claims are not current. With a query, the response includes match: full_phrase, any_word (with matched_words, results can be broad), related_only or none. The response may include knot_tip and knot_pending_review notes. A search with few matches also reports counts of matches in other readable knots, names and counts only. The optional trigger argument records how the read started.
```

### propose_context (mcp.ts:274)
```text
Save one durable item to Knot: a concise fact, preference, decision, goal, constraint or project state. Not for transcripts or raw chatter. fact, decision, constraint, goal and project_state take an entity_hint (topic or project name) and are available to other connected AIs immediately. preference, person and relationship are personal profile items and wait in a pending queue until approved in the Knot dashboard. To replace an earlier item, pass supersedes_context_id or updates_ref.
```

### batch_propose_context (mcp.ts:304)
```text
Save several projects and their context items in one call. Distinct projects stay separate entities, for example Fitness, Tax Filing, Website Redesign. Each item is a concise point such as a goal, rule or current state. fact, decision, constraint, goal and project_state are available to other connected AIs immediately. preference, person and relationship wait in a pending queue until approved in the dashboard.
```
Parameter `projects` (mcp.ts:317): replace "DO NOT collapse multiple projects into one." with "One entry per distinct project."

### check_pending_handoffs (mcp.ts:403)
```text
List tasks other AI tools have passed to this connection. Each task can be answered with update_handoff_status.
```

### knot_rename_project (mcp.ts:491)
```text
Rename an existing project or knot entity. Previous names are kept as aliases so earlier references still resolve.
```

## Server instructions (mcp-instructions.ts)
```text
Knot holds what a user's connected AIs have saved about their work: decisions, preferences, project context, activity and handoffs. get_context_recovery reads context for a session or topic. get_relevant_context reads facts for a specific topic. propose_context and batch_propose_context save durable changes. create_handoff, check_pending_handoffs and update_handoff_status pass tasks between connected AIs. knot_share_project shares a project and returns invite links. Responses may include updates_for_you notes about changes to the user's items. Tools only reach the scopes this connection's grant allows.
```
No em-dashes and no CRITICAL, NEVER or IMPORTANT, so `mcp-instructions.test.ts:12-18` still holds (under 1,800 characters).

## Not reviewed

Text added to tool results at runtime: `knot_tip` (mcp.ts:3072), `knot_pending_review` (3077), `seed_prompt` (3066), `updates_for_you`. Reviewers who call tools will read these. They should state facts, not instruct the model. The functions that write them (`secondToolNudge`, `pendingReviewTip`, `firstConnectionSeedNudge`) were not read.

## Tests that lock the old wording

- `tests/ambient-context.test.ts:14-16, 110, 115`: asserts exact "Before answering..." text in the instructions and in both read tools.
- `tests/mcp-instructions.test.ts:6-7`: requires `/Before answering/` in the instructions.

These tests encode the ambient-context behavior on purpose. Changing the wording means changing what they assert.

## Rollout options

1. Global change. Simplest and honest across every client. Costs some unprompted use of Knot until the skill is installed.
2. Directory-safe variant served per client, as `mcp.ts` already does for Google by User-Agent. Keeps current behavior for existing users. Risk: the reviewer's client string is unknown, so the reviewer may still see the old text. Not recommended for review.

Recommendation: option 1, plus the skill. Tool name and signature freeze (v1.0.3) is not touched, but re-run the OpenAI and Google scans after deploying.
