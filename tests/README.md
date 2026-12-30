# LMArenaBridge build pack

Scope: arena.ai only, via CloudWaddie/LMArenaBridge. No official API. No Colab.

Read in order. Each phase doc ends with a GATE line - do not start the next doc until the gate passes.

| Phase | Doc | Gate |
|---|---|---|
| 0 | 00-decisions.md | Decisions written down |
| 1 | 01-baseline-and-reference.md | Working repo pinned, tarball stored, reference forks cloned |
| 2 | 02-host-setup.md | Bridge answers on loopback |
| 3 | 03-auth-accounts.md | One real completion returned |
| 4 | 04-model-allowlist.md | Allowlist frozen in harness config |
| 5 | 05-config-reference.md | config.json written and restarted |
| 6 | 06-harness-wiring.md | Harness reaches bridge with 1 worker |
| 7 | 07-battle-detection.md | Middleware rejects a known battle response |
| 8 | 08-tool-calling.md | Parser round-trips a valid call and rejects a malformed one |
| 9 | 09-soak-test.md | 2-hour soak passes on 3 models |
| 10 | 10-supervision.md | systemd + healthcheck live |
| 11 | 11-runbook.md | Printed and pinned |
| 12 | 12-semi-automatic-roadmap.md | Stage 0 running daily |

## Naming

- Working repo - your pinned clone of CloudWaddie/LMArenaBridge. The only tree you run.
- Reference repo - any fork, cloned read-only, never executed.

## Layout after setup

    /opt/lmarena-bridge/       working repo, branch pinned, KNOWN_GOOD file
    /opt/lmarena-reference/    forks, detached HEAD, read-only
    /opt/lmarena-pack/         this pack
    /var/backups/lmarena/      tarballs

## One line

Arena's web app has no extractable key. The bridge mints its own key and drives arena.ai with your session cookie. You are operating a compatibility shim against an undocumented upstream. Treat it as infrastructure you own and patch.
