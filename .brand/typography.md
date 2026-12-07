# Tipografía — Los Infiltrados (v2.0)

Todas las fuentes son **locales (self-hosted)** en `assets/fonts/` y `.brand/fonts/` — cero dependencias externas de Google Fonts en producción, PDFs Typst o renders SVG (`resvg`).

| Rol | Familia | Pesos | Uso |
|---|---|---|---|
| **Display / Titulares** | `Space Grotesk` | 500, 700 | `H1`, `H2`, cifras hero (`85`, `132d`, `$99`), títulos de anuncios Meta Ads. Tracking ajustado (`-0.03em`). |
| **Cuerpo / UI** | `Aeonik` | 400, 500, 700, 900 | Párrafos, bullets, tablas, botones, tarjetas de planes y cuerpo de Expedientes PDF. |
| **Énfasis Editorial** | `Instrument Serif` | 400 Italic | **Máximo 1 palabra por titular principal** (ej. *sí le vende*, *dinero*, *Lunes 07:00 AM*) para contraste editorial humano. |
| **Telemetría / Datos** | `Space Mono` | 400, 700 | Etiquetas técnicas, CPCs (`$4.32 MXN`), badges (`COMPROBADO`, `SIN COMPROBAR`), folios (`EXP-2026-W49`), `font-variant-numeric: tabular-nums`. |

## Reglas de contraste y escala
- Tamaño base cuerpo: `16px` (`line-height: 1.55`).
- Ningún texto legible en web por debajo de `12px` (`0.75rem`).
- En anuncios Meta Ads `1080×1350`, titular mínimo `68–84px`, subtítulo `30–36px`, etiquetas `20–24px` para lectura instantánea en pantalla móvil de 390px.
