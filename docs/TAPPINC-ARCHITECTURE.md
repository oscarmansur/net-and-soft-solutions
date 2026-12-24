# Arquitectura TAPPINC — Infraestructura Supervisada

**Servidor producción:** IT Support `12.167.236.72` — Ubuntu 24.04 LTS
**Plataforma de despliegue:** Coolify en SRVMP3DEV `10.3.110.35`
**Documento gemelo de:** `ARCHITECTURE.md` (ecosistema Net & Soft, sept-2026)
**Última auditoría:** 24 diciembre 2026 — Argos control-plane bajo Coolify / runtime v7.9.0 / telemetría operativa end-to-end
**Monitoreo:** ccw-watch + Telegram (alertas cruzadas TAPPINC activas desde dic-2026)

---

## 1. Matriz de Servicios TAPPINC (producción: IT Support `12.167.236.72`)

| Servicio | Directorio / Imagen | Gestor | Runtime | Puerto | Base de Datos | Acceso |
|---|---|---|---|---|---|---|
| **Argos IDE Control Plane** | imagen propia `argos-coder-control-plane:2.40.2` (Debian bookworm) construida desde `TAPPINC-COM/argos-ide@master` | **Coolify** (app `argos`, uuid `erjtclgs5ucd2zhn0gdan6j3`) | Coder v2.40.2 + Terraform + git, usuario no-root `coder` | `127.0.0.1:7080` | PostgreSQL 16 (contenedor `argos-coder-db`, volumen externo `coder_coder_pgdata_debian`) | `https://argos.netandsoft.com.ve` + wildcard `*.argos.netandsoft.com.ve` (Nginx host SSL) |
| **Workspaces Argos** (5 activos) | `ghcr.io/foxtnaider/argos-runtime:v7.9.0` (Debian bookworm) | Docker (creados/destruidos por el propio Coder vía docker.sock — nunca son apps Coolify) | Node 22 toolchain completo | dinámicos vía wildcard | volúmenes persistentes por workspace (data/home/workspaces) | `https://<ws>.argos.netandsoft.com.ve` |
| **TAPP Auth Sync** | `/home/projects/tapp-auth-sync` | `tapp-auth-sync.service` | Python/FastAPI + uvicorn | `127.0.0.1:8788` | sincronización OTP/perfiles TAPP Suite | interno |
| **TAPP Non-Invoiceable Hub** | `/home/projects/tapp-non-invoiceable` | `tapp-non-invoiceable.service` | Python/FastAPI + uvicorn (`SYNC_MODE=push`, auth `@tappinc.com` vía `:8788`) | `127.0.0.1:8789` | Snapshot persistido (`/var/lib/tapp-non-invoiceable/last_snapshot.json`) | `https://telemetry.netandsoft.com.ve/tapp-non-invoiceable/` |
| **Argos Telemetry Hub** | `/home/projects/argos-telemetry-hub` | `argos-telemetry-hub.service` | FastAPI ingestion & analytics (`/v1/ingest`, `/v1/pull`, `/v1/summary`, `/v1/projects`, `/v1/audits`) | `127.0.0.1:8787` | PostgreSQL host `argos_telemetry` | `https://telemetry.netandsoft.com.ve` |
| **Sync runtime/template** | clone SHA-256 `/home/projects/argos-ide` de `TAPPINC-COM/argos-ide` | `argos-sync.timer` (5 min) | bash + Coder API + git HTTPS token GitHub App | — | — | tags `v*.*.*` del repo canónico |

### Workspaces activos (dic-2026)

| Workspace | Usuario TAPPINC | Estado |
|---|---|---|
| `argos-Manuel-hernandez-Tappinc-argos` | Manuel-hernandez_Tappinc | healthy |
| `argos-Elisnar-mendoza-Tappinc-elisnar` | Elisnar-mendoza_Tappinc | healthy |
| `argos-igor-il-defaultws` | igor | healthy |
| `argos-wilmer-salazar-Tappinc-wilmerworkspace` | wilmer-salazar_Tappinc | healthy |
| `argos-szchmausser-vio` | szchmausser | healthy |

**Regla de identidad:** trabajo TAPP usa solo cuentas `*_Tappinc` y org GitHub `TAPPINC-COM` — **resuelto dic-2026**: repo canónico `TAPPINC-COM/argos-ide` (INTERNAL, SHA-256, historial completo migrado), acceso web/CLI verificado como `Manuel-hernandez_Tappinc`. OJO: la llave SSH local `tappinc_ed25519` autentica como Serverket, **no** como TAPP — no usarla para el canónico. Jamás mezclar identidades RVG/personales.

