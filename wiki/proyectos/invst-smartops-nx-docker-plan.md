---
title: "Plan Akatsuki: INVST SmartOps (Sepresta.app) — Monorepo Nx + Docker"
type: "project"
area: "proyectos"
status: "planificado"
created: 2026-12-15
updated: 2026-12-15
sources:
  - "raw/proyectos/repos/smartops-audit/Invst-smartops-api"
  - "raw/proyectos/repos/smartops-audit/Invst-smartops-front"
  - "wiki/proyectos/smartops-github-audit-pain.md"
  - "wiki/proyectos/masterhub-mg-hub.md"
  - "wiki/programacion/estandar-prisma-v7-monorepo-masterhub.md"
  - "wiki/programacion/guia-git-promocion-selectiva-staging-main.md"
tags:
  - smartops
  - invst
  - seprestaapp
  - nx
  - docker
  - nestjs
  - nextjs
  - prisma
  - postgresql
  - akatsuki
  - arquitectura
  - migracion
---

# Plan Akatsuki — INVST SmartOps (Sepresta.app) → Monorepo Nx + Docker

> *"Primero se contiene el riesgo; después se construye la arquitectura."*

**Cliente / Líder Supremo**: 👑 El Señor (Víctor Montoya)
**Orquestación**: 🤵 ALFRED
**Equipo Akatsuki**: ☁️ Pain (PM), 🐍 Orochimaru (Arquitectura/DevOps), 💍 Frodo (Nx/Docker/CI-CD), 🖤 Kakuzu / ⛏️ Gimli (Backend NestJS), 🔮 Galadriel (PostgreSQL/Prisma), 👁️ Itachi / 🏹 Legolas (Frontend Next.js), 🦋 Konan / 🎨 Sai (UI/UX y marca), 💀 Hidan (QA), 💣 Deidara (Red Team), 🦂 Sasori (Blue Team), 🌿 Zetsu (Documentación).
**Fecha de planificación**: 2026-12-15
**Estado**: Planificación guardada para ejecución el 2026-12-16; decisiones D1–D6 pendientes de El Señor.
**Duración estimada**: 6 sprints × 2 semanas (~12 semanas) + ventana de cutover.
**Esfuerzo preliminar**: 158 SP (se recalibra al cierre del Sprint 0).

> **Alcance**: este plan cubre exclusivamente la plataforma de préstamos e inversiones compuesta por `Invst-smartops-api` + `Invst-smartops-front` (otrora **Sepresta.app**). No cubre SmartOps VE (booking/e-commerce/IA), ni el Quant Engine, ni los repositorios de trading.

---

## 1. Resumen ejecutivo

1. **Objetivo**: lleva la plataforma INVST SmartOps a un **monorepo Nx + Docker** con stack NestJS + Next.js, PostgreSQL + Prisma y CI/CD, replicando el patrón operativo de **MasterHub (MG-HUB)**: `api-gateway` central, servicios especializados, frontend Next.js, contenedores, ramas `dev → staging → main` y despliegue automatizado.
2. **Estrategia recomendada**: mantener el **núcleo financiero como monolito modular NestJS** dentro de Nx (`apps/core-ms`) con dominios separados en `libs/`; separar únicamente `api-gateway` y `auth-ms` desde el inicio. Esto preserva transacciones ACID en préstamos, inversiones, pools, wallets y ledger, y permite extraer microservicios después sin rehacer el dominio.
3. **Decisión crítica bloqueante**: el modelo actual promete **rendimientos mensuales garantizados del 3 % al 8 % sin vínculo con PnL** (hallazgo H3 de la auditoría). No debe migrarse a producción sin decisión de producto y revisión legal; la migración técnica no valida ese modelo de negocio.
4. **Entregables**: repositorio Nx, `api-gateway`, `auth-ms`, `core-ms`, `apps/web`, Docker Compose de desarrollo y producción, pipeline CI/CD, migración ETL Mongo → PostgreSQL con reconciliación, pruebas > 85 %, pentest, documentación y despliegue en staging.

---

## 2. Estado actual verificado

