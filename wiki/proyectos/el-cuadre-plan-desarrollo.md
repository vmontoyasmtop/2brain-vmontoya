---
title: "Plan de Desarrollo: El Cuadre — Tu Flow Personal"
type: "concept"
area: "proyectos"
created: 2026-12-01
updated: 2026-12-01
tags:
  - el-cuadre
  - plan-desarrollo
  - scrum
  - gherkin
  - flutter
  - offline-first
  - telegram-bot
  - akatsuki
---

# ☁️ Plan de Desarrollo: El Cuadre — Tu Flow Personal

> *"Aquel que no conoce el dolor de un sprint sin alcance ni estimación nunca entenderá la verdadera paz del despliegue continuo."* — **Pain (Tendō)**

**Producto:** **El Cuadre — Tu Flow Personal**  
**Slogan:** *"Lleva tu flujo al día, sin rollos ni micro-management"*  
**Arquitectura:** Bot Multimodal Telegram (`scripts/telegram_bot.py` + Gemini Vision/Audio) + App Móvil Flutter 100% Offline-First (`drift` + `flutter_riverpod` + `home_widget` + `Money` `int` escalado)  
**Horizonte MVP:** **10 días de desarrollo enfocado** (3 Micro-Sprints) + **21 días de validación** (Dogfooding + Concierge MVP)  
**Total Story Points MVP:** **52 SP**

---

## 🎯 1. Desglose en Épicas (Ordenadas por Valor y Validación)

| Orden | ID | Épica | Valor de Negocio / Validación | Especialistas | SP |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **1** | **EP-01** | **Bot Multimodal & Motor de Ingesta (Dogfooding Inmediato)** | Permite registrar gastos/ingresos desde el Día 1 vía captura de Pago Móvil (Banesco, BDV, Mercantil) y notas de voz en Telegram, sin abrir app móvil. | 🖤 Kakuzu, 💀 Hidan | **13 SP** |
| **2** | **EP-02** | **Core Offline-First en Flutter (Drift + Riverpod + `Money`)** | Garantiza funcionamiento 100% sin internet en la calle con SQLite ACID, cero errores de punto flotante (`int` x `10_000`) y motor quincenal Proyectado vs. Ejecutado. | 🦈 Kisame, 💀 Hidan | **16 SP** |
| **3** | **EP-03** | **UI Minimalista Dark Mode & Identidad Visual** | Elimina la sobrecarga cognitiva: una sola pantalla protagonista (*"Margen Libre Disponible"*), selector de quincena (1 y 15) e identidad criolla diferenciada de *El Cuadre POS*. | 🦋 Konan, 🎨 Sai, 🦈 Kisame | **8 SP** |
| **4** | **EP-04** | **Widget 1-Tap (`home_widget`) & Quick-Add < 2s** | Elimina el "efecto cajero" en la calle permitiendo registrar un monto en < 2 segundos desde la pantalla de inicio sin conexión. | 🦈 Kisame, 🦋 Konan | **7 SP** |
| **5** | **EP-05** | **Sincronización Inbox Asíncrona & Blindaje QA** | Conecta el Bot de Telegram con SQLite local mediante patrón Buzón (`GET /inbox`, `POST /ack`) sin exponer `BOT_TOKEN` ni causar `409 Conflict`, con cobertura >85%. | 🖤 Kakuzu, 🦈 Kisame, 💀 Hidan | **8 SP** |

---

## 📋 2. Historias de Usuario en Formato Gherkin (`Dado / Cuando / Entonces`)

---

### 🟣 ÉPICA 1: Bot Multimodal & Motor de Ingesta (Uso Inmediato — 13 SP)

#### **US-01: Parseo OCR de Capturas de Pago Móvil Venezolano**
* **Especialista:** 🖤 **Kakuzu** | **Story Points:** `5 SP` | **Prioridad:** Urgente (1)
* *Como* usuario en Venezuela, *quiero* reenviar una captura de Pago Móvil (Banesco, BDV, Mercantil) al Bot de Telegram `ALFRED`, *para* que extraiga automáticamente monto, moneda, banco, referencia y concepto sin tipear nada.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** que el bot `scripts/telegram_bot.py` recibe un mensaje con `photo` de un comprobante de Pago Móvil válido (Banesco, BDV o Mercantil)
  - **Cuando** el handler procesa la imagen mediante Gemini Vision (`Flash` / `Flash-Lite`) con el extractor JSON contable
  - **Entonces** el sistema extrae `monto` (escalado sin pérdida decimal), `moneda` (`VES`/`USD`), `banco`, `referencia`, `fecha` y `concepto`, responde al usuario con el resumen estructurado para confirmación rápida y persiste el movimiento con `origen: "telegram_bot"` y `external_id` único `tg_<chat_id>_<message_id>`.
  - **Dado** que la captura está borrosa o no corresponde a un comprobante legible
  - **Cuando** Gemini Vision detecta baja confianza o ausencia de monto
  - **Entonces** el bot responde solicitando únicamente el dato faltante (ej. monto o concepto) sin registrar datos corruptos.

