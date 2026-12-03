# GastroCaseros — sitio público (gastrocaseros.github.io)

## Qué es

Landing estática del consultorio en Caseros (Tres de Febrero / zona oeste GBA). Dominio: **https://gastrocaseros.com.ar**. Deploy: GitHub Pages vía `npm run build` → `dist/`.

- Path: este repo (`gastrocaseros.github.io`), **público**.
- No es `gastrocaseros-sync` (agenda → altas) ni `gastrocaseros-practicas-tae` (fichas/informes).

## Objetivo de negocio

Primera opción **orgánica** para tests de aire espirado (sin ads por ahora). Embudo: Google → landing → WhatsApp (`5491124573240`).

Frase canónica (no cambiar):

`Test de aire espirado de hidrógeno y metano (SIBO / IMO) en Caseros, Tres de Febrero | GastroCaseros`

## Fuente de verdad

1. [`docs/exposicion-web/README.md`](docs/exposicion-web/README.md)
2. [`docs/exposicion-web/10-estrategia-canales-tests.md`](docs/exposicion-web/10-estrategia-canales-tests.md)
3. [`docs/exposicion-web/04-informe-y-backlog.md`](docs/exposicion-web/04-informe-y-backlog.md)
4. Cadencia calidad: [`docs/WEEKLY_REVIEW.md`](docs/WEEKLY_REVIEW.md) · estado [`docs/REVIEW_LATEST.md`](docs/REVIEW_LATEST.md) · [`docs/TODO.md`](docs/TODO.md)
5. Landings nuevas: [`.cursor/skills/nueva-pagina-gastrocaseros/SKILL.md`](.cursor/skills/nueva-pagina-gastrocaseros/SKILL.md)

## Seguridad / límites

- Sitio público: **no** PHI, tokens, configs privadas ni datos de pacientes.
- No inventar precios, horarios, servicios o matrículas no documentados.
- WhatsApp: siempre `trackWA(...)` con label único; número `5491124573240`.
- Analytics: gtag `G-HDGFHLL04L` — no reemplazar sin pedido explícito.

## Stack

HTML estático en la raíz, `css/style.css`, build local (`build-local.sh`). No framework SPA.

## Fuera de alcance

Automatización OSDE/RCTA/DrApp, PDFs clínicos, Firebase TAE, Google Sheets de prácticas.
