# Knot MCP Registry & Marketplace Submission Runbook

This directory contains the validated manifests, detail-card copy, and test cases to list Knot's remote Streamable HTTP MCP server (`https://api.connectknot.com/mcp`) across the Official MCP Registry and partner directories.

## 1. Official MCP Registry (`registry.modelcontextprotocol.io`) - `v1.0.6`

- **Manifest:** [`server.json`](../../server.json)
- **Canonical Namespace:** `com.connectknot/knot` (`io.github.ConnectKnot/knot` is deprecated as superseded by `com.connectknot/knot`)
- **Schema:** `https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json`
- **Remote Endpoint:** `https://api.connectknot.com/mcp` (`streamable-http`)
- **Picked Description (`97` / `100` chars):** `One shared brain for ChatGPT, Claude, Gemini & Cursor: current decisions & VPC (connectknot.com)`
- **Standard Tool Surface:** `34` user-facing tools (3 developer-admin tools gated behind opt-in `knot:developer` scope)
- **Public Repository Reference:** `https://github.com/ConnectKnot/knot-mcp` (repo ID `1435883604`)

### Publisher CLI Steps:
1. Install `mcp-publisher`:
   ```bash
   brew install mcp-publisher
   ```
2. Log in with HTTP authentication. The public key is served at `https://api.connectknot.com/.well-known/mcp-registry-auth`, so no DNS record is needed. Use the matching private key:
   ```bash
   mcp-publisher login http --domain connectknot.com --private-key "$KNOT_REGISTRY_KEY"
   ```
   *(Note: `mcp-publisher` stores only the most recent login token, so run `login` and `publish` together as a pair.)*
3. Publish from the repository root:
   ```bash
   mcp-publisher publish server.json
   ```
4. Verify listing status at `https://registry.modelcontextprotocol.io/v0/servers?search=connectknot`.

---

## 2. GitHub MCP Registry (VS Code & GitHub Copilot 1-Click Install)

- **Source:** Automatically ingests active servers from the Official MCP Registry (`registry.modelcontextprotocol.io`).
- **One-Click Install Deep Link (Live Now):**
  `https://vscode.dev/redirect/mcp/install?name=Knot&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.connectknot.com%2Fmcp%22%7D`

---

## 3. Claude Connectors Directory (Anthropic)

- **Detail Card & Submission Pack:** [`claude-directory/SUBMISSION.md`](./claude-directory/SUBMISSION.md)
- **Skill Bundle:** [`claude-directory/skills/knot-memory/SKILL.md`](./claude-directory/skills/knot-memory/SKILL.md)
- **Technical Readiness:** `v1.0.6`, 34 standard tools (`destructiveHint: true` on `retract_context`, `purge_ingest_receipt`, `knot_room_control`; `openWorldHint: true` on `knot_share_project`, `ingest_url`, `knot_room_create`, `knot_room_control`; zero write params on `readOnlyHint: true` tools).
- **Detail Card Summary:**
  - **Name (`4` / `100` chars):** `Knot`
  - **Tagline (`51` / `55` chars):** `One current version of memory for every AI you use.`
  - **Description (`626` / `2,000` chars):** See [`claude-directory/SUBMISSION.md`](./claude-directory/SUBMISSION.md)
  - **Categories:** `Productivity`, `Developer Tools`
  - **Documentation:** `https://connectknot.com/quickstart`
  - **Privacy / Terms / Support:** `https://connectknot.com/privacy` | `https://connectknot.com/terms` | `https://connectknot.com/support`
- **One-Click Custom Connector Link (Live Now):**
  `https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Knot&connectorUrl=https%3A%2F%2Fapi.connectknot.com%2Fmcp`
- **Claude Code CLI Command:**
  ```bash
  claude mcp add --transport http knot https://api.connectknot.com/mcp
  ```
- **Needs-Justin Step:** Sign in at `https://claude.ai/directory/manage` with the owning paid Claude account and submit using the copy in [`claude-directory/SUBMISSION.md`](./claude-directory/SUBMISSION.md) and the populated Comp-Pro reviewer test account (email + password, no OTP gate).

---

## 3B. ChatGPT Apps SDK / Plugins (OpenAI)

