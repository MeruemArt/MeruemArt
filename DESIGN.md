---
name: MeruemArt
description: Terminal de operaciones para el portafolio de Luis Arteaga, DevOps Engineer — sesión de terminal oscura, monospace, señal ámbar y estados [OK].
colors:
  # Tema oscuro (por defecto)
  bg: "#04070b"
  bg-elev: "#080d13"
  bg-raise: "#0f1720"
  panel: "#080d13"
  panel-2: "#0b1118"
  panel-3: "#0f1720"
  line: "#1a2530"
  line-strong: "#2a3a48"
  ink: "#e9eff5"
  ink-muted: "#9aabb9"
  ink-faint: "#6d8193"
  accent: "#ffa630"
  accent-hover: "#ffc266"
  accent-ink: "#1b1200"
  signal: "#5cc8f0"
  ok: "#45e08c"
  critical: "#ff6b6b"
  # Tema claro ("papel", html.theme-light)
  bg-light: "#eef1f2"
  bg-elev-light: "#f7f9fa"
  ink-light: "#14181c"
  ink-muted-light: "#3f4f5c"
  ink-faint-light: "#556675"
  accent-light: "#a35400"
  signal-light: "#0a6b8c"
typography:
  display:
    fontFamily: "JetBrains Mono Variable, ui-monospace, monospace"
    weight: 700
    letterSpacing: "-0.03em a -0.05em"
  body:
    fontFamily: "JetBrains Mono Variable, ui-monospace, monospace"
    size: "0.9rem"
    lineHeight: 1.65
  mono:
    fontFamily: "JetBrains Mono Variable"
    use: "toda la interfaz; etiquetas de sistema en mayúsculas con tracking 0.09em"
---

# MeruemArt — Terminal de operaciones

El portafolio se presenta como la **sesión de terminal de un ingeniero real**: un prompt vivo que muestra evidencia medida en formato de log, no una landing decorativa. La credibilidad bancaria es el mecanismo; la terminal es la forma.

## Mundo visual

- **Fondo:** azul-noche casi negro (`--bg`) con halos radiales muy tenues ámbar/cian. En claro, gris frío tipo papel continuo.
- **Superficies:** paneles con borde de 1 px (`--line` / `--line-strong`), radio de 3–6 px y sombra profunda solo en el hero y el CV.
- **Señal:** ámbar (`--accent`) para acción primaria, rol, áreas y énfasis; cian (`--signal`) para datos, enlaces y comandos; verde (`--ok`) para `[OK]`, LED de estado y cifras positivas; rojo (`--critical`) solo para error.
- **Tipografía:** una sola familia, JetBrains Mono Variable self-hosted. Jerarquía por tamaño, peso y color; etiquetas de sistema en mayúsculas con tracking 0.09em.
- **Acento de mundo:** comandos con prompt `➜ ~` (verde `➜`, cian `~`), bloques con cabecera tipo archivo (`cat ~/resultados.log`), estados `[OK]`, cursor parpadeante.

## Piezas

- **Header** sticky: marca `M meruemart // terminal`, navegación Inicio / Trayectoria / Menciones con subrayado ámbar en activo, `header-status mono` con LED "en línea" y toggle de tema con iconos sol/luna.
- **Cinta de métricas:** bajo el header, cuatro resultados reales (RPO, postura de seguridad, ahorro, cobertura) con indicador `▲` verde.
- **Hero:** ventana de terminal (`luis@meruemart — zsh`) con `whoami --verbose`, nombre gigante, rol con cursor, lede como comentario y `./contacto --canal whatsapp`; al lado, panel del operador con retrato, tag `id: luis-arteaga` y ficha `key: value`.
- **Registros:** `cat ~/resultados.log` (7 resultados), `ls ~/capacidades/` (3 módulos), `ls ~/menciones/` (resumen + logos), `cat ~/cv/...pdf` (CV embebido).
- **Contacto:** bloque `./contratar --canal whatsapp --adjuntar cv.pdf` con WhatsApp como acción primaria ámbar, descarga de CV y formulario Netlify dentro de `<details>` como canal escrito.
- **Status rail (heredado de la v2 SRE):** barra fija inferior con `sistema // nominal`, `tramo:` activo según scroll, reloj de Bogotá (`COT`) y progreso ámbar de 2 px.
- **WhatsApp flotante:** verde oficial `#128c7e` para contraste AA del glifo blanco.

## Movimiento

- LED de estado y cursor con pulso/parpadeo lento; progreso del status rail atado al scroll.
- Transiciones cortas (160–180 ms) en botones, enlaces y paneles. Todo se desactiva con `prefers-reduced-motion`.

## Reglas

- Las cifras siempre provienen de `PRODUCT.md` / `Trayectoria`; no se redondean ni se inventan.
- Los comandos de cabecera son decorativos pero veraces: describen lo que muestra el bloque.
- Contraste mínimo AA en ambos temas; foco visible en todos los controles.
- No volver a gradientes en texto, glassmorphism ni tarjetas icono+título+texto.
