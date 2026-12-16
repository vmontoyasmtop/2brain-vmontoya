---
title: "Auditoría Pain: Inventario GitHub de Arbitraje, Trading y Quant (SmartOps)"
type: "project"
area: "proyectos"
created: 2026-12-09
updated: 2026-12-15
sources:
  - "raw/proyectos/repos/smartops-audit/"
  - "wiki/proyectos/ecosistema-trading-smartops.md"
  - "wiki/proyectos/smartops-quant-engine-3-0-market-thesis.md"
tags:
  - smartops
  - auditoria
  - pain
  - arbitraje
  - trading
  - quant
  - deuda-tecnica
---

# ☁️ Auditoría Pain — Inventario GitHub de Arbitraje, Trading y Quant

> *"El primer paso para sanar un sistema es mirarlo sin piedad. Estos son los números, no las promesas."*

**Autor**: ☁️ Pain (Tendō) — PM & Scrum Master
**Fecha de corte**: 2026-12-09
**Método**: clonado de los repositorios privados con historial completo, conteo de líneas y commits, lectura de entrypoints y lógica crítica, verificación de tests reales, búsqueda de secretos y patrones de riesgo.
**Ubicación de los clones**: `raw/proyectos/repos/smartops-audit/` (trabajo local, fuera de control de versiones del proyecto)

---

## 1. Inventario general

| # | Repositorio | Stack | LOC | Commits | Periodo | Tests reales | Estado |
| :-- | :--- | :--- | ---: | ---: | :--- | :-- | :--- |
| 1 | `ArbiON_v1.0` | Node.js, ethers, Hardhat, Mongo, Uniswap SDK | 1,406 | 9 | 2025-03 → 2026-01 | ❌ (solo test de plantilla `Lock.js`) | 🟡 Prototipo observador |
| 2 | `ArbiON_BV1.0` | Python, ccxt, Mongo, Telegram | 1,779 | 6 | 2025-04 → 2026-01 | ❌ | 🟡 Prototipo funcional con riesgo de ejecución |
| 3 | `QuantON_V1` | Python, MetaTrader5, pandas, MQL5 | 4,567 | 21 | 2026-02 → 2026-04 | ⚠️ 1 script manual, no unitario | 🟢 Activo y más maduro |
| 4 | `QuantON_V1_BTC` | Python, MT5, MQL5 | 2,225 | 10 | 2026-02 | ❌ | 🟢 Activo (variante) |
| 5 | `QuantON_V1_Gold` | Python, MT5, MQL5, ML | 3,451 | 14 | 2026-02 | ❌ | 🟢 Activo (variante) |
| 6 | `ToVE-TradingV1` | Python, MT5, unittest | 2,907 | 2 | 2025-12 | ✅ unittest real | 🟢 Base institucional, poca historia |
| 7 | `Invst-smartops-api` | Node 22, Express 5, Mongo, JWT | 10,917 | 23 | 2025-09 → 2025-11 | ❌ | 🔴 Producto con riesgo legal/financiero |
| 8 | `Invst-smartops-front` | Next 16, React 19, Tailwind 4 | 14,134 | 26 | 2025-10 → 2025-11 | ❌ | 🟡 UI funcional, depende del modelo de negocio |

**Total auditado**: 8 repositorios, ~41,300 líneas, 111 commits.

**Nota de contexto**: los repos web de SmartOps (`Website_smartopsve`, `Admin_SmartOps`, `Profile-public-smartops`, `API_V3`) existen y tienen ramas `dev` y `master`; los repos de trading solo tienen `main`. No hay ramas `dev` en el ecosistema de trading.

---

## 2. Diagnóstico por repositorio

