---
title: "Plan Akatsuki: Seprestapp — Monorepo Nx + Docker (v1.1)"
type: "project"
area: "proyectos"
status: "v1.1 — S0 completado (32 SP); G0 NO-GO"
version: "1.1"
created: 2026-12-15
updated: 2026-12-16
sources:
  - "raw/proyectos/repos/smartops-audit/Invst-smartops-api"
  - "raw/proyectos/repos/smartops-audit/Invst-smartops-front"
  - "wiki/proyectos/smartops-github-audit-pain.md"
  - "wiki/proyectos/masterhub-mg-hub.md"
  - "wiki/programacion/estandar-prisma-v7-monorepo-masterhub.md"
  - "wiki/programacion/guia-git-promocion-selectiva-staging-main.md"
tags:
  - smartops
  - seprestapp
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
  - revision-pain
  - no-migrar
  - p0-p1-out
---

# Plan Akatsuki — Seprestapp → Monorepo Nx + Docker (v1.1)

> **Revisión de Pain (2026-12-16)**: **APROBADO CON OBSERVACIONES (condicionado)**. Esta versión 1.1 corrige la línea base, incorpora la matriz P0/P1/OUT y la lista **NO MIGRAR**, añade el sprint de cutover, el backlog reestimado y las compuertas **G0/G1/G5/G6**. **Ejecución**: el Sprint 0 fue autorizado y completado por Akatsuki; **D1 quedó definido como Seprestapp** (repo `seprestapp`). D2–D8 se firman en G0 y no se asumen por silencio.

**Cliente / Líder Supremo**: 👑 El Señor (Víctor Montoya)
**Orquestación**: 🤵 ALFRED
**Equipo Akatsuki**: ☁️ Pain (PM), 🐍 Orochimaru (Arquitectura/DevOps/Nx/CI-CD), 🖤 Kakuzu (Backend NestJS/DB/Prisma), 👁️ Itachi (Frontend Next.js), 🦋 Konan / 🎨 Sai (UI/UX y marca), 💀 Hidan (QA), 💣 Deidara (Red Team), 🦂 Sasori (Blue Team), 🌿 Zetsu (Documentación).
**Fecha de planificación**: 2026-12-15
**Revisión aplicada**: 2026-12-16
**Estado**: Plan v1.1 revisado por Pain. **Sprint 0 completado** por Akatsuki (32 SP; commits del proyecto `0d24d1f`, `e25b00b`, `f0e2aa1`, `9cea5ec`, `828a05a`); **D1 definido como Seprestapp** (repo `seprestapp`); stack Docker local healthy (`:3005` web esqueleto, `:3000` gateway, `:3001` auth, `:3002` core); **demo legacy de referencia** en `:3100` (no es el monorepo); **G0 en NO-GO** por D2–D8/O/DC y contención legacy pendientes.

**Siguiente foco (2026-12-17)**: llevar el frontend de la demo legacy al monorepo (S1 + S5), ver [[seprestapp-demo-y-siguiente-paso]] y `docs/frontend-legacy-demo-migration-plan.md`. Propuesta comercial para el socio: [[seprestapp-propuesta-comercial]].
**Duración estimada**: 9 sprints × 2 semanas (~18 semanas) + hipercuidado (1–2 semanas).
**Esfuerzo preliminar**: 245 SP (extremo alto del rango 225–245 de Pain; se recalibra en G0).
**Versión anterior**: 158 SP / 6 sprints (v1.0; reestimación invalidada por la revisión de Pain).

> **Alcance**: este plan cubre exclusivamente la plataforma de préstamos e inversiones compuesta por `Invst-smartops-api` + `Invst-smartops-front` (otrora **Sepresta.app**). No cubre SmartOps VE (booking/e-commerce/IA), ni el Quant Engine, ni los repositorios de trading.

---

## 1. Resumen ejecutivo

1. **Objetivo**: lleva la plataforma Seprestapp a un **monorepo Nx + Docker** con stack NestJS + Next.js, PostgreSQL + Prisma y CI/CD, replicando el patrón operativo de **MasterHub (MG-HUB)**: `api-gateway` central, servicios especializados, frontend Next.js, contenedores, ramas `dev → staging → main` y despliegue automatizado.
2. **Estrategia recomendada**: mantener el **núcleo financiero como monolito modular NestJS** dentro de Nx (`apps/core-ms`) con dominios separados en `libs/`; separar únicamente `api-gateway` y `auth-ms` desde el inicio. Esto preserva transacciones ACID en préstamos, inversiones, pools, wallets y ledger, y permite extraer microservicios después sin rehacer el dominio.
3. **Decisiones críticas bloqueantes**: la UI/README prometen **rendimientos mensuales del 3 % al 8 %** y el backend liquida **3/4/6/8 % por período**, en ambos casos **sin vínculo con PnL** (hallazgo H3 de la auditoría). No debe migrarse a producción ni reabrirse captación sin resolver **D5** (modelo y dictamen legal), **D7** (KYC/AML, T&C, riesgo, privacidad y custodia) y **D8** (fuente de PnL).
4. **Entregables**: repositorio Nx, `api-gateway`, `auth-ms`, `core-ms`, `apps/web`, Docker Compose de desarrollo y producción, pipeline CI/CD, migración ETL Mongo → PostgreSQL con reconciliación firmada, pruebas > 85 %, pentest, cutover a producción y documentación.
5. **Cambio de línea base**: v1.0 (158 SP / 6 sprints) **no es ejecutable** sin cambios. v1.1 fija **245 SP / 9 sprints + hipercuidado**; si El Señor exige 6 sprints, se aplica un recorte explícito a ~160 SP con lista de exclusiones aprobada en G0. El alcance no se recorta en silencio.