---

## 2. Plataforma Coolify (SRVMP3DEV `10.3.110.35`)

- **Coolify `4.13.x`** corre en la VM interna SRVMP3DEV (API local `127.0.0.1:8000`). GitHub no la alcanza con webhooks (RFC1918) — de ahí los pollers.
- **App `argos`** (producción): repo `TAPPINC-COM/argos-ide` rama `master`, build pack dockercompose, compose `deploy/coder/docker-compose.coolify.yml`, servidor destino `it-support-72` (proxy NONE — el edge es el nginx host de `.72`, no el proxy de Coolify). Secretos/env viven en Coolify, hash-verificados contra el `.env` legacy.
- **Auto-deploy en master:** poller `/root/argos-autodeploy/poll.sh` en SRVMP3DEV (cron cada minuto) consulta master vía GitHub App `t-a-p-p-deploy` y redespliega **solo si el diff toca `deploy/coder/docker-compose.coolify.yml` o `deploy/coder/control-plane/**`**. Commits de IDE/runtime/templates no rebotan el control-plane (esos fluyen por `argos-sync` y tags). Si el compare falla (force-push), no despliega a ciegas — WARN para revisión manual. Deploy con `force:true`; el build corre antes del recreate, downtime real ~1 min.
- **Responsabilidades que NO son de Coolify** (host-level en `.72`): nginx edge (wildcard TLS, virtualhosts argos/telemetry), workspaces de usuarios, `argos-sync.timer`, servicios adjuntos systemd (telemetry/auth/non-invoiceable), certbot.
- `vps-coder-autoupdate.timer` **retirado del flujo** (recreaba contenedores por fuera de Coolify). Limpieza Docker automática de Coolify desactivada en `.72` para no competir con imágenes/workspaces de Coder.
- **No usar `docker compose up/down` manual** sobre `argos-coder-server`/`argos-coder-db` — colisiona con Coolify. Stop/start/redeploy desde UI/API de Coolify.
- Otras apps TAPPINC en el mismo Coolify: `tapp-suite`, `masterplan`, `master-plan-3.0:prod-login-api`.

---

## 3. Coexistencia — lo que quedó en VPS2 `31.220.81.78` (Net & Soft, NO TAPPINC)

> Decisión del usuario (24-dic-2026): estos proyectos **no son TAPPINC** y **permanecen en VPS2** — no migrarlos ni apagarlos.

| Servicio | Puerto interno | Dominio |
|---|---|---|
| Proposal Builder (Docker, Debian) | `127.0.0.1:3000` | `cotiza.netandsoft.com.ve` |
| Accounting Backend (FastAPI/gunicorn) | `0.0.0.0:8000` | `acc-back.duckdns.org/accounting/` |
| API Support (Node/Express) | `127.0.0.1:3008` | `acc-back.duckdns.org/api/` |
| PostgreSQL host (accounting, api_support) | `127.0.0.1:5432` | solo localhost |

Además en VPS2 queda la **copia congelada de rollback de Argos** (del corte 23-dic): contenedor `argos-coder-db` healthy, workspaces detenidos, control-plane parado, dumps finales en `/root/argos-migration/`. Candidata a limpieza cuando el usuario autorice — ya no es rollback útil tras el re-platform a Coolify.

---

## 4. Diagrama de Arquitectura

