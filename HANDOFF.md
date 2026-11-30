# HANDOFF · Quién se ha pasado

Tarea 2 del Design Roadmap (Epic 3 A). PM: Pol. Estado a 30/11/2026: ronda 7 (comentario de Pol del 30/11) aplicada; pendiente de que Pol revise y valide.

## Dónde está

- **Proto:** rama `propuesta-tarea-2` en el worktree `claude files/proforma-propuesta`, desplegada a mano con `npx vercel --prod --yes --scope cdamato`: https://proforma-propuesta.vercel.app
  - `main` y proforma-por-contrato.vercel.app siguen como antes de la tarea 2 (tag `antes-tarea-2`).
- **Figma:** rama de MASTER - PROCUREMENT: https://www.figma.com/design/xgqGVHd2g7hCtrHjnp7Bci/branch/he3mkO30DniVJCR2Cgr8Xi/MASTER---PROCUREMENT?node-id=747-49321
  - Listado con estados, vistas y tarjetas: nodo 747:49321. Filas con estado: componente 4004:46159 (Sin estado · Se ha pasado · En riesgo).
  - Casos sueltos en la banda del proveedor (2170:43573): «En riesgo» en la tarjeta de saldo, ejecución por encima del 100 %, tooltip del estado y contrato liquidado. Cada uno con título y notas de Dev Mode.
- **Artefacto de Pol** (recorrido de 9 pasos, aprueba o pide cambios por paso): https://claude.ai/artifact/MwU92R5qG9g6PApFT5DpHM

## Decidido

- Dos estados y dos colores: «Se ha pasado» (rojo, saldo < 0) y «En riesgo» (amarillo: saldo ≥ 0, pero el fuera de contrato supera el saldo). Sin naranja.
- El margen lo fija negocio y no es un estado: el tooltip de la etiqueta dice «Dentro del margen: le quedan X €» o «Fuera del margen: X € por encima».
- Vistas: Todos · Se han pasado · Con fuera de contrato. Son filtros: un proveedor puede salir en dos. «En riesgo» sale en «Con fuera de contrato».
- Celda del proveedor en dos líneas: nombre, y etiqueta con los contratos por encima («1 de 4 contratos por encima»). El porqué, en el tooltip.
- Cabecera de cuatro tarjetas: Por encima del saldo («N proveedores · Ver»), Proformado del periodo, Saldo disponible y Ejecución de contrato.
- Ejecución de contrato: contrato en verde y fuera de contrato en amarillo. Por encima del 100 %, raya en el 100 % y el exceso rayado en rojo.
- El fuera de contrato suma a la ejecución y resta del saldo, pero no al total contratado.
- Contratos liquidados: se ven en la proforma con «Liquidado», pero no cuentan para el estado, las tarjetas ni el listado. No se les asignan líneas fuera de contrato.
- Sin casillas: descarga por fila y «Descargar proformas (N)» con lo filtrado.

## Pendiente

- **Pol** revisa y valida en su artefacto; mira el alcance con el equipo (primera fase: la tarjeta de ejecución con el fuera de contrato).
- **Pol con backend:** de dónde sale «liquidado» por contrato. Hoy un contrato solo está firmado o pendiente de cancelación.
- **Aparte:** el saldo a 0,000 € en proveedores sin proformas es un fallo de producción, con borrador de Jira en https://claude.ai/artifact/HkHc8WTezqpSrvEyD22xp7
- **Si se aprueba:** fusionar la rama `propuesta-tarea-2` en `main` y la rama de Figma en el archivo principal.
