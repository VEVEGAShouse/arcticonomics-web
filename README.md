# arctic-onomics.com

Arcticonomics, una teoría de FRONTTIER por Virginia E. Vegas: la economía del Ártico es contracíclica a la del mundo.

- `/` (v6, la elegida y la que se indexa): una idea por pantalla, contada como una charla: la lente, la ley, Noruega, Groenlandia, la paradoja nórdica, la credibilidad y el Quijote.
- `/v1/` … `/v6/`: versiones anteriores, sin indexar (noindex).
- `data.js`: precio mensual del WTI (FRED, WTISPLC), enero 1947 – octubre 2026, nominal y real (deflactado con el IPC de EE. UU., CPIAUCSL, a dólares de octubre de 2026). Octubre de 2025 interpolado (no se publicó el IPC).
- Los eventos están en la lista `EV` de cada `app.js`.

Publicado gratis con GitHub Pages.

Analítica: `door.js` cuenta las visitas para el Studio de VE VEGAS (Analytics › Overview), sin cookies y sin guardar nada de quién entra. Cuenta de dónde llegan, hasta qué parte de la página bajan (`data-at` en `index.html`), cuánto se quedan y qué pulsan (`data-do`). Si cambias o añades una parte o un botón con esos nombres, cámbialo también en el Studio (`src/lib/analytics/sites.ts`): un nombre que no esté en los dos sitios no se cuenta.
