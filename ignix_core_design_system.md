---
name: "IGNIX CORE — Sistema de Diseño"
description: "Identidad visual oscura de alto contraste para la plataforma gastronómica y operativa IGNIX CORE, basada en Naranja Principal (#FF6A00), Negro Carbón (#0D0D0D) y Gris Oscuro (#1F1F1F)."
---

## Overview

IGNIX CORE es una plataforma de software operativa diseñada para ofrecer soluciones tecnológicas potentes, seguras e intuitivas en la gestión de pedidos e inventarios gastronómicos. La interfaz adopta un modo oscuro técnico y de alto contraste (`#0D0D0D` y `#1F1F1F`) que prioriza la legibilidad en entornos de cocina y administración, destacando las acciones críticas, alertas y métricas clave con el Naranja Principal (`#FF6A00`).

El estilo combina **Minimalismo Técnico** y **Alto Contraste**: superficies oscuras escalonadas con bordes sutiles de baja opacidad, jerarquía tipográfica condensada en titulares y tabular en cifras, y controles redondeados con estados semánticos claros.

## Colors

La paleta parte directamente de la identidad gráfica oficial de IGNIX CORE: Naranja Principal (`#FF6A00`) y Naranja Secundario (`#FF8C33`) sobre bases Negro Carbón (`#0D0D0D`) y Gris Oscuro (`#1F1F1F`), complementados con tokens de estado semántico para pedidos, stock y mermas.

- **Naranja Principal (`primary`):** Acciones primarias, navegación activa, indicadores de foco y acentos de marca.
- **Superficies (`background`, `surface`, `surface-container`):** Escala de grises carbón (`#0D0D0D` → `#141414` → `#1F1F1F` → `#2A2A2A`) para separar navegación, tarjetas y modales sin ruido visual.
- **Estados Semánticos (`success`, `warning`, `error`, `info`):** Reservados exclusivamente para estados de pedidos (Confirmado, En preparación, Enviado, Entregado, Cancelado) y niveles de inventario (Disponible, Stock bajo, Agotado, Crítica).

```yaml
colors:
  primary: "#FF6A00"
  on-primary: "#0D0D0D"
  primary-container: "#351000"
  on-primary-container: "#FFDBCC"
  naranja-secundario: "#FF8C33"
  on-naranja-secundario: "#0D0D0D"
  negro-carbon: "#0D0D0D"
  gris-oscuro: "#1F1F1F"
  blanco: "#FFFFFF"
  background: "#0D0D0D"
  on-background: "#FFFFFF"
  surface: "#141414"
  on-surface: "#F3F0EF"
  surface-container-lowest: "#0D0D0D"
  surface-container-low: "#181818"
  surface-container: "#1F1F1F"
  surface-container-high: "#282828"
  surface-container-highest: "#333333"
  on-surface-variant: "#ADABAA"
  outline: "#474646"
  outline-variant: "#2C2C2C"
  success: "#22C55E"
  on-success: "#0D0D0D"
  success-container: "#0F2E1A"
  on-success-container: "#86EFAC"
  warning: "#F59E0B"
  on-warning: "#0D0D0D"
  warning-container: "#2E2008"
  on-warning-container: "#FCD34D"
  error: "#EF4444"
  on-error: "#0D0D0D"
  error-container: "#3B1212"
  on-error-container: "#FCA5A5"
  info: "#3B82F6"
  on-info: "#0D0D0D"
  info-container: "#102342"
  on-info-container: "#93C5FD"
  scrim: "#000000"
```

## Typography

La identidad oficial define **Panton Narrow Bold** como tipografía principal y **Inter** como tipografía secundaria. Dado que Panton Narrow Bold no está disponible en Google Fonts, se sustituye por **Barlow Condensed** (peso 700) para encabezados y cifras de alto impacto, manteniendo **Inter** para cuerpo, etiquetas y controles, y **JetBrains Mono** para códigos de registro (`PED-1048`, `INS-001`, `MER-048`).

```yaml
typography:
  display-lg:
    fontFamily: "Barlow Condensed"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Barlow Condensed"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Barlow Condensed"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Barlow Condensed"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Barlow Condensed"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Sistema de cuadrícula fluido en móvil (`390px`, 4 columnas con margen de `16px` y canal de `12px`) que escala a cuadrícula responsiva de 12 columnas en tableta y escritorio (`md:` / `lg:`), colapsando la barra lateral fija en un menú deslizable (`drawer`) en móvil y convirtiendo las tablas densas en tarjetas apiladas escaneables. Escala estricta basada en múltiplos de `4px`.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

Estrategia basada en **capas tonales y contornos de bajo contraste** (`outline-variant` `#2C2C2C`). En modo oscuro se evitan sombras pesadas; la profundidad se construye escalando desde `background` (`#0D0D0D`) hacia `surface` (`#141414`), `surface-container` (`#1F1F1F`) y `surface-container-high` (`#282828`), reservando los bordes de acento (`primary`) únicamente para elementos activos o alertas de integridad.

## Shapes

Bordes redondeados consistentes con el manual de marca: botones tipo píldora o redondeo medio (`8px`–`12px`), tarjetas con `12px`–`16px` y modales con `16px`, manteniendo coherencia geométrica entre controles anidados.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Transiciones rápidas y precisas que refuerzan la sensación de software operativo inmediato. Cambios de estado en botones y pestañas responden en `120ms`, mientras que modales y paneles laterales entran con desaceleración suave en `220ms`. Se animan exclusivamente `transform`, `opacity` y color.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tono:** Directo, operativo y confiable en español neutro de gestión gastronómica.
- **Capitalización:** Tipo oración (*Sentence case*) en títulos, botones y mensajes; mayúsculas solo en etiquetas de sección de barra lateral (`GESTIÓN`, `OPERACIÓN`, `ANÁLISIS`) y códigos (`PED-1048`, `INS-001`).
- **Acciones:** Verbos claros orientados al resultado (`+ Nuevo pedido`, `Registrar pedido`, `Atender`, `Registrar merma`, `Descontar stock`).
- **Cifras:** Formato tabular (`tabular-nums`) para montos (`$ 84.500`), cantidades (`42 kg`, `18 L`) y porcentajes (`92%`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
