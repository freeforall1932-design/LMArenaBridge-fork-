# 06 - Harness wiring

Base URL http://localhost:5102/api/v1. One bearer key per worker. Models from allowlist.json only.

    from openai import OpenAI
    client = OpenAI(base_url="http://localhost:5102/api/v1", api_key=KEY, max_retries=1)

## Settings that matter

| Setting | Value | Why |
|---|---|---|
| max_retries | 1 | Retries stack against a rate-limited upstream. |
| concurrency | 1-2 | One choice per request, no batching. |
| context trim | 40-50k chars | count_tokens is a local estimate, not a tokenizer. |
| temperature / top_p | ignore | Advisory, folded into the prompt. |
| stop | emulate client-side | Unsupported upstream. |
| prompt caching | assume none | Full system prompt resent every turn. Keep it short. |

## Worker isolation

chat_sessions is keyed per API key. Two workers on one key bleed into one conversation.

    WORKER_KEY = {"worker-1": os.environ["KEY_1"], "worker-2": os.environ["KEY_2"]}

One process, one key, one session lineage. To reset a lineage drop the client and start a new chat, not a new key.

## Claude Code

Anthropic route /api/v1/messages via ANTHROPIC_BASE_URL and ANTHROPIC_API_KEY. Parallel tool calls serialize and token accounting is fiction. Usable, not fast.

## aider

    export OPENAI_API_BASE=http://localhost:5102/api/v1
    export OPENAI_API_KEY=$KEY
    aider --model openai/<allowlisted-id> --no-auto-commits --map-tokens 1024

--map-tokens 1024 matters: the repo map eats context with no caching behind it.

GATE: one worker completes 5 turns with no cross-talk.
