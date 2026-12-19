# Última revisión — sitio público

| Campo | Valor |
| --- | --- |
| **Fecha** | 2026-12-19 |
| **Repo** | `gastrocaseros/gastrocaseros.github.io` · `main` @ `7f20975` |
| **Alcance** | Diff HTML/CSS/sitemap/schema desde revisión 2026-12-12; build local + checklist Bugbot |

## Resumen

Semana tranquila en `main`: sin cambios de HTML/CSS desde el 10/12. Solo merges de artefacto de revisión (12/12–13/12), ajuste `lastmod` del sitemap (ya 2026-12-10) y doc de PR durable en `WEEKLY_REVIEW.md`. `npm run build` OK; canonical/og/WA/trackWA sin regresiones.

## 1. Hallazgos

| Severidad | Hallazgo | Estado |
| --- | --- | --- |
| Info | Sin commits HTML/CSS 12–19/12; copy CTR + fixes GSC del 06–10/12 siguen en prod | OK |
| Media | CTR `imo caseros` / pylori vs baseline GSC | **W3b** — ventana ideal **~27-dic-2026–10-ene-2027** (aún no abre del todo) |
| Info | `sitemap.xml` `lastmod` = 2026-12-10 | Correcto (último cambio real de páginas indexables) |
| Info | `404.html` sin enlace footer Privacidad | Aceptable (`noindex`); opcional después |
| Info | `print/` local sin versionar | Sin cambio (no commitear) |

## 2. Puedo arreglar solo

- Nada accionable esta semana (sin typos/links rotos ni desalineación sitemap).
- Próximo solo-agente: post W3b, pasada GSC queries héroe; fixes menores si aparecen.

## 3. Necesito Oscar

1. **W3b:** En GSC, comparar clics/CTR de `imo caseros` y landing pylori vs baseline (`05-gsc`: 115 imp / 0 clic en `imo caseros`) — ideal **~2026-12-27 a 2026-01-10**.
2. **W8:** IG Insights 90d — checklist [`11-checklist-insights-ig.md`](exposicion-web/11-checklist-insights-ig.md).
3. GBP: fotos diferidas; pedir reseñas en recepción (ongoing).

## 4. Re-triar

| ID | Estado |
| --- | --- |
| W1 Bugbot ON | Cerrado |
| W2 Automation semanal | Cerrado |
| W3 CTR copy | En `main` 2026-12-06 |
| W3b Validar GSC | **Abierto** — ventana ~27-dic |
| W4 GA4 key event | Cerrado |
| W5 Atribución | Cerrado (baseline) |
| W7 SLA informes | Cerrado en copy 2026-12-06 |
| W8 IG Insights | **Abierto** |
| K1 kit calidad | Cerrado |
| Backlog #10 E-E-A-T | Diferido |
| Backlog #12–15 trimestre | Sin cambio |

## Cómo correr la próxima

Ver `docs/WEEKLY_REVIEW.md`. Cloud: push `chore/weekly-review-YYYY-MM-DD` + PR; no merge. Issues deshabilitados: el PR es el aviso.