# HANDOFF · Control de costes, entrega a Pol

Tareas 2 y 3 del Design Roadmap en un solo proto (la 1, Concepto legible, ya está en `main`). PM: Pol. Tech lead: Oscar. Estado a 30/11/2026: aplicado lo de la reunión de traspaso del 30/11 en proto, Figma y artefactos; desplegado en los dos dominios. Pendiente de que Pol revise y valide.

Reunión de traspaso (acta y transcripción): https://app.notion.com/p/4285118e0237817fb5b0d3a1c1c23f29

## Dónde está

- **Proto:** rama `entrega-pol` en el worktree `claude files/proforma-propuesta`. Es `propuesta-tarea-2` con `tarea-3-detalle-costes` fusionada; también en GitHub.
  - Despliegue a mano: `npx vercel --prod --yes --scope cdamato` desde este worktree (proforma-propuesta.vercel.app). Para detalle-costes-propuesta.vercel.app, el mismo index.html desde una carpeta con el `.vercel` del worktree `detalle-costes-propuesta`. Los dos dominios sirven lo mismo.
  - `main` y proforma-por-contrato.vercel.app siguen sin las tareas 2 y 3 (tag `antes-tarea-2`).
  - Etiqueta `antes-de-dani`: el estado del traspaso (30/11), como en contratacion-v1. Para volver a él: `git checkout antes-de-dani`.
- **Una URL por pantalla** (la URL sigue a la pestaña y al filtro):
  - `/` listado · `/#exceso` · `/#fuera-de-contrato` · `/#abril` (mes sin proformas)
  - `/#apuntes` · `/#detalle` (versión A) · `/#detalle-agrupar` (versión B)
  - `/#proveedor` · `/#agosto` · `/#proveedor-apuntes` · `/#detalle-proveedor`
- **Figma** (al día con el proto, 30/11):
  - Tarea 2: rama de MASTER - PROCUREMENT https://www.figma.com/design/xgqGVHd2g7hCtrHjnp7Bci/branch/he3mkO30DniVJCR2Cgr8Xi/MASTER---PROCUREMENT?node-id=747-49321
    - Filas con estado: componente 4004:46159 (Sin estado · Exceso fuera del margen · Exceso dentro del margen · En riesgo), descarga con FilePdf.
    - Listado, periodo cerrado (agosto) y mes sin proformas (abril) con la cabecera nueva; sin migas en los listados.
    - Banda del proveedor: R8 «Exceso» en la fila, ejecución por encima del 100 %, «En riesgo» en la tarjeta de saldo y liquidado.
  - Tarea 3: archivo principal, sección 4058:45556 https://www.figma.com/design/xgqGVHd2g7hCtrHjnp7Bci/MASTER---PROCUREMENT?node-id=4058-45556
    - Cabecera 4058:47643 con orden (Table.ColumnHeader Button=Yes, icono ArrowsDownUp), salvo Agrupación de compra; sin migas en los listados.
- **Artefactos** (un paso por cambio, con hoy y propuesta; los pasos con ● cambiaron el 30/11):
  - Tarea 1 · Concepto legible (privado: compartir con Pol): https://claude.ai/artifact/C7AEqxjzKq8G21p1Ae4SLs
  - Tarea 2 · Quién se ha pasado (Pol aprueba o pide cambios por paso): https://claude.ai/artifact/MwU92R5qG9g6PApFT5DpHM
  - Tarea 3 · Detalle costes (igual): https://claude.ai/artifact/8o5ErH86F6ZXthjF4iC4Hh
  - Plan del traspaso, con las tres decisiones del 30/11 (1A, 2A, 3B): https://claude.ai/artifact/DGwvHdySeKgJYGrJTNZ63w
  - Las respuestas de Pol en las tareas 2 y 3 se guardan en la base de datos de cada artefacto (colección `revision`). A 30/11 no hay ninguna.
- **Notion:** «Handover Catalina · December 2026» (https://app.notion.com/p/4215118e0237813389d2fa03515c8d77) resume las tres tareas con sus enlaces.

## Decidido

### Tarea 2 · Quién se ha pasado (reunión 30/11)

- «Se ha pasado» pasa a **«Exceso»** (propuesta de Oscar), con la cifra a la vista: «Exceso 223,00 €».
- Alarmas, solo amarillo y rojo:
  - Exceso (saldo < 0): amarillo hasta el margen de 3000 €, rojo por encima.
  - Fuera de contrato: amarillo («En riesgo») solo si supera el saldo.
- Filtros sin color: Todos · Exceso · Fuera de contrato. El color va en las filas. Un proveedor puede salir en dos.
- Tarjeta «Exceso» con «N proveedores · Ver». En la ejecución, lo que pasa del 100 % también se llama «Exceso».
- Barra de ejecución: contrato en verde y fuera de contrato en `yellow/500` (#EAB308); el relleno es una pieza con los dos extremos redondeados.
- En el listado no hay migas: «Control de costes» solo en la cabecera. Dentro del proveedor, «Control de costes › proveedor».
- Columnas: Proveedor, Nº contratos, Total contratado, Origen proformado, **«En septiembre»** (cambia con el periodo), Saldo disponible y descarga. Pendiente validar con usuarios.
- La tabla cabe en 1366 px: Proveedor es elástica y corta con elipsis (texto entero en el tooltip); las cifras tienen ancho fijo.
- Descarga: icono PDF por fila (FilePdf de Phosphor), solo si hay proforma, y «Descargar proformas (N)» con lo filtrado. Sin casillas.
- Contratos liquidados: se ven con «Liquidado», no cuentan para el estado, las tarjetas ni el listado.

### Tarea 3 · Detalle costes por proveedor

- Árbol categoría › proveedor › contrato, todo desplegado al entrar. Columnas fijas «Proveedor · Contrato» y «Agrupación de compra» (se puede ocultar).
- Las cabeceras ordenan, como en el listado (reunión 30/11). Las categorías y totales no se mueven; se ordenan los proveedores dentro de la categoría y los contratos dentro del proveedor.
- Versión B: «Agrupar por» Proveedor o Contrato. Pol prefiere la B por escalable.
- Línea de traspaso «CD → CI» sin importes de contrato. Excel siempre desplegado.

## Pendiente

- **Cata, antes de irse:**
  - Compartir con el equipo la página de traspaso de Notion y los tres artefactos (el de la tarea 1 es privado).
  - Mandar el mensaje a Pol y el correo de traspaso al equipo (borradores en el chat del 30/11).
- **Pol:**
  - Validar con José (y Joel si se puede) la versión A o B de Detalle costes.
  - Validar con usuarios la columna «En septiembre» y «0 €» frente a «sin rellenar».
- **Pol y Oscar:**
  - Decimales: tarea aparte (3 en el back, 2 en pantalla).
  - Excel de Detalle costes: con filas de proveedor y de contrato, sumar la columna duplica cifras.
  - Con backend: qué dato marca un contrato como liquidado.
- **Si se aprueba:** fusionar `entrega-pol` en `main`; en Figma, fusionar la rama de la tarea 2 y borrar la versión descartada de Detalle costes.
