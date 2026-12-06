# 🌐 ezmon

![Node.js](https://img.shields.io/badge/Bun-v1.3.1-blue?logo=node.js\&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-blue?logo=docker)
![PM2](https://img.shields.io/badge/PM2-runtime-green)
![React](https://img.shields.io/badge/React-frontend-blue?logo=react)

A **lightweight, high-performance site monitoring tool** built with Bun, React, Vite, and PM2. Keep track of your services and applications in **real-time** with minimal overhead.

---

## 🚀 Overview

`ezmon` is designed for **speed, simplicity, and reliability**. It monitors your applications, workers, and services, giving instant feedback on their status. Built with **Bun** and **PM2**, it’s optimized for both development and production environments.

---

## ✨ Features

* 🖥️ **Real-time Monitoring** – Instant service health updates.
* ⚡ **High Performance** – Powered by Bun for lightning-fast execution.
* 🧩 **Worker Management** – Background tasks handled with PM2.
* 🛠️ **Minimal & Lightweight** – Only what you need, no bloat.
* 🛡️ **Production-Ready** – Docker-ready, cluster mode, autorestart, environment support.
* 🧑‍💻 **Developer-Friendly** – Vite + React front-end, Bun dev tooling, conc
* ⏱️ **Per-site check interval** – each site polls on its own cadence (15s–3600s), no global 1-min cron.
* 📈 **Uptime % + latency history** – 7/30/90-day uptime via daily rollups; response-time sparkline per site.
* 🔔 **Alerting** – Telegram / Discord / Slack / email on status change and SSL-expiry thresholds.
* 🛠️ **Advanced checks** – custom HTTP method, headers, expected status, timeout, and SSL-cert monitoring.
* 🔗 **Public status API + SVG badge** – shareable status page & shield badge for readmes.

---

## 🛠️ Tech Stack

| Technology       | Purpose                                |
| ---------------- | -------------------------------------- |
| Bun              | Fast JavaScript runtime                |
| PM2              | Process manager for cluster/fork modes |
| React            | Dynamic, responsive frontend           |
| Vite             | Rapid frontend build & dev tooling     |
| MongoDB/Mongoose | Database layer                         |
| deadslog         | Structured logging                     |

---

## 📦 Installation

Clone the repo and install dependencies:

```bash
git clone <repo-url>
cd ezmon
bun install
bun install:all   # Installs both server & client deps
```

---

## 🏗️ Development

Start development mode with live reloading:

```bash
bun dev
```

This concurrently runs:

* **Client:** React (`bun dev:client`)
* **Server:** Bun backend (`bun dev:server`)
* **Worker:** Background jobs (`bun dev:worker`)

---

## 🚀 Build & Production

### Build the frontend

```bash
bun build-client
```

### Run in production with PM2

```bash
bun start
```

PM2 manages all processes using the configuration in `ecosystem.config.js`.

Other PM2 commands:

```bash
bun stop      # Stop all apps
bun restart   # Restart all apps
bun logs      # Monitor logs in real-time
```

---

## Run with Docker Compose

1. Copy the example compose file and the settings file:

   ```bash
   cp compose.example.yml compose.yml
   cp .env.example .env
   ```

2. Fill in `.env`: `API_KEY` and `MONGO_URI` (the example's Mongo service is at `mongo:27017`), and change the Mongo password in `compose.yml`.
3. Start it:

   ```bash
   docker compose up -d
   ```

You should see ezmon at http://localhost:5000. Its data lives in `./ezmon-data`; back that folder up.

## Run behind a reverse proxy

ezmon works behind any reverse proxy (Traefik, Caddy, nginx, a cloud load balancer) or none. Point the proxy at port 5000 of the container.

- **HTTPS**: serve ezmon over HTTPS. Write requests carry the API key.
- **Client IP**: nothing to set. ezmon does not use the client address.

---

## ⚙️ Configuration

* **Backend:** `.env` file for environment variables
* **PM2:** `ecosystem.config.js` for cluster/fork mode and environment-specific configs
* **Frontend:** `client/vite.config.js` for build and dev settings

---

## 📂 Project Structure

```
/ezmon
├─ /client       # React frontend
├─ /src          # Backend code
├─ package.json
├─ ecosystem.config.js  # PM2 config
├─ Dockerfile
├─ .env
```

---

## 💡 Tips

* Use `bun dev` during development for concurrent server, client, and worker processes.
* Use Docker in production for a lightweight, isolated deployment.
* PM2 cluster mode scales automatically to CPU cores.

---

## 🔗 Links

* [Bun](https://bun.sh)
* [PM2](https://pm2.keymetrics.io/)
* [React](https://reactjs.org/)
* [Vite](https://vitejs.dev/)

## Development

Setup, commands, tests, linting and the `development` → `master` release flow are in [DEVELOPER.md](DEVELOPER.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE).
