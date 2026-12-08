# Google Connected Apps Platform (Gemini & Search) - Submission Pack

Submit at: `https://connected.google.com/console`
Documentation: `https://developers.google.com/connected-apps/gpc/perform-the-steps`

## 1. Create Connected App (Step 1)

| Field | Value | Notes |
| :--- | :--- | :--- |
| **Connected app name** | `Knot` | Used for display across Google products and `@Knot` mentions in Gemini. |
| **Category** | `Productivity` | Defines baseline capability requirements; cannot be changed after creation. |
| **Connection type** | `MCP server` | Cloud-hosted Streamable HTTP MCP server across web, Android, and iOS. |

---

## 2. Public App Details (`App details` -> `Get started`)

| Field | Constraint | Value |
| :--- | :--- | :--- |
| **Connected app name** | Display & `@` handle | `Knot` |
| **Icon** | `512x512` PNG, `< 1 MB` | `/Users/JustinRWong/Desktop/knot-icon-512.png` (or `https://api.connectknot.com/api/brand/knot-icon.png`, `78,387` bytes) |
| **Description** | Single sentence, `< 30` words | `Save and read one current version of your project decisions, preferences, and handoffs across Gemini, ChatGPT, Claude, and Cursor.` (`20` words) |
| **Terms of Service URL** | Public `https://` URI | `https://connectknot.com/terms` |
| **Policy URL (Privacy)** | Public `https://` URI | `https://connectknot.com/privacy` |
| **Website URL** | Public `https://` URI | `https://connectknot.com` |

### Verbatim Copy Blocks

#### Description (`20` / `30` words, single sentence)
```text
Save and read one current version of your project decisions, preferences, and handoffs across Gemini, ChatGPT, Claude, and Cursor.
```

#### Capabilities (Minimum 3 required; no leading numbers; one capability per entry)

- **Capability 1:**
  ```text
  Recover current project decisions and recent activity across your connected AI tools
  ```
- **Capability 2:**
  ```text
  Save new decisions, ingest facts from public URLs, and supersede outdated versions with change history
  ```
- **Capability 3:**
  ```text
  Pass structured task handoffs between Gemini, Claude, ChatGPT, and coding agents
  ```
- **Capability 4 (Optional):**
  ```text
  Search decisions and delete specific saved items within a project or shared workspace
  ```

#### Example Prompts (Minimum 3 required; >=2 starting with `@Knot`, >=1 mentioning `Knot` naturally in-sentence, no numbering or quotes)

- **Prompt 1 (Starts with `@Knot`):**
  ```text
  @Knot catch me up on the basement rental project and what we decided
  ```
- **Prompt 2 (Starts with `@Knot`):**
  ```text
  @Knot save a decision that our checkout retry policy is now 3 attempts
  ```
- **Prompt 3 (Mentions `Knot` naturally without starting with `@Knot`):**
  ```text
  Check my pending handoffs in Knot and tell me what needs attention
  ```

---

## 3. MCP Endpoint & Domain Verification (`MCP and tools setup` -> Step 1)

- **MCP server endpoint:**
  ```text
  https://api.connectknot.com/mcp
  ```
- **Domain Verification (`/.well-known/google-connected-apps`):**
  - Download `google-connected-apps.json` from the **Verify domain ownership** card in Google Connected Console.
  - Set `GOOGLE_CONNECTED_APPS_VERIFICATION_TOKENS` on Cloud Run (`knot-mcp-server`) so `HTTP 200 OK` (no redirects) is served at `https://api.connectknot.com/.well-known/google-connected-apps` and `https://connectknot.com/.well-known/google-connected-apps`:
    ```json
    {
      "verification_tokens": [
        "YOUR_VERIFICATION_TOKEN"
      ]
    }
    ```
  - Wired in [`artifacts/api-server/src/routes/domain-verification.ts`](../../../artifacts/api-server/src/routes/domain-verification.ts).

---

## 4. Access Credentials & Tool Sync

- **Does your server require authorization?** `Yes`
- **Authorization model:** `User-delegated (Authorization Code)`
- **OAuth server authentication method:** `Client ID metadata or Dynamic client registration (recommended)`
  - RFC 9728 Protected Resource Metadata: `https://api.connectknot.com/.well-known/oauth-protected-resource`
  - RFC 8414 Authorization Server Metadata: `https://api.connectknot.com/.well-known/oauth-authorization-server`
  - Dynamic Client Registration Endpoint: `https://api.connectknot.com/api/oauth/register`
  - Redirect URIs (`*.googleusercontent.com` and `*.google.com`) are pre-verified in [`VERIFIED_AI_REDIRECT_DOMAINS`](../../../artifacts/api-server/src/routes/oauth.ts) and CIMD cross-domain fallback.
- **Developer credential authentication:** `Authenticate via Pop up (recommended)` (or `Authenticate via Redirect` if popup is blocked).
- **Sync Tools:** Sign in with a standard Knot grant (without `knot:developer`) so the snapshot captures all **`34` standard user tools**.
  - Note: [`mcp.ts`](../../../artifacts/api-server/src/routes/mcp.ts) automatically strips `additionalProperties` from tool `inputSchema` payloads when `User-Agent` includes `Google`.

---

## 5. Availability & Tool Settings (Step 2 of `MCP and tools setup`)

- **Countries / regions:** All available regions (or US + primary markets)
- **Languages:** `en-US`
- **Products:** `Gemini` and `Search`
- **Tool Configuration (`29` enabled consumer tools / `5` room tools toggled OFF):**
  - **Enable these `29` tools:**
    - Memory & recovery: `get_context_recovery`, `get_relevant_context`, `get_shared_understanding`, `propose_context`, `batch_propose_context`, `retract_context`, `sync_context_snapshot`, `search_context`, `list_context`, `get_context`, `context_diff`
    - Activity & handoffs: `report_active_state`, `get_active_state`, `create_handoff`, `check_pending_handoffs`, `list_handoffs`, `update_handoff_status`
    - Scopes & sharing: `knot_list_scopes`, `knot_set_active_scope`, `knot_rename_project`, `knot_share_project`, `knot_list_members`, `knot_list_shared_updates`, `get_knot_connection_status`, `propose_board_card`
    - Multimodal ingest: `create_ingest_drop`, `get_ingest_drop_status`, `ingest_url`, `purge_ingest_receipt`
  - **Toggle OFF these `5` Knot Rooms tools** (multi-agent waiting rooms target IDE/CLI agents rather than request-response Gemini/Search chat):
    - `knot_room_create`, `knot_room_post`, `knot_room_read`, `knot_room_wait`, `knot_room_control`
  - **User confirmation required:**
    - **Checked (`true`)** on destructive/external-sharing tools: `retract_context`, `purge_ingest_receipt`, `knot_share_project`.
    - **Unchecked (`false`)** on all `readOnlyHint: true` tools and standard additive context saves.
  - **Additional context (`Locale`, `Approximate location`, `Precise location`):** Leave **unchecked** on all tools.

---

## 6. Testers & Review Submission

- **Manage Testers:** Add `@gmail.com` test accounts (including `justin.wong26@gmail.com`) under **Test your app -> Add testers**. Wait up to 10 minutes for propagation, then verify in Gemini (`Settings & help -> Connected apps` and `@Knot` in chat).
- **Reviewer Test Account:** Provide the populated Comp-Pro email + password Knot test account (2FA/OTP disabled) so Google QA reviewers can test end-to-end tool execution.
