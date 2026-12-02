---
title: "El Cuadre: Estudio de Viabilidad, Oportunidad de Negocio & Stack Flutter"
type: "concept"
area: "proyectos"
created: 2026-12-01
updated: 2026-12-01
tags:
  - el-cuadre
  - finanzas
  - flutter
  - viabilidad
  - negocio
  - offline-first
  - akatsuki
---

# 📊 El Cuadre — Estudio de Viabilidad, Oportunidad de Negocio & Arquitectura Flutter

> **Evaluación conjunta de la Organización Akatsuki**  
> 🎭 **Tobi / Obito (`tobi-marketing`)** — Viabilidad Comercial, Monetización & Validación  
> 🦈 **Kisame Hoshigaki (`kisame-mobile`)** — Arquitectura Técnica & Stack Flutter Offline-First  
> 🤵 **ALFRED** — Orquestación y Consolidación en `2brain` (Brain Personal)

---

## 1. 💼 Veredicto de Viabilidad & Oportunidad de Negocio (Tobi)

### A. Matriz de Viabilidad

| Escenario | Veredicto | Puntaje | Justificación Estratégica |
| :--- | :--- | :---: | :--- |
| **Uso Personal / Familiar** | **Altamente Viable (Obligatorio)** | **10/10** | Retorno inmediato: detiene fugas de capital ($50–$120/mes) y entrega el *"Margen Disponible Quincenal"* sin hacer de cajero manual. |
| **App B2C Genérica (Play Store)** | **No Viable (Cementerio)** | **3/10** | Competir como "otra app de gastos" tiene CAC alto y *churn* severo al mes 2 por fatiga de tipeo. |
| **Micro-SaaS "Bot-First" (VE/LATAM)** | **Viable con Pivote de Empaquetado** | **7.5/10** | Vendida como *"Tu Copiloto de Telegram/WhatsApp que cuadra tus Pago Móvil y quincenas"* resuelve un dolor real para freelancers, independientes y parejas. |

### B. Dolores del Mercado VE / LATAM que Resuelve
1. **Caos Multimoneda & Brecha Cambiaria (`USD / VES / USDT`):** Las apps globales (Wallet, Monefy) asumen una sola moneda estable; no guardan tasa histórica real (BCV vs. P2P) ni entienden un Pago Móvil.
2. **Psicología Quincenal (Día 1 y Día 15):** El usuario promedio no quiere 40 categorías ni gráficos complejos, sino **una sola cifra**: *"Ya cubrí alquiler, servicios, diezmo y colegios... ¿cuánto me queda libre HOY?"*
3. **Fatiga del Registro Manual ("Efecto Cajero"):** Capturar el gasto en 2–3 segundos vía audio, reenvío de captura de Pago Móvil o Widget 1-Tap offline.

### C. Modelos de Monetización Realistas
* **Híbrido Freemium + Micro-SaaS Bot IA:**
  * **Gratis (Gancho):** App Flutter 100% offline (SQLite local = $0 costo de servidor para nosotros), reglas fijas y Widget 1-Tap manual.
  * **Plan "Cero Fricción" ($2.99–$4.99/mes o $29/año):** Bot de Telegram/WhatsApp con OCR de Pago Móvil y notas de voz (tope 100–150 registros IA/mes con `Gemini Flash` / `Flash-Lite`).
  * **Plan "Cuadre en Pareja / Hogar" ($6.99/mes):** Dos usuarios alimentando un mismo flujo quincenal compartido (menor *churn*).
* **Pase Fundador (Pago Único VE):** $14.99–$19.99 USD (Pago Móvil, Binance Pay, Zinli) para financiar el proyecto desde el día 1.
* **B2B2C / Alianzas:** Licencias por volumen para comunidades freelance, mentores financieros o iglesias (mayordomía familiar).

### D. Estrategia de Validación Rápida (21 Días — Sin Desperdicio)
1. **Semana 1 (Dogfooding):** Usar solo el Bot de Telegram (`ALFRED`) con tu flujo real y validar >95% de precisión OCR en capturas de Banesco, BDV y Mercantil.
2. **Semanas 2–3 (Concierge MVP):** 10–15 beta testers en Telegram recibiendo su margen disponible cada 3 días.
3. **Criterio Go / No-Go:** Si al día 14 al menos **40% sigue enviando registros por iniciativa propia** y **3 de 10 pagan piloto ($3–$5/mes)**, se escala a producto comercial; si no, queda como herramienta privada de altísimo valor familiar.

> ⚠️ **Nota de Marca:** Diferenciar claramente de *El Cuadre POS* (comercios) usando un descriptor claro como **"El Cuadre — Tu Flow Personal"**.

---

## 2. 📱 Arquitectura y Stack Tecnológico en Flutter (Kisame)

