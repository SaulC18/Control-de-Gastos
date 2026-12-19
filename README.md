# Control de Gastos (nombre provisional)

Aplicación web progresiva (PWA) para el control de finanzas personales enfocada en la **proyección de liquidez futura**. Además de registrar ingresos y gastos diarios, permite administrar tarjetas de crédito (cortes y compras a MSI), deudas entre personas y simular si una compra futura afectará pagos comprometidos.

> **Estado:** En desarrollo — Fase 1 (Diseño y creación de la base de datos).

## Stack tecnológico

- **Frontend:** React (PWA responsiva para escritorio y móvil)
- **Backend:** Python con FastAPI
- **Base de datos:** PostgreSQL

## Alcance y hoja de ruta

- [x] Diseño del modelo de datos relacional (8 tablas) y reglas de negocio
- [ ] Creación de esquema SQL y restricciones de integridad en PostgreSQL
- [ ] API REST con autenticación, cuentas, movimientos, MSI y deudas
- [ ] Motor de proyección de flujo de caja y simulador de compras
- [ ] Interfaz en React con captura rápida móvil y soporte PWA

## Decisiones técnicas destacadas

- **Precisión financiera:** Uso de tipos exactos (`NUMERIC`) en lugar de punto flotante.
- **Fuente única de verdad:** Los saldos de cuentas y montos pendientes de deudas se calculan desde el historial de movimientos para evitar descuadres.
- **Integridad en transferencias:** Las transferencias y pagos a tarjeta se registran en pares enlazados dentro de transacciones atómicas.

## Estructura del proyecto

```text
├── backend/     # API REST en FastAPI
├── frontend/    # Interfaz web / PWA en React
└── database/    # Scripts SQL y esquema de PostgreSQL