| Componente | Stack | Tamaño / actividad | Hallazgo principal |
| :--- | :--- | :--- | :--- |
| `Invst-smartops-api` | Node 22, Express 5, MongoDB/Mongoose, JWT, Swagger | ~10,900 LOC; 23 commits; 2025-09-01 → 2025-11-26; 10 módulos y 8 modelos | Sin tests reales, sin `.env.example`, sin rate limiting; `docker-compose.yml` solo levanta la API (sin MongoDB). |
| `Invst-smartops-front` | Next.js 16, React 19, Tailwind 4, JavaScript, Axios | ~14,100 LOC; 26 commits; 2025-10-27 → 2025-11-26; 19 páginas | Front funcional pero en JS (no TS) y acoplado a endpoints legacy; branding Sepresta.app en 4 archivos. |
| Origen Sepresta.app | Rebranding del par Invst-smartops | 2025-11-24 (commits `759c416` y `38845e5`) | El paquete cambió de `smartops-invs` a `sepresta-app-api`; Swagger y Docker pasaron a Sepresta.app; el front estrenó branding y módulos de préstamos. |
| Auditoría Pain | — | 2026-12-09 | Rendimientos garantizados sin respaldo (H3); cero tests en 6 de 8 repos; sin CI/CD ni observabilidad. |

**Módulos funcionales a preservar**: auth, admin, users, investments, pools, loans, transactions, notifications, wallet-addresses y binances (servicio de apoyo). El front tiene pantallas de dashboard, inversiones, pools, préstamos, usuarios, administración, depósitos, retiros y notificaciones.

**Referencias**: [[smartops-github-audit-pain]] · [[smartops-clickup-backlog]] · `raw/proyectos/repos/smartops-audit/`.

---

## 3. Arquitectura de referencia: MasterHub (MG-HUB)

| Patrón MasterHub | Adaptación a INVST SmartOps |
| :--- | :--- |
| Nx 23 + npm workspaces + SWC | Mismo workspace; Nx fija versiones y caching de build. |
| `api-gateway` + microservicios NestJS | `api-gateway`, `auth-ms` y `core-ms` modular; extracción futura de `notifications-ms` y dominios financieros si la escala lo exige. |
| Next.js como app del monorepo | `apps/web` con Next.js 16 App Router. |
| PostgreSQL + Prisma 7 por servicio | `auth_db` y `core_db` en PostgreSQL; `prisma.config.ts` por servicio. |
| Docker Compose + GitHub Actions + VPS | Compose dev/prod, pipeline CI y despliegue a staging/producción. |
| Ramas `dev → staging → main` | Mismo flujo con promoción selectiva y PR de release. |
| Comandos `docker:up`, `start:all` | `npm run docker:up`, `npm run start:all` y `npx nx run-many -t ...`. |

**Nota de criterio**: MasterHub separa más microservicios porque su dominio es corporativo multi-departamento. Para un producto financiero pequeño, fragmentar préstamos, pools y transacciones en bases distintas desde el día 1 introduce transacciones distribuidas, sagas y outbox sin necesidad. Por eso el núcleo financiero arranca unido y **listo para extraerse**.

---

## 4. Arquitectura objetivo propuesta

### 4.1 Topología

```mermaid
flowchart LR
    WEB["apps/web<br/>Next.js 16"] --> GW["apps/api-gateway<br/>NestJS REST"]
    GW --> AUTH["apps/auth-ms<br/>Usuarios · JWT · RBAC"]
    GW --> CORE["apps/core-ms<br/>loans · investments · pools<br/>transactions · wallets · admin"]
    AUTH --> ADB[("PostgreSQL<br/>auth_db")]
    CORE --> CDB[("PostgreSQL<br/>core_db")]
    CORE -. "Outbox / eventos" .-> NOTI["apps/notifications-ms<br/>(fase 2 opcional)"]
    NOTI -.-> NDB[("notifications_db")]
```

### 4.2 Aplicaciones

| App | Responsabilidad | Base de datos | Sprint |
| :--- | :--- | :--- | :---: |
| `apps/api-gateway` | Único punto HTTP público: routing, verificación JWT, rate limiting, CORS, validación global, request-id, Swagger, `/health` y `/ready`. | — | 1 |
| `apps/auth-ms` | Registro, login, refresh tokens, perfiles, roles/permisos, auditoría de accesos. | `auth_db` | 1 |
| `apps/core-ms` | Núcleo financiero modular: loans, investments, pools, transactions, wallets, admin y notificaciones base. | `core_db` | 1–3 |
| `apps/web` | Frontend Next.js 16 App Router; consume únicamente el gateway. | — | 4 |
| `apps/notifications-ms` | Consumidor de eventos/outbox para email y notificaciones in-app. Se activa cuando exista cola o volumen que lo justifique. | `notifications_db` | Fase 2 |