```mermaid
flowchart TB
    subgraph WAN["Internet"]
        Dev["Developers TAPPINC\n(navegador)"]
        CF["Cloudflare zona netandsoft.com.ve\n(solo DNS: argos, *.argos, telemetry)"]
    end

    subgraph MP3["SRVMP3DEV 10.3.110.35 — Coolify"]
        Cool["Coolify 4.13\napp 'argos'"]
        Poll["argos-autodeploy poller (1 min)\nfiltro por rutas control-plane"]
    end

    subgraph VPS["IT Support 12.167.236.72 — Ubuntu 24.04"]
        subgraph Nginx["Nginx host 80/443 (edge, wildcard TLS)"]
            VArgos["argos.netandsoft.com.ve\n+ *.argos wildcard"]
            VTel["telemetry.netandsoft.com.ve"]
        end

        subgraph CoderNet["Red Docker: coder_coder_internal"]
            CoderSV["argos-coder-server\nCoder v2.40.2 Debian\n127.0.0.1:7080\n(gestionado por Coolify)"]
            CoderDB[("argos-coder-db\nPostgreSQL 16\nvol externo: coder_coder_pgdata_debian")]
        end

        subgraph Workspaces["Workspaces Docker (argos-runtime v7.9.0)"]
            WS1["Manuel-argos"]
            WS2["Elisnar-elisnar"]
            WS3["igor-IL-DefaultWS"]
            WS4["wilmer-wilmerworkspace"]
            WS5["szchmausser-vio"]
        end

        subgraph Native["Systemd nativos"]
            TappAuth["tapp-auth-sync.service\nFastAPI 127.0.0.1:8788"]
            TelHub["argos-telemetry-hub.service\n:8787 ingest/analytics"]
            NonInv["tapp-non-invoiceable.service\n:8789 push/SSE"]
        end

        subgraph Auto["Automatización host"]
            ArgosSync["argos-sync.timer (5 min)\ntags v*.*.* → template/runtime"]
            HB["itsupport-heartbeat.timer (3 min)"]
        end

        Sock["/var/run/docker.sock"]
    end

    subgraph VPS1["VPS1 207.180.192.102 — CCW Watch"]
        Watch["ccw-watchdog (3 min)\nevalúa push_agents + web_checks"]
        API["ccw-watch-api :8010\nHeartbeat receiver"]
        TG[("Telegram Bot\nalertas al usuario")]
    end

    subgraph GH["GitHub TAPPINC-COM"]
        Repo["argos-ide (SHA-256, INTERNAL)"]
        GHCR["ghcr.io/foxtnaider/argos-runtime"]
    end

    Dev --> CF --> Nginx
    VArgos -->|proxy 7080| CoderSV
    VTel --> TelHub
    VTel --> NonInv
    CoderSV --> CoderDB
    CoderSV -->|monta| Sock
    Sock -.->|provisiona| WS1
    Sock -.-> WS2
    Sock -.-> WS3
    Sock -.-> WS4
    Sock -.-> WS5

    Repo -->|clone/build master| Cool
    Poll -->|trigger deploy filtrado| Cool
    Cool -->|deploy via sentinel| CoderSV
    ArgosSync -.->|fetch tags HTTPS\nGitHub App token| Repo
    CoderSV -.->|pull runtime| GHCR

    HB -->|heartbeat 3min\nlocal_checks+failed_units| API
    API --> Watch
    Watch -->|discrepancia/fallo| TG
```

---

## 5. Pipelines de Actualización

### 5.1. Control-plane (Coolify auto-deploy)
```
push a master en TAPPINC-COM/argos-ide que toca
  deploy/coder/docker-compose.coolify.yml o deploy/coder/control-plane/**
  → poller (1 min) lo detecta → compare API confirma rutas
  → deploy Coolify force:true → build → recreate (~1 min downtime)
```
Manual: UI/API de Coolify sobre la app `argos`. Backup de seguridad: `/home/projects/argos-ide/deploy/coder/.env` legacy + compose original permiten levantar manual si Coolify cae (documentado en memoria operativa).

### 5.2. Runtime / Workspaces / Branding / Desktop (argos-sync)
```
tag v*.*.* en el canónico → argos-sync.timer (5 min) lo detecta
  → checkout tag, build/pull argos-runtime, push templates Coder,
    sync branding, build+publish instaladores desktop en /var/www/argos-downloads,
    upgrade sprint-safe de workspaces idle (busy=false)
```
Fetch por HTTPS con token de instalación de GitHub App refrescado cada 10-40 min desde SRVMP3DEV (`/etc/argos-coder/github-token` + credential helper — el token nunca se persiste en repos ni logs).

### 5.3. Versionado semántico
`package.json` es la fuente canónica; `npm run release` sincroniza backend, dashboard, README, changelog, portal downloads en un solo commit de release.

---

## 6. Telemetría (operativa end-to-end desde 24-dic-2026)

- Hub FastAPI en `127.0.0.1:8787` con PostgreSQL host `argos_telemetry`. Proyecto registrado: `argos-default` (retention 90d). Token de ingesta en `.env` (`ARGOS_DEFAULT_PROJECT_TOKEN`), admin key `ARGOS_ADMIN_KEY`.
- Contrato: `POST /v1/ingest` con batch de eventos de un solo `project_id`, header `X-Argos-Project-Token`. Consumo admin: `/v1/pull`, `/v1/summary`, `/v1/projects`, `/v1/audits`.
- **Validado end-to-end 24-dic**: ingesta local y pública vía Cloudflare 200, token inválido rechazado 403, consumo operativo. Defecto de migración (fila de proyecto perdida en el restore) corregido restaurando desde el dump final.
- Clientes: beacon template en `.orchestra/telemetry_templates/` del repo (`argos_beacon.py` / `argos-beacon.ts`, OTel-aligned, scrubbing PII/secretos, cola async). Variables por app: `ARGOS_TELEMETRY_ENDPOINT`, `ARGOS_PROJECT_ID`, `ARGOS_PROJECT_TOKEN`. **Pendiente decisión del usuario: qué apps cablear primero** — ninguna app ha reportado telemetría aún (histórico en cero).

