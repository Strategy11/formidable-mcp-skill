# Formidable MCP Adapter: Protocol, Setup & Abilities

Read this when: you need to connect to, configure, or call the Formidable Forms MCP adapter — protocol/session details, the wp-cli stdio bridge, the full abilities catalog, error solutions, or the access policy governing MCP vs REST.

## Access policy (mandatory)

- **Use the Formidable MCP exclusively for ALL operations** — creates, updates, deletes, and normal reads. **Never fall back to the Formidable REST API** (`/wp-json/frm/v3/` current or `/wp-json/frm/v2/` legacy endpoints). MCP is the intended abstraction layer; REST fallbacks circumvent its validation and permission model.
- If your client supports command deny rules, use them to block direct Formidable REST requests. For example, Claude Code can put rules like these in `.claude/settings.json`:
  ```json
  "deny": [
    "Bash(curl * /wp-json/frm*)",
    "Bash(curl * /wp-json/)"
  ]
  ```
  This is Claude Code permission syntax, not Codex configuration. In every client, follow the MCP-only rule above regardless of whether equivalent command rules are available.
- **Never write to the database directly.** MCP abilities handle validation, serialization, and cache clearing; raw writes bypass all three. When an MCP call fails, investigate the error rather than working around it.
- If an MCP tool isn't exposing its abilities, **diagnose the MCP configuration** rather than routing around it (don't install packages manually, don't switch to REST, don't script direct DB writes). Workarounds mask the real problem and don't persist to future sessions.
- For verifying WordPress admin state programmatically, prefer MCP abilities (`list-forms`, `get-form`, etc.) over browser-based admin-page authentication — MCP bypasses the login redirect entirely.
- If MCP endpoints are unavailable or undocumented for a task, ask the user rather than switching to REST.

## Protocol overview

- **Protocol:** MCP over JSON-RPC 2.0
- **Protocol version:** `2025-11-25` — what the adapter reports from `initialize` (`serverInfo` there also names the build, e.g. `Formidable MCP Server v1.18`). It answers with its own version regardless of what the client sends, so a stale value in a client's request is tolerated rather than rejected
- **Transports:** HTTP POST (REST-routed MCP endpoint) or stdio via WP-CLI
- **Content-Type:** `application/json`
- **Session management (HTTP):** header-based (`mcp-session-id`); sessions expire after inactivity
- **Abilities:** registered via the WordPress Abilities API, namespaced `formidable-forms/<action>`, each marked `mcp.public => true` and `show_in_rest => true`

## Connecting: credentials go in a file, never in the chat

Before the first call, the site URL and credentials must be somewhere the tooling can read them: a `frm-mcp.env` file. **The recommended way to get one is Formidable's own download** — WP Admin → **Formidable → Settings → MCP** → turn on **Enable the Formidable MCP server** → **Download frm-mcp.env**. The file comes finished, with a fresh application password that only works on the Formidable MCP endpoint (see § "Scoped connection-file passwords"). On a Formidable version without that button, the site owner creates an application password by hand and fills in `frm-mcp.env.example` instead (§ "Creating an application password").

The helpers look for the file in this order, first match wins:

1. `$FRM_MCP_ENV`, if set
2. `frm-mcp.env` next to the installed `scripts/frm-mcp` — **the default location.** Keep the file beside the current helper after a plugin update.

Credentials stay out of version control, off the command line, and out of permission prompts — the helper reads them at call time instead.

### Moving a downloaded file into place

The setup prompt on Formidable's settings screen asks the assistant to do this step, and it is the one time an assistant handles the credential file. Move it; never read it:

```bash
f=$(ls -t ~/Downloads/frm-mcp*.env 2>/dev/null | head -1)    # browsers rename repeats: "frm-mcp (1).env"
scripts_dir="/path/to/installed/skill/scripts"
mv "$f" "$scripts_dir/frm-mcp.env" && chmod 600 "$scripts_dir/frm-mcp.env"
```

Use the actual installed `scripts/` path for `scripts_dir`, then run `scripts/frm-mcp-setup`. If no file matches, say so and ask the user to download it again — don't search further afield or ask for the values. Replacing an existing `frm-mcp.env` is expected (each download is a new password); once the new one connects, remind the user they can revoke the older files under **Manage connection files**. On macOS the terminal may need permission to read Downloads the first time; in Codex the move writes outside the workspace and needs approval to run outside the sandbox.

**Never ask the user to paste credentials into the conversation, and never type them into a command.** An application password sent to an AI assistant is in the transcript, in the model provider's logs, and potentially in a permission prompt or shell history — it must be rotated afterward, so treat pasted credentials as burned. This applies to every route to the same secret:

- **Do:** point the user at **Download frm-mcp.env** (or, on older versions, the template they fill in themselves); move a downloaded file into place as above without opening it; then just call `frm-mcp` and let it pick the values up. If a call fails on auth, report the failure and ask them to re-check the file — do not offer to take the password "just this once".
- **Don't:** ask "what's your application password?"; don't offer to write `frm-mcp.env` for them from values they supply in chat; don't put credentials in an inline `-u "user:password"` curl command, a `SITE_URL=… APPLICATION_PASSWORD=… frm-mcp …` prefix, or an `export` the user is told to run; don't echo, `cat`, or otherwise read the contents of `frm-mcp.env` back — checking that the file exists is enough.
- If the user pastes a credential anyway, don't repeat it in your replies, and tell them plainly that it should be revoked — **Formidable → Settings → MCP → Manage connection files → Revoke** for a downloaded file, **Users → Profile → Application Passwords** for one made by hand — and replaced with a fresh download.

The same rule covers the WP-CLI transport: it needs no password at all, so if the user has shell access to the WordPress host, prefer it.

## Choosing a transport

| Transport | Use when | Needs |
|---|---|---|
| **HTTP endpoint (curl)** | You do NOT have shell access to the WordPress server — remote/production sites, shared hosting. **The most common case.** | A downloaded `frm-mcp.env` (or a hand-made application password) for an admin user; nothing but curl (+ jq) locally |
| **WP-CLI stdio bridge** | You have a shell on the machine hosting WordPress (typical for local dev sites) | wp-cli and filesystem access to the install |

Both transports expose identical abilities and accept identical `tools/call` bodies — every `ability_name`/`parameters` example in this skill's references works verbatim on either transport. Only the wrapping differs: HTTP needs Basic Auth + a session header; stdio needs neither.

## Transport 1: WP-CLI stdio bridge (server shell access)

Run the adapter as a local stdio MCP server through WP-CLI — no HTTP auth or session headers needed.

### MCP client config

Any MCP client that can launch a stdio server works. The `wp` command and arguments are the same; the configuration format differs by client. For clients using JSON with an `mcpServers` key:

```json
{
  "mcpServers": {
    "formidable": {
      "type": "stdio",
      "command": "wp",
      "args": [
        "--path=/path/to/wordpress",
        "mcp-adapter",
        "serve",
        "--server=formidable-mcp",
        "--user=1"
      ],
      "env": {}
    }
  }
}
```

