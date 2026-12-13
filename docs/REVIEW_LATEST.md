# Última revisión — sitio público

| Campo | Valor |
| --- | --- |
| **Fecha** | 2026-12-12 |
| **Repo** | `gastrocaseros/gastrocaseros.github.io` · `main` @ `50df563` |
| **Alcance** | Diff HTML/CSS/sitemap/schema desde revisión 2026-12-06; build local + checklist Bugbot |

## Resumen

Semana productiva en `main`: copy CTR SIBO/IMO + pylori (W3), plazos reales de informes (W7), fixes GSC/Cloudflare (404 email + favicon cache-bust), CI Pages build/deploy separado. Build `npm run build` OK. Canonical/og/WA/trackWA sin regresiones; `privacidad.html` fuera del sitemap (coherente con `noindex`).

## 1. Hallazgos

| Severidad | Hallazgo | Estado |
| --- | --- | --- |
| Info | Commits 06–10/12: SEO CTR, SLA informes, GSC 404, favicon `?v=`, deploy CI | En `main`; monitorear GSC 404 |
| Media | CTR `imo caseros` / pylori vs baseline GSC | W3 en prod; **W3b** — ventana 2–4 sem (día ~6 post-deploy) |
| Baja | `sitemap.xml` `lastmod` desactualizado vs deploy reciente | Corregido: `lastmod` 2026-12-10 (último cambio de páginas) |
| Info | `404.html` sin enlace footer Privacidad | Aceptable (`noindex`); opcional después |
| Info | `print/` local sin versionar | Sin cambio (no commitear) |

## 2. Puedo arreglar solo

- Hecho: `lastmod` sitemap → 2026-12-10.
- Próximo solo-agente (cuando cierre ventana W3b): otra pasada GSC queries héroe; typos/links si aparecen.

## 3. Necesito Oscar

1. **W3b:** En GSC, comparar clics/CTR de `imo caseros` y landing pylori vs baseline (`05-gsc`: 115 imp / 0 clic en `imo caseros`) — ideal **~2026-12-27 a 2026-01-10** (2–4 sem post 06-12).
2. **W8:** IG Insights 90d — checklist [`11-checklist-insights-ig.md`](exposicion-web/11-checklist-insights-ig.md).
3. GBP: fotos diferidas; pedir reseñas en recepción (ongoing).

## 4. Re-triar

| ID | Estado |
| --- | --- |
| W1 Bugbot ON | Cerrado |
| W2 Automation semanal | Cerrado |
| W3 CTR copy | En `main` 2026-12-06 |
| W3b Validar GSC | **Abierto** — esperar ventana |
| W4 GA4 key event | Cerrado |
| W5 Atribución | Cerrado (baseline) |
| W7 SLA informes | Cerrado en copy 2026-12-06 |
| W8 IG Insights | **Abierto** |
| K1 kit calidad | Cerrado |
| Backlog #10 E-E-A-T | Diferido |
| Backlog #12–15 trimestre | Sin cambio |

## Cómo correr la próxima

Ver `docs/WEEKLY_REVIEW.md`. Cloud: push `chore/weekly-review-YYYY-MM-DD` + PR; no merge. Issues deshabilitados: el PR es el aviso.