#### **US-02: Registro de Gastos e Ingresos por Nota de Voz (3 Segundos)**
* **Especialista:** 🖤 **Kakuzu** | **Story Points:** `5 SP` | **Prioridad:** Urgente (1)
* *Como* usuario en movimiento, *quiero* enviar una nota de voz corta por Telegram (ej. *"Gasté 5 dólares en gasolina"*), *para* registrar gastos variables en 3 segundos sin abrir formularios.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** que el usuario envía un mensaje de audio (`voice`) al bot de Telegram
  - **Cuando** el handler descarga el audio y lo procesa con Gemini Multimodal
  - **Entonces** el sistema transcribe la intención, clasifica automáticamente `tipo` (`GASTO_VARIABLE` o `INGRESO_VARIABLE`), `monto`, `moneda` (`USD`, `VES` o `USDT`) y `concepto`, registra el movimiento con la tasa BCV vigente en caché y envía confirmación con el saldo/margen actualizado.

#### **US-03: Cola Inbox Estructurada para Consumo Móvil Seguro**
* **Especialista:** 🖤 **Kakuzu** | **Story Points:** `3 SP` | **Prioridad:** Alta (2)
* *Como* sistema de ingesta, *quiero* depositar cada movimiento procesado por el bot en un buzón JSON asíncrono (`GET /inbox` y `POST /ack`), *para* que la app móvil Flutter sincronice registros sin usar `getUpdates` ni exponer el `BOT_TOKEN`.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** que el bot confirma un movimiento válido de imagen, voz o texto
  - **Cuando** se persiste en el buzón Inbox (Cloudflare Worker + KV/D1 o micro-API)
  - **Entonces** el registro queda marcado con estado `pending`, `external_id` único (`tg_<chat_id>_<message_id>`) y payload JSON validado, listo para ser consultado vía `GET /inbox` y confirmado con `POST /ack`.

---

### 🔵 ÉPICA 2: Core Offline-First en Flutter (Drift + Riverpod + `Money` — 16 SP)

#### **US-04: Value Object `Money` Cero `double` y Esquema Drift ACID**
* **Especialista:** 🦈 **Kisame** | **Story Points:** `5 SP` | **Prioridad:** Urgente (1)
* *Como* arquitecto móvil, *quiero* modelar todo monto y tasa de cambio usando un Value Object `Money` inmutable respaldado por `int` de 64 bits escalado (`x 10_000`) y el paquete `decimal`, *para* evitar errores de punto flotante en conversiones `USD / VES / USDT` dentro de SQLite (`drift`).
* **Criterios de Aceptación (Gherkin):**
  - **Dado** un monto en `VES` (ej. `1540.50`) y una tasa de cambio BCV/USDT con hasta 4 decimales (ej. `52.3485`)
  - **Cuando** `Money` convierte o persiste el valor en la tabla `movements` o `recurring_rules` de Drift
  - **Entonces** el valor se almacena exclusivamente como `INTEGER` escalado (`x 10_000`), no existe ningún tipo `double` en dominio ni persistencia, y la suma/conversión mantiene exactitud matemática determinista.

#### **US-05: Motor de Reglas Recurrentes (Día 1 y Día 15) y Caché Tasa BCV**
* **Especialista:** 🦈 **Kisame** | **Story Points:** `5 SP` | **Prioridad:** Urgente (1)
* *Como* usuario con ingresos y gastos fijos quincenales, *quiero* que la app pre-calcule automáticamente mis reglas fijas (sueldo, alquiler, diezmo, servicios) para el ciclo del Día 1 y Día 15 usando la tasa BCV en caché local, *para* saber mi margen real sin tipear el 70% de mis finanzas cada quincena.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** que existen reglas activas en `rules_dao.dart` con `frecuencia` (`MENSUAL`, `QUINCENAL`, `SEMANAL`) y `diaEjecucion` (`1` o `15`)
  - **Cuando** inicia la quincena activa o el usuario consulta la proyección sin conexión a internet
  - **Entonces** `recurring_engine.dart` proyecta los ingresos y gastos fijos del período y `cashflow_calculator.dart` calcula el **Margen Libre Disponible** usando la última tasa BCV cacheada en SQLite (`updated_at`), permitiendo editar manualmente la tasa en 1 toque si no hay señal.