### A. Stack Recomendado (Ultra-Ligero & 100% Offline-First)

| Capa | Tecnología Elegida | Justificación Técnica |
| :--- | :--- | :--- |
| **Framework** | **Flutter 3.24+ / 3.27+ (Dart 3.5+)** | Motor **Impeller** por defecto (60/120 FPS sin *jank* al abrir) y *pattern matching* de Dart 3. |
| **Gestión de Estado** | **`flutter_riverpod` (v2.x)** (`Notifier` + `StreamProvider`) | Conecta `Stream<T>` de SQLite directo a la UI sin el boilerplate de BLoC para 1–2 pantallas. |
| **Base de Datos Local** | **`drift` + `drift_flutter`** (`sqlite3_flutter_libs`) | SQLite real tipado, ACID, migraciones seguras y queries reactivas (`watch()`). Se descarta *Isar* (estancado) y *ObjectBox* (binario C++ pesado). |
| **Dinero y Decimales** | **`decimal` (`^3.0.0`)** + Value Object `Money` | **Cero `double`**. Montos persistidos en SQLite como `INTEGER` de 64 bits escalados (`x 10_000`) para soportar 4 decimales en tasas BCV y USDT sin errores de punto flotante. |
| **Widget 1-Tap Home** | **`home_widget` (`^0.7.0`)** | `RemoteViews`/`Glance` (Android) y `WidgetKit` (iOS). Soporta inserción en segundo plano (`HomeWidgetBackgroundIntent`) o *deep link* `elcuadre://quick-add` en < 2 segundos. |

### B. Arquitectura de Carpetas (Clean Architecture Ligera / Feature-First)

```text
lib/
├── main.dart
├── app.dart
├── core/
│   ├── database/
│   │   ├── app_database.dart         # Drift DB, tablas y migraciones
│   │   └── daos/
│   │       ├── movements_dao.dart    # Queries reactivas (watchMargenQuincenal)
│   │       └── rules_dao.dart        # Reglas recurrentes (día 1 y 15)
│   ├── types/
│   │   ├── money.dart                # Value Object inmutable (int scaled + Currency)
│   │   └── currency.dart             # Enum USD, VES, USDT
│   ├── theme/app_theme.dart          # Dark Mode minimalista (Konan)
│   └── widgets/home_widget_bridge.dart
└── features/
    ├── cashflow/                     # Margen Libre + Proyectado vs Ejecutado
    │   ├── domain/                   # cashflow_calculator.dart, recurring_engine.dart
    │   └── presentation/             # home_screen.dart, margin_hero_card.dart, biweekly_toggle.dart
    ├── quick_entry/                  # quick_add_sheet.dart + biweekly_settle_modal.dart
    └── sync/                         # Inbox JSON del Bot de Telegram + deduplicación
```

### C. Estrategia de Sincronización Offline-First (SQLite ↔ Bot de Telegram)
* **Regla de oro:** La app nunca espera a internet; toda lectura/escritura es local contra Drift.
* **Por qué no usar `getUpdates` directo desde el APK:** Expondría el `BOT_TOKEN` y causaría `409 Conflict` con `scripts/telegram_bot.py`.
* **Patrón Buzón / Inbox Asíncrono:**
  1. **Bot (`telegram_bot.py`):** Procesa audio o captura de Pago Móvil con Gemini Vision, extrae JSON y lo deposita con `external_id` único (`tg_<chat_id>_<message_id>`) en un buzón mínimo (Cloudflare Worker + KV/D1 gratis o micro-API de 2 endpoints: `GET /inbox` y `POST /ack`).
  2. **App Flutter:** Al abrir o recuperar red, descarga pendientes, inserta en SQLite dentro de una transacción ignorando duplicados (`UNIQUE(external_id)`) y confirma `ack`.
  3. **Tasa BCV Offline:** Caché local de la última tasa BCV con `updated_at` y edición manual en 1 toque si no hay señal.

### D. Estimación de Rendimiento, Peso y Tiempo de MVP
* **Cold Start:** ~350–550 ms (sin SDKs pesados como Firebase).
* **Peso del APK (`--split-per-abi`, `arm64-v8a`):** **~11 a 14 MB** (Universal ~19–22 MB).
* **RAM en reposo:** ~50–75 MB | **Consultas Drift:** < 2 ms.
* **Tiempo estimado de MVP funcional:** **7 a 10 días** de desarrollo enfocado.

---

## 🔗 Referencias en `2brain`
* 🚀 [[flujo-cero-finanzas-personales|Proyecto: El Cuadre — Especificación General]]
* 🔍 [[analisis-rea-chekea-control-financiero-sin-friccion|Informe REA: Chekea (Cheqea) vs. El Cuadre]]
* 💰 [[pilar-finanzas-personales|Pilar de Finanzas Personales]]
