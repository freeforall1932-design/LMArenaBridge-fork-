# Checklist

## Phase 0
- [ ] D1 host, 4 GB RAM
- [ ] D2 harness
- [ ] D3 accounts >= workers
- [ ] D4 bid_dodge 150
- [ ] D5 non-streaming
- [ ] D6 chat-only week 1

## Phase 1
- [ ] Working repo at /opt/lmarena-bridge
- [ ] Pinned, branch pinned
- [ ] KNOWN_GOOD written
- [ ] Tarball in /var/backups/lmarena
- [ ] Reference forks cloned, chmod a-w

## Phase 2
- [ ] venv, requirements installed
- [ ] chromium + firefox with deps
- [ ] Bridge listens on 5102
- [ ] /v1/models responds

## Phase 3
- [ ] password changed
- [ ] 3 burner accounts
- [ ] 2 named keys, rpm 6
- [ ] persist_arena_auth_cookie true
- [ ] Completion returned
- [ ] Refresh recovers after forced token loss

## Phase 4
- [ ] Models enumerated
- [ ] None strict-chrome
- [ ] allowlist.json written
- [ ] Harness hardcodes the list

## Phase 5
- [ ] config.json 0600, gitignored
- [ ] bid_dodge 150 confirmed in /debug

## Phase 6
- [ ] One worker, 5 turns, no cross-talk
- [ ] max_retries 1
- [ ] Trim 40-50k

## Phase 7
- [ ] Battle fixture captured
- [ ] Detector flags fixture, passes clean
- [ ] Retry opens new chat

## Phase 8
- [ ] Parser round-trips valid
- [ ] Parser rejects malformed
- [ ] Write requires approval

## Phase 9
- [ ] Cold soak 200 clean
- [ ] Warm soak after restart clean

## Phase 10
- [ ] systemd enabled
- [ ] Healthcheck timer live
- [ ] Log rotation set

## Phase 11
- [ ] Runbook printed
- [ ] Rollback tested