---

## 7. Monitoreo y Alertas (alertas cruzadas TAPPINC)

| Capa | Qué verifica | Frecuencia | Alerta |
|---|---|---|---|
| **Heartbeat `.72`** (`itsupport-heartbeat.timer` → ccw-watch VPS1) | control-plane healthz, telemetry/auth/non-invoiceable 200, contenedores server+db healthy, coolify-sentinel, argos-sync.timer, unidades fallidas, disco, RAM | 3 min | Telegram si algún check falla, unidad falla, disco >85%, RAM >90% o heartbeat STALE >10 min |
| **Heartbeat VPS2** (`vps2-heartbeat.timer`) | cotiza 200, accounting-backend, api-support, contenedores Debian, git-watchdog, ≥3 contenedores, unidades fallidas | 3 min | igual |
| **Web checks externos** (desde VPS1) | `cotiza.netandsoft.com.ve/login` y `/`, **`argos.netandsoft.com.ve/healthz`**, **`telemetry.netandsoft.com.ve/health`** → HTTP 200 | 3 min | Telegram si no responde |
| **Reporte `/status` Shuru** | agrupado por empresa › servidor › servicio | bajo demanda | panel bot |

**Canal:** bot Telegram compartido con ccw-watch. Credenciales en `/root/.ccw-notify.env` (0600) — nunca en repos.
**Logs:** `/var/log/itsupport-heartbeat.log`, `/var/log/vps2-heartbeat.log` (solo errores de envío).

---

## 8. Seguridad

1. **Cero exposición directa:** 7080, 8787-8789, 5432 solo localhost o red Docker interna. Todo el tráfico público pasa por Nginx SSL (edge host) o Cloudflare proxy (telemetry).
2. **Cero Alpine/musl** en contenedores de producción TAPPINC.
3. **Coder corre como usuario no-root** con acceso al docker.sock vía `group_add` numérico (`DOCKER_GID=996` en `.72`).
4. **Artefactos verificados:** build de Coder valida SHA256 del `.deb` oficial y de Terraform.
5. **Repo canónico SHA-256** en org enterprise `TAPPINC-COM`; pushes con identidad `Manuel Hernandez <manuel.hernandez@tappinc.com>`.
6. **Secretos centralizados en Coolify** para el control-plane; los `.env` legacy en el host son solo respaldo de emergencia.
7. **Tokens de corta vida** para git fetch (GitHub App installation tokens, 60 min, refresh automático).
8. **fail2ban** activo; certbot renueva SSL automáticamente (wildcard argos válido hasta 2027-03).
9. **Backups:** dumps pre-cutover en `/root/argos-migration/` de `.72`; `pg-backup-accounting.timer` diario en VPS2.

---

## 9. Riesgos y pendientes conocidos

| Item | Estado |
|---|---|
| Login OIDC end-to-end post-Coolify | envs verificados por hash y presencia; falta validación de usuario real en `/login` |
| ~~Cert zombie `itsopport.duckdns.org`~~ RESUELTO 24-dic | cert eliminado con aprobación del usuario (nombre duckdns vestigial, reemplazado por `support.tappinc.com`); pipeline certbot verificado y `support.tappinc.com` regenerado (89 días). Único residuo: entrada DNS en panel DuckDNS apuntando a VPS1 — requiere acceso a la cuenta DuckDNS, fuera de alcance servidor |
| Rollback congelado de Argos en VPS2 | ya no útil post-Coolify; limpieza pendiente de autorización |
| Apps cliente de telemetría sin cablear | infraestructura lista; decisión de producto pendiente |
| Rotación passwords PostgreSQL locales telemetry/auth en `.72` | pendiente de hardening post-migración (DSNs expuestos accidentalmente en sesión previa) |
| Ciclo positivo del poller autodeploy | caso negativo probado en vivo (SKIP correcto en commit de docs); primer deploy real de control-plane pendiente de observación |
| SMTP de Proposal (`SMTP_PASSWORD`) | vacío desde siempre — la app no envía emails; requiere app password de Google Workspace si se quiere activar |
| Vulnerabilidades npm preexistentes en Proposal (10 high, 1 critical) | pendiente de sprint de dependencias, no relacionado con infraestructura |