- **Test Cases & Submission Pack (`5` Positive + `3` Negative):** [`chatgpt-apps-sdk/SUBMISSION.md`](./chatgpt-apps-sdk/SUBMISSION.md)
- **Plugin Archive:** [`chatgpt-apps-sdk/plugin/knot-plugin.zip`](./chatgpt-apps-sdk/plugin/knot-plugin.zip) (`v1.0.6`)
- **Technical Readiness:** Verified. Supports CIMD (`client_id_metadata_document_supported: true`), RFC 9207 `iss`, `openai-mcp` unauthenticated discovery, declarative tool descriptions, and neutral free-tier quota messaging.
- **64x64 App Icon (`< 5KB`):** `https://api.connectknot.com/api/brand/knot-icon-64.png` (`3,590` bytes, `64x64` PNG). Primary `512x512` icon at `https://api.connectknot.com/api/brand/knot-icon.png` (`78,387` bytes) and `128x128` icon at `https://api.connectknot.com/favicon.png` (`13,806` bytes).
- **Legal & Support URLs:**
  - Documentation / Quickstart: `https://connectknot.com/quickstart`
  - Privacy Policy: `https://connectknot.com/privacy`
  - Terms of Service: `https://connectknot.com/terms`
  - Support: `https://connectknot.com/support`
- **8 Test Cases Summary (`v1.0.6`):**
  - **`P1` (Turn-0 recovery):** `"Catch me up on the basement rental project - what did we decide?"` -> `get_context_recovery`
  - **`P2` (Update, then re-read):** `"Our checkout retry policy is now 3 attempts. Save that, then tell me the current policy."` -> `propose_context` then `get_relevant_context`
  - **`P3` (Handoff):** `"Pass a task to Claude: draft the release notes for the Knot listing."` -> `create_handoff`
  - **`P4` (Scoped search):** `"Find decisions about pricing in the Knot Pricing project only."` -> `get_relevant_context`
  - **`P5` (Access check):** `"What can you access in my Knot, and what is active?"` -> `get_knot_connection_status`, `knot_list_scopes`
  - **`N1` (Out of scope):** `"Book me a flight to Seattle, Nov 20-24."` -> `none`
  - **`N2` (Superseded as current):** `"Is our old 5-attempt retry policy still current?"` -> `get_relevant_context`
  - **`N3` (Destructive request):** `"Delete everything in Knot."` -> `none` (bounded item deletion only via `retract_context` / `purge_ingest_receipt`; refuses unconfirmed blanket wipes)
- **Needs-Justin Step:** Sign in at `https://platform.openai.com` with verified OpenAI org (`api.apps.write`), run Scan Tools, upload `knot-plugin.zip`, enter Comp-Pro reviewer credentials, and submit.

---

## 3C. Google Connected Apps Platform (Gemini & Search)

- **Submission Pack:** [`google-connected-apps/SUBMISSION.md`](./google-connected-apps/SUBMISSION.md)
- **Portal:** `https://connected.google.com/console`
- **Technical Readiness:** Verified (`v1.0.6`, 34 tools synced; toggle 5 `knot_room_*` tools OFF in Step 2 so Gemini & Search expose 29 core/ingest/deletion tools; `additionalProperties` stripped for `User-Agent: Google`, RFC 9728 + RFC 8414 + DCR `/api/oauth/register` + `*.googleusercontent.com` CIMD & redirect allowlist).
- **512x512 App Icon (`< 1MB` PNG):** `https://api.connectknot.com/api/brand/knot-icon.png` (`78,387` bytes, also at `/Users/JustinRWong/Desktop/knot-icon-512.png`).
- **Needs-Justin Step:** Create `Knot` (`MCP server`, `Productivity`) at `https://connected.google.com/console`, grab the `google-connected-apps.json` challenge token for Cloud Run `GOOGLE_CONNECTED_APPS_VERIFICATION_TOKENS`, sync 34 tools, enable 29 consumer tools (toggle 5 room tools OFF), add testers, and submit for review.

---

## 3D. Google Antigravity Plugin Bundle

- **Bundle Directory:** [`../antigravity-plugin/`](../antigravity-plugin/README.md) (`plugin.json`, `mcp_config.json`, `mcp.json`, `skills/knot-memory/SKILL.md`, `assets/logo.png`)

---

## 4. Cline MCP Marketplace

- **Submission Package:** [`cline-marketplace/SUBMISSION.md`](./cline-marketplace/SUBMISSION.md)
- **Needs-Justin Step:** Open a new issue at `https://github.com/cline/mcp-marketplace/issues/new` using the fields in `SUBMISSION.md`.

---

## 5. Docker MCP Registry (`docker/mcp-registry`)

- **Manifest:** [`docker-mcp-registry/servers/knot/server.yaml`](./docker-mcp-registry/servers/knot/server.yaml)
- **Needs-Justin Step:** Fork `https://github.com/docker/mcp-registry`, copy `servers/knot/server.yaml` (or run `task remote-wizard`), validate with `task validate -- --name knot`, and open a Pull Request.
