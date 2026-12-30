# 14 - Limits and rot

## Hard limits

- One choice per request
- No sampling params, custom stop sequences, or logprobs
- No embeddings, audio, or batch
- store unsupported on /responses - resend full history with store:false
- Tool calls are text suggestions; intent unverifiable
- X-LMArenaBridge-Usage: estimated - token budgets are advisory
- Arena enforces its own rate limits regardless of per-key rpm

## Rot vectors

| Vector | Likelihood | Mitigation |
|---|---|---|
| Session invalidated | High | Burner accounts, rotation, persist cookie |
| API shape change | Medium | Pin, weekly diff, patch from reference |
| Turnstile tightening | Medium | proxy_url, browser fallback order, residential IP |
| Maintainer stops | Medium, after 23 Dec 2026 | Own the tree, keep tarballs, read transport.py |
| Model id churn | Medium | Re-run allowlist monthly |
| Harness assumes native tools | Certain | Text-prompt schemas only |

## Monthly re-checks
- KNOWN_GOOD still boots and completes
- allowlist ids still resolve
- battle rate under 2%
- /debug token health green

## What this is not
Not a stable API contract. Not private - do not send secrets or confidential file contents. Not real function calling. It burns free web quota; cheap in money, expensive in attention.
