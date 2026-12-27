# arctic-onomics.com

Arcticonomics, una teoría de FRONTTIER por Virginia E. Vegas: la economía del Ártico es contracíclica a la del mundo.

- `/` (v6, la elegida y la que se indexa): una idea por pantalla, contada como una charla: la lente, la ley, Noruega, Groenlandia, la paradoja nórdica, la credibilidad y el Quijote.
- `/v1/` … `/v6/`: versiones anteriores, sin indexar (noindex).
- `data.js`: precio mensual del WTI (FRED, WTISPLC), enero 1947 – octubre 2026, nominal y real (deflactado con el IPC de EE. UU., CPIAUCSL, a dólares de octubre de 2026). Octubre de 2025 interpolado (no se publicó el IPC).
- Los eventos están en la lista `EV` de cada `app.js`.

Publicado gratis con GitHub Pages.

Analítica: `door.js` cuenta las visitas para el Studio de VE VEGAS (Analytics › Overview), sin cookies y sin guardar nada de quién entra. Cuenta de dónde llegan, hasta qué parte de la página bajan (`data-at` en `index.html`), cuánto se quedan y qué pulsan (`data-do`). Si cambias o añades una parte o un botón con esos nombres, cámbialo también en el Studio (`src/lib/analytics/sites.ts`): un nombre que no esté en los dos sitios no se cuenta.

Aviso de cookies: `consent.js` enseña el aviso y es la única puerta de Google Analytics y Microsoft Clarity. Hasta que alguien pulsa Accept no se pide nada a Google ni a Microsoft; con Decline, nunca. La elección se guarda en el navegador (`vv_consent`) y se cambia desde «Cookies», al pie; al retirarla se borran `_ga`, `_clck` y `_clsk`. La publicidad va siempre denegada. Los códigos están arriba del todo (`GA`, `CLARITY`): si uno se deja vacío, ese no carga. `door.js` va aparte y no depende del permiso. `privacy.html` cuenta todo esto a quien visita: si cambia lo que hace la página, cambia también ese texto. Los campos donde alguien escribe llevan `data-clarity-mask`.

Letras: están en `fonts/` (los mismos archivos de Google Fonts, licencia SIL OFL, en `fonts/LICENSES.txt`), para no pedir nada a Google al abrir la página.

Prueba: `node _dev/consent-test.cjs` abre la página en un navegador (hace falta Playwright) y comprueba lo anterior. GitHub Pages no publica las carpetas que empiezan por `_`.
