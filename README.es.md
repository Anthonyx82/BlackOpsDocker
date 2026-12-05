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
| **telegram-ip-bot** | Avisa por Telegram cuando cambia la IP pública | — |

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
│   ├── dynamic_conf.yml      # middlewares de ejemplo (rate limit, fail2ban, sablier)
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

- Solo 80/443 abiertos; el resto de puertos (9000, 8082, 9090, 16686, 61208) solo dentro de la red `web`.
- El dashboard de Traefik va con `api.insecure: false` y basic auth.
- `.env`, `acme.json`, logs y datos de Portainer y Kuma están en `.gitignore`.
- Uptime Kuma y Portainer montan `docker.sock`: protege bien sus contraseñas.

## Licencia

MIT
