# Kudora · sitio web

Sitio estático de **Kudora** (GitHub Pages): portada, soporte, privacidad, términos y press kit.
Inglés en la raíz y español en `/es/`, con selector de idioma y `hreflang` en cada página.

Kudora (rediseño de dic 2026): juegos de fiesta para 1 a 4 personas **a la vez** en un solo teléfono sobre la mesa, cada quien con su botón en su esquina. 18 minijuegos vectoriales con los Kudos, modo fiesta (7/10/15 juegos por el trofeo), equipos 2 vs 2, bots, reto diario y vestidor.

- URL: https://llcaballeroll.github.io/kudora_web/
- Privacidad: `privacy.html` · Términos: `terms.html` (las tiendas enlazan estas URLs: no cambiarlas). En español: `es/privacy.html`, `es/terms.html`.
- Diseño: como la app. Degradado violeta `#7B5CFF` → cian `#2EC5FF`, tarjetas blancas "chunky" con canto inferior, botones redondeados y tipografía redondeada del sistema (`ui-rounded` / SF Pro Rounded). CSS propio en `css/styles.css`, sin fuentes ni dependencias externas. Sin pixel art.
- Imágenes:
  - `assets/img/`: íconos (180, 32, 192, 512) y `og-image.jpg` (1200×630), desde `assets/icon/icon.png` del proyecto de la app.
  - `assets/games/<id>.webp`: tarjetas de los 18 minijuegos (340×260), desde `build/cards/` del proyecto (`flutter test tool/render_icon_test.dart`).
  - `assets/shots/<en|es>/`: capturas JPG de 600 px, desde `capturas/ios-iphone-6.9/<en-US|es-MX>/`. `08-collection.jpg` va recortada (solo la parte de arriba, para la sección del vestidor); en el ZIP del press kit va completa.
  - `assets/presskit/`: ícono 1024 y ZIP con capturas completas (sin la 08), tarjetas PNG de 680×520 e ícono.

## Cómo se generan las páginas

`index.html`, `es/index.html`, `presskit.html` y `es/presskit.html` salieron de un script de Python (textos en un JSON con los argumentos de `store_assets/listings/` de la app). Si cambias textos a mano, cámbialos en las dos versiones de idioma. Soporte, privacidad, términos y 404 se editan a mano.

## Pendiente antes de publicar

- Reemplazar el marcador del App Store (`https://apps.apple.com/app/id0000000000`, marcado con `TODO: id real`) por el id real en todas las páginas.
- Rehacer la captura `08-collection` sin el aviso de depuración "BOTTOM OVERFLOWED" (y arreglar ese desborde en el vestidor de la app); luego volver a meterla completa en la galería y el press kit.
- `app-ads.txt` vive en la raíz de `llcaballeroll.github.io` (misma cuenta de AdMob que las otras apps); aquí no se publica.

## Al actualizar

Cambia la fecha en `sitemap.xml` y, si tocas privacidad o términos, "Last updated / Última actualización" en las dos versiones.
