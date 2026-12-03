# Última revisión — sitio público

| Campo | Valor |
| --- | --- |
| **Fecha** | 2026-12-03 |
| **Repo** | `gastrocaseros/gastrocaseros.github.io` · branch `chore/calidad-kit` |
| **Alcance** | Kit agente/Bugbot + build + SEO estructural + cadencia semanal |

## Resumen

Kit de calidad instalado (`AGENTS.md`, `.cursor/BUGBOT.md`, `bugbot.yaml`, playbooks). Build OK. Links internos OK. Sitemap actualizado con `privacidad.html`.

## 1. Hallazgos

| Severidad | Hallazgo | Estado |
| --- | --- | --- |
| Media | Bugbot aún no confirmado ON en dashboard Cursor | Abierto (W1) — acción manual Oscar |
| Media | Automation semanal no creada aún en Automations | Abierto (W2) |
| Baja | `privacidad.html` no estaba en `sitemap.xml` | Corregido en este branch |
| Info | Carpeta local `print/` untracked — no versionar | Ignorar / no commit |
| Info | Backlog CTR SIBO/pylori y GA4 key event siguen en 04 | W3–W5 |

## 2. Puedo arreglar solo

- Kit + sitemap privacidad (hecho en `chore/calidad-kit`).
- Próximos runs: typos, links rotos, sync sitemap/build si se agregan páginas.

## 3. Necesito Oscar

1. `gh auth login` como `oscar-alvarez-i` (token inválido hoy).
2. Cursor dashboard → Bugbot **ON** para `gastrocaseros.github.io`.
3. Confirmar Automation semanal (sáb 09:00 ART) cuando se abra el editor.
4. GA4 key event + atribución recepción (fuera de repo).

## 4. Re-triar

Ver `docs/TODO.md`. Pendientes de producto siguen en `docs/exposicion-web/04-informe-y-backlog.md`.

## Cómo correr la próxima

Ver `docs/WEEKLY_REVIEW.md`.
