# home-dashboard

A [Glance](https://github.com/glanceapp/glance) home page for a home server: server load and disk, container states, AdGuard Home statistics, service checks, links and weather.

```bash
cp .env.example .env
nano .env
docker compose up -d
```

Open `http://SERVER_IP:8080`. The page has no login: keep it inside your home network or VPN and do not publish port 8080 to the internet.

Container states come through [socket-proxy](https://github.com/wollomatic/socket-proxy), limited to `GET /containers/json`, so the page never gets container variables, logs or control over Docker.

Update: `git pull && docker compose up -d --force-recreate`.