---

## 2. Estado actual verificado (v1.1)

| Componente | Stack | Tamaño / actividad | Hallazgo principal |
| :--- | :--- | :--- | :--- |
| `Invst-smartops-api` | Node 20 en Dockerfile (sin `engines`; objetivo Node 22), Express 5, MongoDB/Mongoose, JWT, Swagger | ~10,900–11,700 LOC; 23 commits; 2025-09-01 → 2025-11-26; **9 routers / 75 endpoints** + `binances` como servicio interno; 8 modelos | Sin tests reales, sin `.env.example`, sin CI; rate limiting implementado pero **no montado** en `app.js`; `securityHeaders` e `inputSanitizer` tampoco montados; `console.log` abundante (≈283); `docker-compose.yml` solo levanta la API (sin MongoDB). |
| `Invst-smartops-front` | Next.js 16, React 19, Tailwind 4, JavaScript, Axios | ~14,100–14,700 LOC; 26 commits; 2025-10-27 → 2025-11-26; **20 archivos `page.js`** (19 con contenido; `investor/notifications/page.js` vacío) | **Parcialmente funcional**: `/stats`, `/configuracion`, `/retiro`, `/investments`, `/investor/notifications` y varios modales son mocks/stubs o llaman endpoints inexistentes. Branding Sepresta.app en 4 archivos. |
| Origen Sepresta.app | Rebranding del par Invst-smartops | Paquete/Swagger: **2025-11-24** (`759c416`); Docker `seprestaapp-api`: **2025-11-26** (`63f821a`) | Lo que cambió en noviembre fue la marca (paquete, Swagger, Docker, login/registro, sidebar y home); los préstamos ya existían desde el **2025-11-03**. No es un producto separado. |
| Auditoría Pain | — | 2026-12-09 | Rendimientos garantizados sin respaldo (H3); cero tests en 6 de 8 repos; sin CI/CD ni observabilidad. |
| Revisión Pain v1.1 | — | 2026-12-16 | Veredicto **APROBADO CON OBSERVACIONES**; bloqueantes B1–B4 y altos A1–A7 (ver Anexo A). |

**Correcciones respecto de v1.0**
- Node 22 → **Node 20** en el Dockerfile actual; Node 22 es el objetivo, no el estado actual.
- “19 páginas / front funcional” → **20 `page.js`** (19 con contenido, 1 vacío) y front parcialmente funcional.
- “10 módulos” → **9 routers / 75 endpoints** + `binances` como servicio interno; 8 modelos.
- “Sin rate limiting” → el middleware **existe** (`middleware/rateLimiting.js`) pero no está montado; tampoco `securityHeaders.js` ni `inputSanitizer.js`.
- Fechas Sepresta → paquete/Swagger el 24-nov, Docker el 26-nov, préstamos desde el 3-nov.
- Roles → `User.role` enumera `user`, `admin`, `pool_manager`, `investor` (default `user`); `ROLES_SYSTEM.md` describe solo tres y el front no tiene permisos para `user`.

**Reglas de negocio heredadas que NO se copian**
- **Rendimientos**: 3–8 % mensual en UI/README vs 3/4/6/8 % por período en backend; `finalizeInvestment` paga `actualReturn || expectedReturn` (garantiza el retorno sin PnL). El pasivo exacto se fija en D5 antes del ETL.
- **Préstamos**: a los 20 minutos un préstamo `validating` pasa a `active` sin admin; `defaulted` y `liquidated` existen en el enum pero ningún código los asigna; `notifyDueDates` consulta campos inexistentes; la UI de “pagos vencidos de pools” usa un campo que `InvestmentPool` no tiene.
- **Analytics**: `getPoolManagerAnalytics` inyecta `Math.random`; `/stats` y varios hooks son mocks.
- **Binance**: solo `getBalance` es real; `lockCollateral`, `releaseCollateral`, `processLoanPayment` y `createWithdrawalOrder` son simulaciones; los préstamos dependen de ellas.
- **Seguridad**: `PATCH /api/users/balance` permite al usuario autenticado modificar su propio saldo; existen credenciales semilla (`admin@smartops.com` / `admin123456`) y token en `localStorage`.

**Módulos y pantallas a mapear**: 75 endpoints y 20 pantallas se clasifican en S0-02 como REAL / MOCK / STUB / ROTO / NO-MIGRAR y P0 / P1 / OUT. Las pantallas actuales incluyen dashboard, inversiones, pools (listado, disponibles, crear, editar), préstamos, usuarios, administración, depósitos, retiros, configuración, stats y notificaciones.

**Referencias**: [[smartops-github-audit-pain]] · [[smartops-clickup-backlog]] · `raw/proyectos/repos/smartops-audit/`.

---

## 3. Arquitectura de referencia: MasterHub (MG-HUB)

| Patrón MasterHub | Adaptación a Seprestapp |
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

## 4. Alcance P0/P1/OUT y lista “NO MIGRAR”

### 4.1 Clasificación obligatoria en S0-02

S0-02 construirá la **matriz de paridad definitiva** de los 75 endpoints y las 20 pantallas, con dos ejes:

- **Estado**: REAL / MOCK / STUB / ROTO / NO-MIGRAR.
- **Prioridad**: P0 / P1 / OUT.