### 4.3 Librerías Nx

```text
apps/
  api-gateway/
  auth-ms/
  core-ms/
  notifications-ms/        # fase 2
  web/
libs/
  contracts/               # DTOs, enums, tipos, esquemas de respuesta
  common/                  # filtros, interceptores, logging, config, errores
  auth/                    # guards, decoradores, matriz de permisos
  domain/
    loans/
    investments/
    pools/
    transactions/
    wallets/
  notifications/
  ui/
  testing/
docker/
  Dockerfile.api
  Dockerfile.web
  nginx/
scripts/
  migration/               # ETL Mongo → PostgreSQL
.github/workflows/
docker-compose.yml
docker-compose.prod.yml
nx.json
package.json
tsconfig.base.json
.env.example
```

Cada microservicio tiene su propio `prisma/schema.prisma`, `prisma.config.ts` y `package.json` con la versión de Prisma fijada en la raíz (estándar Prisma 7 documentado en [[estandar-prisma-v7-monorepo-masterhub]]).

### 4.4 Decisiones arquitectónicas (ADR) y decisiones para El Señor

| ID | Decisión | Recomendación | Estado |
| :---: | :--- | :--- | :--- |
| **D1** | Marca y nombre del producto/repo | Definir si se conserva **Sepresta.app** o se unifica a **INVST SmartOps**; el front aún muestra Sepresta.app y el paquete se llama `sepresta-app-api`. | Pendiente (El Señor) |
| **D2** | Motor de datos | **PostgreSQL 16 + Prisma 7** (alineado a MasterHub, ACID, `Decimal`, migraciones). Alternativa: conservar MongoDB para reducir alcance. | Recomendado |
| **D3** | Granularidad backend | **Monolito modular `core-ms`** + `auth-ms` + `api-gateway`; extraer `loans-ms`, `pools-ms`, `transactions-ms` solo con evidencia de carga/equipo. | Recomendado |
| **D4** | Repositorio | Crear monorepo privado nuevo (nombre de trabajo `invst-smartops`) y archivar los dos repos legacy tras el cutover, conservándolos como referencia. | Recomendado |
| **D5** | Modelo de rendimientos / cumplimiento | Suspender el modelo de rendimientos garantizados hasta dictamen legal; definir rendimiento variable y auditable vinculado a PnL antes de abrir captación. | **Bloqueante de negocio** |
| **D6** | Hosting | VPS/Coolify propio en staging y producción, siguiendo el patrón MasterHub; **no compartir bases de datos de producción** con MasterHub. | Recomendado |

Si El Señor no indica lo contrario, el plan asume **D2 = PostgreSQL + Prisma**, **D3 = núcleo modular**, **D4 = repositorio nuevo** y **D6 = VPS separado**. D1 y D5 requieren respuesta explícita.

### 4.5 Modelo de datos v1

**Auth (`auth_db`)**
- `User`, `Role`, `Permission`, `UserRole`, `RefreshToken`, `AuthAuditLog`.

**Core (`core_db`)**
- `InvestmentPool`, `PoolMember`, `PoolPerformanceRecord`, `Investment`, `Payout`.
- `Loan`, `LoanCollateral`, `LoanRepayment`.
- `Transaction`, `LedgerEntry`, `WalletAddress`.
- `Notification`, `AdminLog`.
- Campos transversales: `legacyId`, `createdAt`, `updatedAt`, `createdBy`, `status`, `version`.
- Montos en `Decimal` (o entero en unidades mínimas); **nunca** `number` flotante. `LedgerEntry` será la fuente inmutable de todo movimiento de balance; los saldos se derivan/reconcilian contra el ledger.

**Reconciliación ETL**: mapear `ObjectId` → UUID conservando `legacyId`; comparar por colección: conteos, sumas monetarias por usuario, pool, préstamo y transacción; reporte de diferencias antes de aprobar el cutover.

