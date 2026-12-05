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
│   ├── dynamic_conf.yml      # security: fail2ban, rate limit, headers, TLS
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

Every HTTPS route goes through the global **`secure-chain`** (`traefik/dynamic_conf.yml`), attached in `traefik.yml` to the `websecure` entrypoint. No per-site labels are needed.

| Layer | What it does |
|---|---|
| **Fail2ban** (plugin `tomMoulard/fail2ban` v0.11) | Blocks and bans scanner paths at once (`/.env`, `/.git`, `wp-login.php`, `phpmyadmin`, `cgi-bin`…). Counts 401/403/405 per IP: 20 in 10 min means a 3 h ban. The ban applies to **every domain** and survives restarts (`logs/fail2ban-jail.csv`). LAN and Docker networks are allowlisted. |
| **Real IP behind Cloudflare** | When domains use Cloudflare's proxy (orange cloud), Traefik only trusts `X-Forwarded-For` coming from [Cloudflare's IPs](https://www.cloudflare.com/ips/) (`forwardedHeaders.trustedIPs`), and fail2ban, rate limit and inflight count the visitor's IP instead of Cloudflare's. A ban never blocks everyone behind the same edge, and nobody can spoof the header by connecting directly. |
| **Rate limit** | 100 req/s per IP (bursts of 300) → 429. |
| **InFlightReq** | At most 100 concurrent requests per IP. |
| **Headers** | 1-year HSTS with subdomains, `X-Frame-Options: SAMEORIGIN`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`; strips `Server`, `X-Powered-By` and the client's `Forwarded` header. |
| **TLS** | TLS 1.2 minimum, ECDHE + AEAD suites only, X25519/P-256/P-384 curves and `sniStrict` (connections to the bare IP are refused). |
| **HTTP entrypoint** | All `:80` traffic redirects to HTTPS (301); Let's Encrypt's ACME challenge still works. |
| **Odd requests** | `aliasHeadersStrategy: delete` (headers like `X_Auth_User` that alias `X-Auth-User`) and `%00` / `%5C` in the path are rejected. |

Also:

- Only 80/443 are open. Every other port (9000, 8082, 9090, 16686, 61208) stays inside the `web` network.
- Admin UIs use basic auth (bcrypt), and the dashboard runs with `api.insecure: false`.
- `.env`, `acme.json`, logs and Portainer/Kuma data are in `.gitignore`.
- Uptime Kuma and Portainer mount `docker.sock`: use strong passwords.

To list or lift bans:

```bash
cat traefik/logs/fail2ban-jail.csv           # IP,date of each ban
docker logs traefik 2>&1 | grep -i fail2ban   # plugin errors only
# unban: delete its lines from the csv and restart Traefik
```

If a site needs something different (e.g. being embedded in an iframe), give it its own `headers` middleware via labels: it runs after the global chain.

To rotate the ban file, sample `/etc/logrotate.d/traefik-fail2ban`:

```
/mnt/raid0/BlackOpsDocker/traefik/logs/fail2ban-jail.csv {
  weekly
  rotate 2
  maxsize 5M
  compress
  missingok
  notifempty
  copytruncate
}
```

## License

MIT
