# GBP + Indexación GSC (capturas 2026-11-12)

## Indexación — las 3 “no indexadas” (OK / esperado)

| Motivo | URL | Lectura |
|--------|-----|---------|
| Alternate page with proper canonical | `https://gastrocaseros.com.ar/index.html` | Normal: canónica es `/`. No indexar `index.html` es correcto. |
| Discovered - currently not indexed | `https://gastrocaseros.com.ar/privacidad.html` | Esperable: página con `noindex`. Sacarla del **sitemap** para no pedir indexación. |
| Crawled - currently not indexed | `http://gastrocaseros.com.ar/` | Variante **http** (sin s). Google la rastrea; debe redirigir 301 a https. No es la home https indexada. |

**Las 3 páginas útiles (home, SIBO, pylori) están indexadas.** No hay crisis de indexación de landings.

## Update 2026-12-10 — alerta GSC «Not found (404)»

El mail de Search Console (2026-12-09) marca 1 URL nueva como 404. Las landings útiles siguen en 200.

Causa en el HTML servido: Cloudflare Email Address Obfuscation reescribe los `mailto:` de `privacidad.html` a `/cdn-cgi/l/email-protection#…`. Googlebot pide `/cdn-cgi/l/email-protection` y recibe 404.

Corrección en repo: comentarios `<!--email_off-->` en `privacidad.html` (el build los conserva), `Disallow: /cdn-cgi/` en `robots.txt`, `privacidad.html` fuera del sitemap (sigue `noindex`), y `favicon.ico` porque `/favicon.ico` devolvía 404.

Tras el deploy: en GSC → Indexación → Páginas → Not found (404) → Validar corrección. Confirmar la URL exacta en esa lista.

Nota UI: GSC muestra submenú **Performance → Generative AI** — vale exportar/capturar si hay datos de citas en AI Overviews.

## GBP — ficha

| Campo | Valor actual | vs web |
|-------|--------------|--------|
| Nombre | Consultorio Gastroenterológico Caseros — GastroCaseros | OK |
| Dirección | Justo José de Urquiza 4530, B1678AEN Caseros | OK |
| Tel | 011 15-2457-3240 | OK (mismo WA) |
| Web | gastrocaseros.com.ar | OK |
| Horario | Oficial: **martes y jueves 8:00–12:00** | Web/schema actualizado. **GBP aún decía solo jueves 8:00–12:30** → editar ficha. |
| Resto días | Closed | OK |
| Rating | **5.0 / 7 reseñas** | Bajo volumen; alta calidad |
| Respuestas | **Ninguna** respondida (Reply visible) | Responder las 2–7 mejora señal local |

### Servicios ya cargados (bien alineados al Héroe)

1. Consulta de Gastroenterología  
2. **Test de Aire Espirado H₂/CH₄** — SIBO / intolerancias (descripción truncada en UI)  
3. Test de Helicobacter Pylori (UBT)

GBP ya nombra H₂/CH₄. El gap de IAs no es “falta el servicio en Maps”; es consistencia web + menciones + confianza de entidad.

### Reseñas (texto útil para citabilidad)

- Roxana: Dra. Pest excelente, humana, confianza.  
- Claudia: amables; **resultados a las 24 hs** (alineado con SIBO/IMO 24–48 hs; H. pylori es ~1 semana).  
- Julieta / Natalia: empatía, atención cálida, Dra. Pest.  
- Agostina: 5★ sin texto (Local Guide).

**Acción:** responder reseñas; pedir más. Plazos web alineados 2026-12-06 (W7).
