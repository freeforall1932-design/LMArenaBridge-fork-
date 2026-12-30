# 02 - Host setup

    sudo apt update
    sudo apt install -y python3.12 python3.12-venv git curl jq
    sudo useradd -m -s /bin/bash lmb
    sudo chown -R lmb:lmb /opt/lmarena-bridge
    sudo -iu lmb
    cd /opt/lmarena-bridge
    python3.12 -m venv .venv
    . .venv/bin/activate
    pip install -r requirements.txt
    python -m playwright install --with-deps chromium
    python -m playwright install firefox

- requirements.txt is a hashed lockfile. Do not regenerate it casually.
- Both browsers: Chromium for Turnstile, Firefox/Camoufox for the fallback transport and startup scrape.
- Headless box: --with-deps is required. Missing system libs are the top boot failure.

## First boot

    python -m src.main
    curl -s -o /dev/null -w '%{http_code}\n' localhost:5102/v1/models

200 or 401 both mean it is listening. 401 is correct pre-auth.

## Bind

Loopback default, reach via ssh -L 5102:localhost:5102 host. If you bind LAN, change password first - the server warns on non-loopback bind with the default.

GATE: /v1/models responds on loopback.