Codex uses TOML instead — `~/.codex/config.toml`, or `.codex/config.toml` in a trusted project (or run `codex mcp add formidable -- wp --path=... mcp-adapter serve --server=formidable-mcp --user=1`):

```toml
[mcp_servers.formidable]
command = "wp"
args = ["--path=/absolute/path/to/wordpress", "mcp-adapter", "serve", "--server=formidable-mcp", "--user=1"]
```

Check the connection with `codex mcp list`, or `/mcp` inside a session.

| Client | Config file | Wrapper key |
|---|---|---|
| Claude Code | `.mcp.json` in the project root (or add it with `claude mcp add --scope project`) | `mcpServers` |
| Claude Desktop | `claude_desktop_config.json` — macOS `~/Library/Application Support/Claude/`, Windows `%APPDATA%\Claude\` | `mcpServers` |
| Codex | `~/.codex/config.toml`, or `.codex/config.toml` in a trusted project (or add it with `codex mcp add`) | `[mcp_servers.formidable]` (TOML) |
| Cursor | `.cursor/mcp.json` in the project, or `~/.cursor/mcp.json` globally | `mcpServers` |
| VS Code (agent mode) | `.vscode/mcp.json` | `servers` |
| Anything else | see that client's MCP documentation | usually `mcpServers` |

Locations move between releases — if one doesn't match what you see, the client's own MCP docs are authoritative. After saving, restart or reload the client so it launches the server, then confirm it appears in the client's MCP server list (`/mcp` in Claude Code or Codex; `codex mcp list` from a terminal).

Key points:
- `--path` — absolute path to the WordPress install root
- `--server=formidable-mcp` — the registered MCP server name
- `--user=1` — WordPress user ID to run as (an admin, for permission callbacks)
- Use the full path to the `wp` binary if it isn't on PATH (e.g., a Homebrew install)

### Ad-hoc CLI usage (piped JSON-RPC)

Pipe newline-delimited JSON-RPC requests via stdin; responses come back on stdout, one per line:

```bash
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"claude","version":"1.0"}}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"mcp-adapter-execute-ability","arguments":{"ability_name":"formidable-forms/list-forms","parameters":{}}}}' \
  | wp --path="/path/to/wordpress" mcp-adapter serve --server=formidable-mcp --user=1 2>/dev/null \
  | grep '^{' | tail -1 | jq '.'
```

- Multiple requests can be piped in one command; use `tail -N` to grab the last N responses
- **`grep '^{'` is not optional.** PHP notices and wp-cli's own deprecation warnings interleave with the responses on **stdout** — under PHP's CLI SAPI `display_errors` writes there, so `2>/dev/null` alone does not protect the stream. Verified against wp-cli on PHP 8.5: a `Deprecated: WP_CLI\Runner::get_subcommand_suggestion()...` line arrived between the request and the first response, and any whole-stream `jq` failed on it. Filtering to lines that start with `{` leaves exactly the JSON-RPC responses
- One JSON object per line, in request order, so `select(.id==N)` picks a specific response out of a batch
- Extract data: `.result.structuredContent.data`, or parse `.result.content[0].text` as a JSON string

## Transport 2: HTTP endpoint (curl)

**Endpoint:** `https://your-site.local/wp-json/mcp/formidable-mcp`

**Authentication:** HTTP Basic Auth with a WordPress username and an application password, supplied by `frm-mcp.env` rather than typed into a command (see "Connecting" above). In the raw curl examples throughout this skill, `-u "USERNAME:APPLICATION_PASSWORD"` is a placeholder showing where the header comes from — run the calls through `scripts/frm-mcp` instead of substituting real values into them.

### Scoped connection-file passwords

A password created by **Download frm-mcp.env** is restricted by Formidable, on top of the user's normal capabilities:

- **REST only** — it is rejected on XML-RPC and other transports.
- **Only the `/mcp/formidable-mcp` route** — any other REST route, including `/wp/v2/*` and the Formidable REST API, returns `403 frm_mcp_skill_scope`.
- **Only these JSON-RPC methods:** `initialize`, `notifications/initialized`, `ping`, `tools/list`, and `tools/call` for `mcp-adapter-execute-ability` / `mcp-adapter-get-ability-info` with a Formidable ability (category `formidable-forms`). **`mcp-adapter-discover-abilities` is blocked**, as are other plugins' abilities (e.g. `core/get-site-info`), `resources/*` and `prompts/*` — all `403 frm_mcp_skill_scope`. `tools/list` still lists `mcp-adapter-discover-abilities`, so its presence there doesn't mean it can be called. A JSON-RPC batch is rejected whole if any one item is out of scope.

`scripts/frm-mcp` and `frm-mcp-setup` only send `initialize` and `execute-ability`, so they work unchanged. To look up an ability's schema with a scoped password, call `mcp-adapter-get-ability-info` with its name from § "Abilities catalog" rather than discovering it.

Each download creates a new password and leaves the old ones working. The settings screen lists them under **Manage connection files**, with when each was last used, and revokes them one at a time. They keep working as ordinary application passwords if Formidable is deactivated — so revoke them first.

### Creating an application password (site owner, in the browser)

Only needed on a Formidable version without **Download frm-mcp.env** — the download does all of this and scopes the password too.

1. WP Admin → **Users → Profile** (of an **administrator** — the ability permission callbacks check real capabilities, so a low-role user's password will get 403s on most abilities)
2. Scroll to **Application Passwords**, enter a name (e.g. `formidable-mcp`), click **Add New Application Password**
3. Copy the generated password immediately (shown once)
4. Paste it straight into `scripts/frm-mcp.env` (copied from `frm-mcp.env.example`) as `APPLICATION_PASSWORD`, alongside `SITE_URL` and `WP_USERNAME`. Spaces in the password are fine — keep the quotes. Nothing else needs to see this value; it should not be pasted into a chat, a command, or a shell export.

Requirements & hosting gotchas:

- **WordPress requires HTTPS** for application passwords by default (local `.local`/`.test` environments are exempted as "local"). If the Application Passwords section is missing from the profile screen, the site is plain HTTP on a non-local host.
- **Self-signed certs** (Local by Flywheel, Laravel Valet, DDEV, etc.): trust the environment's local CA rather than disabling verification — Local has "Trust" beside the site's SSL entry, Valet has `valet trust`, DDEV has `mkcert -install`. Failing that, point curl at the certificate with `--cacert /path/to/local-ca.pem`. Reach for `-k` only as a temporary local workaround, never against a remote site.
- **Some hosts strip the `Authorization` header** before it reaches PHP (common on Apache CGI/FastCGI). Symptom: valid credentials always return `401`/`rest_not_logged_in`. Fix in `.htaccess`: `SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1` (or `CGIPassAuth On` on Apache 2.4.13+).
- The MCP adapter ships with Formidable Lite and runs only while **Formidable → Settings → MCP → Enable the Formidable MCP server** is on; it needs WordPress 6.9+ (the Abilities API) and PHP 7.4+. Formidable versions without that settings section get the adapter from the Formidable Forms API add-on instead. If `/wp-json/mcp/formidable-mcp` 404s, check the toggle (the screen says why the server isn't running when something blocks it) and that permalinks aren't set to "Plain".

### Step 1 — Point the helper at the site (once per machine)

Put a downloaded `frm-mcp.env` at `scripts/frm-mcp.env` (§ "Moving a downloaded file into place"), or copy `scripts/frm-mcp.env.example` there and fill in `SITE_URL`, `WP_USERNAME`, and `APPLICATION_PASSWORD`. That is the whole connection setup — see "Connecting" above for why the values belong in the file and nowhere else.

### Step 2 — Make calls through the bundled helper

Sessions expire after inactivity, and hand-rolling every curl call is error-prone. **This skill ships a ready-to-use wrapper at `scripts/frm-mcp`** — it caches the session, auto-re-initializes on expiry, normalizes the response envelope, and takes the ability name plus a pretty-printed JSON body (YAML also accepted), so permission prompts stay readable:

```bash
./scripts/frm-mcp formidable-forms/list-forms
./scripts/frm-mcp formidable-forms/create-entry '{"form_id": "123", "456": "value"}'
```

The helper reads `SITE_URL`, `WP_USERNAME`, and `APPLICATION_PASSWORD` from `frm-mcp.env` (env vars of the same names override it, which is for CI and scripted use — don't put a real password in a command prefix). Secrets never appear on the command line, so they never show in permission prompts either. If your client gates shell commands behind per-call approval — Claude Code, for example — prefix-based allow rules pair well with this: permanently allow read-only calls (`frm-mcp formidable-forms/list-*`, `get-*`) while `create-*`/`update-*`/`delete-*` keep prompting. In Codex the default sandbox blocks network access, so `frm-mcp` has to run outside it — see `getting-started.md` § "Running `frm-mcp` from inside Codex".

### Under the hood — the session protocol

The helper handles this for you; you need it only when debugging or when writing your own client.

A session is opened by `initialize`, and **the session ID comes back in the `mcp-session-id` HTTP response header, not the JSON body**:

```bash
curl -s -i -X POST "$SITE_URL/wp-json/mcp/formidable-mcp" \
  -H "Content-Type: application/json" \
  -u "$WP_USERNAME:$APPLICATION_PASSWORD" \
  -d '{
    "jsonrpc": "2.0",
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {"name": "claude", "version": "1.0"}
    },
    "id": 1
  }' 2>&1 | grep "mcp-session-id" | cut -d' ' -f2 | tr -d '\r'
```

Every subsequent call carries it as a header:

```
-H "Mcp-Session-Id: {session-id-from-initialize}"
```

The equivalent inline recipe, if you can't use the bundled file (it is the same logic). Note that it too takes credentials from the environment rather than embedding them:

```bash
#!/bin/bash
# mcp.sh — usage: ./mcp.sh <ability-name> '<json-parameters>'
# e.g.:    ./mcp.sh formidable-forms/list-forms '{}'
set -euo pipefail
DIR="$(cd "$(dirname "$0")" && pwd)"
[ -f "$DIR/frm-mcp.env" ] && . "$DIR/frm-mcp.env"   # SITE_URL, WP_USERNAME, APPLICATION_PASSWORD
URL="${SITE_URL%/}/wp-json/mcp/formidable-mcp"
AUTH="$WP_USERNAME:$APPLICATION_PASSWORD"
SESSION_FILE="$DIR/.mcp-session"

init_session() {
  curl -s -i -X POST "$URL" \
    -H "Content-Type: application/json" \
    -u "$AUTH" \
    -d '{"jsonrpc":"2.0","method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"claude","version":"1.0"}},"id":1}' \
    2>/dev/null | grep -i "mcp-session-id" | head -1 | cut -d' ' -f2 | tr -d '\r' > "$SESSION_FILE"
}

call() {
  local ability="$1" params="$2" body
  body=$(jq -n --arg a "$ability" --argjson p "$params" \
    '{jsonrpc:"2.0",method:"tools/call",params:{name:"mcp-adapter-execute-ability",arguments:{ability_name:$a,parameters:$p}},id:2}')
  curl -s -X POST "$URL" \
    -H "Content-Type: application/json" \
    -H "Mcp-Session-Id: $(cat "$SESSION_FILE" 2>/dev/null || true)" \
    -u "$AUTH" -d "$body" 2>/dev/null
}

ability="$1"; params="${2:-{\}}"
out=$(call "$ability" "$params")
if echo "$out" | grep -qiE 'session not found|Missing Mcp-Session-Id|Invalid or expired'; then
  init_session
  out=$(call "$ability" "$params")
fi
echo "$out" | jq '.result.structuredContent // (.result.content[0].text | fromjson?) // .result'
# NOTE the parentheses close BEFORE the final `// .result`. Written as
# `(... | fromjson? // .result)`, jq binds the alternative inside the pipe, so on
# non-JSON text (e.g. validation errors: `Ability "…" has invalid input`) it tries
# to index the string with "result" and errors out instead of printing the envelope.
```

Notes: fill in `URL` and `AUTH`. Output is the normalized `{success, data, error}` object, so calls read like `./mcp.sh formidable-forms/create-field '{"form_id":"123","type":"text","name":"My Field"}' | jq '.data.id'`. Keep `.mcp-session` out of version control.

**zsh users — never `echo "$json" | jq`.** zsh's builtin `echo` interprets backslash escapes, so JSON containing `\"` or `\n` sequences (any response carrying HTML content) gets corrupted and jq fails with `Invalid string: control characters ... must be escaped` — *after* the API call already succeeded, which reads like a phantom failure and invites a duplicate retry. Capture responses to a file and run `jq ... file.json`, or use `printf '%s\n' "$json" | jq`. (The bundled `scripts/frm-mcp` helper is unaffected — it runs under bash, whose `echo` doesn't interpret escapes.)

## Adapter tools

The MCP server exposes three generic tools; all Formidable operations go through them.

### 1. `mcp-adapter-discover-abilities`
Lists all registered WordPress abilities.
- **Input:** empty object
- **Output:** an object wrapping the list — `{"abilities": [{name, label, description}, …]}` — not a bare array
- **Blocked for scoped passwords** from **Download frm-mcp.env** (`403 frm_mcp_skill_scope`) — use the stdio bridge or the catalog below with `get-ability-info` instead
- Abilities from **other plugins** appear here too (a site with WP Mail SMTP returns `wp-mail-smtp/get-debug-events` alongside the Formidable ones). Filter on the `formidable-forms/` prefix rather than assuming everything returned belongs to Formidable

### 2. `mcp-adapter-get-ability-info`
Get detailed info about one ability, including schemas.
- **Input:** `ability_name` (required), e.g. `"formidable-forms/create-form"`
- **Output:** ability info with `input_schema`, `output_schema`, metadata

### 3. `mcp-adapter-execute-ability`
Execute an ability.
- **Input:** `ability_name` (required) + `parameters` (object matching the ability's input_schema)
- **Output:**
  ```json
  {
    "success": boolean,
    "data": "<ability-return-value>",
    "error": "string (if success=false)"
  }
  ```

## 7.0 capability placement

Core MCP no longer requires the API add-on. Lite supplies forms, fields, entry list/get/delete, form actions, payment/subscription management, and style list/get/update. Pro supplies entry create/update, stats, applications, and style create/delete/assignment. Other abilities depend on the relevant add-ons. New settings often live in existing `options`/`field_options` objects rather than new abilities; see [advanced-settings.md](advanced-settings.md). There is no reviewed global-settings ability. Lite 7.1+ accepts top-level `editable` on update. Set `logged_in` at creation.

## Abilities catalog

All ability IDs are namespaced `formidable-forms/<action>`. Most `id`/`form_id` inputs accept either a numeric ID or an alphanumeric key (`form_key`, `item_key`, `field_key`).

### Forms
| Ability | Description | Notes |
|---|---|---|
| `get-ai-status` | Check setup readiness and obtain the settings URL (Lite 7.1+) | readonly |
| `list-forms` | List forms (id, form_key, name, description, status) — published and draft; trashed forms are excluded | readonly, idempotent |
| `get-form` | Get one form by id/form_key; return format array or html | readonly |
| `create-form` | Create a form with optional `fields[]` array; accepts `parent_form_id` for repeater child forms | not idempotent |
| `update-form` | Update name, description, status, top-level `editable` (7.1+), options, or `parent_form_id` | not idempotent |
| `delete-form` | Delete a form — **cascades: the form's entries are deleted with it** (verified) | destructive |

### Workflows (Workflows add-on)

See [workflows.md](workflows.md) for input formats, activation checks, and a complete approval/revision example. IDs in this domain are positive integers.

| Ability | Description | Notes |
|---|---|---|
| `get-workflow-schema` / `list-workflow-templates` | Discover installed steps, settings, and starter graphs | readonly |
| `list-workflows` / `get-workflow` | Read definitions, problems, and writable builder rows | readonly; requires `frm_edit_forms` |
| `create-workflow` / `update-workflow` | Create inactive by default or partially update a definition | builder rows in `steps`; activation can be refused |
| `delete-workflow` | Delete a definition and cancel its active runs | destructive |
| `list-workflow-runs` / `get-workflow-run` | Inspect run summaries without internal context or task tokens | readonly; requires `frm_view_entries` |

### Memberships (Memberships add-on)

See [memberships.md](memberships.md) for all inputs, level settings, role warnings and lifecycle boundaries. Requires active Pro, the add-on's abilities integration, shared MCP enabled, and a license not expired outside its grace period. IDs are numeric integers; collections page until an empty array (default 20, maximum 200).

| Abilities | Purpose and permissions |
|---|---|
| `list-membership-levels`, `get-membership-level`, `create-membership-level`, `update-membership-level`, `delete-membership-level` | Level configuration CRUD; `frm_change_settings`; deletion refuses referenced levels |
| `list-memberships`, `get-membership` | Membership lifecycle/payment reads; `frm_view_entries` |
| `list-membership-groups`, `get-membership-group` | Group owner/level/seat reads; `frm_view_entries` |
| `list-membership-gifts`, `get-membership-gift` | Gift/invitation reads; `frm_view_entries`; redemption codes excluded |

Only levels have write abilities. Enrollment, membership transitions, group changes and gift/invitation operations use their normal product workflows. Level `price` is a display amount in major currency units; payment actions determine actual charges.

### Bookings (Bookings add-on)

See [bookings.md](bookings.md) for all inputs, settings, replacement semantics, timezone rules and staff scope. Requires active Pro, the add-on's abilities integration, shared MCP enabled, and a license not expired outside its grace period. IDs are numeric integers; collections page until an empty array (default 20, maximum 200).

| Abilities | Purpose and boundaries |
|---|---|
| `list-booking-resources`, `get-booking-resource`, `create-booking-resource`, `update-booking-resource`, `delete-booking-resource` | Resource/staff CRUD; `settings` replaces the override map; resources with any booking history cannot be deleted |
| `list-booking-locations`, `get-booking-location`, `create-booking-location`, `update-booking-location`, `delete-booking-location` | Location CRUD |
| `list-booking-services`, `get-booking-service`, `create-booking-service`, `update-booking-service`, `delete-booking-service` | Service CRUD; `rate_minor` is integer hundredths |
| `get-booking-resource-hours`, `set-booking-resource-hours` | Read/replace the whole weekly schedule; `[]` closes the resource |
| `get-booking-resource-services`, `set-booking-resource-services` | Read/replace the complete service assignment set |
| `list-booking-time-off`, `get-booking-time-off`, `create-booking-time-off`, `update-booking-time-off`, `delete-booking-time-off` | Manual block CRUD; resource ID required; externally synced blocks are read-only |
| `get-booking-availability` | Picker-equivalent availability for a booking form and date; no reservation |
| `list-bookings`, `get-booking` | Staff-scoped booking reads only |
| `list-booking-waitlist`, `get-booking-waitlist-entry` | Staff-scoped waitlist reads only |

Catalogue, schedule and availability calls use the admin resource-management permission; booking/waitlist reads use the existing booking-view permission and staff scope. Calendar feed URLs/internal calendar identifiers are excluded. New resources start with a full open week; set intended hours before activating staged resources. There are no booking/waitlist mutation abilities in this add-on integration.

### Entries
| Ability | Description | Notes |
|---|---|---|
| `list-entries` | List submissions; supports form_id, paging, order, search, start_date/end_date | readonly |
| `mark-entry-spam` | Move a submitted parent entry to spam by ID or key (Lite 7.1+) | idempotent |
| `get-entry` | Get one entry by id/item_key. Also returns spam entries (`is_draft: 4`, meta HTML-escaped) | readonly |
| `create-entry` | Submit an entry; requires form_id + values keyed by field id/field_key | |
| `update-entry` | Update an entry's values (item_meta) | |
| `delete-entry` | Delete an entry | destructive |

### Fields
| Ability | Description | Notes |
|---|---|---|
| `list-fields` | List a form's fields (id, field_key, name, type, options); use to map values for create/update-entry | readonly |
| `create-field` | Add a field to an existing form; same field object as `create-form`'s inline `fields[]` | not idempotent |
| `update-field` | Update a field's name, options, or settings by field id — no `form_id` needed | not idempotent |
| `delete-field` | Delete a field by id | destructive |
| `get-stats` | Field statistics across entries. Types: `total`, `count`, `average`, `median`, `star`, `maximum`, `minimum`, `unique`, `deviation`. `field_id` accepts id, key, or comma-separated list | readonly, idempotent; requires Formidable Pro |

### Form Actions
| Ability | Description | Notes |
|---|---|---|
| `list-form-actions` | List a form's post-submission actions — `form_id`, `type`, `post_status`, `page`, `page_size` | readonly; `page_size` capped at 200, default 200 |
| `get-form-action` | Get single form action by id | readonly |
| `create-form-action` | Create a form action (email, webhook, etc.) | not idempotent |
| `update-form-action` | Update an existing form action | not idempotent |
| `delete-form-action` | Delete a form action | destructive |

### Styles
| Ability | Description | Notes |
|---|---|---|
| `list-styles` / `get-style` | Read styles | readonly |
| `create-style` / `update-style` | Manage styles | |
| `delete-style` | Delete a style | destructive |
| `assign-style-to-form` | Assign a style to a form | |

### Applications (Formidable Pro only)
| Ability | Description | Notes |
|---|---|---|
| `list-applications` | List all applications (id, name, form/view/page counts, dates) | readonly, idempotent |
| `get-application` | Get one application by id — same fields as the list | readonly, idempotent |
| `create-application` | Create an application | not idempotent |
| `add-item-to-application` | Add item to application | not idempotent |
| `remove-item-from-application` | Remove item from application | destructive |
| `list-application-items` | List all items in an application | readonly, idempotent |
| `delete-application` | Delete an application (requires application_id) | destructive |

### Coupons (requires Formidable Coupons v1.1 or later)

Requires Formidable Coupons **v1.1 or later**. If a coupon endpoint is unavailable, check whether the site is running an older version. See `coupons.md` for usage and assignment errors.

| Ability | Description | Notes |
|---|---|---|
| `list-coupons` | List coupons (id, name, code, amount, uses, dates, `allowed_form_ids`, computed status); supports paging, `order_by` (`id`/`name`/`date`/`modified`), `search` (name or code), `form_id` | readonly, idempotent |
| `get-coupon` | Get one coupon — **`id` accepts the numeric ID or the coupon code** | readonly, idempotent |
| `create-coupon` | Create a coupon; requires `name`, `code`, `amount`. **Also send `start` and `allowed_form_ids` or the coupon never applies** — see `coupons.md` and the active bug in `gotchas.md` | not idempotent |
| `update-coupon` | Update a coupon by ID or code; only keys sent are changed. `code`/`amount` are frozen once the coupon has been used | not idempotent |
| `delete-coupon` | Delete a coupon by ID or code; submitted entries keep their code | destructive |

### Landing Pages (requires the Formidable Landing Pages add-on)

Requires the Formidable Landing Pages add-on. If a landing-page endpoint is unavailable, check whether the add-on needs updating.

| Ability | Description | Notes |
|---|---|---|
| `list-landing-pages` | List the site's landing pages (id, form_id/form_key, slug, url, status, enabled, content, layout, background); supports paging, `status`, `order` | readonly, idempotent |
| `get-landing-page` | Get one by `form` (ID/key) or `id` (post ID); **404 when the form has none** — the way to ask whether a form has one | readonly, idempotent |
| `save-landing-page` | **The write to use.** Upserts the one landing page for a `form` — creates or updates, never duplicates. Returns `created` and `form_embed_injected` | idempotent |
| `update-landing-page` | Update by landing page `id`; cannot reassign the form. Prefer `save-landing-page` | not idempotent |
| `delete-landing-page` | Delete by `form` or `id`; hard-deletes and clears the form's toggle. `force: false` trashes instead | destructive |

### Views (requires Formidable Views plugin)
`list-views`, `get-view`, `create-view`, `update-view`, `delete-view`

### View Layouts (requires FrmAPIViewLayoutsController)
`list-view-layouts`, `get-view-layout`, `create-view-layout`, `update-view-layout`, `delete-view-layout`

### Payments (Lite core — always available, no add-on required)
Read/manage transaction records from whichever gateway add-on (Stripe/Square/PayPal) processed them. **No create/edit** — a payment is created by the gateway's own checkout flow, never via MCP. Full treatment — payment fields, gateway actions, and these records — is in `payments.md`.

| Ability | Description | Notes |
|---|---|---|
| `list-payments` | List payments — `form_id`, `status`, `page`, `page_size`, `order_by`, `order` | readonly, idempotent |
| `get-payment` | Get one payment by `id` | readonly |
| `delete-payment` | Delete a payment record | destructive |
| `refund-payment` | Refund a payment through its original gateway (dispatches on the payment's `paysys`: `stripe`/`square`/`paypal`) | destructive, not idempotent |

Payment object fields: `id`, `item_id`, `action_id`, `receipt_id`, `invoice_id`, `sub_id`, `amount`, `status`, `paysys`, `begin_date`, `expire_date`, `created_at`, `test`.

### Subscriptions (Lite core — always available, no add-on required)
Same shape as Payments, for recurring subscriptions. **No create/edit.**

| Ability | Description | Notes |
|---|---|---|
| `list-subscriptions` | List subscriptions — `form_id`, `status`, `page`, `page_size`, `order_by`, `order` | readonly, idempotent |
| `get-subscription` | Get one subscription by `id` | readonly |
| `delete-subscription` | Delete a subscription record | destructive |
| `cancel-subscription` | Cancel a subscription through its original gateway (dispatches on `paysys`) | destructive, not idempotent |

Subscription object fields: `id`, `item_id`, `action_id`, `sub_id`, `amount`, `first_amount`, `interval_count`, `time_interval`, `fail_count`, `end_count`, `next_bill_date`, `status`, `paysys`, `created_at`, `test`.

### Logs (requires the Logs add-on)
List, read, and delete debug logs. **No create/update** — logs are written by Formidable's own operation (webhook failures, add-on activity), never via MCP.

| Ability | Description | Notes |
|---|---|---|
| `list-logs` | List logs — `form_id`, `search`, `page`, `page_size`, `order` | readonly, idempotent |
| `get-log` | Get one log entry by `id`, with its content and every detail as separate fields | readonly |
| `delete-log` | Permanently delete a single log entry (bypasses trash). Returns the log as it was, plus `deleted: true` | destructive |

Log summary fields (`list-logs`): `id`, `title`, `entry_id`, `form_id`, `action` (the form action's **post ID**, not a type name; `0` when none), `code` (status code as a string, `""` when none), `date_created` (GMT).

`get-log` / `delete-log` add `content` (the logged response body) and `fields`, an object keyed the way the admin Log Details screen labels rows: `frm_url`, `frm_request`, `frm_code`, `frm_message`, `frm_entry`, `frm_action`, `frm_form`, and any others the logger stored. The add-on stores all of these in one PHP-serialized `frm_custom_fields` meta row; the ability expands it, and JSON values (`frm_request`, `frm_message` for JSON APIs) come back as decoded objects, so there is nothing to unserialize or `json_decode` client-side. `frm_message` can be a full HTML page for webhooks that return one — expect large payloads.

### Translations (requires the WPML compatibility add-on, with WPML itself active)
List and manage translations for every normally-translatable string in a form (labels, descriptions, choices, validation messages — form-level and field-level), backed by WPML's own String Translation tables. Full treatment is in `translations.md`.

| Ability | Description | Notes |
|---|---|---|
| `list-translatable-strings` | List every translatable string for a form — requires `form_id`, optional `search` | readonly, idempotent |
| `get-translation` | Get one string's translation in a given language — requires `string_id` + `language` | readonly |
| `create-translation` | Add a translation for a `string_id` + `language`; **errors if one already exists** (use `update-translation` instead) | not idempotent |
| `update-translation` | Update an existing translation for a `string_id` + `language`; **errors if none exists** (use `create-translation` instead) | not idempotent |
| `delete-translation` | Delete a single translation row by `translation_id` — deletes only that language's translation, not the source string or its other translations | destructive |

Two different IDs are in play here, and mixing them up is the most likely mistake:
- **`string_id`** — the id of the *source string* (a row in WPML's `icl_strings`), returned by `list-translatable-strings` as each item's `id`. Used by `get-translation`, `create-translation`, `update-translation`.
- **`translation_id`** — the id of one *specific translation* (a row in WPML's `icl_string_translations`), returned by `get-translation`/`create-translation`/`update-translation` as `translation_id` in their response. Used only by `delete-translation`. There is no bulk "delete all translations of this string" ability — that would require unregistering the source string entirely, which this ability set intentionally does not expose.

Typical sequence: `list-translatable-strings` (form_id) → pick a `string_id` → `get-translation` (string_id + language) to see the current value → `create-translation` or `update-translation` depending on whether one already exists → `delete-translation` (translation_id) if it needs removing later.

### Implementation details
- Each ability has an `input_schema`, `output_schema`, `execute_callback`, and `permission_callback`
- Permission callbacks enforce per-action capability checks (e.g., `can_create_entry`)
- In 7.0, core abilities are implemented by `FrmAbilities*Controller` in Lite and `FrmProAbilities*Controller` in Pro, using model helpers and their own schemas/permissions. Add-ons can have different adapters. Diagnose the installed ability implementation and reproduce through MCP; do not assume every executor delegates to a REST controller.
- Registered via hooks: categories (`register_categories`), abilities (`register_abilities`), wired into `wp_abilities_api_init`

## Common ability parameters

### create-form
- `name` (required): form name
- `description`: form description
- `status`: `"published"` | `"draft"` (default: published). `update-form` also accepts `trash`, and normalizes the WP-style value `publish` to `published`
- `logged_in`: boolean (default: false)
- `is_template`: boolean (default: false)
- `parent_form_id`: integer (default: 0)
- `editable`: boolean (default: false)
- `fields`: array of field objects (optional)

### Field object

```json
{
  "type": "text",                    // Required. See field types below
  "name": "Field Label",             // Field display name
  "description": "Help text",        // Optional field description
  "required": true,                  // Whether field must be filled
  "field_order": 1,                  // Display order (auto if omitted)
  "field_key": "custom_key",         // Unique identifier (auto-generated if omitted)
  "placeholder": "Type here...",     // Placeholder text
  "default_value": "Default text",   // Pre-filled value
  "options": [                       // For radio/checkbox/dropdown only
    "Option 1",
    "Option 2",
    "Option 3"
  ]
}
```

Two verified behaviors of inline `fields[]`:

- **`options` takes the same shapes as `create-field`.** Plain strings (`["Paris", "Lyon"]`) or `{label, value}` objects (`[{"label": "Paris", "value": "1"}]`) both work, and separate label/values set `separate_value` on the field automatically. Fields sent inline with `create-form` go through the same creation pipeline as fields added later with `create-field`, so there is no reason to split a form build into two calls.
- **Keys are derived from names, and are unique site-wide.** A field named "Full Name" gets `field_key: "full-name"`, and a form named "Volunteer Signup 2026" gets `form_key: "volunteer-signup-2026"` — the same `sanitize_title` rule the builder uses when you rename a form. Pass an explicit `field_key`/`form_key` to override. Because uniqueness spans the whole site rather than one form, a name that collides with an existing key is silently suffixed (`full-name` → `full-name2`). **Never assume you got the key you asked for** — read the keys back (`list-fields` or the create response) before writing entry payloads or view shortcodes, or `[full-name]` in your view will silently pull from a different form's field.

### list-entries parameters
- `form_id`: filter by form
- `page`: pagination (default: 1)
- `page_size`: results per page, **capped at 200** (see note below)
- `order_by`: sort field
- `search`: search query
- `start_date` / `end_date`: date range filtering
- `is_draft`: 0 = submitted only, 1 = drafts only; **drafts are included when omitted**. Lite 7.1+ accepts 4 for spam only. See `entries-and-views.md` § "Spam entries"

### The 200-per-page cap

Every paginated `list-*` ability caps `page_size` at 200 per call — `list-entries`, `list-forms`, `list-payments`, `list-subscriptions`, and `list-form-actions` all clamp a requested `page_size` down to 200 (silently, not an error) and default to 200 or less if `page_size` is omitted. To read more than 200 rows total, increment `page` and keep calling rather than requesting a bigger `page_size`. Only `list-entries`/`list-payments`/`list-subscriptions` describe the cap in their own schema text; `list-forms` and `list-form-actions` enforce it just as strictly even though older tool descriptions may not spell it out — don't assume an uncapped result set from any `list-*` ability without checking whether you actually got everything (compare the row count returned against what you expected, or keep paging until a page comes back short).

## Field types reference

**Basic text:** `text` (single line), `textarea` (multi-line), `email`, `url`, `phone`, `password` (masked)

**Selections:** `radio`, `checkbox`, `dropdown`, `toggle`

**Numeric:** `number`, `range` (slider), `scale` (rating scale), `star_rating` (1–5 stars)

**Date/time:** `date`, `time`

**Media:** `file` (upload), `signature`, `image`

**Special:** `html` (display), `divider`, `section`, `user_id` (current user), `captcha`, `hidden`

## Common workflows

Typical sequence: `list-forms` → find the target form → `list-fields` → get field IDs/keys → `create-entry` keyed by field ID → `list-entries`/`get-entry` to read back.

The HTTP examples below assume `SESSION` was captured from initialize (see Transport 2). The same `tools/call` bodies work verbatim over the stdio bridge.

### Create form with fields

```bash
curl -s -X POST "https://your-site.local/wp-json/mcp/formidable-mcp" \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: $SESSION" \
  -u "USERNAME:APPLICATION_PASSWORD" \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "mcp-adapter-execute-ability",
      "arguments": {
        "ability_name": "formidable-forms/create-form",
        "parameters": {
          "name": "Form Name",
          "description": "Form description",
          "status": "published",
          "fields": [
            {"type": "text", "name": "Full Name", "required": true},
            {"type": "email", "name": "Email Address", "required": true},
            {"type": "textarea", "name": "Message", "required": false}
          ]
        }
      }
    },
    "id": 2
  }' 2>&1 | jq '.result.structuredContent.data'
```

Response:

```json
{
  "success": true,
  "data": {
    "id": "1408",
    "form_key": "xzj31",
    "name": "Form Name",
    "description": "<p>Form description</p>",
    "status": "published",
    "created_at": "2026-06-15 14:59:19"
  }
}
```

### List fields in a form

```bash
curl -s -X POST "https://your-site.local/wp-json/mcp/formidable-mcp" \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: $SESSION" \
  -u "USERNAME:APPLICATION_PASSWORD" \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "mcp-adapter-execute-ability",
      "arguments": {
        "ability_name": "formidable-forms/list-fields",
        "parameters": {"form_id": "1408"}
      }
    },
    "id": 2
  }' 2>&1 | jq '.result.structuredContent.data[] | {id, name, type}'
```

### List all forms

```bash
curl -s -X POST "https://your-site.local/wp-json/mcp/formidable-mcp" \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: $SESSION" \
  -u "USERNAME:APPLICATION_PASSWORD" \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "mcp-adapter-execute-ability",
      "arguments": {
        "ability_name": "formidable-forms/list-forms",
        "parameters": {}
      }
    },
    "id": 2
  }' 2>&1 | jq '.result.structuredContent.data'
```

### Create entry (submit form)

Field values are keyed by **numeric field ID** (or field_key) at the top level of `parameters`, alongside `form_id`. Get IDs from `list-fields` first.

```bash
curl -s -X POST "https://your-site.local/wp-json/mcp/formidable-mcp" \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: $SESSION" \
  -u "USERNAME:APPLICATION_PASSWORD" \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "mcp-adapter-execute-ability",
      "arguments": {
        "ability_name": "formidable-forms/create-entry",
        "parameters": {
          "form_id": "1408",
          "12752": "John Doe",
          "12753": "john@example.com",
          "12754": "This is my message"
        }
      }
    },
    "id": 2
  }' 2>&1 | jq '.result.structuredContent'
```

## Creating grid views with layouts

Grid views display form entries in a multi-column layout with customizable content boxes. Three steps: create the view, set its `post_content` boxes, create the layout mapping.

### Step 1: Create grid view

```json
{
  "ability_name": "formidable-forms/create-view",
  "parameters": {
    "form_id": 1494,
    "name": "My Grid View",
    "type": "grid"
  }
}
```

Save the returned view ID (`.result.structuredContent.data.id`).

### Step 2: Update view with post_content

`post_content` is a JSON string defining what appears in each box:

```json
[
  {"box": 0, "content": ""},
  {"box": 1, "content": "Box 1 content"},
  {"box": 2, "content": "Box 2 content"}
]
```

```json
{
  "ability_name": "formidable-forms/update-view",
  "parameters": {
    "id": "VIEW_ID",
    "post_content": "[{\"box\":0,\"content\":\"\"},{\"box\":1,\"content\":\"Box 1\"},{\"box\":2,\"content\":\"Box 2\"}]"
  }
}
```

### Step 3: Create the view layout

The layout defines the grid structure (columns) and which boxes go where. `create-view-layout` upserts: grid views get a default 1-column layout at creation, and this call replaces it (same view_id + type) rather than adding a duplicate. Example 2-column layout:

```json
{
  "ability_name": "formidable-forms/create-view-layout",
  "parameters": {
    "view_id": "VIEW_ID",
    "type": "listing",
    "data": [
      {
        "id": 0,
        "layout": 2,
        "boxes": [
          {"id": 1},
          {"id": 2}
        ]
      }
    ]
  }
}
```

### Layout constants

The `layout` value controls column structure:

| Value | Layout |
|---|---|
| 1 | 1 column (100%) |
| 2 | 2 columns (50/50) |
| 3 | 3 columns (33 each) |
| 4 | 4 columns (25 each) |
| 5 | 1-3 split (33%–67%) |
| 6 | 3-1 split (67%–33%) |
| 7 | 1-2-1 split (33%–33%–33%) |
| 8 | 1-2 split (25%–75%) |
| 9 | 2-1 split (75%–25%) |

### Grid view requirements

For grid views to display entries:
1. The form must have **at least one entry**
2. `post_content` must be properly formatted JSON with box definitions
3. The layout must map boxes to the grid structure
4. Boxes are numbered starting from 1 (**box 0 is reserved for structure**)

Content types allowed in boxes:
- Literal text: `"content": "Plain text"`
- Field shortcode: `"content": "[12345]"` (field ID)
- HTML: `"content": "<strong>Bold</strong>"`
- Mixed: `"content": "Text and [12345] mixed"`

## Response structure

All ability responses follow this pattern:

```json
{
  "result": {
    "content": [{"type": "text", "text": "JSON string"}],
    "structuredContent": {
      "success": true,
      "data": { /* actual response data */ },
      "error": "error message if failed"
    },
    "isError": false
  }
}
```

- **Extract data from:** `.result.structuredContent.data`
- Both transports return `structuredContent` on `tools/call` (verified on adapter v1.18 over stdio and HTTP), so the same jq path works on either. It is absent from `initialize` and `tools/list` responses, which carry no ability payload. Keep `// (.result.content[0].text | fromjson?)` as a fallback anyway — `scripts/frm-mcp` does — since the text block is the transport-guaranteed copy
- On failure, `isError` is `true`; error details are in `result.content[0].text` or `structuredContent.error`

## Common errors and solutions

### "Missing Mcp-Session-Id header"
**Cause:** Forgot the session ID header on an HTTP request.
**Fix:** Initialize first, extract the session ID from the `mcp-session-id` response header, and include `-H "Mcp-Session-Id: $SESSION"` on every call after initialize.

### "Session not found: Invalid or expired session"
**Cause:** Session ID is invalid or expired (sessions expire after inactivity — this WILL happen during long working sessions).
**Fix:** Re-initialize to get a fresh session ID. Better: use the Step 3 helper script, which detects this and re-initializes + retries automatically.

### 401 / `rest_not_logged_in` / `rest_forbidden` despite correct credentials
**Cause:** The password was revoked (check **Manage connection files** for a downloaded one), the host strips the `Authorization` header before PHP sees it (common on Apache CGI/FastCGI and some shared hosts), or the application password was created for a non-admin user, or application passwords are unavailable because the site is plain HTTP on a non-local domain.
**Fix:** Add `SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1` to `.htaccess` (or `CGIPassAuth On`); use an administrator's application password; serve the site over HTTPS.

### curl: SSL certificate problem (self-signed)
**Cause:** Local dev environments (Local by Flywheel, Valet, DDEV) use self-signed certificates.
**Fix:** Trust the environment's local CA — Local by Flywheel has a "Trust" button next to the site's SSL certificate, Valet has `valet trust`, DDEV has `mkcert -install`. Once trusted, curl verifies normally and nothing needs to change per call. If you can't trust the CA, pass `--cacert /path/to/local-ca.pem`. Disabling verification with `-k` is a last-resort local workaround: it silently accepts any certificate, so never use it against a remote or production site. The bundled `scripts/frm-mcp` gates it behind `FRM_MCP_INSECURE=1` for exactly this reason.

### 404 on `/wp-json/mcp/formidable-mcp`
**Cause:** The MCP server is off or can't run, or permalinks are set to "Plain".
**Fix:** Formidable → Settings → MCP → turn on **Enable the Formidable MCP server**; if it's on, that screen names what blocks it (WordPress 6.9+, PHP 7.4+). On Formidable versions without that section, activate the Formidable Forms API add-on. Set permalinks to any non-Plain structure.

### 403 `frm_mcp_skill_scope`
**Cause:** A password from **Download frm-mcp.env** was used for something outside its scope — a REST route other than the MCP endpoint, `mcp-adapter-discover-abilities`, or a non-Formidable ability. See § "Scoped connection-file passwords".
**Fix:** Stay on `execute-ability` / `get-ability-info` with `formidable-forms/*` abilities. Never "fix" this by switching to the REST API or an unscoped password.

### "Ability 'formidable-forms/xyz' has invalid input"
**Cause:** Required parameter missing or wrong format.
**Fix:** Check the ability schema with `mcp-adapter-get-ability-info` and verify all required fields are present.

### "name is a required property of input"
**Cause:** Missing required `name` when creating a form.
**Fix:** Always include `name` at the top level of the parameters object.

### Wrong field ID when creating entry
**Cause:** Using a field name instead of a field ID.
**Fix:** Call `list-fields` first to get numeric field IDs; use those in `create-entry`.

## Best practices

1. **Always initialize before first use** (HTTP transport) — the session ID comes from the response header
2. **Extract the session ID from the header, not the JSON body**
3. **Use field IDs for entries** — when submitting entries, key values by numeric field ID (not label)
4. **Verify schema before executing** — use `mcp-adapter-get-ability-info` when unsure about parameters
5. **Read `.result.structuredContent.data`** — the actual payload is nested there
6. **Set `field_key` explicitly for easier reference** — auto-generated keys can change; explicit keys are stable
7. **Use `form_key` for form references** — more human-readable than numeric IDs (e.g., `"xzj31"`)
8. **Debug MCP failures, don't route around them** — no REST fallback, no SQL writes, no manual package installs

---

## Appendix: REST API reference (normally blocked — MCP is mandatory)

> **Do not use this API in this setup.** REST endpoints under `/wp-json/frm/*` are deny-listed and all Formidable operations must go through MCP (see Access policy). This appendix is retained only as background reference — e.g., for understanding field data formatting conventions that also apply to entry values, or for environments where MCP is unavailable and the user has explicitly authorized REST.

**Base URL:** `https://your-site.local/wp-json/frm/v3/` (current) or `https://your-site.local/wp-json/frm/v2/` (frozen legacy)

**Requirements:** Form Webhooks API add-on (Business license or above)

### Namespace versions (since the Abilities/MCP release)

- **`frm/v3` — current.** Full surface: everything below plus views CRUD (`GET/POST /views`, `POST/DELETE /views/{id}`), `POST/PUT/PATCH /forms/{id}` (update form), `styles`, `form-actions`, `form-styles`, `applications`, and `view-layouts`. The MCP abilities are backed by these v3 controllers. Behavior notes: entry listings **include drafts** unless `is_draft` is passed; forms/fields GETs require the `frm_view_forms` capability; `GET /views/{id}` returns view metadata (no `renderedHtml`).
- **`frm/v2` — frozen legacy, for pre-existing integrations only.** Exactly the pre-v3 route surface and behavior: entry listings always exclude drafts, forms/fields GETs are readable without capability checks, `GET /views/{id}` returns the core post envelope with the `renderedHtml` field, and none of the new endpoints exist here. Never add routes or change behavior under this namespace — `tests/test_FrmAPILegacyV2.php` in formidable-api pins this contract and also passes on pre-v3 releases.

### Authentication
- **Method:** Basic Auth
- **Format:** `API-KEY:x` (where `x` is a placeholder password)
- **Setup:** Formidable → Global Settings → API
- **Default:** requests without an API key are treated as logged-out users

### Core endpoints

Forms:
- `GET /forms` — list all forms
- `POST /forms` — create new form
- `GET /forms/{id}` — retrieve specific form
- `DELETE /forms/{id}` — delete form
- `GET /forms/{id}?return=html` — get rendered form HTML

Fields:
- `GET /forms/{id}/fields` — list form fields
- `POST /forms/{id}/fields` — add field to form
- `PATCH /forms/{id}/fields` — update form fields

Entries:
- `GET /entries` — all entries across forms
- `GET /entries/{id}` — specific entry
- `GET /forms/{id}/entries` — entries in a specific form
- `POST /entries` — create new entry
- `POST/PUT/PATCH /entries/{id}` — update entry
- `DELETE /entries/{id}` — remove entry

Views:
- `GET /views/{id}` — v2: core post envelope + `renderedHtml`; v3: view metadata (title, form_id, view_type, content, limit)
- v3 only: `GET/POST /views`, `POST /views/{id}` (update), `DELETE /views/{id}`

Statistics:
- Pattern: `/stats/{method}/{field_id}` — methods: `total`, `count`, `average`, `median`, `star`, `maximum`, `minimum`, `unique`, `deviation`

### Query parameters for entries

| Parameter | Purpose |
|-----------|---------|
| `order_by` | Sort field (default: id) |
| `order` | ASC or DESC |
| `page` | Pagination (default: 1) |
| `page_size` | Results per page (default: 25) |
| `search` | Search all fields |
| `start_date` / `end_date` | Date range filtering |

### Field data formatting

These sub-key conventions matter for compound field values:

- **Address fields:** `fieldkey|line1`, `fieldkey|city`, `fieldkey|state`, `fieldkey|zip`, `fieldkey|country`
- **Name fields:** `fieldkey|first`, `fieldkey|last`
- **Checkbox fields:** comma-separated — `"field_id": "Option 1, Option 2"`
- **File upload fields:** pass a file URL to the receiving field
- **Credit card fields:** `fieldkey|cc`, `fieldkey|month`, `fieldkey|year`

### Features
- **Repeater support:** create/update repeater rows via parent/child form relationships
- **Cross-site:** transfer entries between WordPress sites
- **Embed:** display forms on non-WordPress sites via script or `[frm-api]` shortcode
- **Integrations:** Zapier, WordPress REST API, external services

### Common REST issues
- DNS resolution errors
- 403 Basic Auth failures (verify the server supports Basic Authentication)
- 409 validation errors (missing required fields)
- Use the Logs add-on to diagnose failures
