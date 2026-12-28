# telegram-bot-mcp

A small, dependency-free (Python stdlib only) [Model Context Protocol](https://modelcontextprotocol.io) server that bridges **Today** to the **Telegram Bot API**.

It is meant to run inside Amir's Today cloud sandbox and be exposed through an SSH reverse tunnel, so Today can message a personal Telegram bot and read its replies.

> **Security note:** the server never ships, stores or logs a bot token. The token is sent by the MCP client on every request in a header, validated against `getMe`, and only used in memory to call `api.telegram.org`.

## Public endpoint (changes on tunnel reconnect)

| What | Value |
|---|---|
| MCP endpoint (Streamable HTTP) | `https://pejtl-54-148-163-224.free.pinggy.net/mcp` |
| Legacy HTTP+SSE | `https://pejtl-54-148-163-224.free.pinggy.net/sse` (then POST to `/messages?session_id=...`) |
| Docs page | `https://pejtl-54-148-163-224.free.pinggy.net/docs` |
| Health check | `https://pejtl-54-148-163-224.free.pinggy.net/health` |

The hostname is assigned by Pinggy's free tier. A free tunnel expires 60 minutes after it connects; the supervisor restarts it automatically, which yields a **new hostname**. The current URL is always written to `data/tunnel_url.txt` inside the sandbox (and the `/docs` page reads it live). Check it with:

```bash
cat /var/lib/sandbox/durable/telegram-mcp/data/tunnel_url.txt
```

## Authentication

Every `/mcp`, `/sse` and `/messages` request must carry the Telegram bot token in one of these headers:

- `X-Telegram-Bot-Token: <bot token>`  (recommended: the header value is just the token)
- `Authorization: Bearer <bot token>`

On first sight of a token the server calls `https://api.telegram.org/bot<token>/getMe` (result cached 10 min). An invalid token, a malformed token or a missing header gets HTTP `401`.

`GET /`, `GET /docs` and `GET /health` are public and contain no personal data.

## Tools

| Tool | Purpose |
|---|---|
| `telegram_get_me` | Bot profile (id, username, name). Confirms which bot is connected. |
| `telegram_read_messages` | Pull new incoming messages via `getUpdates`, store them (deduped by `update_id`), return the latest ones (optional `chat_id` filter, `limit`, `wait_seconds` long-poll 0-20). Each message has `chat.id`, sender, UTC time, text. |
| `telegram_list_chats` | Chats that recently messaged the bot (chat_id, type, title/username, last message time). |
| `telegram_send_message` | `sendMessage` to a `chat_id` (text <= 4096 chars, optional `parse_mode` HTML/MarkdownV2, reply, silent, no-preview). |
| `telegram_edit_message` | `editMessageText` for a message the bot sent. |
| `telegram_delete_message` | `deleteMessage` for a message the bot sent. |
| `telegram_get_chat` | `getChat` details (title, username, type, description, member count). |
| `telegram_send_chat_action` | `sendChatAction` (e.g. `typing`). |
| `telegram_get_updates` | Raw `getUpdates` for advanced use; `confirm=true` acknowledges updates. |

Typical flow: you write to your bot in Telegram -> the assistant calls `telegram_read_messages` -> replies with `telegram_send_message` using the `chat.id` from the incoming message.

### Notes

- `telegram_read_messages` keeps a cursor (in `data/state.json`, keyed by a SHA-256 prefix of the token - the token itself is never stored) and acknowledges updates by advancing the `getUpdates` offset, so the same update is not returned twice.
- The last 500 messages are kept in `data/state.json` for `telegram_read_messages` / `telegram_list_chats`.
- Do not set a webhook on this bot: `getUpdates` only works while no webhook is set (`deleteWebhook` clears one).
- Bot API limits apply: the bot only sees messages sent to it (private chat: press **Start** first), commands/replies in groups with privacy mode on, or posts in channels where it is an admin.

## Protocol support

- MCP Streamable HTTP: `POST /mcp` with JSON-RPC 2.0 (single or batch). Responds `application/json` normally, or a single SSE `event: message` if the client's `Accept` is `text/event-stream` only. Stateless (no `Mcp-Session-Id` required). `GET /mcp` -> 405, `DELETE /mcp` -> 200 (no-op).
- Legacy HTTP+SSE: `GET /sse` -> `event: endpoint` with `/messages?session_id=...`; `POST /messages` answers `202 Accepted` and pushes the JSON-RPC response on the SSE stream.
- Supported protocol versions for negotiation: `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05` (default `2025-06-18`).
- Methods: `initialize`, `ping`, `tools/list`, `tools/call`, `resources/list` (empty), `resources/templates/list` (empty), `prompts/list` (empty), `logging/setLevel`, notifications ignored with `202`.

## How it runs (in the Today sandbox)

Everything lives in `/var/lib/sandbox/durable/telegram-mcp/`:

```
server.py        MCP server (stdlib HTTP server, listens 127.0.0.1:8790)
tunnel.py        SSH reverse tunnel through the sandbox HTTP proxy (Pinggy, paramiko)
data/            state.json, tunnel_url.txt, tunnel_status.json
logs/            server.log, tunnel.log
```

Both processes are managed by `supervisord` (`/etc/supervisor/conf.d/telegram-mcp.conf`, `autorestart=true`):

```bash
supervisorctl status telegram-mcp-server telegram-mcp-tunnel
supervisorctl restart telegram-mcp-server telegram-mcp-tunnel
tail -f /var/lib/sandbox/durable/telegram-mcp/logs/server.log
```

### Why not cloudflared / ngrok / serveo?

This sandbox only allows outbound traffic through a local HTTP proxy (`127.0.0.1:18080`):

- cloudflared cannot connect (its edge uses QUIC/UDP and TCP 7844, both blocked; it ignores the HTTP proxy).
- localhost.run / serveo / localtunnel rely on direct TCP or did not route / returned 502 here.
- Pinggy's SSH server on `a.pinggy.io:443` works through the proxy via `paramiko`, hence the custom `tunnel.py` (auth via keyboard-interactive, `request_port_forward`, bidirectional relay to `127.0.0.1:8790`, auto-reconnect, URL written to `data/tunnel_url.txt`).

## Limits

- **Free tunnel:** expires 60 minutes after connect, hostname changes on every reconnect. For a permanent URL you need a Pinggy Pro account (custom domain) or any always-on host.
- **Sandbox lifetime:** the server is only alive while this Today cloud sandbox exists; if the sandbox is rebuilt, restart the two supervisor programs (or re-create them from this document).
- **Bot scope:** Bot API only (no user-account access, no reading your personal chats).
- **History:** last 500 messages only, stored locally in the sandbox.
- **No OAuth/MCP auth spec:** authentication is the Telegram bot token in a header; treat the endpoint URL + token as secrets.

## Quick test (from anywhere)

```bash
URL=https://pejtl-54-148-163-224.free.pinggy.net
curl -s $URL/health

# initialize (replace <BOT_TOKEN> with a real token)
curl -s -X POST $URL/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'X-Telegram-Bot-Token: <BOT_TOKEN>' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'

# list tools
curl -s -X POST $URL/mcp \
  -H 'Content-Type: application/json' \
  -H 'X-Telegram-Bot-Token: <BOT_TOKEN>' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

Without a header the endpoint answers `401 {"error":"missing bot token: ..."}`; with a wrong token `401 {"error":"Telegram API error 401: invalid bot token ..."}`.
