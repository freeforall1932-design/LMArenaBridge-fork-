# 09 - Soak test

Run before trusting anything, and after every patch or config change.

    python scripts/soak.py --base http://localhost:5102/api/v1 --key $KEY \
      --models "$(jq -r '.primary,.secondary,.fallback' allowlist.json | paste -sd,)" \
      --turns 200 --workers 1 --out soak-$(date +%F).jsonl

Recorded per turn: status, latency, battle flag, retry count, chars.

## Abort thresholds per model

| Metric | Threshold |
|---|---|
| error rate | > 5% |
| battle rate | > 2% |
| p95 latency | > 25 s |
| empty completions | > 2 in a row |

Run twice: cold, then after a restart and a forced token expiry. The second run is the one that matters.

Pass: 200 turns, no abort, one worker, zero cross-talk.

GATE: two clean runs logged.
