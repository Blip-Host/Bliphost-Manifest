# `bliphost.toml` — Open Discord Bot Manifest

`bliphost.toml` is a lightweight, open repository manifest that lets any Discord bot author declare runtime settings, Discord Privileged Gateway Intents, invite permissions, managed databases, and typed environment fields right in the root of their GitHub repository.

When a server owner opens your **Deploy on Blip Host** link (or deploys your repository through the Blip Host dashboard or MCP server), Blip Host reads `bliphost.toml` automatically and builds a tailored setup form with live intent checks, pre-calculated invite links, one-click PostgreSQL, MongoDB, or Redis setup, and live `#channel` / `@role` / server pickers.

> Full platform guide: **[bliphost.com/docs/bliphost-toml](https://bliphost.com/docs/bliphost-toml)**

## Quick Start

Add a `bliphost.toml` file to the root of your repository (next to `package.json`, `requirements.txt`, `go.mod`, or `package.blood`):

```toml
#:schema https://raw.githubusercontent.com/Blip-Host/bliphost-manifest/main/schema/bliphost.v1.schema.json

schema_version = 1

[bot]
name = "ModGuard"
description = "Moderation, audit logs, and verification for Discord communities."
runtime = "node"
node_version = "24"
build_command = "npm run build"
start_command = "node dist/index.js"
token_env = "DISCORD_TOKEN"
shared_compatible = true

[discord]
required_intents = ["message_content", "guild_members"]
invite_permissions = [
  "view_channel",
  "send_messages",
  "embed_links",
  "kick_members",
  "ban_members",
  "manage_roles",
]

[[databases]]
engine = "postgres"
env = "DATABASE_URL"
required = true

[[env]]
key = "MOD_LOG_CHANNEL_ID"
label = "Moderation log channel"
type = "discord_channel"
required = true
hint = "Channel where moderation actions are posted."

[[env]]
key = "STAFF_ROLE_ID"
label = "Staff role"
type = "discord_role"
required = false
```

The `#:schema` comment at the top gives instant autocomplete and validation in VS Code (with the [Even Better TOML](https://marketplace.visualstudio.com/items?itemName=tamasfe.even-better-toml) extension) and any Taplo-compatible editor.

## Add a "Deploy on Blip Host" Badge

Point your badge at `https://bliphost.com/deploy?repo=OWNER/REPO`:

```markdown
[![Deploy on Blip Host](https://bliphost.com/img/badges/deploy.svg)](https://bliphost.com/deploy?repo=OWNER/REPO)
```

More SVG and PNG badge variants (dark, light, amethyst, shields, BBCode) are listed at **[bliphost.com/brand#deploy-badges](https://bliphost.com/brand#deploy-badges)**.

### Creator Referrals

If you have a Blip Host referral code, set `referral_code = "your-code"` under `[bot]` (or link directly through your `/r/your-code` referral link). When a visitor lands on `/deploy?repo=OWNER/REPO` without an existing referral cookie, Blip Host attributes signups to your referral code automatically.

---

## Specification (`schema_version = 1`)

- **File path:** `bliphost.toml` in the repository root.
- **Limits:** Maximum 64 KiB, 1,000 lines, 2 databases, and 30 `[[env]]` fields.
- **Minimal shorthand:** Every section besides `schema_version` is optional. For small bots, `[bot]` and `[discord]` keys can also be placed at the top level (see [`examples/minimal/bliphost.toml`](examples/minimal/bliphost.toml)).

### Top Level

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `schema_version` | integer | `1` | Manifest format version. Must be `1`. |

### `[bot]`

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string (max 100) | repo name | Display name shown on the deploy page and pre-filled for the bot. |
| `description` | string (max 300) | — | Short one-sentence summary shown on the deploy page. |
| `runtime` | `"node"` \| `"bun"` \| `"python"` \| `"go"` \| `"rattle"` \| `"blood"` | auto-detected | Override automatic runtime detection. `"blood"` requires a dedicated slot and forces `shared_compatible = false`. |
| `node_version` | `"18"` \| `"20"` \| `"22"` \| `"24"` | platform default | Pin a supported Node.js major version (string or integer). |
| `python_version` | `"3.11"` \| `"3.12"` \| `"3.13"` \| `"3.14"` | platform default | Pin a supported Python version. |
| `root_dir` | string (max 255) | repo root | Subdirectory inside a monorepo containing the bot source. |
| `build_command` | string (max 1000) | auto-detected | Custom build command run after installing dependencies. |
| `start_command` | string (max 255) | auto-detected | Start command override (e.g. `node dist/index.js`). |
| `before_start_command` | string (max 255) | — | Pre-start step run before launch (such as database migrations). Executed directly with no shell operators (`&&`, `\|`, `;`, redirects). |
| `token_env` | env var name | `"DISCORD_TOKEN"` | Environment variable where Blip Host injects the bot token from the Token Vault. Never declare the token inside `[[env]]`. |
| `shared_compatible` | boolean | `true` | Set to `false` if the bot requires a dedicated slot (e.g. continuous audio transcoding, `runtime = "blood"`, or a local Redis sidecar). |
| `slot` | `"shared"` \| `"dedicated"` | `"shared"` | Alternative way to request a dedicated slot (`slot = "dedicated"` sets `shared_compatible = false`). |
| `allow_app_edits` | boolean | `false` | Enables persistent edits under `/app` for bots that write config or state next to their code instead of `/data`. |
| `enable_redis` | boolean | `false` | Requests a local Redis sidecar. Requires a dedicated slot and forces `shared_compatible = false`. |
| `referral_code` | string (`[A-Za-z0-9_-]{2,40}`) | — | Optional Blip Host referral link code credited on `/deploy?repo=...`. |

### `[discord]`

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `required_intents` | array of strings or integer bitmask | `[]` | Privileged Gateway Intents checked live when the user pastes their token. Accepted names: `"message_content"`, `"guild_members"` (aliases `"server_members"`, `"members"`), `"presence"` (aliases `"guild_presences"`, `"presences"`). |
| `invite_permissions` | array of strings, integer bitmask, or numeric string | — | Permissions pre-filled in the Discord bot invite link (see full list below). |
| `http_interactions` | boolean | `false` | Enables HTTP Interactions mode (also enables `[web]` with default port `3000`). |
| `interactions_path` | string (max 128) | `"/interactions"` | HTTP endpoint path for Discord interactions when `http_interactions = true`. Must start with `/` and contain no spaces or query strings. |

#### Supported `invite_permissions` Names

`create_instant_invite`, `kick_members`, `ban_members`, `administrator`, `manage_channels`, `manage_guild`, `add_reactions`, `view_audit_log`, `priority_speaker`, `stream`, `view_channel`, `send_messages`, `send_tts_messages`, `manage_messages`, `embed_links`, `attach_files`, `read_message_history`, `mention_everyone`, `use_external_emojis`, `view_guild_insights`, `connect`, `speak`, `mute_members`, `deafen_members`, `move_members`, `use_vad`, `change_nickname`, `manage_nicknames`, `manage_roles`, `manage_webhooks`, `manage_guild_expressions`, `use_application_commands`, `request_to_speak`, `manage_events`, `manage_threads`, `create_public_threads`, `create_private_threads`, `use_external_stickers`, `send_messages_in_threads`, `use_embedded_activities`, `moderate_members`, `send_voice_messages`, `send_polls`.

### `[web]`

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | boolean | `false` | Exposes an HTTPS web port for dashboards, webhooks, or HTTP interactions. |
| `port` | integer (`1024`–`65535`) | `3000` (when enabled) | Internal HTTP port your process binds to (`0.0.0.0:$PORT`). |

### `[[databases]]` (or single `[database]`)

Declare up to **2** managed databases. Users can check a single box during deployment to provision and wire the connection URI automatically.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `engine` | `"postgres"` \| `"mongodb"` \| `"redis"` | *(required)* | Managed database engine. |
| `env` | env var name | `"DATABASE_URL"` (Postgres) / `"MONGODB_URI"` (MongoDB) / `"REDIS_URL"` (Redis) | Environment variable injected with the connection URI. |
| `required` | boolean | `true` | Marks whether the database is required for the bot to function. |

### `[[env]]`

Declare up to **30** typed environment fields rendered in the Blip Host setup form and exposed to AI coding agents over MCP.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | env var name | *(required)* | Environment variable name. Must not match `token_env`, `DISCORD_TOKEN`, `BOT_TOKEN`, `DISCORD_BOT_TOKEN`, or reserved system variables (`PORT`, `PATH`, `HOME`, etc.). |
| `label` | string (max 80) | `key` | Human-readable field label shown in the setup form. |
| `type` | enum | `"string"` | Field type (see table below). |
| `required` | boolean | `false` | Marks the field as required during setup. |
| `hint` | string (max 240) | — | Short inline helper shown below the field. |
| `placeholder` | string (max 120) | — | Input placeholder text. |
| `default` | string \| number \| boolean | — | Default value (max 512 chars; ignored when `type = "secret"`). |

#### Supported `[[env]]` Types

| `type` | Launchpad UI Behavior |
| --- | --- |
| `string` | Plain text input |
| `secret` | Masked input stored encrypted at rest (never echoed back after save) |
| `number` | Numeric input |
| `boolean` | `true` / `false` toggle |
| `discord_guild` | Live Discord server picker (populated automatically after token check) |
| `discord_channel` | Live `#channel` picker across the bot's servers |
| `discord_role` | Live `@role` picker across the bot's servers |
| `discord_user` | Discord user snowflake ID input |

---

## Starter Examples

- [`examples/minimal/bliphost.toml`](examples/minimal/bliphost.toml) — 6-line flat manifest for a simple bot
- [`examples/node-discordjs-postgres/bliphost.toml`](examples/node-discordjs-postgres/bliphost.toml) — Node.js / `discord.js` + TypeScript build + PostgreSQL + `#channel`/`@role` pickers
- [`examples/python-discordpy-moderation/bliphost.toml`](examples/python-discordpy-moderation/bliphost.toml) — Python 3.13 / `discord.py` + MongoDB + Privileged Intents
- [`examples/go-http-interactions/bliphost.toml`](examples/go-http-interactions/bliphost.toml) — Go HTTP Interactions bot with custom webhook endpoint and public key

## License

MIT — see [`LICENSE`](LICENSE).