### 2.1 `ArbiON_v1.0` — Arbitraje on-chain (Polygon / Uniswap v3)
**Lo observado**
- Escanea 20 tokens, 4 fee tiers, arbitraje directo y triangular.
- `scripts/bot.js` solo **detecta y guarda en MongoDB**: no existe función de swap ni de ejecución.
- Umbral de disparo: **2% de diferencia de precio**. En Uniswap v3 real, un gap de 2% entre pools del mismo par es prácticamente inexistente; cuando aparece, suele ser un pool sin liquidez real o un precio obsoleto.
- El ciclo hace hasta **~1,500 llamadas RPC por vuelta** (190 pares × 4 fees × 2 precios) cada 10 s, sin cálculo local de Tick Math.
- La rentabilidad comparada **no descuenta fees, gas ni slippage**.
- `handleProviderError` usa variables no definidas (`polygonProvider`) → la ruta de recuperación está rota.
- `ethers.Zero` en comparación BigInt es sospechoso de fallo en tiempo de ejecución.

**Lo inferido**: es un **radar de oportunidades**, no un bot. Su valor real es el modelo de datos (`ArbitrageOpportunity`) y los helpers de pools; el motor de beneficio no es utilizable.

**Lo desconocido**: si alguna vez corrió contra un RPC con datos reales y cuántas oportunidades registró (no hay dataset en el repo).

### 2.2 `ArbiON_BV1.0` — Stablecoins en Binance spot
**Lo observado**
- Bot ccxt real + backtester + Mongo + Telegram.
- Estrategia `HyperStableStrategy`: EMA8, RSI10, entrada si precio < EMA8×0.998 y RSI<25, en `FDUSD/USDT` 15m.
- Filtros de liquidez razonables: spread ≤ 1 bp y `quoteVolume` ≥ 2M.
- La orden se envía con `params={'test': True}`. En CCXT, `test` **no** es un modo paper universal: Binance puede ignorarlo y ejecutar una orden real. Es un riesgo operativo serio.
- Al abrir posición, el SL/TP se vigila con un `while True` de polling cada 30 s: sin stop en el exchange, un gap se salta el stop.
- Fees modelados como multiplicación simple; sin slippage ni spread en el backtest.

**Lo inferido**: hay infraestructura aprovechable (ccxt + Mongo + Telegram), pero la ejecución no está endurecida y el paper trading no es confiable.

### 2.3 `QuantON_V1` / `_BTC` / `_Gold` — Suite MT5
**Lo observado**
- Es el activo más maduro: conectores MT5, motores de backtest (breakout, reversión, reversion ML), métricas, EAs en MQL5.
- `QuantON_V1` documenta varias estrategias con resultados de backtest (PF 2.56, 2.30, 1.16) — todos **in-sample**, sin walk-forward ni out-of-sample.
- `run_live.py`: ORB de apertura NY, ADX ≥ 30, riesgo 1.5%/trade, RR 2.5, break-even a 1R, máximo 1 trade/día.
- El `core/` está **triplicado** entre los tres repos con variaciones menores: deuda de mantenimiento evidente.
- Incluye binarios (`.ex5`) y `__pycache__` versionados.

**Lo inferido**: el motor y los EAs son la base real del Quant Engine. Los resultados publicados no son evidencia suficiente para capital real: falta validación fuera de muestra.

### 2.4 `ToVE-TradingV1` — Bot Axi Select
**Lo observado**
- Único repo con **tests unitarios reales** (`unittest`).
- `RiskManager` completo: tamaño por riesgo, drawdown máximo 5%, pausa de 24 h, límite de 1 entrada/día, validación de spread, lot step y stops level, parada de emergencia al 50% del balance.
- `risk_percent = min(Config.RISK_PERCENTAGE, 0.01)`: techo estricto del 1% por operación. Bien.
- Solo 2 commits; `.env` **con credenciales reales commiteado**.

**Lo inferido**: la capa de riesgo es el mejor activo del ecosistema y debe ser la semilla del `RiskGuardian` único. La fuga de credenciales es el hallazgo más urgente.

