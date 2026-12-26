# Última revisión — sitio público

| Campo | Valor |
| --- | --- |
| **Fecha** | 2026-12-26 |
| **Repo** | `gastrocaseros/gastrocaseros.github.io` · `main` @ `7f20975` |
| **Alcance** | Diff HTML/CSS/sitemap/schema desde revisión 2026-12-12; build local + checklist Bugbot |

## Resumen

Semana sin cambios de producto en landings: último touch de páginas **2026-12-10** (GSC/CF + favicon). En `main` solo entraron la revisión 2026-12-12 (`06fcc15`), alineación `sitemap` `lastmod` (`bbf49d6`) y doc del flujo PR durable (`7f20975`). `npm run build` OK. Canonical/og/WA/trackWA sin regresiones; `privacidad.html` fuera del sitemap (coherente con `noindex`).

## 1. Hallazgos

| Severidad | Hallazgo | Estado |
| --- | --- | --- |
| Info | Sin diff HTML/CSS desde 2026-12-10; producto estable | OK |
| Media | **W3b** — ventana GSC `imo caseros` / pylori vs baseline | Abre **~27-dic-2026–10-ene-2027** (copy prod desde 06-12) |
| Info | `sitemap.xml` `lastmod` = 2026-12-10 (último cambio real) | OK en `main` |
| Info | `404.html` sin enlace footer Privacidad | Aceptable (`noindex`); opcional |
| Info | `print/` local sin versionar | Sin cambio (no commitear) |

## 2. Puedo arreglar solo

- Nada accionable esta semana en código (sitemap ya alineado).
- Próximo solo-agente: typos/links si aparecen; post-W3b otra pasada copy/GSC si hace falta.

## 3. Necesito Oscar

1. **W3b:** En GSC, comparar clics/CTR de `imo caseros` y landing pylori vs baseline (`05-gsc`: 115 imp / 0 clic en `imo caseros`) — **desde ~27-dic-2026 hasta ~10-ene-2027**.
2. **W8:** IG Insights 90d — checklist [`11-checklist-insights-ig.md`](exposicion-web/11-checklist-insights-ig.md).
3. GBP: fotos diferidas; pedir reseñas en recepción (ongoing).

## 4. Re-triar

| ID | Estado |
| --- | --- |
| W1 Bugbot ON | Cerrado |
| W2 Automation semanal | Cerrado |
| W3 CTR copy | En `main` 2026-12-06 |
| W3b Validar GSC | **Abierto** — ventana desde ~27-dic |
| W4 GA4 key event | Cerrado |
| W5 Atribución | Cerrado (baseline) |
| W7 SLA informes | Cerrado en copy 2026-12-06 |
| W8 IG Insights | **Abierto** |
| K1 kit calidad | Cerrado |
| Backlog #10 E-E-A-T | Diferido |
| Backlog #12–15 trimestre | Sin cambio |

## Cómo correr la próxima

Ver `docs/WEEKLY_REVIEW.md`. Cloud: push `chore/weekly-review-YYYY-MM-DD` + PR; no merge. Issues deshabilitados: el PR es el aviso.