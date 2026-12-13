# Raíces de Oriente

Sitio web de la Etapa 4 del proyecto de Sociología General (Universidad Gerardo Barrios): fichas técnicas del patrimonio natural (Golfo de Fonseca, La Unión) y cultural (Catedral Basílica Nuestra Señora de la Paz, San Miguel), El Salvador.

Sitio estático: HTML, CSS y JavaScript sin compilación. Abrir `index.html` o publicar la carpeta tal cual.

## Publicar en GitHub Pages

1. Crear un repositorio público en GitHub (por ejemplo, `raices-de-oriente`).
2. Subir **el contenido** de esta carpeta a la raíz del repositorio (que `index.html` quede en la raíz).
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)` y **Save**.
4. En uno o dos minutos el sitio queda en `https://USUARIO.github.io/raices-de-oriente/`.

Los códigos QR de cada ficha se generan solos con la dirección donde se publique el sitio.

## Funciones

- Versión en español e inglés (botón ES/EN, se recuerda la elección).
- Tema claro y oscuro.
- Descarga de cada ficha en PDF (botón en cada ficha; usa «Guardar como PDF» en el diálogo de impresión).
- Vista previa al compartir el enlace (Open Graph, imagen `og.jpg`).
- Fotos en WebP con carga diferida y miniaturas en `img/mini/`.

## Estructura

- `index.html`: página completa (inicio, fichas, mapa, voces del campo, galería, cómo contribuir, fuentes y equipo).
- `img/`: fotografías propias en WebP, miniaturas (`img/mini/`), diagramas y logotipo.
- `og.jpg`: imagen de vista previa para redes sociales.
- `media/`: relatos en audio (MP3) y video del golfo (MP4).
- `js/qrcode.js`: biblioteca qrcode-generator (licencia MIT, Kazuhiko Arase).

Contenido: Equipo de investigación, 2026, licencia CC BY-NC 4.0.
