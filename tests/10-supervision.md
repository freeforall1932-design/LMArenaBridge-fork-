# 10 - Supervision

    sudo cp systemd/lmarena-bridge.service /etc/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable --now lmarena-bridge

Restart=always covers crashes. The healthcheck covers hangs, which Restart does not. Run scripts/healthcheck.sh on a 60s timer; 3 consecutive failures restart the unit.

Logs: journalctl -u lmarena-bridge -f. Rotate weekly. Never log the bearer key.

GATE: kill the process and confirm it returns; force healthcheck failure and confirm the timer restarts it.
