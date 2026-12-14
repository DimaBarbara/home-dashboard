# home-dashboard

A [Glance](https://github.com/glanceapp/glance) home page for a home server: server load and disk, AdGuard Home statistics, service checks, links and weather.

```bash
cp .env.example .env
nano .env
docker compose up -d
```

Open `http://SERVER_IP:8080`. The page has no login: keep it inside your home network or VPN and do not publish port 8080 to the internet.

Update: `git pull && docker compose up -d --force-recreate`.
