<p align="right">
  <strong>English 🇬🇧</strong> | <a href="README.es.md">Español 🇪🇸</a>
</p>

# BlackOpsDocker

Base stack for a Docker homelab or server: **reverse proxy with automatic HTTPS** plus **full monitoring**, all in one `docker-compose.yml` deployed from Portainer.

| Service | Purpose | Example URL |
|---|---|---|
| **Traefik 3** | Reverse proxy, Let's Encrypt certificates, basic auth, redirects | `dashboard.yourdomain.com` |
| **Prometheus** | Traefik metrics (requests, status codes, latency per service) | `prometheus.yourdomain.com` |
| **Jaeger** | Traces of every request through Traefik (OpenTelemetry) | `jaeger.yourdomain.com` |
| **Uptime Kuma** | Uptime of sites, ports and containers; public status page and Telegram alerts | `status.yourdomain.com` |
| **Glances** | Live CPU, RAM, disks, network, sensors and containers of the host | `performance.yourdomain.com` |
| **Portainer CE + agent** | Deploys and updates every stack from its GitHub repo | `portainer.yourdomain.com` |
| **telegram-ip-bot** | Sends the public IP to Telegram every 10 min | — |

Full guide with screenshots (Spanish): **https://www.web82.es/html/SysAdmin/inverso.html**

![Architecture](docs/arquitectura.svg)

---

## How it works

- Traefik is the **only** container publishing ports (80 and 443). Every other service, and any site you deploy later, joins the external `web` network and announces itself with **labels**:

  ```yaml
  networks: [web]
  labels:
    - "traefik.enable=true"
    - "traefik.http.routers.mysite.rule=Host(`mysite.yourdomain.com`)"
    - "traefik.http.routers.mysite.entrypoints=websecure"
    - "traefik.http.routers.mysite.tls.certresolver=myresolver"
    - "traefik.http.services.mysite.loadbalancer.server.port=80"
  ```

- `exposedByDefault: false`: nothing is published without `traefik.enable=true`.
- Admin UIs (Traefik dashboard, Prometheus, Jaeger, Glances) are protected with **basic auth** (bcrypt hash in `.env`).
- Traefik sends **metrics** to Prometheus (`metrics` entrypoint, port 8082, internal only) and **traces** to Jaeger (OTLP HTTP, `jaeger:4318`).
- `websecure` has `readTimeout: 3600s` so large uploads work (e.g. Pterodactyl's file manager).

## Layout

```
.
├── docker-compose.yml        # the whole stack (what Portainer deploys)
├── .env.example              # required variables (copy to .env)
├── traefik/
│   ├── traefik.yml           # Traefik static configuration
│   ├── dynamic_conf.yml      # sample middlewares (rate limit, fail2ban, sablier)
│   ├── acme.json             # certificates (NOT versioned, chmod 600)
│   └── logs/                 # access.log (NOT versioned; rotate it with logrotate)
├── prometheus/prometheus.yml # Prometheus scrape targets
├── akuma/                    # Uptime Kuma data (only db-config.json is versioned)
├── portainer/                # Portainer data (NOT versioned)
├── scripts/redeploy-blackopsdocker
└── docs/arquitectura.svg
```

Volumes are bind mounts to `/mnt/raid0/BlackOpsDocker/...`. If you clone elsewhere, change the `device:` entries at the end of `docker-compose.yml`.

---

## Setup from scratch

Requirements: Docker + Docker Compose v2, a domain whose subdomains point to your IP, and ports **80 and 443** forwarded to the server.

1. **Clone** into the path used by the volumes:

   ```bash
   sudo git clone https://github.com/Anthonyx82/BlackOpsDocker.git /mnt/raid0/BlackOpsDocker
   cd /mnt/raid0/BlackOpsDocker
   ```

2. **Network and files** that are not in Git:

   ```bash
   docker network create web
   mkdir -p traefik/logs portainer akuma
   touch traefik/acme.json && chmod 600 traefik/acme.json
   ```

3. **Variables:** `cp .env.example .env` and fill it in. Basic auth hashes (package `apache2-utils`):

   ```bash
   htpasswd -nbB admin 'your_password'
   # admin:$2y$05$....   → paste it as is in .env, no quotes
   ```

4. **Domains and email:** replace `web82.es` with your domain in the `Host(...)` rules of `docker-compose.yml`, and set your email in `traefik/traefik.yml` (`certificatesResolvers.myresolver.acme.email`).

5. **First start** (Portainer does not exist yet, so do it by hand):

   ```bash
   docker compose up -d
   docker compose ps
   ```

   Within a minute or two Traefik will have the certificates. Open `https://portainer.yourdomain.com` and create the admin user **within 5 minutes** (Portainer locks itself otherwise).

6. **Hand it over to Portainer** (managed from Git like everything else): *Stacks → Add stack → Repository* with
   - Repository URL `https://github.com/Anthonyx82/BlackOpsDocker` (or your fork), reference `refs/heads/main`.
   - Compose path `docker-compose.yml`.
   - *Environment variables → Load variables from .env file* (upload your `.env`).

   Portainer lives **inside** this stack, so it cannot redeploy itself: use `scripts/redeploy-blackopsdocker` (below).

7. **Uptime Kuma:** at `https://status.yourdomain.com` add monitors, a Telegram notification and optionally a public status page.

## Updating

- **Regular stacks** (your sites): *Pull and redeploy* in Portainer.
- **This stack:** `sudo scripts/redeploy-blackopsdocker`. It starts a temporary Portainer, removes the main one, deploys the stack from GitHub with the saved variables and deletes the temporary one. The main Portainer comes back with its data and keeps managing the stack. Traefik is recreated for a few seconds: if you run a standby server with a virtual IP (keepalived), stop it first so it does not take over.

## Security

- Only 80/443 are open; every other port (9000, 8082, 9090, 16686, 61208) stays inside the `web` network.
- Traefik dashboard: `api.insecure: false` plus basic auth.
- `.env`, `acme.json`, logs and Portainer/Kuma data are in `.gitignore`.
- Uptime Kuma and Portainer mount `docker.sock`: use strong passwords.

## License

MIT
