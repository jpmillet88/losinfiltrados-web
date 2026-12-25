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

## Fuentes en la web
La landing carga `assets/web/*-v1.woff2`: las mismas letras, recortadas al alfabeto latino. Los `.ttf` y `.otf` de `assets/fonts/` se quedan para PDFs y renders.

Para agregar un carácter o un peso, genera un archivo con nombre nuevo (`-v2`) y cambia la ruta en el `@font-face` (sin `--glyph-names`, macOS suaviza distinto las letras en pantallas 1x):

```
pyftsubset assets/fonts/Aeonik-Bold.ttf --flavor=woff2 --output-file=assets/web/Aeonik-Bold-v2.woff2 \
  --notdef-outline --glyph-names --name-IDs=0,1,2,4,5,6,13,14 --layout-features=ccmp,locl,mark,mkmk,kern,liga,calt \
  --unicodes="U+0-FF,U+131,U+152-153,U+2BB-2BC,U+2C6,U+2DA,U+2DC,U+300-36F,U+2000-206F,U+20AC,U+2122,U+2190-2193,U+2212,U+2215,U+FEFF,U+FFFD"
```
