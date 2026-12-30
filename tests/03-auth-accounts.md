# 03 - Auth

Email/password only. Cookie paste rots within hours and hits the chunk trap.

## Chunk trap

Signed-in sessions exceed the browser cookie limit and split into arena-auth-prod-v1.0 and .1. Pasting .0 alone returns 401 {"message":"User not found"}. If you must paste, concatenate both, or paste a raw Cookie header / JSON export and let the bridge merge.

## Setup

Dashboard on localhost: http://localhost:5102/dashboard, default password admin.

1. Change password to 32 random chars.
2. Add 3 burner accounts under Arena accounts.
3. Create 2 API keys named worker-1, worker-2, rpm 6.
4. Set persist_arena_auth_cookie true.
5. Restart.

Burner accounts only. A bridge bug can invalidate a session; never risk your main login.

## Verify

    curl -s localhost:5102/api/v1/chat/completions \
      -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
      -d '{"model":"<allowlisted-id>","messages":[{"role":"user","content":"say ok"}]}'

Then delete one token in the dashboard and re-call. Auto-refresh must recover without a 401 loop. If it does not, auth is broken and nothing downstream matters.

GATE: completion returned, refresh recovers after forced token loss.
