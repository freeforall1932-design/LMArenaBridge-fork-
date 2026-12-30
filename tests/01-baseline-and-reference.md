# 01 - Baseline and reference

## Working repo

    sudo mkdir -p /opt && cd /opt
    sudo git clone https://github.com/CloudWaddie/LMArenaBridge lmarena-bridge
    cd lmarena-bridge
    git checkout <sha-you-verified-working>
    git checkout -b pinned
    git rev-parse HEAD | sudo tee KNOWN_GOOD
    sudo mkdir -p /var/backups/lmarena
    sudo tar czf /var/backups/lmarena/baseline-$(date +%F).tar.gz --exclude=.venv .

Rule: never `git pull` into `pinned`. Test on a branch, diff, merge.

## Reference repos

Forks are the same tree with drift. Clone detached, read-only:

    cd /opt
    for r in hung319/lmarena2api zzzAwake/lmarenabridge CloudCompile/LMArenaBridge dudubuntu/LMArenaBridge cyber-wojtek/LMArenaBridge Blacklisted-Binary/LMArenaProxy; do
      sudo git clone --depth 50 "https://github.com/$r" "lmarena-reference/$(echo $r | tr / _)"
    done
    sudo chmod -R a-w /opt/lmarena-reference

## What reference is for

| Use | Command |
|---|---|
| See if a fork fixed your bug | diff -u /opt/lmarena-bridge/src/transport.py fork/src/transport.py |
| Check if a fork tracks a newer API shape | grep -rn "arena.ai" fork/src/constants.py |
| Read commit messages for known breakage | git -C fork log --oneline -30 |
| Compare auth handling | diff -u fork/src/auth.py |

Anything adopted comes across as a patch against your pinned tree, reviewed line by line, never a checkout.

## Read before depending on it

- src/transport.py - transport selection, browser fallback order
- src/auth.py - token round-robin, refresh paths
- src/constants.py - STRICT_CHROME_FETCH_MODELS, URLs, selectors
- src/main.py - chat_sessions keying, route handlers

GATE: pinned, KNOWN_GOOD written, tarball off-box, reference read-only.
