# Última revisión — sitio público

| Campo | Valor |
| --- | --- |
| **Fecha** | 2027-01-02 |
| **Repo** | `gastrocaseros/gastrocaseros.github.io` · `main` @ `7f20975` |
| **Alcance** | Diff HTML/CSS/sitemap/schema desde revisión 2026-12-12; build local + checklist Bugbot |

## Resumen

Tres semanas sin cambios de copy en landings: en `main` solo docs de proceso (artefacto durable) y corrección de `lastmod` del sitemap (2026-12-10, último deploy real de páginas). Build `npm run build` OK. Canonical/og/WA/trackWA sin regresiones; `privacidad.html` fuera del sitemap; labels `trackWA` únicos.

## 1. Hallazgos

| Severidad | Hallazgo | Estado |
| --- | --- | --- |
| Info | Sin commits HTML/CSS en páginas desde 2026-12-10 | Estable; monitorear GSC en ventana W3b |
| Media | **W3b** medido: CTR landing SIBO 7.6% → 2.1%. `imo caseros` es una clínica oftalmológica | Corregido 2027-01-02 (W9) |
| Info | `sitemap.xml` `lastmod` = 2026-12-10 | Correcto vs último cambio de contenido |
| Info | `404.html` sin enlace footer Privacidad | Aceptable (`noindex`); opcional después |
| Info | `print/` local sin versionar | Sin cambio (no commitear) |

## 2. Puedo arreglar solo

- Nada pendiente esta semana (sitemap ya alineado en `bbf49d6`).
- Próximo solo-agente: typos/links si aparecen; post W3b otra pasada GSC queries héroe si Oscar comparte datos.

## 3. Necesito Oscar

1. GBP: fotos diferidas; pedir reseñas en recepción (ongoing).

## 4. Re-triar

| ID | Estado |
| --- | --- |
| W1 Bugbot ON | Cerrado |
| W2 Automation semanal | Cerrado |
| W3 CTR copy | En `main` 2026-12-06 |
| W3b Validar GSC | Cerrado |
| W9 Reorientar SIBO | Cerrado; medir en W9b desde 2027-02-06 |
| W4 GA4 key event | Cerrado |
| W5 Atribución | Cerrado (baseline) |
| W7 SLA informes | Cerrado en copy 2026-12-06 |
| W8 IG Insights | Cerrado |
| K1 kit calidad | Cerrado |
| Backlog #10 E-E-A-T | Diferido |
| Backlog #12–15 trimestre | Sin cambio |

## Cómo correr la próxima

Ver `docs/WEEKLY_REVIEW.md`. Cloud: push `chore/weekly-review-YYYY-MM-DD` + aviso ntfy con el link; no merge. Issues y PRs deshabilitados.
