# 13 - Patching

Arena changes; the maintainer's commitment ends 23 December 2026. You will patch.

## Weekly

    cd /opt/lmarena-bridge
    sudo git fetch origin
    sudo git log --oneline KNOWN_GOOD..origin/main
    sudo git diff KNOWN_GOOD..origin/main -- src/transport.py src/auth.py src/constants.py

Then on a branch:

    sudo git checkout -b trial-$(date +%F) origin/main
    sudo -iu lmb bash -c 'cd /opt/lmarena-bridge && . .venv/bin/activate && pip install -r requirements.txt'
    python scripts/soak.py --turns 60 --workers 1 ...

Merge only on a clean soak.

## When Arena breaks something

1. journalctl for the real status and body
2. curl the same call by hand - confirm it is upstream, not your harness
3. Check reference repos for an existing fix
4. Check open issues with /debug output
5. Patch the narrowest surface: selectors in constants.py, then transport.py, then auth.py
6. Soak 60 turns, merge to pinned, git tag fix-DATE, new tarball

## Rules

- One concern per commit, message names the symptom
- Never patch main.py route logic unless nothing else works
- Never change the request shape to Arena without a soak
- Keep KNOWN_GOOD current - it is your rollback anchor