### 2.5 `Invst-smartops-api` + `Invst-smartops-front` — Plataforma de inversión
**Lo observado**
- API Express 5 + Mongo + JWT + roles + Swagger; front Next 16 + React 19 + Tailwind 4.
- Planes con **rendimiento mensual garantizado**: 3% (1 mes), 4% (3 meses), 6% (6 meses), 8% (12 meses), aplicados como `defaultRates` sobre el capital.
- **No existe vínculo entre esos rendimientos y el PnL de ningún bot.** Es un pasivo calculado por fórmula, no un rendimiento generado.
- Sin rate limiting, sin `.env.example`, sin tests, 13 TODOs.
- Nombre interno del paquete: `sepresta-app-api` (herencia de otro producto).

**Lo inferido — hallazgo crítico**: prometer 3–8% mensual (36–96% anual) sin una fuente de rendimiento verificada es, como mínimo, insostenible; y en la mayoría de jurisdicciones, **oferta de rendimientos garantizados sin respaldo = riesgo legal grave** (valores no registrados / fraude). Con la tesis de mercado actual (BTC funding 4% anual, sin edge que sostenga 36%+), este modelo no se puede defender con números.

**Recomendación**: **pausar captación** hasta dictamen legal y rediseño del modelo (rendimiento variable, auditado y vinculado a PnL real, o producto de deuda con tasas plausibles).

---

## 3. Hallazgos transversales (los que importan)

| # | Hallazgo | Severidad | Evidencia |
| :-- | :--- | :--- | :--- |
| H1 | **Credenciales MT5 reales commiteadas** en `ToVE-TradingV1/.env` (cuenta + password + servidor) | 🔴 Crítica | Archivo versionado en el repo |
| H2 | **API key de The Graph expuesta** en `ArbiON_v1.0/config.json` | 🔴 Alta | URL con clave en claro |
| H3 | **Rendimientos garantizados sin respaldo** en la plataforma de inversión | 🔴 Crítica (legal) | `defaultRates` 3–8% mensual |
| H4 | **Cero tests reales** en 6 de 8 repos; los "backtests" no son tests | 🟠 Alta | `npm test` = "no test specified" |
| H5 | **Duplicación de núcleo** MT5 en 3 repos y de lógica ArbiON en 2 | 🟠 Media | `core/` triplicado |
| H6 | **Sin RiskGuardian unificado**: cada bot tiene su propia idea de riesgo | 🟠 Alta | 3 implementaciones distintas |
| H7 | **Paper trading no confiable** (`params={'test': True}` no es paper) | 🟠 Alta | `hyperstable_bot.py:83` |
| H8 | **Sin observabilidad ni telemetría común**: logs sueltos, Mongo por repo | 🟠 Media | 0 métricas unificadas |
| H9 | **Backtests sin costos completos** (sin slippage ni spread) | 🟠 Media | `backtester.py` aplica solo fee |
| H10 | **Sin CI/CD, sin linting, sin pre-commit** en ningún repo | 🟡 Media | Ausencia de workflows |

---

## 4. Lo que sí vale (activos a conservar)

1. **`ToVE-TradingV1/src/risk_management.py`** → semilla del `RiskGuardian` (drawdown, pausa, límites, validación de órdenes).
2. **`QuantON_V1/core/`** → conector MT5, motores de backtest y métricas; unificar en un solo paquete.
3. **`QuantON_V1_Gold`** → lógica de sesiones (Asia/NY) directamente alineada con la estrategia S3 de la tesis.
4. **`ArbiON_BV1.0`** → ccxt + Mongo + Telegram como base del ejecutor CEX (con paper trading real).
5. **`ArbiON_v1.0/models/ArbitrageOpportunity.js`** → esquema útil para el radar de oportunidades.
6. **`Invst-smartops-api`** → auth JWT, roles, Swagger y estructura modular reutilizable (el modelo de negocio es lo que se descarta, no el código).

---

## 5. Brechas frente a la tesis de Minato

