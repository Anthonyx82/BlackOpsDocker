<p align="right">
  <a href="README.md">English 🇬🇧</a> | <strong>Español 🇪🇸</strong>
</p>

# BlackOpsDocker

Stack base de un homelab o servidor con Docker: **proxy inverso con HTTPS automático** y **monitorización completa**, todo en un solo `docker-compose.yml` que se despliega desde Portainer.

| Servicio | Para qué sirve | URL de ejemplo |
|---|---|---|
| **Traefik 3** | Proxy inverso, certificados Let's Encrypt, basic auth y redirecciones | `dashboard.tudominio.com` |
| **Prometheus** | Métricas de Traefik (peticiones, códigos, latencias por servicio) | `prometheus.tudominio.com` |
| **Jaeger** | Trazas de cada petición que pasa por Traefik (OpenTelemetry) | `jaeger.tudominio.com` |
| **Uptime Kuma** | Disponibilidad de webs, puertos y contenedores; página de estado pública y avisos por Telegram | `status.tudominio.com` |
| **Glances** | CPU, RAM, discos, red, sensores y contenedores del host en tiempo real | `performance.tudominio.com` |
| **Portainer CE + agente** | Despliega y actualiza todos los stacks desde sus repos de GitHub | `portainer.tudominio.com` |
| **telegram-ip-bot** | Envía la IP pública por Telegram cada 10 min | — |

Guía completa con capturas: **https://www.web82.es/html/SysAdmin/inverso.html**

![Arquitectura](docs/arquitectura.svg)

---

## Cómo funciona

- Traefik es lo **único** que publica puertos (80 y 443). El resto de servicios, y cualquier web que despliegues después, se une a la red externa `web` y se anuncia con **labels**:

  ```yaml
  networks: [web]
  labels:
    - "traefik.enable=true"
    - "traefik.http.routers.miweb.rule=Host(`miweb.tudominio.com`)"
    - "traefik.http.routers.miweb.entrypoints=websecure"
    - "traefik.http.routers.miweb.tls.certresolver=myresolver"
    - "traefik.http.services.miweb.loadbalancer.server.port=80"
  ```

- `exposedByDefault: false`: ningún contenedor se publica si no lleva `traefik.enable=true`.
- Los paneles de administración (dashboard de Traefik, Prometheus, Jaeger y Glances) van protegidos con **basic auth** (hash bcrypt en `.env`).
- Traefik envía **métricas** a Prometheus (entrypoint `metrics`, puerto 8082 solo interno) y **trazas** a Jaeger (OTLP HTTP, `jaeger:4318`).
- El entrypoint `websecure` tiene `readTimeout: 3600s` para permitir subidas grandes (p. ej. el gestor de archivos de Pterodactyl).

## Estructura

```
.
├── docker-compose.yml        # el stack completo (lo que despliega Portainer)
├── .env.example              # variables necesarias (copiar a .env)
├── traefik/
│   ├── traefik.yml           # configuración estática de Traefik
│   ├── dynamic_conf.yml      # seguridad: fail2ban, rate limit, cabeceras, TLS
│   ├── acme.json             # certificados (NO versionado, chmod 600)
│   └── logs/                 # access.log (NO versionado; rotarlo con logrotate)
├── prometheus/prometheus.yml # qué scrapea Prometheus
├── akuma/                    # datos de Uptime Kuma (solo db-config.json versionado)
├── portainer/                # datos de Portainer (NO versionado)
├── scripts/redeploy-blackopsdocker
└── docs/arquitectura.svg
```

Los volúmenes son *bind mounts* a `/mnt/raid0/BlackOpsDocker/...`. Si clonas en otra ruta, cambia los `device:` del final de `docker-compose.yml`.

---

## Puesta en marcha desde cero

Requisitos: Docker + Docker Compose v2, un dominio con los subdominios apuntando a tu IP y los puertos **80 y 443** redirigidos al servidor.

1. **Clonar** en la ruta que usan los volúmenes:

   ```bash
   sudo git clone https://github.com/Anthonyx82/BlackOpsDocker.git /mnt/raid0/BlackOpsDocker
   cd /mnt/raid0/BlackOpsDocker
   ```

2. **Red y ficheros** que no van en Git:

   ```bash
   docker network create web
   mkdir -p traefik/logs portainer akuma
   touch traefik/acme.json && chmod 600 traefik/acme.json
   ```

3. **Variables:** `cp .env.example .env` y rellénalo. Los hashes de basic auth se generan así (paquete `apache2-utils`):

   ```bash
   htpasswd -nbB admin 'tu_contraseña'
   # admin:$2y$05$....   → pégalo tal cual en .env, sin comillas
   ```

4. **Ajustar dominios y email:** cambia `web82.es` por tu dominio en los `Host(...)` de `docker-compose.yml` y pon tu email en `traefik/traefik.yml` (`certificatesResolvers.myresolver.acme.email`).

