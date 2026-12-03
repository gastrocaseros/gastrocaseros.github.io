# Bugbot — gastrocaseros.github.io

Reglas de review para PRs del sitio público. Complementa [.cursor/rules/nueva-pagina-landing.mdc](rules/nueva-pagina-landing.mdc).

## Blocking

- No commitear secretos, tokens, `.env`, credenciales ni datos de pacientes (PHI).
- No inventar ni cambiar sin evidencia: precios, horarios, servicios, matrícula, NAP, teléfono.
- Mantener WhatsApp `5491124573240` y `trackWA(...)` en CTAs WA; labels únicos.
- No romper `canonical` / `og:url` / `og:image` absolutos a `https://gastrocaseros.com.ar/...`.
- JSON-LD: conservar `@id` de `#physician` / `#clinic` / `#doctor` alineados al home; `sameAs` solo Instagram GastroCaseros.
- Si se agrega o clona una landing: exigir `index.html` + cross-links + `sitemap.xml` + `npm run build` OK.

## SEO / producto

- Frase canónica H₂+CH₄ / SIBO·IMO + geo (Caseros, Tres de Febrero) no diluir en titles/H1 héroes.
- Preferir copy local Caseros / zona oeste; no claims genéricos de “mejor” sin fuente.
- Señalar regresiones de CTR/copy en landings SIBO/IMO y H. pylori.

## Calidad

- Cambios acotados; no reescribir el design system CSS sin necesidad.
- Build: cada `*.html` de raíz debe salir en `dist/` con CSS hasheado.
- No proponer ads pagos ni stacks SPA salvo pedido explícito.