#### **US-06: Queries Reactivas en Riverpod (`watchMargenQuincenal`)**
* **Especialista:** 🦈 **Kisame** | **Story Points:** `3 SP` | **Prioridad:** Alta (2)
* *Como* usuario de la app móvil, *quiero* que cualquier nuevo gasto o pago fijo marcado actualice inmediatamente la métrica principal en pantalla, *para* tener visibilidad en tiempo real en < 2 ms sin recargas manuales.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** que la UI está suscrita mediante `StreamProvider` de `flutter_riverpod` al método `watchMargenQuincenal()` en `movements_dao.dart`
  - **Cuando** se inserta, edita o liquida un movimiento en SQLite local (estando offline u online)
  - **Entonces** la tarjeta protagonista se actualiza automáticamente en < 16 ms (60/120 FPS) manteniendo coherencia entre Proyectado y Ejecutado.

#### **US-07: Botón "Cuadre Quincenal" (Liquidación Masiva de Fijos en 1 Toque)**
* **Especialista:** 🦈 **Kisame** | **Story Points:** `3 SP` | **Prioridad:** Alta (2)
* *Como* usuario en día de cobro (1 o 15), *quiero* presionar un único botón de *"Cuadre Quincenal"* para marcar como pagados/ejecutados los compromisos fijos seleccionados de la quincena, *para* cerrar mis cuentas fijas en segundos.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** que el usuario abre `biweekly_settle_modal.dart` con la lista de `ReglaRecurrente` pendientes de la quincena actual
  - **Cuando** confirma la acción *"Cuadrar Quincena"*
  - **Entonces** Drift ejecuta una transacción atómica que genera los registros en `MovimientoReal` vinculados por `reglaId`, actualiza el estado de la quincena y recalcula el Margen Libre Disponible sin duplicar ejecuciones si se vuelve a abrir el modal.

---

### 🟢 ÉPICA 3: UI Minimalista Dark Mode & Identidad Visual (8 SP)

#### **US-08: Identidad Visual Criolla y Design System Dark Mode**
* **Especialistas:** 🎨 **Sai** & 🦋 **Konan** | **Story Points:** `3 SP` | **Prioridad:** Alta (2)
* *Como* producto en el ecosistema VE/LATAM, *quiero* contar con logotipo SVG propio, descriptor *"El Cuadre — Tu Flow Personal"* y tokens de diseño Dark Mode (`app_theme.dart`) con contraste accesible, *para* diferenciarlo de *El Cuadre POS* y reducir fatiga visual al consultar finanzas.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** el paquete de identidad entregado por Sai y los tokens de Konan
  - **Cuando** se compila `app_theme.dart` en Flutter
  - **Entonces** la paleta Dark Mode cumple contraste mínimo WCAG AA, define jerarquía tipográfica clara para cifras multimoneda (`USD`, `VES`, `USDT`) y muestra la marca *"El Cuadre — Tu Flow Personal"* en splash/header e ícono de launcher.

#### **US-09: Pantalla Única Protagonista ("Margen Libre Disponible" + Toggle Quincenal)**
* **Especialistas:** 🦋 **Konan** & 🦈 **Kisame** | **Story Points:** `5 SP` | **Prioridad:** Urgente (1)
* *Como* usuario que detesta gráficos complejos y 40 categorías, *quiero* abrir la app y ver de inmediato una única cifra protagonista (**Margen Libre Disponible**) con el selector de quincena (1–15 / 16–fin de mes) y el resumen Proyectado vs. Ejecutado, *para* tomar decisiones de gasto en 3 segundos.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** que el usuario abre `home_screen.dart` sin conexión a internet
  - **Cuando** la app completa el arranque en frío (Cold Start ~350–550 ms)
  - **Entonces** se renderiza `margin_hero_card.dart` con el Margen Libre Disponible en USD (y su equivalente referencial en VES/USDT según tasa en caché), `biweekly_toggle.dart` para alternar quincena, la barra Proyectado vs. Ejecutado y los movimientos recientes sin bloqueos ni spinners de red.

---