5. **Primer arranque** (Portainer todavía no existe, así que va a mano):

   ```bash
   docker compose up -d
   docker compose ps
   ```

   En uno o dos minutos Traefik habrá pedido los certificados. Entra en `https://portainer.tudominio.com` y crea el usuario administrador **antes de 5 minutos** (Portainer se bloquea si no).

6. **Pasarlo a Portainer** (para gestionarlo desde Git como el resto): *Stacks → Add stack → Repository*, con
   - Repository URL: `https://github.com/Anthonyx82/BlackOpsDocker` (o tu fork) y *Reference* `refs/heads/main`.
   - Compose path: `docker-compose.yml`.
   - *Environment variables → Load variables from .env file* (sube tu `.env`).

   Como Portainer va **dentro** de este stack, no puede redesplegarse a sí mismo: el primer despliegue y los siguientes se hacen con `scripts/redeploy-blackopsdocker` (ver abajo).

7. **Uptime Kuma:** en `https://status.tudominio.com` crea los monitores, una notificación de Telegram y, si quieres, una página de estado pública.

## Actualizar

- **Stacks normales** (tus webs): en Portainer, *Pull and redeploy*.
- **Este stack:** `sudo scripts/redeploy-blackopsdocker`. El script arranca un Portainer temporal, quita el principal, despliega el stack desde GitHub con las variables guardadas y borra el temporal. El Portainer principal vuelve con sus datos y sigue gestionando el stack. Traefik se recrea unos segundos: si tienes un servidor de reserva con IP virtual (keepalived), páralo antes para que no tome la IP.

## Seguridad

Toda ruta HTTPS pasa por la cadena global **`secure-chain`** (`traefik/dynamic_conf.yml`), aplicada desde `traefik.yml` a la entrada `websecure`. No hay que añadir labels a cada web.

| Capa | Qué hace |
|---|---|
| **Fail2ban** (plugin `tomMoulard/fail2ban` v0.11) | Bloquea y banea al momento las rutas típicas de escáneres (`/.env`, `/.git`, `wp-login.php`, `phpmyadmin`, `cgi-bin`…). Cuenta los 401/403/405 de cada IP: con 20 en 10 min, ban de 3 h. El ban vale para **todos los dominios** y sobrevive a reinicios (`logs/fail2ban-jail.csv`). LAN y redes Docker en lista blanca. |
| **IP real detrás de Cloudflare** | Si los dominios van con el proxy de Cloudflare (nube naranja), Traefik solo confía en el `X-Forwarded-For` que llega desde las [IPs de Cloudflare](https://www.cloudflare.com/ips/) (`forwardedHeaders.trustedIPs`), y fail2ban, el rate limit y el inflight cuentan por la IP del visitante, no por la de Cloudflare. Así un ban no corta a todos los que entran por el mismo nodo, y nadie puede falsear la cabecera conectándose directo. |
| **Rate limit** | 100 peticiones/s por IP (ráfagas de 300) → 429. |
| **InFlightReq** | Máximo 100 peticiones simultáneas por IP. |
| **Cabeceras** | HSTS 1 año con subdominios, `X-Frame-Options: SAMEORIGIN`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`; quita `Server`, `X-Powered-By` y la cabecera `Forwarded` del cliente. |
| **TLS** | Mínimo TLS 1.2, solo suites ECDHE con AEAD, curvas X25519/P-256/P-384 y `sniStrict` (las conexiones a la IP sin dominio se rechazan). |
| **Entrada HTTP** | Todo `:80` redirige a HTTPS (301); el reto ACME de Let's Encrypt sigue funcionando. |
| **Peticiones raras** | `aliasHeadersStrategy: delete` (cabeceras tipo `X_Auth_User` que imitan a `X-Auth-User`) y rechazo de `%00` y `%5C` en la ruta. |

Además:

- Solo están abiertos 80/443. El resto de puertos (9000, 8082, 9090, 16686, 61208) solo se ven dentro de la red `web`.
- Los paneles de administración van con basic auth (bcrypt), y el dashboard con `api.insecure: false`.
- `.env`, `acme.json`, los logs y los datos de Portainer y Kuma están en `.gitignore`.
- Uptime Kuma y Portainer montan `docker.sock`: usa contraseñas fuertes.

Para ver o quitar bans:

```bash
cat traefik/logs/fail2ban-jail.csv           # IP,fecha de cada ban
docker logs traefik 2>&1 | grep -i fail2ban   # solo errores del plugin
# desbanear: borra sus líneas del csv y reinicia Traefik
```

Si alguna web necesita otra cosa (p. ej. dejar que la incrusten en un iframe), crea su propio middleware `headers` y añádelo por labels: se aplica después de la cadena global.

Para rotar el fichero de bans, ejemplo de `/etc/logrotate.d/traefik-fail2ban`:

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

## Licencia

MIT