---

## 5. Infraestructura, seguridad y operación

### 5.1 Docker

- `docker-compose.yml` (dev): `postgres` (dos bases), `mailpit`, `auth-ms`, `core-ms`, `api-gateway`, `web`; healthchecks, redes internas, volúmenes persistentes.
- `docker-compose.prod.yml`: imágenes construidas por CI, `restart: unless-stopped`, puertos de base de datos no expuestos, proxy reverso con TLS (Nginx/Caddy) y `prisma migrate deploy` antes de levantar tráfico.
- Dockerfiles multi-stage (Node 22 Alpine), usuario no-root y build cacheado. Next.js con `output: "standalone"`.
- `.env.example` completo: `NODE_ENV`, `DATABASE_URL_AUTH`, `DATABASE_URL_CORE`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `CORS_ORIGINS`, SMTP, URLs de gateway y web. **Ningún `.env` real en Git.**

### 5.2 API y seguridad

- REST versionado `/api/v1`, OpenAPI/Swagger generado desde NestJS.
- DTOs con `class-validator`; respuestas de error estandarizadas; paginación y filtros consistentes.
- JWT de acceso corto + refresh token rotativo; RBAC con roles `admin`, `pool_manager`, `investor` y permisos granulares.
- Rate limiting en login/registro y endpoints sensibles; bloqueo progresivo; CORS allowlist; Helmet; logs sin PII.
- Secret scanning (gitleaks) y `npm audit` en CI; escaneo de imágenes con Trivy; pentest OWASP por Deidara y remediación por Sasori.
- Adapters para Binance y wallets con idempotencia, timeouts, reintentos y mocks en tests.

### 5.3 CI/CD y entornos

- **CI** (PR y push): `npm ci`, `nx affected -t lint test build`, `prisma validate`, tests de integración con Postgres de servicio, build de imágenes Docker.
- **CD staging**: push/merge a `staging` → build/push de imágenes → despliegue SSH/Coolify → `prisma migrate deploy` → health checks.
- **Producción**: promoción selectiva a `main` (cherry-pick/PR de release) → mismo pipeline con aprobación y verificación.
- Ramas: `dev` (integración), `staging` (preproducción), `main` (producción). Releases con tag semántico.
- Observabilidad: pino/JSON logs, request-id, métricas básicas, `/health` y `/ready`; backups diarios de PostgreSQL con prueba de restauración documentada.

---

## 6. Roadmap y backlog

**Duración**: 6 sprints de 2 semanas (~12 semanas) + ventana de cutover. **Total preliminar**: 158 SP. Los sprints son secuenciales en dependencias, pero frontend puede adelantarse en cuanto el gateway exponga contratos estables.

### Sprint 0 — Fundación, decisiones y andamiaje (22 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S0-01 | ADR de arquitectura, alcance y decisiones D1–D6 | 3 | ☁️ Pain / 🐍 Orochimaru |
| S0-02 | Matriz de paridad funcional (endpoints legacy vs dominio objetivo) | 5 | ☁️ Pain / 🖤 Kakuzu |
| S0-03 | Scaffold Nx: apps/libs base, TypeScript estricto, lint/format | 5 | 💍 Frodo |
| S0-04 | Docker Compose base + `.env.example` | 3 | 💍 Frodo |
| S0-05 | CI skeleton + flujo de ramas dev/staging/main | 3 | 💍 Frodo / 🐍 Orochimaru |
| S0-06 | Inventario de datos y plan ETL Mongo → PostgreSQL | 3 | 🖤 Kakuzu / 🔮 Galadriel |

### Sprint 1 — Plataforma base (26 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S1-01 | `auth-ms`: registro, login, perfiles, RBAC, JWT y refresh | 8 | 🖤 Kakuzu / ⛏️ Gimli |
| S1-02 | `api-gateway` + `contracts` y `common` libs | 5 | 🖤 Kakuzu / ⛏️ Gimli |
| S1-03 | `core-ms` base + Prisma 7 + migraciones | 5 | 🖤 Kakuzu / 🔮 Galadriel |
| S1-04 | Compose dev con Postgres, Mailpit, servicios y healthchecks | 3 | 💍 Frodo |
| S1-05 | CI de tests/build/Docker + seeds y fixtures base | 3 | 💍 Frodo / 💀 Hidan |
| S1-06 | `apps/web` esqueleto + cliente API tipado | 2 | 👁️ Itachi / 🏹 Legolas |