### 🟡 ÉPICA 4: Widget 1-Tap (`home_widget`) & Quick-Add < 2s (7 SP)

#### **US-10: Widget de Pantalla de Inicio 1-Tap (`home_widget`)**
* **Especialista:** 🦈 **Kisame** | **Story Points:** `5 SP` | **Prioridad:** Alta (2)
* *Como* usuario en la calle sin internet, *quiero* tocar un widget en la pantalla de inicio de mi teléfono (`RemoteViews`/`Glance` en Android) que muestre mi Margen Libre actual y un acceso directo de 1 toque, *para* registrar un gasto en menos de 2 segundos.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** que el usuario tiene instalado el widget de El Cuadre en el launcher del teléfono
  - **Cuando** toca el botón de acción rápida del widget sin conexión a internet
  - **Entonces** `home_widget_bridge.dart` abre directamente el flujo `elcuadre://quick-add` (o ejecuta `HomeWidgetBackgroundIntent`) y, tras guardar el gasto en SQLite, actualiza el texto del Margen Libre mostrado en el propio widget.

#### **US-11: Bottom Sheet Ultra-Rápido de Captura (`quick_add_sheet.dart`)**
* **Especialistas:** 🦋 **Konan** & 🦈 **Kisame** | **Story Points:** `2 SP` | **Prioridad:** Alta (2)
* *Como* usuario capturando un gasto manual, *quiero* un modal minimalista con teclado numérico enfocado automáticamente, selector de moneda (`USD`/`VES`/`USDT`) y chips de conceptos frecuentes, *para* guardar un movimiento en 2 taps sin llenar formularios largos.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** que se abre `quick_add_sheet.dart` desde el widget o el botón principal
  - **Cuando** el usuario digita el monto, selecciona moneda (opcional, por defecto USD o última usada) y toca guardar
  - **Entonces** el gasto se inserta en Drift con `origen: "mobile_widget"` o `"manual"`, el modal se cierra y la métrica principal se recalcula al instante.

---

### 🔴 ÉPICA 5: Sincronización Inbox Asíncrona & Blindaje QA (8 SP)

#### **US-12: Sincronizador Inbox Idempotente en App Móvil**
* **Especialistas:** 🦈 **Kisame** & 🖤 **Kakuzu** | **Story Points:** `5 SP` | **Prioridad:** Alta (2)
* *Como* usuario que envía capturas y audios al Bot de Telegram durante el día, *quiero* que la app Flutter descargue automáticamente los registros pendientes al abrirse con internet y los guarde sin duplicados en SQLite, *para* mantener unificado el flujo entre Telegram y mi teléfono.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** que existen registros pendientes en el buzón (`GET /inbox`) generados por `telegram_bot.py`
  - **Cuando** la app Flutter detecta conectividad al abrir o mediante pull-to-refresh
  - **Entonces** descarga el lote JSON, inserta cada registro dentro de una transacción Drift respetando la restricción `UNIQUE(external_id)` (ignorando duplicados de forma segura) y envía `POST /ack` solo tras confirmar el commit local en SQLite.
  - **Dado** que el dispositivo está en modo avión o sin señal
  - **Cuando** el usuario abre la app
  - **Entonces** la sincronización falla silenciosamente sin bloquear la UI ni mostrar errores invasivos.

#### **US-13: Suite de Pruebas Unitarias, Multimoneda y Tolerancia Offline (>85% Cobertura)**
* **Especialista:** 💀 **Hidan** | **Story Points:** `3 SP` | **Prioridad:** Urgente (1)
* *Como* guardián de calidad, *quiero* validar mediante tests automatizados en Flutter (`flutter test`) y Python (`pytest`) toda la aritmética `Money`, cálculos quincenales, deduplicación de `external_id` y parser OCR, *para* garantizar cero errores de redondeo o pérdida de datos financieros.
* **Criterios de Aceptación (Gherkin):**
  - **Dado** el conjunto de pruebas unitarias e integración del dominio financiero (`money.dart`, `cashflow_calculator.dart`, `recurring_engine.dart`, `sync_repository`) y del parser del bot
  - **Cuando** Hidan ejecuta la suite completa de pruebas
  - **Entonces** el 100% de los tests pasan sin excepciones, la cobertura de código del dominio financiero y sincronización supera el **85%**, y se verifica mediante análisis estático que no existe ningún `double` en lógica monetaria.

---

## ⚠️ 3. Matriz de Riesgos & Mitigaciones