| Estrategia aprobada | ¿Existe hoy? | Brecha |
| :--- | :--- | :--- |
| **S1** Base de stablecoins (maker-only) | Parcial (`ArbiON_BV1.0`) | Falta ejecución maker real, paper trading confiable y stop de depeg |
| **S2** PAXG vs XAUT | ❌ No existe | Requiere conector de tokens de oro y control de liquidez |
| **S3** Tendencia XAU endurecida | Parcial (`QuantON_V1_Gold`) | Falta walk-forward, filtro de régimen y sellado de riesgo unificado |
| **S4** Corredor VES | ❌ No existe | Requiere compliance, KYC/AML y contrapartes |

---

## 6. Backlog propuesto (listo para ClickUp)

### Épica E0 — Contención de seguridad (Sprint 0, obligatorio)
| ID | Historia | SP | Responsable |
| :--- | :--- | ---: | :--- |
| E0-1 | Como responsable de seguridad, quiero **rotar las credenciales MT5 y la API key de The Graph** y purgar el historial de Git, para eliminar el riesgo de toma de cuenta. | 3 | 🦂 Sasori + 🖤 Kakuzu |
| E0-2 | Como equipo, quiero **secret scanning en pre-commit y CI**, para que ninguna credencial vuelva a entrar al repositorio. | 2 | 🦂 Sasori |
| E0-3 | Como PM, quiero **congelar la captación de la plataforma de inversión** hasta dictamen legal, para evitar exposición regulatoria. | 3 | ☁️ Pain + 🦂 Sasori |

**Criterio de aceptación E0-1 (Gherkin)**
- **Dado** que existen credenciales en `ToVE-TradingV1/.env` y en `ArbiON_v1.0/config.json`
- **Cuando** se ejecute el plan de rotación
- **Entonces** las credenciales antiguas deben estar revocadas, el historial purgado y un escaneo debe devolver cero coincidencias

### Épica E1 — Núcleo Quant Engine 3.0
| ID | Historia | SP | Responsable |
| :--- | :--- | ---: | :--- |
| E1-1 | Como arquitecto, quiero un **monorepo** con paquetes `risk-core`, `cex`, `defi`, `mt5`, `telemetry`, para eliminar la duplicación. | 8 | 🐍 Orochimaru |
| E1-2 | Como operador, quiero un **RiskGuardian único** (1–2% por trade, DD 5%, kill-switch) compartido por las tres turbinas. | 8 | 🖤 Kakuzu + ⚡ Minato |
| E1-3 | Como operador, quiero **telemetría unificada** (PnL, exposición, latencia, slippage) con comandos `/status`, `/pnl`, `/pause`. | 5 | 🖤 Kakuzu |
| E1-4 | Como analista, quiero **paper trading real** (órdenes simuladas en libro propio, sin tocar el exchange). | 5 | 🖤 Kakuzu + 💀 Hidan |

### Épica E2 — Estrategias aprobadas
| ID | Historia | SP | Responsable |
| :--- | :--- | ---: | :--- |
| E2-1 | Como trader, quiero el **ejecutor maker-only de FDUSD/USDT** con stop de depeg a −0.8%. | 8 | 🖤 Kakuzu + ⚡ Minato |
| E2-2 | Como analista, quiero el **radar L2** (profundidad, spread, costo estimado) y alertas Telegram. | 5 | 🖤 Kakuzu + ⚡ Minato |
| E2-3 | Como quant, quiero el **walk-forward de XAU y del spread PAXG/XAUT** con resultados out-of-sample. | 8 | 💀 Hidan + ⚡ Minato |
| E2-4 | Como operador MT5, quiero el **motor único configurable por YAML** (US100, XAUUSD, BTC). | 8 | 🖤 Kakuzu |

### Épica E3 — Producto y cumplimiento
| ID | Historia | SP | Responsable |
| :--- | :--- | ---: | :--- |
| E3-1 | Como inversionista, quiero un **dashboard de métricas auditadas** (Sharpe, Sortino, Max DD, hit rate) vinculado al PnL real. | 5 | 👁️ Itachi + 🦋 Konan |
| E3-2 | Como negocio, quiero un **modelo de rendimiento variable y auditable** que reemplace la promesa fija de 3–8%. | 5 | ☁️ Pain + 🦂 Sasori |

