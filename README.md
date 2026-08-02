# rpi-server-template

**Шаблон продакшн-сервера на Raspberry Pi. FastAPI + systemd + Nginx + SSL. То, на чём у меня крутится локальный чат-сервер.**

---

Я собирал распределённый чат-сервер для M5Stack-устройств на Raspberry Pi 5. Проект живой, работает, кушает ~100 МБ RAM в покое. Понял, что бóльшая часть кода — не сам чат, а инфраструктура вокруг него. Выделил самое переиспользуемое в шаблон. Берите, пользуйтесь.

## Что в коробке

- **FastAPI-приложение** с примерами: healthcheck, CORS, rate limiting
- **systemd-сервис** (настоящий, production-grade):
  - авто-перезапуск при падении (`Restart=always`)
  - корректное завершение (`KillSignal=SIGINT`)
  - лимиты на файловые дескрипторы
  - переменные окружения через `EnvironmentFile`
- **Nginx reverse proxy** c поддержкой WebSocket и готовыми безопасными заголовками
- **SSL** через certbot с авто-обновлением (systemd timer)
- **Скрипты деплоя**: bash для RPi, PowerShell для прошивки M5Stack-устройств
- **Скрипт настройки точки доступа**: hostapd + dnsmasq + captive portal (RPi раздаёт Wi-Fi)

## Структура

```
├── server/
│   ├── app/main.py              # точка входа FastAPI
│   └── config/app.env.example   # переменные для продакшена
├── systemd/
│   ├── local-chat-server.service    # готовый unit-файл
│   └── local-chat-proxy.service
├── nginx/
│   └── server.conf              # reverse proxy + WebSocket
├── scripts/
│   ├── deploy-rpi.sh            # деплой на RPi
│   ├── setup-rpi.sh             # настройка точки доступа
│   ├── flash-cardputer.ps1      # прошивка M5Cardputer
│   ├── flash-stickc.ps1         # прошивка M5StickC
│   └── flash-all.ps1            # прошивка всего сразу
└── docs/
    ├── DEPLOY.md
    ├── SECURITY.md
    └── ARCHITECTURE.md
```

## Быстрый старт на RPi

```bash
git clone https://github.com/catcore-dev/rpi-server-template.git
cd rpi-server-template/server

# настраиваем
cp config/app.env.example config/app.env
nano config/app.env

# ставим зависимости
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# systemd-сервис
sudo cp ../systemd/local-chat-server.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now local-chat-server
```

## systemd unit (как должно быть в продакшене)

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

Обрати внимание: `Restart=always` + `RestartSec=5` означает, что если приложение упадёт — оно поднимется через 5 секунд. Без этого — постучался по API в 3 часа ночи, получил 502, и всё лежит до утра.

## Настройка Wi-Fi точки доступа

Raspberry Pi может раздавать Wi-Fi. Полезно для IoT-устройств, которые общаются по локальной сети без интернета.

```bash
chmod +x scripts/setup-rpi.sh
sudo ./scripts/setup-rpi.sh
```

Скрипт настроит:
- Wi-Fi сеть `LC-Hub` (открытая)
- DHCP на 192.168.4.0/24
- Captive portal (весь трафик → на локальный сервер)

## Nginx с WebSocket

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

SSL потом накрутится certbot'ом автоматически.

## Прошивка M5Stack (Windows)

Нужен PlatformIO (`pip install platformio`). Потом:

```powershell
.\scripts\flash-cardputer.ps1   # M5Cardputer
.\scripts\flash-stickc.ps1      # M5StickC
.\scripts\flash-all.ps1         # всё разом
```

## На чём проверял

- Raspberry Pi 5 (8 ГБ) — Debian 12
- Raspberry Pi Zero 2W — Raspberry Pi OS Lite
- M5Stack Cardputer + M5StickC Plus 2 — PlatformIO

---

## English

Production server template for Raspberry Pi. FastAPI + systemd units with auto-restart + Nginx reverse proxy with WebSocket support + SSL auto-renewal. Includes deployment scripts for RPi and firmware flashing scripts for M5Stack devices (PlatformIO).

---

**Нужен сервер на Raspberry Pi, но нет времени копаться в systemd и nginx'е? Напиши — настрою.**
