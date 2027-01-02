# Revisión semanal — sitio público

Objetivo: que Oscar sepa si el sitio y la exposición orgánica requieren atención.

## Cadencia

- **Preferido:** sábados ~9:00 (America/Argentina/Buenos_Aires).
- **Revisión profunda:** Cursor Cloud Agent / Automation.
- **Trigger manual:** pedir «revisión semanal sitio» en Cursor.
- Este repo tiene **Issues y pull requests deshabilitados**. El artefacto durable es la **branch** pusheada.

## Qué leer primero

1. `docs/REVIEW_LATEST.md`
2. `docs/TODO.md`
3. `docs/exposicion-web/04-informe-y-backlog.md` + `10-estrategia-canales-tests.md`
4. `AGENTS.md` + `.cursor/BUGBOT.md`
5. Diff desde la fecha de `REVIEW_LATEST.md` (HTML, CSS, sitemap, schema)

Hacé la revisión de verdad: leé el diff desde la fecha de `REVIEW_LATEST.md` y corré `npm run build`.

## Formato de respuesta (obligatorio)

### 1. Hallazgos
Severidad: SEO / conversión WA / técnica / contenido.

### 2. Puedo arreglar solo
Fixes seguros (typos, links rotos, sitemap, build, copy acotado ya acordado).

### 3. Necesito tu ayuda
Precios, horarios, servicios nuevos, GBP/IG fuera del repo, decisiones de canal.

### 4. Re-triar pendientes
Cada ítem abierto en `docs/TODO.md` y backlog de `04-informe-y-backlog.md`.

## Artefactos (obligatorio, o la semana se pierde)

El disco del Cloud Agent se borra. Un commit local **no** alcanza.

1. Reescribir `docs/REVIEW_LATEST.md`.
2. Actualizar `docs/TODO.md`.
3. Branch: `chore/weekly-review-YYYY-MM-DD` (fecha ART del run).
4. **Push** de esa branch.
5. **No abrir PR** (deshabilitados en este repo). En el aviso ntfy incluir el link `https://github.com/gastrocaseros/gastrocaseros.github.io/compare/main...chore/weekly-review-YYYY-MM-DD`.
6. **No** merge a `main`. Oscar mergea.
7. `lastmod` del sitemap = fecha del último cambio real de cada URL, no la fecha de la revisión.
8. No commitear `print/`, secretos ni PHI.

Si el push falla, el run no está completo.

Si el prompt de la automation contradice este playbook, manda el playbook.

## Guardrails

- Sitio público: sin PHI ni secretos.
- No inventar datos clínicos/NAP.
- Frase canónica H₂+CH₄ intacta.