### Sprint 2 — Inversiones, pools y ETL inicial (28 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S2-01 | Dominio pools e investments (backend) | 8 | 🖤 Kakuzu / 🔮 Galadriel |
| S2-02 | Aprobaciones, pagos y dashboards de administración | 8 | 🖤 Kakuzu |
| S2-03 | Notificaciones base (in-app/email) | 3 | 🖤 Kakuzu |
| S2-04 | ETL de usuarios, pools e inversiones | 5 | 🔮 Galadriel / 🖤 Kakuzu |
| S2-05 | Pruebas de dominio + reconciliación de datos | 4 | 💀 Hidan |

### Sprint 3 — Préstamos, transacciones y wallets (30 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S3-01 | Ciclo de vida completo de préstamos: solicitud, validación, colateral, aprobación, pago, mora y liquidación | 13 | 🖤 Kakuzu / ⛏️ Gimli |
| S3-02 | Transacciones, ledger inmutable, wallet addresses, depósitos y retiros | 8 | 🖤 Kakuzu / 🔮 Galadriel |
| S3-03 | Operaciones administrativas de préstamos + audit logs | 3 | 🖤 Kakuzu |
| S3-04 | ETL de préstamos, transacciones, wallets y notificaciones | 4 | 🔮 Galadriel |
| S3-05 | Pruebas y reconciliación de saldos | 2 | 💀 Hidan |

### Sprint 4 — Frontend y paridad funcional (26 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S4-01 | App web integrada en Nx: auth, layout, rutas y cliente tipado | 5 | 👁️ Itachi / 🏹 Legolas |
| S4-02 | Migración de pantallas de préstamos (usuario y admin) | 8 | 👁️ Itachi / 🏹 Legolas |
| S4-03 | Migración de pools, inversiones, transacciones y administración | 8 | 👁️ Itachi / 🏹 Legolas |
| S4-04 | Tokens de diseño, marca y pulido UX | 3 | 🦋 Konan / 🎨 Sai |
| S4-05 | Pruebas E2E Playwright (humo) | 2 | 💀 Hidan |

### Sprint 5 — Hardening, seguridad y release (26 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S5-01 | Cobertura > 85 % y quality gate en dominios financieros | 6 | 💀 Hidan |
| S5-02 | Pentest OWASP, remediación y retest | 8 | 💣 Deidara / 🦂 Sasori |
| S5-03 | CD a staging, migraciones y backups | 5 | 💍 Frodo / 🐍 Orochimaru |
| S5-04 | Observabilidad, health/ready y runbooks | 3 | 🐍 Orochimaru / 💍 Frodo |
| S5-05 | Documentación: OpenAPI, C4, manual y cutover/rollback | 4 | 🌿 Zetsu |

**Total**: 158 SP.

---

## 7. Criterios de aceptación clave (Gherkin)

**Monorepo + Docker local**
- **Dado** un clon limpio del repositorio
- **Cuando** ejecuto `npm ci && docker compose up -d --build`
- **Entonces** `postgres`, `auth-ms`, `core-ms`, `api-gateway` y `web` quedan `healthy`; `/health` del gateway responde 200 y la web responde 200.

**Autenticación y RBAC**
- **Dado** un usuario registrado
- **Cuando** inicia sesión con credenciales válidas
- **Entonces** recibe access y refresh token; y un usuario sin rol administrativo recibe 403 en `/api/v1/admin/*`.

**Ciclo de préstamo**
- **Dado** un inversionista autenticado
- **Cuando** solicita un préstamo con colateral
- **Entonces** queda en `validating`; al confirmar el administrador el colateral pasa a `active`; al registrar el pago total pasa a `repaid`; cada transición genera `AdminLog` y movimiento de `LedgerEntry`.

**Migración ETL**
- **Dado** un snapshot de MongoDB
- **Cuando** se ejecuta la migración a PostgreSQL
- **Entonces** los conteos por colección y las sumas monetarias por usuario, pool y préstamo coinciden al 100 % con el reporte de reconciliación, con 0 errores de integridad.

