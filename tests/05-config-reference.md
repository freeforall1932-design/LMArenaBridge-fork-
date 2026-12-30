# 05 - Config reference

config.json sits in the working repo root, mode 0600, gitignored. Never commit it.

## Template

See config.example.json in this pack.

## Field notes

| Field | Why |
|---|---|
| password | Dashboard login. Load-bearing on non-loopback bind. |
| arena_accounts | Rotation assigns a fresh account per new conversation; follow-ups stay pinned to the owner. |
| api_keys | Shape is name, key, rpm, created. chat_sessions is keyed per API key - one key per worker. |
| bid_dodge_turns | 150. 0 disables, max 150, 5s search cap. Read at boot only. |
| persist_arena_auth_cookie | Without it the ephemeral token dies on restart and every restart costs a full re-auth. |
| playwright_browser | chromium or firefox. Chromium unless Turnstile is hostile to you. |
| proxy_url | scheme://user:pass@host:port or host:port:user:pass. Empty until needed. |
| auth_tokens | Manual cookies. Empty in password mode. |

## Dashboard safety

The dashboard refuses to delete the last key - without one the API accepts anonymous traffic. Hand-editing config.json is fine; a restart re-provisions a key if the list is empty.

## uscript proxy

First start also provisions userscript_proxy_secret. /api/v1/userscript/poll and /push need it in X-LMBridge-Secret; without it those endpoints return 503.

GATE: config written, restarted, bid_dodge_turns 150 visible in /debug.