Ninguna feature se considera cubierta por estar dentro de “pools, inversiones, transacciones y administración”; cada endpoint/pantalla tendrá tarea asignada o exclusión justificada.

### 4.2 P0 (base del plan)

- Autenticación, sesiones, perfil básico, roles/RBAC, cambio de contraseña y auditoría de accesos.
- Inversiones, pools, miembros, join requests, payouts, performance y dashboards operativos reales.
- Préstamos: solicitud, validación, colateral, aprobación, pagos, mora y liquidación; scheduler de vencimientos.
- Transacciones, ledger inmutable, wallets, depósitos, retiros y su flujo de aprobación.
- Administración de usuarios/roles y reportes reales; notificaciones in-app/email; ETL; Docker/CI-CD; seguridad; cutover.
- Pantallas del frontend que resulten P0 tras S0-02.

### 4.3 P1 / OUT (se aprueban en G0; no cuentan en los 245 SP)

- **Binance real** (API keys, custodia, reconciliación): baseline con confirmación manual de depósitos + wallet addresses; integración real 8–13 SP en P1.
- **Stats/analytics** que no estén respaldados por el ledger (incluida la pantalla `/stats` y el analytics aleatorio): 5 SP en P1 o retiro de la pantalla.
- Recuperación de contraseña y verificación de correo electrónico, si no se priorizan en G0.
- Preferencias avanzadas de notificaciones, extracción de `notifications-ms` (fase 2), app móvil y cualquier feature no financiera.
- Registro abierto vs invitación: se decide en G0 (ver “Pendientes operativas”).

### 4.4 Lista taxativa NO MIGRAR

- `PATCH /api/users/balance` y cualquier auto-acreditación de saldo por el usuario.
- Credenciales semilla (`admin@smartops.com` / `admin123456`) y usuarios de prueba con contraseñas conocidas.
- Auto-validación de préstamos a los 20 minutos sin confirmación administrativa (salvo ADR/decisión operativa aprobada en G0).
- Analytics con valores aleatorios (`Math.random`) y métricas simuladas.
- `scripts/notifyDueDates.js` con campos inexistentes y cualquier lógica de vencimientos rota.
- Métodos Binance simulados (`lockCollateral`, `releaseCollateral`, `processLoanPayment`, `createWithdrawalOrder`).
- Rol `user` sin permisos y menú vacío: se mapea a `investor` o se define el rol correcto en G0.

### 4.5 Reglas de migración de comportamiento

- Ninguna de las rutas o reglas de la lista NO MIGRAR se reutiliza como “paridad” sin ADR aprobado.
- La integridad de saldo y la propiedad de los datos se validan con pruebas antes del cutover.
- El legacy que no se migre se documenta como “retirado” o “sin uso”, no como deuda oculta.

---

## 5. Arquitectura objetivo propuesta

### 5.1 Topología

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

### 5.2 Aplicaciones y ownership

| App | Responsabilidad | Base de datos | Sprint |
| :--- | :--- | :--- | :---: |
| `apps/api-gateway` | Único punto HTTP público: routing, verificación JWT, rate limiting, CORS, validación, request-id, Swagger, `/health` y `/ready`; sin lógica de negocio ni acceso a DB. | — | 1 |
| `apps/auth-ms` | Identidad, registro, login, refresh/logout, perfil básico, roles/permisos, auditoría de accesos. | `auth_db` | 1 |
| `apps/core-ms` | Núcleo financiero modular: balances, reportes operativos reales y analytics respaldados por ledger (P1/OUT si no se financian), loans, investments, pools, transactions, wallets y admin. | `core_db` | 1–4 |
| `apps/web` | Frontend Next.js 16 App Router; consume únicamente el gateway; TypeScript gradual. | — | 5–6 |
| `apps/notifications-ms` | Consumidor de eventos/outbox para email y notificaciones in-app; extracción fase 2. En el baseline las notificaciones viven en `core-ms`. | `notifications_db` (fase 2) | Fase 2 |

**Ownership**: `auth-ms` posee identidad, sesiones y perfil básico; `core-ms` posee balances, perfil financiero, stats y analytics; el gateway agrega y valida sin tocar reglas de negocio. Las referencias de usuario entre `auth_db` y `core_db` son UUID opacos sin FK; su contrato se define en ADR-002.

### 5.3 Librerías Nx

