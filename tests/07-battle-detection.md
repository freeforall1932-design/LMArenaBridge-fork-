# 07 - Battle detection

direct-battle deterministically converts roughly 10% of follow-up turns into blind two-model battles, seeded off the session UUIDv7. The bridge brute-forces session ids that stay battle-free for bid_dodge_turns. At 150 the odds are low, not zero.

## 1 - capture a real sample

Set bid_dodge_turns to 0, restart, fire 20 follow-up turns, save any two-answer response verbatim to fixtures/battle.json. Do not guess the shape.

## 2 - detector

See scripts/battle_detect.py. Signals in priority order: returned model differs from requested; a marker string present in your fixture; duplicate-prefix heuristic as last resort.

## 3 - handler

On match: discard, drop the session, open a new chat on the same key, retry up to 2 times. Never reuse a battle turn - its content is from an unrequested model.

## 4 - instrument

Log battles / total_turns. Above ~2% at 150 means ids are no longer dodging and something in src/ changed.

Restore bid_dodge_turns to 150 and restart.

GATE: detector flags the fixture, passes a clean response, retry path completes.
