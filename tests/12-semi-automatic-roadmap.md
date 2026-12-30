# 12 - Semi-automatic roadmap

Five stages. Advance only after a full week without an unexplained failure. Semi-automatic means the bridge does the calling and you keep the approvals.

## Stage 0 - Manual
Hand-written prompts, one turn at a time, eyeball everything. Establishes baseline latency and failure rate. No scripts.

## Stage 1 - Templated
Prompt templates per task class in prompts/. Same manual firing, consistent input shape. Record which templates produce parse failures.

## Stage 2 - Assisted
Harness drafts, you approve before send. tool_parser runs dry-run: parse, validate, print, execute only on y.
Guardrails: max 8 iterations, 40k trim, allowlist only, write approval on.

## Stage 3 - Guarded loop
Unattended multi-turn, human gate on writes and shell. Auto-retry on battle and 5xx, cap 2. Budget 30 turns or 10 minutes. Kill switch: systemctl stop lmarena-bridge.

## Stage 4 - Unattended with budgets
Scheduled tasks. Hourly token budget, daily turn budget, alert on 3 consecutive failures. Graph battle and error rate from soak logs.

## Promotion

| From | To | Requirement |
|---|---|---|
| 0 | 1 | 50 turns logged, failure rate known |
| 1 | 2 | 3 templates stable, under 5% parse failure |
| 2 | 3 | 20 approved runs, zero bad writes |
| 3 | 4 | 1 week, under 1% errors, zero interventions |

## Demotion
Any silent bad write, or over 5% error rate for a day, drops one stage. Re-earn promotion.
