---
name: MeruemArt
description: Sala de control SRE para el portafolio de Luis Arteaga, DevOps Engineer — consola oscura, retícula de plano, señal ámbar y telemetría cian.
colors:
  # Tema oscuro (por defecto)
  bg: "#060e17"
  bg-elev: "#0a1623"
  bg-raise: "#0f2032"
  panel: "#0b1a29"
  line: "#1b3348"
  line-strong: "#2c4c68"
  ink: "#e9f2fa"
  ink-muted: "#a8bccd"
  ink-faint: "#8298ad"
  accent: "#ffb224"
  accent-hover: "#ffc552"
  accent-ink: "#1a1200"
  signal: "#62c9f5"
  ok: "#55e0a3"
  critical: "#ff7a7a"
  # Tema claro (html.theme-light)
  bg-light: "#eef2f5"
  bg-elev-light: "#f7f9fb"
  ink-light: "#0a1824"
  ink-muted-light: "#3f566a"
  ink-faint-light: "#4f687c"
  accent-light: "#9a5800"
  signal-light: "#0a6b8c"
typography:
  display:
    fontFamily: "Space Grotesk Variable, system-ui, sans-serif"
    weight: 600
    letterSpacing: "-0.03em a -0.04em"
  body:
    fontFamily: "Inter Variable, system-ui, sans-serif"
    size: "1rem"
    lineHeight: 1.65
  mono:
    fontFamily: "JetBrains Mono Variable, ui-monospace, monospace"
    use: "datos, mediciones, etiquetas de sistema"
    letterSpacing: "0.07em a 0.09em"
---

# MeruemArt — Sala de control SRE

El portafolio se presenta como la **consola de operaciones de un ingeniero real**: un muro de control en turno que muestra evidencia medida, no una landing decorativa. La credibilidad bancaria es el mecanismo; la consola es la forma.

## Mundo visual

- **Fondo:** azul-noche casi negro (`--bg`) con retícula tenue de 72 px (`--grid`), como plano de sala de control. En claro, gris frío con la misma retícula.
- **Superficies:** paneles con borde de 1 px (`--line` / `--line-strong`), radio pequeño (0.3–0.45 rem) y sombra profunda suave solo en paneles elevados (monitor del operador, CV, formulario).
- **Señal:** ámbar (`--accent`) exclusivo para acción primaria, rol y énfasis; cian (`--signal`) para datos, enlaces y etiquetas; verde (`--ok`) solo para estado nominal; rojo (`--critical`) solo para error.
- **Tipografía:** Space Grotesk para nombre, titulares y cifras; Inter para prosa (medida 46–68 ch); JetBrains Mono solo en datos, etiquetas y mediciones. Todo self-hosted vía `@fontsource-variable/*`.
- **Browser surfaces:** selección ámbar, foco cian de 2 px, scrollbar fina con `--line-strong`, `color-scheme` sincronizado con el tema.

## Piezas

- **Header** sticky: marca `MeruemArt // ops`, navegación Inicio / Trayectoria / Menciones con subrayado ámbar en activo, estado "en línea" con LED y toggle de tema.
- **Monitor del operador:** figura con cabecera mono (`Operador · MT-001 · en línea`), retrato con overlay de scanlines tenue y ficha de datos en dos columnas.
- **Cinta de telemetría:** banda bajo el hero con cuatro resultados reales (RPO, postura de seguridad, ahorro, cobertura); cifras Space Grotesk y etiqueta mono.
- **Registro de resultados:** filas de tabla continua (área mono cian + cifra + detalle), sin tarjetas; borde superior por fila.
- **Canales:** tres columnas separadas por filetes de 1 px, con herramienta mono, título y detalle.
- **Status rail:** barra fija inferior (`sistema // nominal`, tramo activo por scroll, reloj de Bogotá y progreso ámbar de 2 px). Es la interacción de firma.
- **Contacto:** WhatsApp como acción primaria ámbar; formulario Netlify dentro de un `<details>` como canal escrito secundario.
- **WhatsApp flotante:** verde oficial `#128c7e` para contraste AA del glifo blanco.

## Movimiento

- Un solo gesto orquestado: el status rail actualiza tramo y progreso; LED de estado con pulso lento (2.8 s).
- Transiciones cortas (180 ms) en botones, enlaces y paneles. Todo se desactiva con `prefers-reduced-motion`.

## Reglas

- No usar `clip-path` decorativos, gradientes en texto, glassmorphism ni tarjetas iguales icono+título+texto.
- Las cifras siempre provienen de `PRODUCT.md` / `Trayectoria`; no se redondean ni se inventan.
- Etiquetas de sistema en mono solo cuando son datos o mediciones reales.
- Contraste mínimo AA en ambos temas; foco visible en todos los controles.
