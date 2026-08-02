# rpi-server-template

**Production server template for Raspberry Pi. FastAPI + systemd + Nginx + SSL. What my local chat server runs on.**

I built a distributed chat server for M5Stack devices on a Raspberry Pi 5. The project works, consumes ~100 MB RAM at idle. I realized most of the code isn't the chat itself — it's the infrastructure around it. Extracted the reusable parts into this template.

## What's included

- **FastAPI app** with examples: healthcheck, CORS, rate limiting
- **systemd service** (production-grade):
  - auto-restart on failure (`Restart=always`)
  - graceful shutdown (`KillSignal=SIGINT`)
  - file descriptor limits
  - environment via `EnvironmentFile`
- **Nginx reverse proxy** with WebSocket support and security headers
- **SSL** via certbot with auto-renewal (systemd timer)
- **Deploy scripts**: bash for RPi, PowerShell for M5Stack device flashing
- **Access point setup script**: hostapd + dnsmasq + captive portal

## Structure

```
├── server/
│   ├── app/main.py              # FastAPI entry point
│   └── config/app.env.example   # production env vars
├── systemd/
│   ├── local-chat-server.service
│   └── local-chat-proxy.service
├── nginx/
│   └── server.conf              # reverse proxy + WebSocket
├── scripts/
│   ├── deploy-rpi.sh            # deploy to Raspberry Pi
│   ├── setup-rpi.sh             # Wi-Fi access point setup
│   ├── flash-cardputer.ps1      # flash M5Cardputer
│   ├── flash-stickc.ps1         # flash M5StickC
│   └── flash-all.ps1            # flash all devices
└── docs/
    ├── DEPLOY.md
    ├── SECURITY.md
    └── ARCHITECTURE.md
```

## Quick start on RPi

```bash
git clone https://github.com/catcore-dev/rpi-server-template.git
cd rpi-server-template/server

cp config/app.env.example config/app.env
nano config/app.env

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

sudo cp ../systemd/local-chat-server.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now local-chat-server
```

## systemd unit (production ready)

```ini
[Unit]
Description=Production Server (RPi)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=localchat
Group=localchat
WorkingDirectory=/opt/my-app
EnvironmentFile=/opt/my-app/config/app.env
ExecStart=/opt/my-app/.venv/bin/uvicorn app.main:app --host ${HOST} --port ${PORT}
Restart=always
RestartSec=5
KillSignal=SIGINT
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

`Restart=always` + `RestartSec=5` means if the app crashes, it comes back in 5 seconds. Without this — you hit the API at 3 AM, get a 502, and everything stays down until morning.

## Nginx with WebSocket

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:18080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

SSL gets added by certbot automatically.

## Tested on

- Raspberry Pi 5 (8 GB) — Debian 12
- Raspberry Pi Zero 2W — Raspberry Pi OS Lite
- M5Stack Cardputer + M5StickC Plus 2 — PlatformIO

---

MIT license. Use as a base for your own RPi projects.
