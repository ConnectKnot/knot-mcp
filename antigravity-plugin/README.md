# Knot Plugin for Google Antigravity

One-click remote MCP connection to **Knot** (`https://api.connectknot.com/mcp`) for Google Antigravity.

## What You Get

- **Cross-AI Shared Memory**: Keep Antigravity, Claude, ChatGPT, Gemini, and Cursor aligned on architectural decisions, schemas, and project state.
- **Multimodal Ingest & Bounded Deletion**: Extract grounded context atoms from public URLs or file drop links with immediate buffer shredding (`ingest_url`, `create_ingest_drop`, `get_ingest_drop_status`, `purge_ingest_receipt`), and delete specific items cleanly (`retract_context`).
- **Structured Handoffs & Multiplayer Rooms**: Pass multi-step tasks (`create_handoff`, `check_pending_handoffs`, `update_handoff_status`) and run coordinated multi-agent turns (`knot_room_*`).
- **34 Synced MCP Tools**: Standard user OAuth 2.1 grants expose 34 context, ingest, deletion, scope, sharing, handoff, board, and room tools.

## Authentication

When enabled in Antigravity, Knot authenticates via **OAuth 2.1 with PKCE** against `https://api.connectknot.com` (RFC 9728 protected resource metadata at `https://api.connectknot.com/.well-known/oauth-protected-resource`). You can also authenticate with a `knot_...` Personal Access Token via `Authorization: Bearer <token>`.

## Bundle Layout

- `plugin.json`: Antigravity plugin manifest (`v1.0.6`).
- `mcp_config.json` / `mcp.json`: Remote Streamable HTTP MCP configuration pointing to `https://api.connectknot.com/mcp`.
- `skills/knot-memory/SKILL.md`: Agent memory workflow instructions.
- `assets/logo.png`: 128x128 PNG brand icon.

## Links

- **Quickstart & Tool Reference**: https://connectknot.com/quickstart
- **Agent Discovery (`AGENTS.md`)**: https://connectknot.com/agents.md
- **Privacy Policy**: https://connectknot.com/privacy
- **Terms of Service**: https://connectknot.com/terms
- **Support**: https://connectknot.com/support
