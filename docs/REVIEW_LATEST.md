# Última revisión — sitio público

| Campo | Valor |
| --- | --- |
| **Fecha** | 2026-12-03 |
| **Repo** | `gastrocaseros/gastrocaseros.github.io` · `main` |
| **Alcance** | Baseline local post kit calidad + fixes menores trackWA/privacidad |

## Resumen

Build OK. Links/canonical/og/WA OK. Kit Bugbot + semanales cloud ya configurados por Oscar. Fixes locales: `trackWA('ubicacion_numero')` + link Privacidad en footers.

## 1. Hallazgos

| Severidad | Hallazgo | Estado |
| --- | --- | --- |
| Baja | WA número ubicación sin `trackWA` | Corregido (local, pendiente commit) |
| Baja | `privacidad.html` en sitemap sin enlace | Corregido: link en footers |
| Media | CTR SIBO/pylori vs GSC | Abierto (W3) |
| Media | GA4 key event `whatsapp_click` | Abierto (W4) |
| Media | Atribución recepción | Abierto (W5) |
| Info | `print/` untracked | No versionar |

## 2. Puedo arreglar solo

- Fixes trackWA + footer Privacidad (hechos local).
- Copy CTR si Oscar prioriza W3.

## 3. Necesito Oscar

1. Commit/push de los fixes del sitio (cuando lo pida).
2. GA4 key event (W4).
3. Atribución recepción (W5).
4. GBP fotos/reseñas.
5. ¿Priorizar W3 CTR ahora?

## 4. Re-triar

| ID | Estado |
| --- | --- |
| W1 Bugbot ON | Cerrado (dashboard) |
| W2 Automation semanal | Cerrado (3 automations) |
| W3 CTR | Abierto |
| W4 GA4 | Abierto |
| W5 Atribución | Abierto |
| K1 kit | Cerrado en `main` |

## Cómo correr la próxima

Ver `docs/WEEKLY_REVIEW.md`. Cloud: Automations → Runs (sábados).
