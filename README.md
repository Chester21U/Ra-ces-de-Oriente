<p align="center">
  <img src="img/logo-raices-de-oriente.svg" alt="Logo de Raíces de Oriente" width="100">
</p>

# Raíces de Oriente

Sitio web con las fichas técnicas de dos bienes patrimoniales del oriente de El Salvador: el Golfo de Fonseca (La Unión) y la Catedral Basílica Nuestra Señora de la Paz (San Miguel).

Sitio publicado: https://chester21u.github.io/Ra-ces-de-Oriente/

![Portada del sitio](docs/inicio.webp)

## Sobre el proyecto

Este sitio es la Etapa 4 del proyecto de patrimonio natural y cultural de la materia Sociología General, en la Universidad Gerardo Barrios. En las etapas anteriores escogimos los dos bienes, buscamos información, hicimos las visitas de campo y armamos las fichas técnicas. Aquí juntamos todo para que cualquier persona lo pueda consultar.

- Golfo de Fonseca, La Unión. Patrimonio natural. Visita: 11 de diciembre de 2026.
- Catedral Basílica Nuestra Señora de la Paz, San Miguel. Patrimonio cultural. Visita: 11 de diciembre de 2026.

Cada ficha tiene nombre, tipo, categoría de protección, ubicación, descripción, historia, valor patrimonial, estado de conservación, amenazas y acciones para conservarlo. También se indica qué datos salieron del trabajo de campo y cuáles de la consulta documental.

## Capturas

| Fichas | Mapa |
|---|---|
| ![Fichas](docs/fichas.webp) | ![Mapa](docs/mapa.webp) |
| Ficha en tema oscuro | Voces del campo |
| ![Ficha en tema oscuro](docs/ficha-oscuro.webp) | ![Voces del campo](docs/voces-oscuro.webp) |
| Versión en inglés | Celular |
| ![Versión en inglés](docs/contribuir-en.webp) | <img src="docs/movil.webp" alt="Vista en celular" width="220"> |

## Qué tiene el sitio

- Video donde el equipo explica cómo funciona el sitio
- Las dos fichas técnicas completas
- Mapa con la ubicación de los dos lugares
- Audios con relatos sobre la Catedral y un video del Golfo
- Galería de fotos de las visitas
- Versión en español y en inglés
- Tema claro y oscuro
- Código QR y descarga en PDF de cada ficha
- Sección de documentos con los PDF originales de las etapas 1 a 3, para leerlos en el sitio o descargarlos
- Se adapta a celular, tablet y computadora

## Cómo está hecho

Usamos solo HTML, CSS y JavaScript, sin frameworks. Los códigos QR se generan con la librería [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator). Las imágenes están en formato WebP para que cargue más rápido. El sitio se publica con GitHub Pages.

```
index.html      página principal (contenido, estilos y scripts)
img/            fotos, diagramas y logo
img/mini/       miniaturas de la galería
media/          audios, video del Golfo y video del recorrido
js/qrcode.js    librería para los QR
documentos/     PDF de respaldo de las etapas 1 a 3
docs/           capturas de este README
```

## Verlo en tu computadora

```bash
git clone https://github.com/Chester21U/Ra-ces-de-Oriente.git
cd Ra-ces-de-Oriente
python -m http.server 8000
```

Luego abrir http://localhost:8000 en el navegador.

## Equipo

Universidad Gerardo Barrios, Facultad de Ciencia y Tecnología, Ingeniería en Sistemas y Redes Informáticas.
Materia: Sociología General. Docente: Lic. Kevin Francisco Muñoz Paniagua.

| Integrante | Carné |
|---|---|
| Mónica Alessandra Bonilla Escobar | SMSS144822 |
| Yesy Emilia Benítez Ríos | SMSS936120 |
| Edgar Arnoldo Campillo Orellana | SMSS016224 |
| Michaell Daniel Chavarría Romero | SMSS077926 |
| Fabian Antonio Escobar Romero | SMSS133126 |
| Andy Jhoan Navarrete Ramos | SMSS074626 |
| Abraham Bladimir Umanzor Vasquez (desarrollo del sitio web) | SMSS201426 |

Las fotos, audios y el video son del equipo, tomados en las visitas de diciembre de 2026.

## Licencia

El contenido del sitio (textos, fotos, audios y video) se puede compartir con fines educativos citando al equipo, bajo licencia [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.es). La librería qrcode-generator tiene licencia MIT. Las fuentes consultadas están en la sección Fuentes del sitio.
