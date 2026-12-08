# Claude Connectors Directory Submission - Detail Card Copy

Submit at: `https://claude.ai/directory/manage`

## Portal Detail Card Fields

| Field | Limit | Value | Length |
| :--- | :--- | :--- | :--- |
| **Name** | `<= 100` chars | `Knot` | `4` chars |
| **Tagline** | `<= 55` chars | `One current version of memory for every AI you use.` | `51` chars |
| **Description** | `<= 2,000` chars | See verbatim block below | `626` chars |
| **Remote MCP Endpoint** | HTTPS URI | `https://api.connectknot.com/mcp` | - |
| **Transport** | N/A | `streamable-http` | - |
| **Authentication** | N/A | OAuth 2.1 with PKCE & Dynamic Client Registration | - |
| **Suggested Categories** | N/A | `Productivity`, `Developer Tools` | - |
| **Documentation URL** | HTTPS URI | `https://connectknot.com/quickstart` | - |
| **Agent Instructions URL** | HTTPS URI | `https://connectknot.com/agents.md` | - |
| **Privacy Policy URL** | HTTPS URI | `https://connectknot.com/privacy` | - |
| **Terms of Service URL** | HTTPS URI | `https://connectknot.com/terms` | - |
| **Support URL** | HTTPS URI | `https://connectknot.com/support` (`support@connectknot.com`) | - |
| **Primary Brand Icon (`512x512` PNG)** | PNG | `https://api.connectknot.com/api/brand/knot-icon.png` | `78,387` bytes |
| **Medium Brand Icon (`128x128` PNG)** | PNG | `https://api.connectknot.com/favicon.png` (and `https://connectknot.com/favicon.png`) | `13,806` bytes |
| **Fallback Compact Icon (`64x64` PNG < 5KB)** | PNG | `https://api.connectknot.com/api/brand/knot-icon-64.png` | `3,590` bytes |

---

## Verbatim Copy Blocks

### Name (`4` / `100` chars)
```text
Knot
```

### Tagline (`51` / `55` chars)
```text
One current version of memory for every AI you use.
```

### Description (`626` / `2,000` chars)
```text
Knot is one shared brain for all your AIs. Connect Claude, ChatGPT, Gemini, Cursor, and more through a single OAuth login, and every agent reads and saves the same decisions, preferences, and project context. Knot keeps one current version with what changed, when, and who wrote it. Agents catch up at session start, save updated decisions, extract grounded facts from URLs or uploaded files (then immediately shred source buffers), delete specific items on request, pass tasks as handoffs, and reach only the workspaces your grant allows. Encryption, retention, and model-training details are in the published Privacy Policy.
```

---

## Tool Surface & Annotation Verification (`v1.0.6`)

- **Standard User Grant Surface:** `34` tools (`title`, `readOnlyHint`, `destructiveHint`, and `openWorldHint` explicitly declared on all 34; zero write parameters on `readOnlyHint: true` tools).
  - **`destructiveHint: true` (`3` standard tools):** `retract_context` (bounded permanent item removal, max 20 explicit IDs/refs), `purge_ingest_receipt` (retracts items from a specific ingest receipt), `knot_room_control` (can archive rooms or revoke guest invites).
  - **`openWorldHint: true` (`4` standard tools):** `knot_share_project`, `ingest_url`, `knot_room_create`, `knot_room_control`.
  - **Idempotent (`idempotentHint: true`):** `propose_context`, `batch_propose_context`, `sync_context_snapshot`, `knot_set_active_scope`, `retract_context`, `purge_ingest_receipt`.
  - **Optional Skill Bundle:** [`skills/knot-memory/SKILL.md`](./skills/knot-memory/SKILL.md)
- **Gated Developer Surface:** `3` developer-admin tools (`knot_provision_developer_app`, `knot_list_developer_apps`, `knot_rotate_developer_credential`) are gated behind the opt-in `knot:developer` OAuth scope and are not advertised on standard user grants.

## Domain Verification & Reviewer Inputs (At Portal Entry)

- **Optional Domain Verification Route:** `https://api.connectknot.com/.well-known/anthropic-domain-verification.txt` (pre-wired to `ANTHROPIC_DOMAIN_VERIFICATION_TOKEN`).
- **Reviewer Test Account:** Populated Comp-Pro email + password account (no OTP/2FA gate) for Anthropic directory reviewers.
- **Screenshots / Demo Media:** Portal-requested screenshots or walkthrough clip (`https://connectknot.com/demo`) if prompted.
