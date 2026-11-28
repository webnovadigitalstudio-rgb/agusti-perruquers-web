# Agustí Perruquers · web de proposta

Web d'una pàgina en català (`/`) i castellà (`/es/`), feta el 28/11/2026 per ensenyar-la al negoci. Publicada amb GitHub Pages: https://webnovadigitalstudio-rgb.github.io/agusti-perruquers-web/

## Dades del negoci
Carrer del Comandant Benítez, 20, 08028. Tel. 93 490 94 39. A Google: «Agustí Peluqueros», 4,8, fitxa sense reclamar.

## D'on surt cada cosa
- Horari: Fresha (fitxa sense reclamar) i Google Maps: dl–dv 10:00–20:00, ds 9:00–14:00
- Foto: façana de Google Maps
- Transport (metro, bus i Bicing): parades d'OpenStreetMap; els minuts a peu són aproximats (80 m per minut)

No s'ha inventat res: ni preus, ni horaris, ni opinions. El que falta surt a la web com a espai pendent o amb un enllaç per trucar.

## Pendent de confirmar amb el client
- [ ] Llista de serveis i preus (ara n'hi ha quatre de genèrics: tall, color, metxes, rentar i pentinar)
- [ ] Fotos de treballs i del local (hi ha tres caselles preparades)
- [ ] Si tenen WhatsApp per demanar cita
- [ ] Avís legal i privacitat
- [ ] «Com és una visita» i els consells són genèrics: adaptar-los al saló

## Com editar-la
- El text és a `src/pagina.html`, amb les dues llengües juntes: `[[text en català||texto en castellano]]`.
- Després d'editar: `python build.py` genera `index.html` (català) i `es/index.html` (castellà).
- Commit + push a `main` i GitHub Pages la torna a publicar sola en un minut.
- `assets/base.css` i `assets/base.js` són la base comuna (menú, horari amb «obert ara», galeria, formularis).
- Té `noindex` fins que el client l'aprovi: treure `<meta name="robots" content="noindex">` de `src/pagina.html`.
