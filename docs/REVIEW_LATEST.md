# Última revisión — sitio público

| Campo | Valor |
| --- | --- |
| **Fecha** | 2026-12-06 |
| **Repo** | `gastrocaseros/gastrocaseros.github.io` · `main` |
| **Alcance** | Baseline local post kit calidad + fixes menores trackWA/privacidad |

## Resumen

Build OK. Links/canonical/og/WA OK. Kit Bugbot + semanales cloud ya configurados por Oscar. Fixes `trackWA('ubicacion_numero')` + link Privacidad en footers ya en `main`.

## 1. Hallazgos

| Severidad | Hallazgo | Estado |
| --- | --- | --- |
| Baja | WA número ubicación sin `trackWA` | Cerrado (`main`) |
| Baja | `privacidad.html` en sitemap sin enlace | Cerrado: link en footers |
| Media | CTR SIBO/pylori vs GSC | W3 copy listo; W3b validar en GSC |
| Media | GA4 key event `whatsapp_click` | Cerrado (W4) |
| Media | Atribución recepción | Cerrado baseline (W5): Google + recomendación |
| Info | `print/` untracked | No versionar |

## 2. Puedo arreglar solo

- Nada de código. Tras deploy: mirar GSC query `imo caseros` (W3b).

## 3. Necesito Oscar

1. **W7:** ¿plazo real de informe PDF? (home 48–72 vs SIBO 24–48 vs reseña 24 hs).
2. W8: Insights IG 90d cuando puedas (checklist 11).
3. Fotos GBP: diferido. Pedir reseñas ongoing.

## 4. Re-triar

| ID | Estado |
| --- | --- |
| W1 Bugbot ON | Cerrado (dashboard) |
| W2 Automation semanal | Cerrado (3 automations) |
| W3 CTR | Copy 2026-12-06; W3b = validar GSC |
| W4 GA4 | Cerrado |
| W5 Atribución | Cerrado (baseline) |
| K1 kit | Cerrado en `main` |

## Cómo correr la próxima

Ver `docs/WEEKLY_REVIEW.md`. Cloud: Automations → Runs (sábados).
