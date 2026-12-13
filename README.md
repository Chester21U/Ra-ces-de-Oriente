<div align="center">

<img src="img/logo-raices-de-oriente.svg" alt="Logo de Raíces de Oriente" width="120">

# Raíces de Oriente

**Patrimonio natural y cultural del oriente de El Salvador**

Fichas técnicas del **Golfo de Fonseca** (La Unión) y de la **Catedral Basílica Nuestra Señora de la Paz** (San Miguel), construidas con consulta documental y trabajo de campo.

[![Sitio en vivo](https://img.shields.io/badge/Sitio_en_vivo-GitHub_Pages-0f6e7a?style=for-the-badge&logo=githubpages&logoColor=white)](https://chester21u.github.io/Ra-ces-de-Oriente/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Sin dependencias](https://img.shields.io/badge/build-sin_compilación-2e7d5b?style=flat-square)
![Idiomas](https://img.shields.io/badge/idiomas-ES_%7C_EN-e3a72f?style=flat-square)
![Licencia del contenido](https://img.shields.io/badge/contenido-CC_BY--NC_4.0-lightgrey?style=flat-square)

**[🌐 Ver el sitio](https://chester21u.github.io/Ra-ces-de-Oriente/)**

</div>

<p align="center">
  <img src="docs/inicio.webp" alt="Portada del sitio Raíces de Oriente" width="900">
</p>

---

## 📖 Sobre el proyecto

**Raíces de Oriente** es la Etapa 4 del proyecto de patrimonio de la asignatura **Sociología General** de la **Universidad Gerardo Barrios**. El proyecto se desarrolló en cuatro etapas:

| Etapa | Contenido |
|:-----:|-----------|
| 1 | Selección de los bienes patrimoniales y consulta documental |
| 2 | Trabajo de campo: visitas, fotografías y entrevista |
| 3 | Elaboración de las fichas técnicas |
| 4 | **Este sitio web**, para difundir las fichas al público |

### Bienes documentados

| | Bien | Ubicación | Tipo de patrimonio | Visita de campo |
|:-:|------|-----------|--------------------|:---------------:|
| 🌊 | **Golfo de Fonseca** | La Unión | Natural | 12 de diciembre de 2026 |
| ⛪ | **Catedral Basílica Nuestra Señora de la Paz** | San Miguel | Cultural material inmueble | 11 de diciembre de 2026 |

Cada ficha reúne nombre, tipo, categoría de protección, ubicación, descripción, historia, valor patrimonial, estado de conservación, amenazas y acciones de conservación, e indica qué datos vienen del trabajo de campo y cuáles de la consulta documental.

## 📸 Capturas

<table>
  <tr>
    <td width="50%"><img src="docs/fichas.webp" alt="Sección de fichas técnicas"><p align="center"><sub>Fichas técnicas</sub></p></td>
    <td width="50%"><img src="docs/mapa.webp" alt="Mapa interactivo"><p align="center"><sub>Mapa de ubicación</sub></p></td>
  </tr>
  <tr>
    <td><img src="docs/ficha-oscuro.webp" alt="Ficha de la Catedral en tema oscuro"><p align="center"><sub>Ficha en tema oscuro</sub></p></td>
    <td><img src="docs/voces-oscuro.webp" alt="Sección Voces del campo en tema oscuro"><p align="center"><sub>Voces del campo (audios y video)</sub></p></td>
  </tr>
  <tr>
    <td><img src="docs/contribuir-en.webp" alt="Sección Cómo contribuir en inglés"><p align="center"><sub>Versión en inglés</sub></p></td>
    <td align="center"><img src="docs/movil.webp" alt="Vista en celular" width="230"><p align="center"><sub>Vista en celular</sub></p></td>
  </tr>
</table>

## ✨ Funciones

- 🌐 **Español e inglés**: botón ES/EN; el sitio recuerda el idioma elegido.
- 🌗 **Tema claro y oscuro**: sigue la preferencia del sistema y se puede cambiar a mano.
- 📋 **Fichas técnicas** en tablas semánticas que se apilan en el celular sin perder la lectura.
- 🗺️ **Mapa** de ubicación de los dos bienes en el oriente salvadoreño.
- 🎧 **Voces del campo**: dos relatos en audio sobre la Catedral y un video del Golfo. Solo uno se reproduce a la vez.
- 🖼️ **Galería** con visor ampliado, y diagramas con zoom.
- 📱 **Código QR por ficha**, generado con la dirección donde esté publicado el sitio.
- 📄 **PDF por ficha**: cada ficha se puede guardar o imprimir sola, con encabezado propio.
- 🔗 **Vista previa al compartir** (Open Graph) en WhatsApp, Facebook y otras redes.
- ⚡ **Carga rápida**: imágenes WebP, miniaturas, carga diferida y medidas fijas para evitar saltos.
- ♿ **Accesibilidad**: HTML semántico, textos alternativos, navegación con teclado y respeto por «reducir movimiento».
- 🎞️ **Animaciones** al hacer scroll, barra de progreso de lectura y botón para volver arriba.

## 🛠️ Tecnologías

- **HTML5** semántico
- **CSS3**: variables, `light-dark()`, Grid, Flexbox, `@media print`
- **JavaScript** sin frameworks: IntersectionObserver, localStorage, traducción en el navegador
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) para los códigos QR
- **GitHub Pages** para la publicación

No hace falta instalar nada ni compilar: es un sitio estático.

## 📁 Estructura

```
├── index.html          # Todo el sitio: contenido, estilos y scripts
├── favicon.svg         # Ícono de la pestaña
├── og.jpg              # Imagen de vista previa al compartir (1200×630)
├── .nojekyll           # Indica a GitHub Pages que sirva los archivos tal cual
├── img/
│   ├── logo-raices-de-oriente.svg
│   ├── *.webp          # Fotografías y diagramas
│   └── mini/           # Miniaturas para la galería
├── media/
│   ├── audio-1.mp3     # Relato sobre la Catedral (parte 1)
│   ├── audio-2.mp3     # Relato sobre la Catedral (parte 2)
│   └── golfo-video.mp4
├── js/
│   └── qrcode.js       # Generador de códigos QR
└── docs/               # Capturas usadas en este README
```

## 💻 Verlo en tu computadora

Clona el repositorio y abre un servidor local (con Python, que ya trae la mayoría de equipos):

```bash
git clone https://github.com/Chester21U/Ra-ces-de-Oriente.git
cd Ra-ces-de-Oriente
python -m http.server 8000
```

Luego abre <http://localhost:8000> en el navegador. También puedes abrir `index.html` directamente, aunque algunas funciones (como los QR con la dirección correcta) se ven mejor con el servidor.

## 👥 Créditos

**Universidad Gerardo Barrios**
Facultad de Ciencia y Tecnología · Ingeniería en Sistemas y Redes Informáticas
Asignatura: Sociología General
Docente: Lic. Kevin Francisco Muñoz Paniagua

| Integrante | Carné | Rol |
|------------|:-----:|-----|
| Mónica Alessandra Bonilla Escobar | SMSS144822 | Investigación y trabajo de campo |
| Yesy Emilia Benítez Ríos | SMSS936120 | Investigación y trabajo de campo |
| Edgar Arnoldo Campillo Orellana | SMSS016224 | Investigación y trabajo de campo |
| Michaell Daniel Chavarría Romero | SMSS077926 | Investigación y trabajo de campo |
| Fabian Antonio Escobar Romero | SMSS133126 | Investigación y trabajo de campo |
| Andy Jhoan Navarrete Ramos | SMSS074626 | Investigación y trabajo de campo |
| **Abraham Bladimir Umanzor Vasquez** | SMSS201426 | **Desarrollo web del sitio (frontend)** · investigación |

Fotografías, audios y video: trabajo de campo del equipo, diciembre de 2026.

## 📜 Licencia

- **Contenido** (textos, fotografías, audios y video): [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.es). Puedes compartirlo y adaptarlo citando a los autores y sin fines comerciales.
- **qrcode-generator**: licencia MIT, © Kazuhiko Arase.
- Las fuentes consultadas se citan en formato APA en la sección **Fuentes** del sitio.

<div align="center">
<sub>Hecho en San Miguel, El Salvador 🇸🇻 · 2026</sub>
</div>
