# 11 - Runbook

| Symptom | Cause | Fix |
|---|---|---|
| Answers reference another conversation | Two workers, one key | Split keys |
| 401 User not found | Truncated cookie, .0 without .1 | Re-auth in password mode |
| Every turn 5s+, CPU pinned | Harness picked a strict-chrome model | Re-pin allowlist |
| Two-model answers | Battle past dodge budget | Retry on new chat, count it |
| 401 storm, no recovery | Session invalidated | Rotate account, check /debug token health |
| Browser launch fails at boot | Playwright/Camoufox missing | python -m playwright install --with-deps chromium firefox |
| Empty completions | reCAPTCHA token stale | Restart; if recurring set proxy_url |
| Tool calls never fire | Native tool support assumed | Move schemas into the system prompt |
| Slow every turn | Long system prompt, no caching | Trim to essentials |

## Escalation order

1. Restart the unit
2. Check /debug - token health, loaded cookies, model count
3. Swap to the secondary allowlisted model
4. Rotate the account
5. Set proxy_url
6. Patch from reference repos (13-patching.md)

## Rollback

    sudo systemctl stop lmarena-bridge
    cd /opt && sudo rm -rf lmarena-bridge
    sudo tar xzf /var/backups/lmarena/baseline-DATE.tar.gz -C /opt
    sudo systemctl start lmarena-bridge

Always include /debug output when filing an issue - it carries no tokens, passwords, emails, or keys.