**Total estimado**: 68 SP → **4 sprints de 2 semanas** (Sprint 0 de seguridad + 3 de construcción).

---

## 7. Riesgos y decisiones que requieren al Señor

1. **Seguridad (inmediato)**: rotar credenciales MT5 y The Graph. Mientras no se roten, cualquier colaborador con acceso al repo puede operar la cuenta.
2. **Legal (inmediato)**: suspender la promesa de rendimientos garantizados. No es un tema de marketing; es exposición real.
3. **Estratégico**: ¿la plataforma de inversión se convierte en producto de rendimiento variable auditado, o se separa del trading y se convierte en SaaS de gestión?
4. **Técnico**: aprobar el monorepo y el `RiskGuardian` único antes de escribir una línea de estrategia nueva.

---

## 8. Anexo: comandos de reproducción

```powershell
# Clonado con historial
git clone https://github.com/vmontoyasmtop/ArbiON_v1.0.git
git clone https://github.com/vmontoyasmtop/ArbiON_BV1.0.git
git clone https://github.com/vmontoyasmtop/QuantON_V1.git
git clone https://github.com/vmontoyasmtop/QuantON_V1_BTC.git
git clone https://github.com/vmontoyasmtop/QuantON_V1_Gold.git
git clone https://github.com/vmontoyasmtop/ToVE-TradingV1.git
git clone https://github.com/vmontoyasmtop/Invst-smartops-api.git
git clone https://github.com/vmontoyasmtop/Invst-smartops-front.git

# Conteo de actividad
git -C <repo> rev-list --count HEAD
git -C <repo> log --reverse --format='%ad' --date=short | Select-Object -First 1
```

---

> **Veredicto de Pain**: hay materia prima real —especialmente en MT5 y en la capa de riesgo de ToVE—, pero el ecosistema está **fragmentado, sin tests, con credenciales expuestas y con un producto de inversión que promete lo que ningún bot puede demostrar**. La reingeniería empieza por contener el riesgo, no por añadir estrategias.

---

## 9. Nota de verificación — Sepresta.app / SeprestaApp (2026-12-15)

Verificado en el historial completo de los clones locales:

- `Invst-smartops-api` nació el **2025-09-01** como `smartops-invs` (API de inversiones). El **2025-11-24**, en el commit `759c416`, el paquete cambió a `sepresta-app-api`, Swagger pasó a "Sepresta.app API para préstamos e inversiones" y Docker a `seprestaapp-api`.
- `Invst-smartops-front` (primer commit el **2025-10-27**) incorporó el branding Sepresta.app el **2025-11-24**, en el commit `38845e5` (login/registro, sidebar y home), y conserva los módulos de préstamos: solicitud, colateral, aprobación administrativa y pago.
- Ambos repositorios tienen su último commit el **2025-11-26** (API: 23 commits; front: 26 commits).
- Los otros seis repos clonados (ArbiON, QuantON, ToVE, Website_smartopsve) no tienen referencias a Sepresta.

**Conclusión**: en lo visible, **SeprestaApp no es un repositorio separado**: es la etapa/rebranding del par `Invst-smartops-api` + `Invst-smartops-front` entre el 24 y el 26 de noviembre de 2025. El nombre del paquete no es solo una herencia: el renombrado está en el historial de este mismo repositorio. Queda pendiente revisar en vivo los repos privados no clonados (`Admin_SmartOps`, `Profile-public-smartops`, `API_V3`) con credenciales de GitHub.

**Plan de ejecución propuesto**: [[invst-smartops-nx-docker-plan|Plan Akatsuki: INVST SmartOps → Monorepo Nx + Docker]] (6 sprints, 158 SP).