**CI/CD staging**
- **Dado** un push a `staging`
- **Cuando** finaliza el workflow
- **Entonces** las imágenes se publican, se despliegan en staging, se ejecuta `prisma migrate deploy` y todos los health checks responden 200.

**Seguridad**
- **Dado** el reporte de pentest
- **Cuando** se ejecuta el retest
- **Entonces** no quedan vulnerabilidades críticas/altas abiertas y el rate limiting está activo en login/registro.

---

## 8. Riesgos y mitigaciones

| Riesgo | Impacto | Mitigación |
| :--- | :--- | :--- |
| Volumen y calidad de datos desconocidos | Alto | Inventario en S0; snapshot; ETL dry-run; reconciliación; rollback; mantener Mongo en solo lectura 30 días. |
| Sobredimensionar microservicios | Alto | Núcleo modular con transacciones ACID; extracción solo con evidencia de carga/equipo. |
| Modelo de rendimientos garantizados | Crítico (legal) | Compuerta D5; no comercializar hasta dictamen legal y rediseño de rendimiento. |
| Errores de precisión monetaria | Alto | `Decimal`/unidades mínimas; ledger inmutable; tests de redondeo y cuadre. |
| Fuga de secretos o accesos | Alto | `.env.example`, secret scanning, rotación, TLS, backups, hardening Docker. |
| Velocidad real menor a la estimada | Medio | Recalibrar al cierre de S0; recortar `notifications-ms` y rediseño visual, nunca el núcleo financiero. |
| Dependencia de Binance/wallets externas | Medio | Adapters, idempotencia, timeouts, mocks y tests; separar credenciales por entorno. |
| Migración de front acoplado | Medio | Paridad funcional primero; TypeScript gradual; E2E humo; no rediseñar en paralelo. |

---

## 9. Definición de Done y compuertas de salida

- [ ] Matriz de paridad P0 al 100 % (módulos actuales cubiertos).
- [ ] `npx nx run-many -t lint test build` en verde y cobertura > 85 % en dominios financieros.
- [ ] `docker compose up -d --build` sano en local; `docker-compose.prod.yml` validado en staging.
- [ ] ETL ejecutado con reconciliación 100 % y reporte firmado.
- [ ] Pentest sin vulnerabilidades críticas/altas abiertas.
- [ ] CI/CD de staging y producción operativo, con `prisma migrate deploy` y health checks.
- [ ] Backups y restauración probados; runbook de cutover/rollback aprobado.
- [ ] OpenAPI, C4, ADRs, manual de usuario y runbook publicados; repos legacy archivados.
- [ ] Decisión D5 (modelo de rendimientos) resuelta antes de abrir producción a usuarios.

---

## 10. Prerrequisitos y siguientes pasos

1. **Aprobación de El Señor**: confirmar D1–D6 y la fecha de arranque del Sprint 0.
2. **Accesos**: repositorio privado en GitHub (`vmontoyasmtop`), credenciales de lectura de MongoDB para el ETL, acceso al VPS/hosting de staging y secrets de GitHub Actions.
3. **Refinamiento Pain**: cargar este backlog en ClickUp (workspace SmartOps) con fechas nativas, épicas y subtareas una vez aprobado; convertir los criterios Gherkin en la definición de Done de cada tarea.
4. **Arranque Sprint 0**: ADRs, matriz de paridad, scaffold Nx, Docker base y plan ETL.
5. **No hacer todavía**: ni captación comercial, ni promesa de rendimientos, ni despliegue a producción hasta resolver D5 y aprobar el pentest.

---

## 🔗 Relación en 2brain
- [[smartops-github-audit-pain|Auditoría Pain — Inventario GitHub SmartOps]]
- [[smartops-ve|Proyecto: SmartOps VE]]
- [[smartops-clickup-backlog|Backlog ClickUp SmartOps VE]]
- [[masterhub-mg-hub|Proyecto: MasterHub (MG-HUB)]]
- [[estandar-prisma-v7-monorepo-masterhub|Estándar Prisma 7 en Monorepo MasterHub]]
- [[guia-git-promocion-selectiva-staging-main|Guía Git: promoción selectiva staging/main]]
- [[api-gateway|Proyecto: API Gateway Core]]
- [[pilar-proyectos|Área Proyectos]]
