<div align="center">

# 📓 Cuaderno de código

### Una formación de desarrollo web en la que cada lección es un mundo

**HTML · CSS · Deploy · Git · JavaScript · React**

[![Abrir la web](https://img.shields.io/badge/▶_ABRIR_LA_WEB-igorhermoso1.github.io-111?style=for-the-badge&labelColor=e8ff3a)](https://igorhermoso1.github.io/Formaci-n_Juritecnia/)
[![Videoteca](https://img.shields.io/badge/🎬_VIDEOTECA-clases_grabadas-111?style=for-the-badge&labelColor=ff5a3c)](https://igorhermoso1.github.io/Video-juritecnia/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111)
![Sin frameworks](https://img.shields.io/badge/sin_frameworks-sin_compilar-2bb15f?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/publicado_con-GitHub_Pages-222?style=flat-square&logo=github)

</div>

---

## 🌍 ¿Qué es esto?

Es el material de clase de una formación de **desarrollo web desde cero**. No son apuntes en PDF: son **páginas web interactivas**, y cada una tiene **su propia estética** y su propio mundo. Flexbox se aprende en un jardín japonés, `position` en un puerto de dirigibles, las animaciones de scroll en una recreativa de 8 bits y Git dentro de Matrix.

Cada página trae lo mismo por dentro:

| | |
|---|---|
| 🧠 **Teoría con analogías** | Cada concepto se explica con una imagen de la vida real antes de escribir código. |
| 🧪 **Ejemplos en vivo** | El código y su resultado, uno al lado del otro. Se copia con un botón. |
| 🎮 **Laboratorios y misiones** | Controles para tocar valores, huecos que rellenar, juegos que se ganan aprendiendo. |
| 🐞 **Errores típicos** | Código roto para descubrir qué falla y por qué. |
| ✅ **Test final y chuleta** | Para comprobar lo aprendido y llevárselo en una tabla. |

> [!NOTE]
> Las tarjetas del índice se **desbloquean en clase**, a medida que avanza el curso. Si una tarjeta pone 🔒, todavía no toca.

---

## 🗺️ El recorrido

```mermaid
flowchart LR
  A["01 · La estructura<br/>HTML"] --> B["02 · Jardín japonés<br/>Flexbox y estilo"]
  B --> C["03 · El invernadero<br/>Imagen, transform, position"]
  C --> D["04 · La página impresa<br/>Selectores, responsive"]
  D --> E["05 · Botánica de casa<br/>Efectos, variables"]
  E --> F["06 · Scroll y ratón<br/>Interacción sin JS"]
  F --> G["07 · Cristal radiante<br/>Tokens, modo oscuro, dialog"]
  G --> H["08 · El metro de la web<br/>Deploy y Supabase"]
  H --> I["09 · Sigue el hilo<br/>Git y GitHub"]
  I --> J["10 · JavaScript"]
  J --> K["11 · React"]
```

| Bloque | Mundo | Qué se aprende | Estado |
|:--|:--|:--|:--:|
| **01 · La estructura** | Laboratorio | Etiquetas HTML, estructura de una página | 🟢 [Abrir](https://igorhermoso1.github.io/Formaci-n_Juritecnia/ejercicios.html) |
| **Extra · Formularios** | La oficina | Formularios HTML, después con CSS y con JavaScript | 🟢 [Abrir](https://igorhermoso1.github.io/Formaci-n_Juritecnia/Formularios/Formularios-HTML.html) · 🔒 2 |
| **02 · Jardín japonés** | Cerezos, tinta y noche | Flexbox, fondos, favicon, fuentes, cursores, tipografía | 🟢 5 páginas |
| **03 · El invernadero** | Solarpunk: cada web, una hora del día | Imágenes y vídeo, `transform`, `transition`, `position` y `z-index` | 🟢 4 páginas |
| **Extras · Los rebeldes** | Punk de los 90 | CSS Grid, textos, trucos, HTML semántico, publicar | 🔒 |
| **04 · La página impresa** | Cómic | Selectores, responsive, animaciones, unidades y color | 🔒 |
| **05 · Botánica de casa** | Cottage | Filtros y efectos visuales, variables, iconos, menús | 🔒 |
| **06 · Scroll y ratón** | Arcade pixel | Animaciones de scroll, `:hover`, `:has()`, ratón y dedo | 🔒 |
| **07 · Cristal radiante** | Glassmorfismo | Design tokens, modo oscuro, BEM, `details`, `dialog` | 🔒 |
| **08 · El metro de la web** | Plano de metro suizo | Entorno, Vercel, producción, Supabase | 🔒 |
| **09 · Sigue el hilo** | Matrix | Git y GitHub desde cero: push, ramas, deployments, releases | 🔒 |
| **10 · JavaScript** | Retrofuturismo (5 partes) | El DOM, los eventos, la lógica, una tienda completa con `localStorage` y `fetch`, y una Pokédex que lee la PokeAPI | 🔒 |
| **11 · React** | Tarot | Componentes y JSX | 🔒 |

---

## 📂 Qué hay en este repositorio

```text
Formaci-n_Juritecnia/
├── index.html            ← el índice: la portada con todos los bloques
├── ejercicios.html       ← bloque 01 · laboratorio HTML
├── flexBox.html          ← bloque 02 · práctica de Flexbox
├── Formularios/          ← extra · la oficina de los formularios
├── SegundoBloque/        ← 02 · jardín japonés
├── TercerBloque/         ← 03 · el invernadero (con sus imágenes en media/)
├── ExtraGrid/            ← extras punk · grid, textos, trucos, publicar
├── CuartoBloque/         ← 04 · la página impresa (cómic y Gotham)
├── QuintoBloque/         ← 05 · botánica de casa
├── SextoBloque/          ← 06 · scroll y ratón
├── SeptimoBloque/        ← 07 · cristal radiante
├── OctavoBloque/         ← 08 · el metro de la web (manual de deploy)
├── NovenoBloque/         ← 09 · Git y GitHub
└── DecimoBloque/         ← 10 · JavaScript (con las portadas del catálogo en img/)
```

Casi todas las páginas son **un único archivo `.html`** con su CSS y su JavaScript dentro (algunas llevan al lado su carpeta de imágenes). Sin instalar nada, sin compilar nada: se abre y funciona.

---

## 🚀 Cómo usarlo

**Para seguir el curso:** entra en la web → [igorhermoso1.github.io/Formaci-n_Juritecnia](https://igorhermoso1.github.io/Formaci-n_Juritecnia/).

**Para tenerlo en tu ordenador** (lo aprenderás en el bloque 09):

```bash
git clone https://github.com/igorhermoso1/Formaci-n_Juritecnia.git
cd Formaci-n_Juritecnia
```

Abre la carpeta en **Visual Studio Code** y lanza `index.html` con la extensión **Live Server**.

---

## 🧭 Las normas de la casa

Todas las páginas siguen las mismas reglas:

1. 🧩 Todo CSS va **siempre con su HTML**: nada de código suelto sin saber dónde se aplica.
2. 💬 **Cada línea de CSS lleva su comentario**; el HTML de los ejemplos va limpio.
3. 🧪 Mucho ejemplo, mucha analogía y los **errores típicos** a la vista.
4. 📅 Los datos que cambian (compatibilidad, planes gratuitos, versiones) llevan **fecha y fuente**.
5. 🎨 **Cada web, una estética distinta**: nada de plantillas repetidas.

---

<div align="center">

**Hecho a mano, una página cada vez.**

*«No hay cuchara.» Solo HTML, CSS y ganas.*

</div>
