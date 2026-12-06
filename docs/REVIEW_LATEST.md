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
| Media | CTR SIBO/pylori vs GSC | Backlog (W3) |
| Media | GA4 key event `whatsapp_click` | Cerrado (W4) |
| Media | Atribución recepción | Cerrado baseline (W5): Google + recomendación |
| Info | `print/` untracked | No versionar |

## 2. Puedo arreglar solo

- Nada abierto. Copy CTR (W3) cuando Oscar lo priorice.

## 3. Necesito Oscar

1. GBP horario Opening hours OK (mar/jue 8:00–12:00). El «Opens 9 AM» en búsqueda era cache/stale.
2. GBP: pegar respuesta a Luis Alberto (ver `09-respuestas-reseñas-gbp.md`) + seguir pidiendo reseñas.
3. GBP fotos: solo si falta algo reciente (opcional).

## 4. Re-triar

| ID | Estado |
| --- | --- |
| W1 Bugbot ON | Cerrado (dashboard) |
| W2 Automation semanal | Cerrado (3 automations) |
| W3 CTR | Backlog |
| W4 GA4 | Cerrado |
| W5 Atribución | Cerrado (baseline) |
| K1 kit | Cerrado en `main` |

## Cómo correr la próxima

Ver `docs/WEEKLY_REVIEW.md`. Cloud: Automations → Runs (sábados).
