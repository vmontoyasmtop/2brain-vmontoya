---
title: "Propuesta comercial — Seprestapp: tres opciones de cobro para presentar al socio"
type: "summary"
area: "proyectos"
created: 2026-12-17
updated: 2026-12-17
sources:
  - "wiki/proyectos/seprestapp-nx-docker-plan.md"
  - "wiki/proyectos/seprestapp-demo-y-siguiente-paso.md"
  - "wiki/proyectos/desglose-presupuesto-cotizacion-finance-ms-equipo-dual.md"
tags:
  - seprestapp
  - comercial
  - propuesta
  - pricing
  - venezuela
---

# Propuesta comercial — Seprestapp

**Para presentar al socio.** Tres opciones con el mismo alcance, techo máximo de **USD 20,000 en efectivo** y **sin equity ni participación en la empresa**. El Señor descartó la opción de ser socio operativo sin cobro.

Cifras en USD, antes de impuestos; no es asesoría legal. Ajustadas al mercado venezolano.

## 1. Alcance y condiciones comunes

- **Alcance:** S1–S8 (213 SP restantes; S0 ya entregado), 8 sprints (~16 semanas) + 1–2 semanas de hipercuidado.
- **Incluye:** desarrollo, QA, Docker/CI, ETL, hardening, cutover y 30–60 días de soporte correctivo.
- **No incluye:** VPS, dominios, APIs pagas, licencias, legal, contabilidad, impuestos, marketing ni mantenimiento posterior.
- **Base del porcentaje:** solo **comisiones, fees o spreads** de la plataforma. **No cuentan depósitos, capital ni retiros**; se descuentan pasarela, impuestos, reembolsos y contracargos.
- **Moneda:** USD o USDT. Si se paga en bolívares, tasa BCV del día + 5%–8% de colchón.
- **Control:** reporte mensual de ingresos y derecho de auditoría.
- **Equity:** ninguna opción incluye participación en la empresa.
- **Propiedad intelectual:** el código nuevo pasa al cliente al completar el pago.
- **Supuestos:** D2 PostgreSQL+Prisma y D8 performance manual; si cambia el alcance o se integra Quant Engine, se re-cotiza.

## 2. Opción A — Pago fijo por desarrollo

| Concepto | Condición |
| :--- | :--- |
| Precio total | **$20,000** |
| Al inicio | **$8,000** (40%) |
| Durante los 8 sprints | **$1,250** cada 2 semanas ($10,000) |
| Retenido al cutover | **$2,000** (10%) |
| Cobro mensual posterior | No hay porcentaje |

**En una frase:** “Me pagan $20,000 por entregar el sistema; si después venden mucho o poco, no cambia nada.”

**Cuándo conviene:** cuando el socio puede pagar el monto fijo y se quiere cobrar con certeza.

## 3. Opción B — Fee medio + 10% mensual (24 meses)

| Concepto | Condición |
| :--- | :--- |
| Pago inicial | **$9,000** |
| Porcentaje mensual | **10% de ingresos netos** |
| Plazo | **24 meses** desde el go-live |
| Techo total | **$20,000** (inicial + porcentajes) |
| Cobro máximo por porcentaje | $11,000 |

**Ejemplo:** con **$10,000 netos/mes**, se reciben **$1,000/mes**; se completan los $20,000 en el mes 11 y no se cobra más.

**En una frase:** “Me pagan $9,000 al empezar y 10% de las comisiones cada mes durante 24 meses, hasta llegar a $20,000.”

**Cuándo conviene:** si el socio quiere un pago inicial intermedio y se quiere terminar de cobrar en menos tiempo.

## 4. Opción C — Fee bajo + 12% mensual (36 meses)

| Concepto | Condición |
| :--- | :--- |
| Pago inicial | **$5,000** |
| Porcentaje mensual | **12% de ingresos netos** |
| Plazo | **36 meses** desde el go-live |
| Techo total | **$20,000** (inicial + porcentajes) |
| Cobro máximo por porcentaje | $15,000 |

**Ejemplo:** con **$10,000 netos/mes**, se reciben **$1,200/mes**; se completan los $20,000 en el mes 13.

**En una frase:** “Me pagan $5,000 al empezar y 12% de las comisiones cada mes durante 36 meses, hasta llegar a $20,000.”

**Cuándo conviene:** si el socio no puede o no quiere pagar mucho al inicio, pero confía en la facturación futura.

## 5. Cuadro comparativo

| | **A — Fijo** | **B — 10% x 24 meses** | **C — 12% x 36 meses** |
| :--- | :---: | :---: | :---: |
| Pago inicial | $8,000 | $9,000 | **$5,000** |
| Cobro mensual | — | 10% neto | 12% neto |
| Plazo del porcentaje | — | 24 meses | 36 meses |
| Techo total | $20,000 | $20,000 | $20,000 |
| Si el negocio no vende | Cobra $20,000 | Cobra $9,000 | Cobra $5,000 |
| Riesgo para el desarrollador | Bajo | Medio | Alto |
| Atractivo para el socio | Menor | Medio | **Mayor** |

**Regla para el socio:** si hay ventas fuertes, las tres opciones cuestan lo mismo como máximo ($20,000). La diferencia es **cuánto adelanta** y **cuánto paga mes a mes**.

## 6. Recomendación y posición de negociación

- Si el socio puede pagar $20,000 fijos: **Opción A**.
- Si quiere arrancar con poca caja pero hay ventas digitales verificables: **Opción C**.
- Si quiere un punto intermedio: **Opción B**.
- **No bajar el pago inicial de la Opción C por debajo de $5,000.** Si el socio pide menos, reducir alcance o aumentar el porcentaje.
- Si no hay ingresos digitales trazables ni auditoría, **no aceptar porcentaje**: cobrar Opción A.
- Antes de firmar: resolver D2/D8 y el marco legal/regulatorio (D5/D7); contrato con definición de ingresos netos, reporte, mora y propiedad intelectual.

## 7. Siguientes pasos

1. Presentar las tres opciones al socio y preguntar cuál prefiere.
2. Si acepta, convertir la opción elegida en term sheet de una página.
3. Confirmar alcance, G0 y fecha de arranque de S1.

## 8. Referencias

- [[seprestapp-nx-docker-plan]] — plan v1.1 (245 SP, 9 sprints, G0).
- [[seprestapp-demo-y-siguiente-paso]] — demo legacy y siguiente foco.
- `raw/proyectos/repos/seprestapp/docs/frontend-legacy-demo-migration-plan.md` — migración del frontend.
