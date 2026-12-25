# MeruemArt v2 — Terminal de operaciones

Sitio personal de **Luis Arteaga, DevOps Engineer** ([meruemart.cloud](https://meruemart.cloud)).
Portafolio estático en Astro 5, sin backend propio; el contacto va por WhatsApp y el formulario usa
Netlify Forms.

## Comandos

```bash
npm install      # instalar dependencias
npm run dev      # servidor local en http://localhost:4321
npm run build    # build estático en ./dist
npm run preview  # previsualizar el build
```

## Estructura

```
src/
  pages/           index, about, mentions, work/[...slug], 404
  layouts/         BaseLayout (head, nav, ticker, footer, status rail, WhatsApp)
  components/      Nav, Ticker, Footer, MainHead, ContactCTA, StatusRail, WhatsAppButton
  content/work/    4 anexos de práctica (content collection)
  styles/global.css tokens, temas, prosa y utilidades
  assets/          retrato, foto personal, logos, capturas de menciones
public/assets/     CV PDF, OG image, íconos, capturas de menciones
DESIGN.md          paleta, tipografía y reglas del mundo visual
PRODUCT.md         verdad del producto: audiencia, evidencia, decisiones
```

## Decisiones vigentes

- Dominio canónico: `https://meruemart.cloud`.
- Título: `DevOps Engineer`, consistente en copy y metadatos.
- Español (Colombia), trato de `tú`; sin versión en inglés.
- Dirección visual: **Terminal de operaciones** (ver `DESIGN.md`); conserva el `StatusRail` y el
  `header-status` con toggle sol/luna de la versión anterior.
- Tema oscuro por defecto; claro tipo papel con el toggle (persistido en `localStorage`).
- Una sola fuente self-hosted (`@fontsource-variable/jetbrains-mono`), sin CDNs de terceros.
- Cifras y trayectoria son contenido real de `PRODUCT.md`; no inflar ni inventar.

## Deploy

Netlify: build `npm run build`, publish directory `dist`. El formulario `contacto` se recibe con
`data-netlify="true"` en ContactCTA.
