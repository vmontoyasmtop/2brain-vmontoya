---
title: "Seprestapp — demo legacy y siguiente foco (sesión 2026-12-17)"
type: "summary"
area: "proyectos"
created: 2026-12-17
updated: 2026-12-17
sources:
  - "raw/proyectos/repos/smartops-audit/smartops-demo/"
  - "raw/proyectos/repos/seprestapp/docs/frontend-legacy-demo-migration-plan.md"
tags:
  - seprestapp
  - nx
  - docker
  - frontend
  - legacy
---

# Seprestapp — demo legacy y siguiente foco

## 1. Estado del monorepo (huir de la confusión con la demo)

- **Monorepo Seprestapp**: `raw/proyectos/repos/seprestapp` — Nx + Docker; web nueva en `http://localhost:3005` (solo esqueleto S0), gateway `:3000`, auth `:3001`, core `:3002`, PostgreSQL `:5432`, Mailpit `:8025`.
- Renombre `INVST SmartOps → Seprestapp`: commit `9cea5ec`; fix de build de APIs (librerías workspace en el bundle): commit `828a05a`.
- **G0 sigue en NO-GO**; D1 (nombre) resuelto. Recomendaciones para D2/D8: **PostgreSQL + Prisma** (D2) y **performance manual atestiguada por el pool manager** (D8), pendientes de firma de El Señor junto con O/DC y la contención legacy.
- Plan v1.1: [[seprestapp-nx-docker-plan]].

## 2. Demo legacy (solo referencia visual, no es el monorepo)

Pain coordinó y desplegó a **Itachi** (frontend + plan de migración) y **Orochimaru** (API legacy, MongoDB aislado y seed); `task-10` cerrada.

- Frontend legacy: `http://localhost:3100` (login “Sepresta.app”; credenciales demo en `raw/proyectos/repos/smartops-audit/smartops-demo/README.md`).
- API legacy: `http://localhost:5000`; MongoDB demo: `127.0.0.1:27018` / DB `smartops_demo` (contenedor `smartops-demo-mongo`).
- Seed: 9 usuarios, 2 pools, 6 inversiones, 4 préstamos, 12 transacciones, 14 notificaciones; API 35/35 checks.
- Verificación UI: 38 capturas limpias, 3 roles, 18/20 rutas 200; 2×500 reales (`/investments`, `/investor/notifications`). Evidencia en `scratch/browser-tools/demo-verification.json` y `smartops-demo/screenshots/`.
- Hallazgo/corrección local: `UserBalanceProvider` consultaba `/api/users/balance` sin token y el 401 recargaba el login en bucle. Parche local mínimo en el clon legacy (`smartops-demo/front-demo-login-loop.patch`, +8/−1; no producción). El frontend legacy no se migró tal cual.

## 3. Siguiente jornada: mejorar el monorepo con lo que ya funciona en la demo

Objetivo de El Señor: que la experiencia de la demo legacy viva dentro del monorepo **Seprestapp**, no como demo aparte.

Orden recomendado (S1 + S5):

1. **S1** — contratos `/api/v1`, auth real (sin `localStorage`, ADR-001), gateway y cliente API tipado; D2 PostgreSQL+Prisma.
2. **S5** — shell + login/logout + dashboard del inversor en `apps/web` con los datos del backend; luego pools/inversiones, préstamos, depósito/retiro, admin y notificaciones.
3. Reutilizar del legacy **flujos, copy y evidencia visual**, no el código ni `localhost:5000`/Mongo; retirar `/investments` (OUT) y reconstruir `/investor/notifications`.
4. Antes de abrir S1: firmar D2/D8, operativas O, DC y autorizar la contención legacy (C-02).

Plan detallado: `raw/proyectos/repos/seprestapp/docs/frontend-legacy-demo-migration-plan.md` y [[seprestapp-nx-docker-plan]].

## 4. Servicios al cierre

Los jobs de frontend legacy (`:3100`), API legacy (`:5000`) y MongoDB demo (`:27018`) quedaron en jobs persistentes del lead y contenedor Docker local; el stack `seprestapp` siguió healthy. Si se reinicia la sesión o Docker Desktop, la demo puede requerir relanzar API/front; los comandos están en `smartops-demo/README.md`. La demo no se conecta a producción.