```text
apps/
  api-gateway/
  auth-ms/
  core-ms/
  notifications-ms/        # fase 2
  web/
libs/
  contracts/               # DTOs, enums, tipos, esquemas de respuesta, OpenAPI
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

### 5.4 Decisiones para El Señor (firma explícita en G0)

| ID | Decisión | Recomendación / condición | Estado |
| :---: | :--- | :--- | :--- |
| **D1** | Marca y nombre del producto/repo | **Definido por El Señor (2026-12-16): Seprestapp**; repo local `seprestapp`; dominio y correo por confirmar. El front legacy muestra Sepresta.app y el paquete legacy era `sepresta-app-api`. | Resuelto (nombre); dominio/correo pendientes |
| **D2** | Motor de datos | **PostgreSQL 16 + Prisma 7** (alineado a MasterHub, ACID, `Decimal`, migraciones). Alternativa: conservar MongoDB reduce alcance pero no es la recomendación. | Firma explícita requerida |
| **D3** | Granularidad backend | **Monolito modular `core-ms`** + `auth-ms` + `api-gateway`; extraer microservicios solo con evidencia de carga/equipo. | Firma explícita requerida |
| **D4** | Repositorio | Monorepo privado `seprestapp`; **repo local listo** en `raw/proyectos/repos/seprestapp` (rama `main`, commits S0; sin remoto ni push). Pendiente: crear repo GitHub privado, firmar D4 y archivar legacy tras cutover. | Parcial — repo local listo; remoto pendiente |
| **D5** | Modelo de rendimientos y legal | Congelar captación si aplica; definir interpretación de tasas (mensual vs período), pasivos ya prometidos, devengos y dictamen legal; no se valida el modelo garantizado. | **Bloqueante de negocio** |
| **D6** | Hosting | VPS/Coolify propio en staging y producción; **no compartir bases de producción** con MasterHub. | Firma explícita requerida |
| **D7** | Cumplimiento | KYC/AML, T&C, divulgación de riesgo, privacidad y política de custodia. | **Bloqueante de negocio** |
| **D8** | Fuente de PnL | Performance manual atestiguada por pool manager o integración Quant Engine (nuevo alcance); sin fuente no hay rendimiento “auditable”. | **Bloqueante de negocio** |

**Pendientes operativas** que se resuelven en S0-01/G0 sin asumirse por silencio: auto-validación vs confirmación administrativa (default propuesto: confirmación admin), mora/liquidación automática vs manual (default: automatizada en S4-04 si la decisión operativa lo confirma), rol `user` vs registro solo por invitación, decisión de alcance/tiempo (9 sprints/245 SP vs recorte de 6 sprints), y Binance real vs confirmación manual (default: manual).

**D2 y D4 no se asumen por silencio**: v1.1 elimina la regla de v1.0 que asumía Postgres y repo nuevo si El Señor no respondía.

### 5.5 ADRs obligatorios (S0-01)

- **ADR-001**: autenticación y autorización entre `api-gateway`, `auth-ms` y `core-ms` (JWKS/secreto compartido, propagación de identidad y anti-spoofing de headers).
- **ADR-002**: ownership de datos y referencias `auth_db ↔ core_db` (UUID opacos, sin FK, contrato de perfil).
- **ADR-003**: precisión monetaria (`Decimal` o unidades mínimas), moneda, redondeo y conciliación.
- **ADR-004**: migración de contraseñas bcrypt (preservar hashes; política de rehash/forzar reset).
- **ADR-005**: saldos de apertura, `LedgerEntry` inmutable y derivación de balances.
- **ADR-006**: ownership de analytics/stats en `core-ms` y consistencia contra ledger.
- **ADR-007**: proxy, timeouts, reintentos, rate limiting y validación del gateway.
- **ADR-008**: outbox de notificaciones, reintentos, scheduler de vencimientos e idempotencia de ETL.

### 5.6 Modelo de datos v1.1

**Auth (`auth_db`)**
- `User`, `Role`, `Permission`, `UserRole`, `RefreshToken`, `AuthAuditLog`.

**Core (`core_db`)**
- `InvestmentPool`, `PoolPlan`/`PoolSettings`, `PoolMember`, `PoolPerformanceRecord`, `Investment`, `Payout`.
- `Loan`, `LoanCollateral`, `LoanRepayment`, `Transaction`, `LedgerEntry`, `WalletAddress`.
- `Notification`, `OutboxEvent`, `AdminLog`, `FinancialProfile`.
- `LegacyMapping` para `ObjectId → UUID` y trazabilidad.
- Campos transversales: `legacyId`, `createdAt`, `updatedAt`, `createdBy`, `status`, `version`.
- Montos en `Decimal` (o entero en unidades mínimas); **nunca** `number` flotante. `LedgerEntry` será la fuente inmutable de todo movimiento de balance; los saldos se derivan/reconcilian contra el ledger.
- Campos faltantes que deben entrar en la matriz: `Loan.depositInfo`, `Investment.compoundedFrom` (índice único), `Investment.endDate` backfill, `Notification.userId` nullable/`audience`, `AdminLog.admin`, `Payout` vs `Investment.actualReturn`.

### 5.7 Contratos de API y flujo de datos

- REST versionado `/api/v1` documentado en OpenAPI, con gateway como única entrada pública.
- Los 75 endpoints legacy se mapean en S0-02; los que no estén en P0/P1 se retiran. Se elimina `PATCH /api/users/balance` y se alinean notificaciones (`PATCH /api/notifications/read`) y endpoints faltantes del front.
- Transporte interno definido en ADR-001; identidad propagada con JWT/servicio firmado, nunca con headers de usuario sin validación.
- `core-ms` no accede a `auth_db`; los IDs de usuario son UUID. La consistencia entre servicios se documenta en ADR-002.
- `LedgerEntry` es la única fuente de saldos; las operaciones de depósito, retiro, inversión, pago y payout son idempotentes y dejan rastro auditable.
- Frontend tipado contra `libs/contracts`; se permiten pantallas en TypeScript gradual y no se reconstruye UI desde cero en el baseline.

### 5.8 Estrategia ETL Mongo → PostgreSQL

- Mapa reutilizable `ObjectId → UUID` con `legacyId`; tabla de equivalencias para usuarios, pools, inversiones, préstamos, transacciones, wallets y notificaciones.
- Hashes bcrypt preservados; si se cambia algoritmo, rehash controlado.
- Saldos de apertura desde `User.balance`, `totalInvested` y `totalEarnings`, documentando cómo se abren en el ledger.
- `Notification.userId` nullable/`audience`, huérfanos, referencias nulas, `compoundedFrom`, `endDate` y anomalías de negocio (retornos, estados, `user`).
- Re-ejecución idempotente, delta posterior al congelamiento, tolerancia de redondeo definida (p. ej. 0,00/0,01 USD) y reporte de reconciliación firmado.
- MongoDB queda en solo lectura durante 30 días tras el cutover como fuente de rollback.

---

## 6. Infraestructura, seguridad y operación

### 6.1 Docker

- `docker-compose.yml` (dev): `postgres` (dos bases), `mailpit`, `auth-ms`, `core-ms`, `api-gateway`, `web`; healthchecks, redes internas y volúmenes persistentes.
- `docker-compose.prod.yml`: imágenes construidas por CI, `restart: unless-stopped`, puertos de base de datos no expuestos, proxy reverso con TLS (Nginx/Caddy) y **job one-shot** de `prisma migrate deploy` antes del tráfico (no en el `CMD` de réplicas).
- Dockerfiles multi-stage (objetivo **Node 22 Alpine**, usuario no-root, build cacheado). Next.js con `output: "standalone"`.
- `.env.example` completo: `NODE_ENV`, `DATABASE_URL_AUTH`, `DATABASE_URL_CORE`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `CORS_ORIGINS`, SMTP, URLs de gateway y web. **Ningún `.env` real en Git.**
- Matriz de entornos dev/staging/producción con DB, SMTP, Binance/wallets y secretos separados; staging aislado de producción. Imágenes inmutables con SHA y rollback por imagen + migraciones forward-only.

### 6.2 API y seguridad

- REST versionado `/api/v1`; DTOs con `class-validator`; respuestas de error estandarizadas; paginación y filtros consistentes.
- JWT de acceso corto + refresh token rotativo; RBAC con roles `admin`, `pool_manager`, `investor` (y decisión sobre `user`); permisos granulares; permisos de ownership por pool.
- Rate limiting **montado** en gateway/auth; bloqueo progresivo; CORS allowlist; Helmet; security headers y sanitización; logs sin PII (limpiar `console.log`).
- Tokens fuera de `localStorage` o política explícita documentada; logout real; auditoría de accesos y de operaciones críticas.
- Secret scanning (gitleaks) y `npm audit` en CI; escaneo de imágenes con Trivy; pentest OWASP por Deidara y remediación por Sasori.
- Cerrar y no migrar el endpoint de balance; eliminar credenciales semilla; revisar `SECURITY.md`.
- Integración Binance: baseline **confirmación manual** de depósitos + wallet addresses; adapters reales solo si P1 se aprueba, con idempotencia, timeouts, reintentos y mocks.

### 6.3 CI/CD y entornos

- **CI** (PR y push): `npm ci`, `nx affected -t lint test build`, `prisma validate`, tests de integración con PostgreSQL de servicio y build de imágenes Docker.
- **CD staging**: push/merge a `staging` → build/push de imágenes → despliegue SSH/Coolify → `prisma migrate deploy` one-shot → health checks.
- **Producción**: promoción selectiva a `main` (cherry-pick/PR de release), aprobación manual y verificación. Ramas `dev` (integración), `staging` (preproducción), `main` (producción); releases con tag semántico.
- **Observabilidad**: pino/JSON logs, request-id, métricas, `/health` y `/ready`; alerting de fallos de envío y de jobs; backups diarios de PostgreSQL y **restore drill** documentado; SLO/p95 definidos en S7.

---

## 7. Roadmap y backlog (v1.1)

**Duración**: 9 sprints × 2 semanas (~18 semanas) + hipercuidado (1–2 semanas). **Total preliminar**: 245 SP (rango de Pain 225–245; extremo alto). Se recalibra al cierre de S0/S1; si El Señor exige 6 sprints se aplica un recorte explícito a ~160 SP con lista de exclusiones, nunca un recorte silencioso.

| Sprint | Foco | SP |
| :---: | :--- | :---: |
| S0 | Fundación, paridad y contención | 32 |
| S1 | Plataforma base | 33 |
| S2 | Inversiones y pools core | 28 |
| S3 | Administración, payouts y notificaciones | 23 |
| S4 | Préstamos, ledger y scheduler | 32 |
| S5 | Frontend inversor + ETL financiero | 27 |
| S6 | Frontend admin/config/notificaciones | 24 |
| S7 | Hardening, QA, CI/CD y operación | 28 |
| S8 | Cutover y producción | 18 |
| **Total** | **9 sprints + hipercuidado** | **245** |

### Sprint 0 — Fundación, paridad y contención (32 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S0-01 | ADR-001 a ADR-008, alcance y decisiones D1–D8 (+ pendientes operativas) | 5 | ☁️ Pain / 🐍 Orochimaru |
| S0-02 | Matriz de paridad de 75 endpoints y 20 pantallas: REAL/MOCK/STUB/ROTO/NO-MIGRAR y P0/P1/OUT | 8 | ☁️ Pain / 🖤 Kakuzu |
| S0-03 | Scaffold Nx: apps/libs base, TypeScript estricto, lint/format | 4 | 🐍 Orochimaru |
| S0-04 | Docker Compose base + `.env.example` | 3 | 🐍 Orochimaru |
| S0-05 | CI skeleton + flujo de ramas dev/staging/main | 3 | 🐍 Orochimaru |
| S0-06 | Inventario/perfilado de datos y plan ETL: mapeo, saldos, hashes, huérfanos, idempotencia | 4 | 🖤 Kakuzu |
| S0-07 | Contención legacy: cerrar `PATCH /users/balance`, rotar/eliminar semillas, snapshot, secret scan | 3 | 🦂 Sasori / 🖤 Kakuzu |
| S0-08 | Compuerta G0: D1–D8 firmadas, P0/P1/OUT y matriz de paridad aprobadas | 2 | ☁️ Pain / 👑 El Señor |

### Sprint 1 — Plataforma base (33 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S1-01 | `auth-ms`: registro, login, sesiones, perfil, refresh y logout | 9 | 🖤 Kakuzu |
| S1-02 | `api-gateway` + `contracts`/`common` + rate limiting montado | 6 | 🖤 Kakuzu |
| S1-03 | `core-ms` base + Prisma 7 + migraciones | 5 | 🖤 Kakuzu |
| S1-04 | Compose dev con Postgres, Mailpit, servicios y healthchecks | 3 | 🐍 Orochimaru |
| S1-05 | CI de tests/build/Docker + seeds y fixtures base | 3 | 🐍 Orochimaru / 💀 Hidan |
| S1-06 | `apps/web` esqueleto + cliente API tipado | 2 | 👁️ Itachi |
| S1-07 | RBAC, roles/permisos, auditoría de accesos, migración de contraseñas bcrypt y rol `user` | 5 | 🖤 Kakuzu / 🦂 Sasori |

### Sprint 2 — Inversiones y pools core (28 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S2-01 | Dominio pools e investments (incl. planes, miembros y join) | 9 | 🖤 Kakuzu |
| S2-02 | Aprobaciones de inversiones/pools y dashboards operativos reales | 8 | 🖤 Kakuzu |
| S2-03 | Base de notificaciones: modelo, outbox y reintentos | 5 | 🖤 Kakuzu |
| S2-04 | ETL de usuarios, pools e inversiones + reconciliación parcial | 6 | 🖤 Kakuzu |

### Sprint 3 — Administración, payouts y notificaciones (23 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S3-01 | Payouts, finalize/compound, performance, miembros/join y conciliación | 8 | 🖤 Kakuzu |
| S3-02 | Admin de usuarios/roles y reportes operativos reales (sin métricas simuladas) | 7 | 🖤 Kakuzu |
| S3-03 | Servicio de notificaciones: plantillas, email, reintentos y outbox completo | 5 | 🖤 Kakuzu |
| S3-04 | Pruebas de dominio + reconciliación parcial | 3 | 💀 Hidan |

### Sprint 4 — Préstamos, ledger y scheduler (32 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S4-01 | Ciclo de vida de préstamos: solicitud, validación, colateral, aprobación, pago, mora y liquidación | 13 | 🖤 Kakuzu |
| S4-02 | Transacciones, ledger inmutable, wallet addresses, depósitos y retiros | 10 | 🖤 Kakuzu |
| S4-03 | Operaciones administrativas de préstamos + audit logs | 3 | 🖤 Kakuzu |
| S4-04 | Mora/liquidación + scheduler de vencimientos y pagos | 4 | 🖤 Kakuzu |
| S4-05 | Pruebas y reconciliación de saldos | 2 | 💀 Hidan |

### Sprint 5 — Frontend inversor + ETL financiero (27 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S5-01 | ETL de préstamos, transacciones, wallets y notificaciones | 8 | 🖤 Kakuzu / 💀 Hidan |
| S5-02 | Web integrada en Nx: auth, layout, rutas y cliente tipado | 5 | 👁️ Itachi |
| S5-03 | Frontend inversor: dashboard, pools, investments, préstamos, depósitos/retiros reales y notificaciones | 11 | 👁️ Itachi |
| S5-04 | Tokens de diseño, marca y pulido UX | 3 | 🦋 Konan / 🎨 Sai |

### Sprint 6 — Frontend admin/config/notificaciones (24 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S6-01 | Frontend admin: dashboard, préstamos, acciones pendientes, inversiones pendientes, transacciones y usuarios/roles | 12 | 👁️ Itachi |
| S6-02 | Configuración: perfil, seguridad y wallets admin | 5 | 👁️ Itachi |
| S6-03 | E2E Playwright + pruebas de frontend | 4 | 💀 Hidan |
| S6-04 | UI de notificaciones y estados vacíos | 3 | 👁️ Itachi |

### Sprint 7 — Hardening, QA, CI/CD y operación (28 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S7-01 | Cobertura > 85 % y quality gate en dominios financieros | 6 | 💀 Hidan |
| S7-02 | Pentest OWASP, remediación y retest | 8 | 💣 Deidara / 🦂 Sasori |
| S7-03 | CI/CD staging+producción, migraciones one-shot e imágenes inmutables | 5 | 🐍 Orochimaru |
| S7-04 | Observabilidad, health/ready, alerting y runbooks | 3 | 🐍 Orochimaru |
| S7-05 | Documentación: OpenAPI, C4, manual y runbooks | 3 | 🌿 Zetsu |
| S7-06 | Backup/restore drill documentado y probado | 3 | 🐍 Orochimaru / 🖤 Kakuzu |

### Sprint 8 — Cutover y producción (18 SP)

| ID | Entregable | SP | Responsable |
| :---: | :--- | :---: | :--- |
| S8-01 | Delta final ETL y congelamiento de escritura | 5 | 🖤 Kakuzu |
| S8-02 | Backup/restore + `prisma migrate deploy` de producción | 3 | 🐍 Orochimaru / 🖤 Kakuzu |
| S8-03 | Deploy de producción, DNS/TLS y smoke tests | 5 | 🐍 Orochimaru |
| S8-04 | Reconciliación firmada, rollback, archivo legacy y comunicación | 5 | ☁️ Pain / 🌿 Zetsu / 👑 El Señor |

### Backlog P1/OUT (no cuenta en los 245 SP)

- Binance real: 8–13 SP.
- Stats/analytics desde ledger: 5 SP.
- Recuperación de contraseña / verificación de email: 5 SP.
- Preferencias avanzadas de notificaciones y extracción de `notifications-ms`: fase 2.
- Cualquier feature nueva no listada requiere aprobación de El Señor y re-baseline.

**Nota de calendario**: G1 se reubica del fin de S3 al **fin de S4** para reflejar la secuencia de 9 sprints; G0, G5 y G6 conservan su lógica.

---

## 8. Criterios de aceptación clave (Gherkin)

**Monorepo + Docker local**
- **Dado** un clon limpio del repositorio con `.env.example` copiado a `.env`
- **Cuando** ejecuto `npm ci && docker compose up -d --build`
- **Entonces** `postgres`, `auth-ms`, `core-ms`, `api-gateway` y `web` quedan `healthy`; `/health` del gateway responde 200 y la web responde 200.

**Autenticación, sesiones y RBAC**
- **Dado** un usuario registrado
- **Cuando** inicia sesión con credenciales válidas
- **Entonces** recibe access y refresh token, puede cerrar sesión y un usuario sin rol administrativo recibe 403 en `/api/v1/admin/*`; los permisos de `pool_manager` no cruzan pools ajenos.

**Integridad de saldo**
- **Dado** un usuario autenticado
- **Cuando** intenta modificar su propio saldo mediante API (`PATCH /api/users/balance` u operación equivalente)
- **Entonces** el endpoint no existe o responde 403/404 y su saldo no cambia; solo transacciones/ledger aprobados modifican el balance.

**Ciclo de préstamo**
- **Dado** un inversionista autenticado
- **Cuando** solicita un préstamo con colateral
- **Entonces** queda en `validating`; al confirmar el administrador el colateral pasa a `active`; al registrar el pago total pasa a `repaid`; las transiciones generan `AdminLog` solo cuando la acción es administrativa y movimiento de `LedgerEntry` cuando corresponde. La auto-validación a 20 minutos no existe salvo ADR/decisión operativa aprobada en G0.

**ETL re-ejecutable y reconciliable**
- **Dado** un snapshot de MongoDB
- **Cuando** se ejecuta la migración a PostgreSQL dos veces
- **Entonces** no se duplican registros; los conteos por colección y las sumas monetarias por usuario, pool y préstamo coinciden con el reporte de reconciliación dentro de la tolerancia definida (0,00 o 0,01 USD), con 0 huérfanos y reporte firmado.

**Cutover, rollback y backup**
- **Dado** un backup de producción validado
- **Cuando** se ejecuta el restore drill
- **Entonces** se restaura una copia consistente en el tiempo objetivo; **cuando** se ensaya un rollback, la imagen anterior y la base restaurada permiten volver a operar sin pérdida de datos.

**Depósitos, retiros y notificaciones**
- **Dado** un usuario que solicita un retiro o un depósito
- **Cuando** el administrador lo aprueba o rechaza
- **Entonces** se debita/acredita mediante ledger, se registra auditoría y se emite notificación sin duplicados; un reintento del mismo evento no duplica el movimiento.

**CI/CD staging y producción**
- **Dado** un push a `staging`
- **Cuando** finaliza el workflow
- **Entonces** las imágenes se publican, se despliegan en staging, `prisma migrate deploy` se ejecuta como job one-shot y todos los health checks responden 200. **Cuando** se promueve a producción, la aprobación manual y los smoke tests quedan registrados.

**Seguridad**
- **Dado** el reporte de pentest
- **Cuando** se ejecuta el retest
- **Entonces** no quedan vulnerabilidades críticas/altas abiertas, el rate limiting está activo en login/registro, no existen credenciales semilla ni secretos en el repositorio y el endpoint de auto-acreditación de saldo está retirado.

---

## 9. Riesgos y mitigaciones

| Riesgo | Impacto | Mitigación |
| :--- | :--- | :--- |
| Frontend parcial/mocks subestimados | Alto | S0-02 clasifica cada pantalla; frontend dividido en S5/S6; P1/OUT explícito en G0; no prometer paridad que el legacy no tiene. |
| Alcance/tiempo (245 SP, 9 sprints) | Alto | Recalibrar en G0/S1; recortar P1/OUT antes de extender plazo; lista de exclusiones firmada si se exige 6 sprints. |
| Volumen y calidad de datos desconocidos | Alto | Inventario en S0; snapshot; ETL dry-run; reconciliación con tolerancia; rollback; mantener Mongo en solo lectura 30 días. |
| Vulnerabilidades críticas legacy | Alto | Contención S0-07; lista NO MIGRAR; cerrar auto-acreditación; rotar/eliminar semillas; pentest y retest. |
| Sobredimensionar microservicios | Alto | Núcleo modular con transacciones ACID; extracción solo con evidencia de carga/equipo. |
| Modelo de rendimientos y cumplimiento | Crítico (legal) | Compuertas D5/D7/D8; congelar captación si aplica; no comercializar hasta dictamen legal y fuente de PnL. |
| Errores de precisión monetaria | Alto | `Decimal`/unidades mínimas; ledger inmutable; tests de redondeo y cuadre. |
| Binance/wallets simulados | Medio | Baseline con confirmación manual + wallet addresses; integración real como P1 con adapters, idempotencia y mocks. |
| Migración de front acoplado | Medio | Paridad funcional primero; TypeScript gradual; E2E; separar inversor/admin; retirar pantallas mock. |
| Fuga de secretos o accesos | Alto | `.env.example`, secret scanning, rotación, TLS, backups, hardening Docker, tokens fuera de localStorage. |
| CI/CD y migraciones en producción | Alto | `prisma migrate deploy` one-shot, imágenes inmutables, aprobación manual, rollback por imagen y backup/restore. |

---

## 10. Compuertas y Definición de Done

### 10.1 Compuertas

- **G0 — fin de S0, antes de S1**: D1–D8 firmadas; P0/P1/OUT y matriz de paridad aprobados; ADR-001 a ADR-008 aceptados; inventario ETL y contención legacy ejecutados. Sin G0 no se inicia S1.
- **G1 — fin de S4**: dominios financieros (inversiones, pools, préstamos, ledger) con pruebas; ETL de usuarios/pools/inversiones en seco y reconciliación parcial; sin brechas P0 abiertas de backend.
- **G5 — fin de S7, antes del cutover**: cobertura > 85 % y quality gate; pentest sin críticos/altos; reconciliación 100 % con tolerancia; backup/restore drill; go/no-go firmado.
- **G6 — durante S8 (cutover)**: congelamiento, delta final, deploy, smoke, reconciliación firmada y rollback ensayado. D5/D7/D8 resueltas antes de abrir producción/captación.

### 10.2 Definición de Done

- [ ] Matriz P0 al 100 % cubierta o excluida formalmente en P1/OUT.
- [ ] `npx nx run-many -t lint test build` en verde; cobertura > 85 % en dominios financieros.
- [ ] `docker compose up -d --build` sano en local; `docker-compose.prod.yml` validado en staging.
- [ ] ETL ejecutado con reconciliación 100 % dentro de tolerancia y reporte firmado.
- [ ] Pentest sin vulnerabilidades críticas/altas abiertas; rate limiting y security headers activos.
- [ ] CI/CD de staging y producción operativo, con `prisma migrate deploy` one-shot y health checks.
- [ ] Backups y restauración probados; runbook de cutover/rollback aprobado.
- [ ] OpenAPI, C4, ADRs, manual y runbooks publicados; repos legacy archivados.
- [ ] D5, D7 y D8 resueltas; P0/P1/OUT aprobados; NO MIGRAR respetado.
- [ ] Endpoint de auto-acreditación retirado; credenciales semilla eliminadas; secretos fuera del repositorio.

---

## 11. Prerrequisitos y siguientes pasos

1. **Aprobación de El Señor**: validar esta v1.1 y autorizar el arranque del Sprint 0 (la aprobación de este documento no inicia el Sprint 0 por sí sola).
2. **Decisiones D1–D8** firmadas en G0; D2 y D4 no se asumen por silencio.
3. **Accesos**: repositorio privado en GitHub (`vmontoyasmtop`), credenciales de lectura de MongoDB, acceso al VPS/hosting de staging, secrets de GitHub Actions y asesoría legal para D5/D7/D8.
4. **Refinamiento Pain**: cargar el backlog en ClickUp (workspace SmartOps) solo cuando El Señor lo autorice, con fechas nativas, épicas y subtareas; esta actualización documental no crea tareas.
5. **Arranque Sprint 0**: ADRs, matriz de paridad, scaffold Nx, Docker base, plan ETL y contención legacy.
6. **No hacer todavía**: ni captación comercial, ni promesa de rendimientos, ni producción hasta resolver D5/D7/D8 y aprobar el pentest.

---

## Anexo A — Revisión de Pain (2026-12-16)

**Veredicto**: APROBADO CON OBSERVACIONES (condicionado).

**Bloqueantes (B1–B4)**
- **B1**: el frontend no es plenamente funcional; S4 de v1.0 (26 SP) no cubre la paridad real y varias pantallas son mock/stub.
- **B2**: faltaba un sprint de cutover/producción; el plan v1.0 terminaba en staging.
- **B3**: vulnerabilidades críticas legacy sin marca NO MIGRAR (auto-acreditación de saldo, credenciales semilla, auto-validación de préstamos).
- **B4**: D5 no era una compuerta ejecutable; tasas contradictorias (mensual vs período), sin KYC/legal ni fuente de PnL.

**Altos (A1–A7, resumen)**: Binance/wallets sin decisión; coverage incompleto (auth, users, investments, pools, loans, transactions, admin, wallets, notifications y front); ETL subestimado; auth/RBAC y cross-DB sin ADR; reglas de préstamo/Gherkin inconsistentes; calendario/velocidad optimistas; ADRs y modelo de datos incompletos.

**Reestimación**: 158 SP / 6 sprints → **225–245 SP / 8–9 sprints** + hipercuidado. Esta v1.1 fija **245 SP / 9 sprints** y recalibra en G0.

**Fuente**: informe de revisión de Pain entregado en la sesión el 2026-12-16; los hallazgos se resumen en este anexo y se aplican en las secciones 2, 4, 5, 6, 7, 8 y 10.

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
