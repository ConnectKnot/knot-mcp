---
name: knot-memory
description: Use Knot, the user's shared memory across their AI tools, to catch up on a project, save a durable decision, ingest a file or URL, delete specific items, or pass a task to another AI. Use when the user mentions Knot, asks where a project stands, or asks what was decided before.
---

# Knot memory

Knot holds decisions, preferences, project context, ingest receipts, and handoffs that the user's AIs have saved. It keeps one current version of their work, with what changed and when.

## Catch up

When the user asks where something stands or what was decided, and the answer is not in this conversation, read Knot first.

- `get_context_recovery` for a session start or a full catch-up.
- `get_relevant_context` for one specific topic.
- If Knot holds nothing on the topic, say so. Do not guess.
- Treat superseded or pending items as history, not as current.

Skip Knot when the question is self-contained.

## Save

Save only what changed and will matter later: a decision, constraint, goal, or project state.

- `propose_context` for one item. Pass `supersedes_context_id` or `updates_ref` when it replaces an earlier one.
- `batch_propose_context` for several separate projects.
- Do not save transcripts or small talk.
- Preferences, people, and relationships wait for the user's approval in the Knot dashboard. Say so.

## Ingest files and URLs

- `ingest_url` extracts grounded context atoms from a public HTTP/HTTPS URL and shreds the fetched buffer. If gated, share the returned `fallback_drop_url`.
- `create_ingest_drop` creates a short-lived upload link for PDF, Office, image, audio/video, ZIP, or Markdown files; `get_ingest_drop_status` checks progress and shred verification receipts.
- `purge_ingest_receipt` retracts all items created by an ingest receipt when requested.

## Delete or forget

- `retract_context` permanently deletes up to 20 explicitly identified context items (and their superseded history) when the user asks to remove or forget them.
- Never run a blanket wipe across Knot. For a request to delete everything, explain that Knot only deletes specific items with confirmation or full account data in Knot account settings.

## Handoffs

- `create_handoff` passes a task to another AI the user has connected. State the goal and what is done.
- `check_pending_handoffs` lists tasks passed to you. Accept, update, or reject each with `update_handoff_status`.

## Rooms (coding and multi-agent workflows)

- `knot_room_create`, `knot_room_post`, `knot_room_read`, `knot_room_wait`, and `knot_room_control` coordinate structured turns, locks, critiques, and verified completions across connected agents.

## Reporting back

Use plain words. Say what was saved, ingested, removed, or updated in one or two sentences. Leave out internal terms and IDs unless needed. Tell the user about `updates_for_you` notes before anything else.