| ID | Riesgo | Prob. | Impacto | Mitigación Concreta | Responsable |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **R-01** | **Imprecisión OCR en capturas de Pago Móvil** (bancos con formatos distintos: Banesco, BDV, Mercantil). | Media | Alto | Prompts especializados por banco en Gemini Vision + respuesta interactiva de confirmación rápida antes de cerrar el registro + >95% precisión en Semana 1 (Dogfooding). | 🖤 Kakuzu |
| **R-02** | **Error `409 Conflict` o exposición del `BOT_TOKEN`** si la app móvil consulta Telegram directo. | Alta | Crítico | Prohibido usar `getUpdates` en Flutter. Implementar patrón Buzón / Inbox asíncrono (`GET /inbox`, `POST /ack`) con `external_id` único (`tg_<chat_id>_<message_id>`). | 🖤 Kakuzu & 🦈 Kisame |
| **R-03** | **Errores de redondeo o pérdida de centavos** en conversiones `USD / VES / USDT`. | Media | Crítico | Prohibición absoluta de `double` para dinero. Uso obligatorio de `Money` con `int` de 64 bits escalado (`x 10_000`) y `decimal` (`^3.0.0`), auditado por Hidan. | 🦈 Kisame & 💀 Hidan |
| **R-04** | **Falta de conectividad o caída de API BCV** al gastar en la calle. | Alta | Alto | Arquitectura 100% offline-first en Drift SQLite + caché local de última tasa BCV (`updated_at`) + edición manual de tasa en 1 toque. | 🦈 Kisame |
| **R-05** | **Fatiga de tipeo / Abandono ("Efecto Cajero")** si la UI exige demasiados pasos. | Media | Alto | Widget 1-Tap (`home_widget`), modal `quick_add_sheet` en < 2s y pre-cálculo automático de fijos del día 1 y 15 (70% sin tipear). | 🦋 Konan & 🦈 Kisame |
| **R-06** | **Confusión comercial de marca** con *El Cuadre POS* (comercios). | Media | Medio | Usar siempre el descriptor completo **"El Cuadre — Tu Flow Personal"** en bot, UI, launcher y material comercial. | 🎨 Sai & ☁️ Pain |

---

## ✅ 4. Definición de Done (DoD) & Criterios de Calidad

Una Historia de Usuario o Sprint se considera **DONE** únicamente cuando cumple **todos** los siguientes criterios:

1. **Cero `double` para Dinero:** Todo monto, saldo, regla recurrente y tasa de cambio usa `Money` (`int` escalado `x 10_000`) y `decimal`; cero tipos `double`/`float` en dominio o tablas SQLite.
2. **Cobertura QA > 85% (Hidan):** Suite `flutter test` y tests del bot (`pytest`) en verde, cubriendo > 85% de la lógica financiera, redondeos multimoneda y deduplicación por `external_id`.
3. **100% Funcional Sin Internet:** Toda lectura, cálculo de margen quincenal, liquidación de fijos y registro vía Widget 1-Tap opera en modo avión sin errores ni bloqueos de red.
4. **Rendimiento Móvil Estricto:**
   - *Cold Start* de la app Flutter entre **~350–550 ms** (sin SDKs pesados).
   - Consultas reactivas Drift **< 2 ms** y renderizado fluido a **60/120 FPS** (Impeller).
   - APK optimizado (`--split-per-abi`, `arm64-v8a`) entre **11–14 MB**.
5. **Idempotencia en Sincronización:** Ningún registro del Bot de Telegram puede duplicarse en SQLite (`UNIQUE(external_id)` + `POST /ack` post-commit).
6. **Validación Visual (Konan & Sai):** Dark Mode consistente con la métrica protagonista *"Margen Libre Disponible"* sin saturación de formularios ni gráficos innecesarios.

---

## 🗓️ 5. Plan de Sprints & Cronograma Realista (MVP en 10 Días + Validación 21 Días)

```mermaid
flowchart LR
    S1["Sprint 1 (Días 1-3)<br/>Bot Multimodal + Inbox<br/>13 SP"] --> S2["Sprint 2 (Días 4-6)<br/>Core Offline-First + UI Dark<br/>24 SP"]
    S2 --> S3["Sprint 3 (Días 7-10)<br/>Widget 1-Tap + Sync + QA<br/>15 SP"]
    S3 --> V1["Validación Semanas 1-3<br/>Dogfooding + Concierge MVP<br/>Criterio Go/No-Go"]
```

