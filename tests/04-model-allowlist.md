# 04 - Model allowlist

Transport is chosen per model. Anything in STRICT_CHROME_FETCH_MODELS launches a browser per request - 3 to 8 seconds, fully serialized. A harness that auto-discovers models will pick one and make every turn crawl.

## Enumerate

    curl -s localhost:5102/v1/models -H "Authorization: Bearer $KEY" > /tmp/models.json
    jq -r '.data[]? | "\(.id)\t\(.owned_by // "")"' /tmp/models.json

## Classify

    grep -rn "<model-id>" /opt/lmarena-bridge/src/constants.py

| Result | Verdict |
|---|---|
| Hit inside STRICT_CHROME_FETCH_MODELS | Exclude |
| No hit, normal vendor in owned_by | Candidate |
| Stealth / codename | Candidate, test first, unstable id |
| owned_by empty and no hit | Test manually |

## Freeze

    printf '%s\n' '{"primary":"ID1","secondary":"ID2","fallback":"ID3","excluded":[]}' > /opt/lmarena-pack/allowlist.json

Hardcode it in the harness. Never enumerate live - a transient models response hands it a browser-transport model.

GATE: three ids chosen, none strict-chrome, written to allowlist.json.