### 🔹 Sprint 1 — Valor Inmediato: Bot Multimodal & Buzón (Días 1 a 3 | 13 SP)
* **Objetivo:** Activar el uso personal diario (*Dogfooding*) desde Telegram antes de terminar la app móvil.
* **Entregables:**
  - **US-01** (`5 SP` — Kakuzu): Handler `photo` en `scripts/telegram_bot.py` con Gemini Vision para Banesco, BDV y Mercantil.
  - **US-02** (`5 SP` — Kakuzu): Handler `voice` para notas de voz de 3 segundos.
  - **US-03** (`3 SP` — Kakuzu): Buzón JSON (`GET /inbox`, `POST /ack`) con `external_id` único.
* **Meta de Cierre Día 3:** Don Víctor reenvía sus capturas de Pago Móvil y notas de voz reales al bot `ALFRED`.

### 🔹 Sprint 2 — Corazón Offline-First & UI Protagonista (Días 4 a 6 | 24 SP)
* **Objetivo:** Levantar la app Flutter limpia, ultra-ligera y 100% operativa sin internet.
* **Entregables:**
  - **US-04** (`5 SP` — Kisame): Esquema `drift`, `Money` (`int` x `10_000`) y `Currency` (`USD`, `VES`, `USDT`).
  - **US-05** (`5 SP` — Kisame): `recurring_engine.dart` (Día 1 y 15), `cashflow_calculator.dart` y caché BCV offline.
  - **US-06** (`3 SP` — Kisame): `movements_dao.dart` + `flutter_riverpod` (`watchMargenQuincenal`).
  - **US-07** (`3 SP` — Kisame): Modal *"Cuadre Quincenal"* en 1 botón (`biweekly_settle_modal.dart`).
  - **US-08** (`3 SP` — Sai & Konan): Logotipo SVG *"El Cuadre — Tu Flow Personal"* + `app_theme.dart` Dark Mode.
  - **US-09** (`5 SP` — Konan & Kisame): `home_screen.dart` con `margin_hero_card.dart` y `biweekly_toggle.dart`.
* **Meta de Cierre Día 6:** App instalable en teléfono personal calculando el Margen Libre Quincenal offline.

### 🔹 Sprint 3 — Widget 1-Tap, Sync Inbox & Blindaje QA (Días 7 a 10 | 15 SP)
* **Objetivo:** Cerrar la brecha de fricción en la calle, unificar el flujo Telegram ↔ SQLite y certificar calidad >85%.
* **Entregables:**
  - **US-10** (`5 SP` — Kisame): Widget 1-Tap (`home_widget`) con `elcuadre://quick-add` y actualización de saldo en pantalla de inicio.
  - **US-11** (`2 SP` — Konan & Kisame): `quick_add_sheet.dart` (< 2 segundos de captura).
  - **US-12** (`5 SP` — Kisame & Kakuzu): Sincronizador Inbox idempotente con deduplicación `UNIQUE(external_id)`.
  - **US-13** (`3 SP` — Hidan): Suite de pruebas unitarias e integración (>85% cobertura, auditoría cero `double` y APK `--split-per-abi`).
* **Meta de Cierre Día 10:** MVP productivo instalado en el dispositivo de Don Víctor (APK ~11–14 MB) + Bot Multimodal sincronizado.

### 🔹 Fase Post-MVP — Validación Comercial Rápida (Días 11 a 31 | 21 Días)
1. **Semana 1 de Validación (Dogfooding):** Verificar >95% de precisión OCR en capturas reales de Banesco, BDV y Mercantil.
2. **Semanas 2–3 (Concierge MVP):** Incorporar 10–15 beta testers en Telegram recibiendo su margen disponible cada 3 días.
3. **Compuerta Go / No-Go (Día 14–21):** Si ≥ 40% sigue enviando registros por iniciativa propia y ≥ 3 de 10 pagan piloto ($3–$5/mes), escalar a Micro-SaaS (*Plan Cero Fricción* / *Cuadre en Pareja*); de lo contrario, consolidar como herramienta privada familiar de alto retorno.

---

## 🔗 Enlaces Relacionados en `2brain`
* 🚀 [[flujo-cero-finanzas-personales|Proyecto: El Cuadre — Especificación General]]
* 📊 [[el-cuadre-viabilidad-negocio-y-stack-flutter|Estudio de Viabilidad, Negocio & Stack Flutter]]
* 🔍 [[analisis-rea-chekea-control-financiero-sin-friccion|Benchmark REA: Chekea (Cheqea)]]
