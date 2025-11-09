# 🎨 Guía Completa de CSS

## 📖 ¿Qué es CSS?

**CSS** (Cascading Style Sheets / Hojas de Estilo en Cascada) es el lenguaje utilizado para dar estilo y diseño a páginas web. Creado en 1996, permite separar el contenido (HTML) de la presentación visual.

---

## ✨ ¿Para qué sirve?

- 🎨 **Diseñar la apariencia** de páginas web (colores, fuentes, espaciados)
- 📱 **Crear diseños responsivos** que se adaptan a diferentes pantallas
- ✨ **Añadir animaciones** y transiciones
- 📐 **Controlar el layout** y posicionamiento de elementos
- 🎭 **Cambiar estilos dinámicamente** con pseudo-clases
- 🖼️ **Crear interfaces atractivas** y modernas
- ♿ **Mejorar la accesibilidad** y experiencia de usuario
- 🎯 **Mantener consistencia visual** en todo el sitio

---

## 🎯 Conceptos Fundamentales

> **Selector**
> Identifica qué elementos HTML recibirán los estilos

> **Propiedad**
> La característica que quieres cambiar (color, tamaño, etc.)

> **Valor**
> El ajuste específico para esa propiedad

> **Cascada**
> Sistema de prioridad cuando múltiples reglas afectan al mismo elemento

> **Especificidad**
> Peso que determina qué estilo se aplica cuando hay conflictos

> **Box Model**
> Modelo que describe cómo se calculan las dimensiones de un elemento

---

## 📝 Sintaxis Básica

```css
selector {
    propiedad: valor;
    otra-propiedad: otro-valor;
}

/* Ejemplo */
h1 {
    color: blue;
    font-size: 24px;
    text-align: center;
}
```

---

## 🔗 Formas de Añadir CSS

### 1. CSS Externo (Recomendado)

```html
<head>
    <link rel="stylesheet" href="estilos.css">
</head>
```

```css
/* estilos.css */
body {
    background-color: white;
}
```

### 2. CSS Interno

```html
<head>
    <style>
        body {
            background-color: white;
        }
    </style>
</head>
```

### 3. CSS Inline (Evitar)

```html
<p style="color: red; font-size: 16px;">Texto</p>
```

---

## 🎯 Selectores

### Selectores básicos

```css
/* Selector de elemento */
p {
    color: blue;
}

/* Selector de clase */
.mi-clase {
    font-size: 18px;
}

/* Selector de ID */
#mi-id {
    background-color: yellow;
}

/* Selector universal */
* {
    margin: 0;
    padding: 0;
}

/* Selector de atributo */
[type="text"] {
    border: 1px solid gray;
}
```

### Selectores combinados

```css
/* Descendientes (todos los p dentro de div) */
div p {
    color: red;
}

/* Hijos directos */
div > p {
    color: blue;
}

/* Hermanos adyacentes (p inmediatamente después de h2) */
h2 + p {
    font-weight: bold;
}

/* Hermanos generales (todos los p después de h2) */
h2 ~ p {
    margin-left: 20px;
}

/* Múltiples selectores */
h1, h2, h3 {
    font-family: Arial;
}
```

### Pseudo-clases

```css
/* Estados de enlaces */
a:link { color: blue; }           /* No visitado */
a:visited { color: purple; }      /* Visitado */
a:hover { color: red; }           /* Mouse encima */
a:active { color: orange; }       /* Al hacer click */

/* Otros estados */
input:focus { border-color: blue; }
button:disabled { opacity: 0.5; }
input:checked + label { font-weight: bold; }

/* Estructurales */
li:first-child { font-weight: bold; }
li:last-child { border-bottom: none; }
li:nth-child(odd) { background: #f0f0f0; }
li:nth-child(even) { background: white; }
li:nth-child(3) { color: red; }
p:not(.especial) { color: gray; }
```

### Pseudo-elementos

```css
/* Antes y después del contenido */
p::before {
    content: "→ ";
    color: blue;
}

p::after {
    content: " ←";
    color: red;
}

/* Primera letra y primera línea */
p::first-letter {
    font-size: 2em;
    font-weight: bold;
}

p::first-line {
    font-variant: small-caps;
}

/* Texto seleccionado */
::selection {
    background: yellow;
    color: black;
}
```

---

## 🎨 Colores

### Formatos de color

```css
/* Nombres de colores */
color: red;
color: blue;
color: transparent;

/* Hexadecimal */
color: #ff0000;      /* Rojo */
color: #00ff00;      /* Verde */
color: #0000ff;      /* Azul */
color: #f00;         /* Forma corta */

/* RGB */
color: rgb(255, 0, 0);
color: rgb(0, 255, 0);

/* RGBA (con transparencia) */
color: rgba(255, 0, 0, 0.5);  /* 50% opaco */

/* HSL */
color: hsl(0, 100%, 50%);     /* Rojo */

/* HSLA (con transparencia) */
color: hsla(0, 100%, 50%, 0.5);
```

### Propiedades de color

```css
/* Color de texto */
color: #333;

/* Color de fondo */
background-color: #f0f0f0;

/* Color de borde */
border-color: blue;

/* Opacidad general */
opacity: 0.8;
```

---

## 📏 Unidades

### Unidades absolutas

```css
/* Píxeles (más común) */
width: 300px;

/* Otras (raramente usadas) */
width: 2cm;
width: 1in;
width: 10mm;
```

### Unidades relativas

```css
/* Em (relativo al tamaño de fuente del padre) */
font-size: 1.5em;    /* 1.5 veces el tamaño del padre */

/* Rem (relativo al tamaño de fuente raíz) */
font-size: 2rem;     /* 2 veces el tamaño del html */

/* Porcentaje */
width: 50%;          /* 50% del ancho del contenedor */

/* Viewport units */
width: 100vw;        /* 100% del ancho de la ventana */
height: 100vh;       /* 100% del alto de la ventana */
font-size: 5vw;      /* 5% del ancho de la ventana */
font-size: 5vh;      /* 5% del alto de la ventana */

/* vmin y vmax */
width: 50vmin;       /* 50% de la dimensión más pequeña */
width: 50vmax;       /* 50% de la dimensión más grande */
```

---

## 📦 Box Model (Modelo de Caja)

```css
/* Anatomía de un elemento */
.elemento {
    /* Contenido */
    width: 200px;
    height: 100px;
    
    /* Relleno interno */
    padding: 20px;
    padding-top: 10px;
    padding-right: 15px;
    padding-bottom: 10px;
    padding-left: 15px;
    padding: 10px 15px;           /* vertical | horizontal */
    padding: 10px 15px 20px 25px; /* top | right | bottom | left */
    
    /* Borde */
    border: 2px solid black;
    border-width: 2px;
    border-style: solid;
    border-color: black;
    border-radius: 10px;
    
    /* Margen externo */
    margin: 20px;
    margin: 10px 20px;            /* vertical | horizontal */
    margin: 10px auto;            /* Centrar horizontalmente */
}

/* Box-sizing */
* {
    box-sizing: border-box;  /* width incluye padding y border */
}
```

### Tipos de border-style

```css
border-style: solid;    /* ────── */
border-style: dashed;   /* - - - - */
border-style: dotted;   /* ······ */
border-style: double;   /* ══════ */
border-style: groove;   /* Efecto 3D */
border-style: ridge;    /* Efecto 3D inverso */
border-style: inset;    /* Hundido */
border-style: outset;   /* Elevado */
border-style: none;     /* Sin borde */
```

---

## 📐 Display y Posicionamiento

### Display

```css
/* Block - Ocupa todo el ancho disponible */
display: block;

/* Inline - Solo el ancho de su contenido */
display: inline;

/* Inline-block - Combinación de ambos */
display: inline-block;

/* None - Ocultar elemento */
display: none;

/* Flex - Layout flexible */
display: flex;

/* Grid - Sistema de cuadrícula */
display: grid;
```

### Position

```css
/* Static (por defecto) */
position: static;

/* Relative - Relativo a su posición original */
position: relative;
top: 10px;
left: 20px;

/* Absolute - Relativo al ancestro posicionado más cercano */
position: absolute;
top: 0;
right: 0;

/* Fixed - Relativo a la ventana del navegador */
position: fixed;
bottom: 20px;
right: 20px;

/* Sticky - Combinación de relative y fixed */
position: sticky;
top: 0;
```

### Z-index

```css
/* Controla la superposición de elementos */
z-index: 1;
z-index: 10;
z-index: 999;
z-index: -1;  /* Detrás */
```

---

## 🎯 Flexbox

```css
/* Contenedor flex */
.container {
    display: flex;
    
    /* Dirección */
    flex-direction: row;          /* → (por defecto) */
    flex-direction: row-reverse;  /* ← */
    flex-direction: column;       /* ↓ */
    flex-direction: column-reverse; /* ↑ */
    
    /* Ajuste de línea */
    flex-wrap: nowrap;   /* No ajustar (por defecto) */
    flex-wrap: wrap;     /* Ajustar a nueva línea */
    
    /* Alineación horizontal (eje principal) */
    justify-content: flex-start;   /* ← */
    justify-content: flex-end;     /* → */
    justify-content: center;       /* Centro */
    justify-content: space-between; /* Espacio entre elementos */
    justify-content: space-around;  /* Espacio alrededor */
    justify-content: space-evenly;  /* Espacio uniforme */
    
    /* Alineación vertical (eje cruzado) */
    align-items: flex-start;  /* Arriba */
    align-items: flex-end;    /* Abajo */
    align-items: center;      /* Centro */
    align-items: stretch;     /* Estirar (por defecto) */
    align-items: baseline;    /* Línea base del texto */
    
    /* Espacio entre elementos */
    gap: 20px;
    gap: 10px 20px;  /* vertical horizontal */
}

/* Items flex */
.item {
    /* Orden */
    order: 1;
    
    /* Crecimiento */
    flex-grow: 1;    /* Crecer para llenar espacio */
    
    /* Encogimiento */
    flex-shrink: 1;  /* Encogerse si es necesario */
    
    /* Base */
    flex-basis: 200px;
    
    /* Atajo */
    flex: 1;         /* grow shrink basis */
    flex: 0 0 200px; /* No crece, no encoge, 200px base */
    
    /* Alineación individual */
    align-self: flex-start;
    align-self: center;
}
```

---

## 📊 Grid

```css
/* Contenedor grid */
.container {
    display: grid;
    
    /* Columnas */
    grid-template-columns: 200px 200px 200px;  /* 3 columnas fijas */
    grid-template-columns: 1fr 1fr 1fr;        /* 3 columnas iguales */
    grid-template-columns: 1fr 2fr 1fr;        /* Columna central doble */
    grid-template-columns: repeat(3, 1fr);     /* 3 columnas iguales */
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); /* Responsivo */
    
    /* Filas */
    grid-template-rows: 100px 200px;
    grid-template-rows: repeat(3, 100px);
    
    /* Espacio entre elementos */
    gap: 20px;
    gap: 10px 20px;     /* vertical horizontal */
    grid-gap: 20px;     /* Sintaxis antigua */
    
    /* Alineación */
    justify-items: start | end | center | stretch;
    align-items: start | end | center | stretch;
    justify-content: start | end | center | stretch | space-between | space-around;
    align-content: start | end | center | stretch | space-between | space-around;
}

/* Items grid */
.item {
    /* Posición */
    grid-column: 1 / 3;      /* De columna 1 a 3 */
    grid-column: span 2;     /* Ocupa 2 columnas */
    grid-row: 1 / 3;         /* De fila 1 a 3 */
    
    /* Atajo */
    grid-area: 1 / 1 / 3 / 3; /* row-start / col-start / row-end / col-end */
}

/* Grid con áreas nombradas */
.container {
    grid-template-areas:
        "header header header"
        "sidebar main main"
        "footer footer footer";
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

---

## ✍️ Tipografía

```css
/* Familia de fuente */
font-family: Arial, Helvetica, sans-serif;
font-family: 'Times New Roman', serif;
font-family: 'Courier New', monospace;

/* Tamaño */
font-size: 16px;
font-size: 1.2rem;
font-size: 120%;

/* Peso */
font-weight: normal;    /* 400 */
font-weight: bold;      /* 700 */
font-weight: 300;       /* Light */
font-weight: 600;       /* Semi-bold */
font-weight: 900;       /* Black */

/* Estilo */
font-style: normal;
font-style: italic;
font-style: oblique;

/* Altura de línea */
line-height: 1.5;
line-height: 24px;

/* Alineación */
text-align: left;
text-align: center;
text-align: right;
text-align: justify;

/* Decoración */
text-decoration: none;
text-decoration: underline;
text-decoration: line-through;
text-decoration: overline;

/* Transformación */
text-transform: uppercase;  /* MAYÚSCULAS */
text-transform: lowercase;  /* minúsculas */
text-transform: capitalize; /* Primera Letra */

/* Espaciado */
letter-spacing: 2px;   /* Entre letras */
word-spacing: 5px;     /* Entre palabras */

/* Sombra de texto */
text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
text-shadow: 0 0 10px blue;

/* Otros */
text-indent: 20px;     /* Sangría */
white-space: nowrap;   /* No saltar línea */
text-overflow: ellipsis; /* ... cuando se corta */
overflow: hidden;      /* Ocultar overflow */
```

### Google Fonts

```html
<!-- En el HTML -->
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
```

```css
/* En el CSS */
body {
    font-family: 'Roboto', sans-serif;
}
```

---

## 🖼️ Backgrounds

```css
/* Color de fondo */
background-color: #f0f0f0;

/* Imagen de fondo */
background-image: url('imagen.jpg');

/* Repetición */
background-repeat: repeat;      /* Por defecto */
background-repeat: no-repeat;
background-repeat: repeat-x;    /* Solo horizontal */
background-repeat: repeat-y;    /* Solo vertical */

/* Posición */
background-position: center;
background-position: top right;
background-position: 50% 50%;
background-position: 20px 30px;

/* Tamaño */
background-size: cover;         /* Cubrir todo */
background-size: contain;       /* Contener sin recortar */
background-size: 100px 100px;
background-size: 50%;

/* Attachment */
background-attachment: scroll;  /* Por defecto */
background-attachment: fixed;   /* Paralax */

/* Atajo */
background: #f0f0f0 url('imagen.jpg') no-repeat center/cover;

/* Gradientes */
background: linear-gradient(to right, red, blue);
background: linear-gradient(45deg, red, yellow, green);
background: linear-gradient(to bottom, rgba(0,0,0,0), rgba(0,0,0,0.8));
background: radial-gradient(circle, red, blue);
```

---

## 🎭 Transiciones y Animaciones

### Transiciones

```css
.elemento {
    transition: all 0.3s ease;
    transition: width 0.5s, height 0.5s;
    
    /* Propiedades detalladas */
    transition-property: all;
    transition-duration: 0.3s;
    transition-timing-function: ease; /* ease, linear, ease-in, ease-out, ease-in-out */
    transition-delay: 0.1s;
}

/* Ejemplo práctico */
button {
    background: blue;
    transition: background 0.3s;
}

button:hover {
    background: darkblue;
}
```

### Animaciones

```css
/* Definir animación */
@keyframes deslizar {
    0% {
        transform: translateX(0);
    }
    50% {
        transform: translateX(100px);
    }
    100% {
        transform: translateX(0);
    }
}

/* O con from/to */
@keyframes aparecer {
    from {
        opacity: 0;
    }
    to {
        opacity: 1;
    }
}

/* Usar animación */
.elemento {
    animation: deslizar 2s ease infinite;
    
    /* Propiedades detalladas */
    animation-name: deslizar;
    animation-duration: 2s;
    animation-timing-function: ease;
    animation-delay: 0s;
    animation-iteration-count: infinite; /* o número */
    animation-direction: normal; /* normal, reverse, alternate */
    animation-fill-mode: forwards; /* Mantener estado final */
    animation-play-state: running; /* running o paused */
}
```

---

## 🔄 Transformaciones

```css
/* Rotar */
transform: rotate(45deg);
transform: rotate(-90deg);

/* Escalar */
transform: scale(1.5);        /* 150% */
transform: scale(0.5);        /* 50% */
transform: scaleX(2);         /* Solo horizontal */
transform: scaleY(0.5);       /* Solo vertical */

/* Trasladar */
transform: translateX(50px);
transform: translateY(-20px);
transform: translate(50px, -20px);

/* Sesgar */
transform: skewX(20deg);
transform: skewY(10deg);
transform: skew(20deg, 10deg);

/* Combinar múltiples */
transform: rotate(45deg) scale(1.5) translate(50px, 0);

/* Origen de transformación */
transform-origin: center;     /* Por defecto */
transform-origin: top left;
transform-origin: 50% 50%;
```

---

## 📱 Responsive Design

### Media Queries

```css
/* Móvil primero (Mobile First) */
/* Estilos base para móvil */
.container {
    width: 100%;
    padding: 10px;
}

/* Tablet (768px en adelante) */
@media (min-width: 768px) {
    .container {
        width: 750px;
        margin: 0 auto;
    }
}

/* Desktop (1024px en adelante) */
@media (min-width: 1024px) {
    .container {
        width: 980px;
    }
}

/* Desktop grande (1200px en adelante) */
@media (min-width: 1200px) {
    .container {
        width: 1140px;
    }
}

/* Orientación */
@media (orientation: landscape) {
    /* Modo horizontal */
}

@media (orientation: portrait) {
    /* Modo vertical */
}

/* Combinaciones */
@media (min-width: 768px) and (max-width: 1023px) {
    /* Solo tablets */
}

/* Modo oscuro */
@media (prefers-color-scheme: dark) {
    body {
        background: #1a1a1a;
        color: white;
    }
}
```

### Unidades responsivas

```css
/* Viewport units */
width: 100vw;        /* 100% del ancho de la ventana */
height: 100vh;       /* 100% del alto de la ventana */
font-size: 5vw;      /* Escalable con el ancho */

/* Clamp (mínimo, preferido, máximo) */
font-size: clamp(16px, 2vw, 24px);
width: clamp(300px, 50%, 800px);

/* Min y Max */
width: min(90%, 1200px);
width: max(300px, 50%);
```

---

## 🎨 Efectos Visuales

### Sombras

```css
/* Sombra de caja */
box-shadow: 0 2px 4px rgba(0,0,0,0.2);
box-shadow: 0 4px 8px rgba(0,0,0,0.3);
box-shadow: 0 0 20px rgba(0,0,0,0.5);
box-shadow: inset 0 0 10px rgba(0,0,0,0.3); /* Interna */

/* Múltiples sombras */
box-shadow: 
    0 2px 4px rgba(0,0,0,0.2),
    0 8px 16px rgba(0,0,0,0.1);

/* Sombra de texto */
text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
```

### Filtros

```css
/* Blur */
filter: blur(5px);

/* Brillo */
filter: brightness(1.5);  /* 150% */
filter: brightness(0.5);  /* 50% */

/* Contraste */
filter: contrast(1.5);

/* Escala de grises */
filter: grayscale(100%);

/* Invertir colores */
filter: invert(100%);

/* Opacidad */
filter: opacity(0.5);

/* Saturación */
filter: saturate(2);

/* Sepia */
filter: sepia(100%);

/* Tono */
filter: hue-rotate(90deg);

/* Combinar filtros */
filter: blur(3px) brightness(1.2) contrast(1.1);
```

### Bordes redondeados

```css
border-radius: 10px;
border-radius: 50%;              /* Círculo */
border-radius: 10px 20px;        /* top-left/bottom-right | top-right/bottom-left */
border-radius: 10px 20px 30px 40px; /* Cada esquina */

/* Esquinas individuales */
border-top-left-radius: 10px;
border-top-right-radius: 20px;
border-bottom-right-radius: 30px;
border-bottom-left-radius: 40px;
```

---

## 🎯 Especificidad

### Orden de prioridad (de menor a mayor)

```css
/* 1. Selectores de elemento (1 punto) */
p { color: black; }

/* 2. Selectores de clase (10 puntos) */
.texto { color: blue; }

/* 3. Selectores de ID (100 puntos) */
#principal { color: red; }

/* 4. Estilos inline (1000 puntos) */
<p style="color: green;">

/* 5. !important (gana a todo, evitar) */
p { color: purple !important; }
```

### Ejemplos de especificidad

```css
/* 1 punto */
p { }

/* 11 puntos (1 + 10) */
p.texto { }

/* 12 puntos (1 + 1 + 10) */
div p.texto { }

/* 111 puntos (1 + 10 + 100) */
div.container #principal { }

/* 21 puntos (1 + 10 + 10) */
p.texto.destacado { }
```

---

## 🛠️ Propiedades Útiles

### Overflow

```css
overflow: visible;   /* Por defecto, desborda */
overflow: hidden;    /* Oculta el desbordamiento */
overflow: scroll;    /* Siempre muestra scroll */
overflow: auto;      /* Scroll solo si es necesario */

overflow-x: hidden;  /* Solo horizontal */
overflow-y: scroll;  /* Solo vertical */
```

### Cursor

```css
cursor: default;
cursor: pointer;     /* Mano */
cursor: text;
cursor: move;
cursor: wait;
cursor: not-allowed;
cursor: help;
cursor: grab;
cursor: url('cursor.png'), auto; /* Cursor personalizado */
```

### Visibilidad

```css
visibility: visible;
visibility: hidden;  /* Oculto pero ocupa espacio */

display: none;       /* Oculto y no ocupa espacio */
```

### Listas

```css
list-style-type: disc;      /* ● */
list-style-type: circle;    /* ○ */
list-style-type: square;    /* ■ */
list-style-type: decimal;   /* 1, 2, 3 */
list-style-type: none;      /* Sin viñeta */

list-style-position: inside;
list-style-position: outside; /* Por defecto */

list-style-image: url('icono.png');

/* Atajo */
list-style: none;
```

### Object-fit (para imágenes)

```css
img {
    width: 300px;
    height: 200px;
    object-fit: cover;      /* Recorta para llenar */
    object-fit: contain;    /* Contiene sin recortar */
    object-fit: fill;       /* Estira (por defecto) */
    object-fit: none;       /* Tamaño original */
    object-fit: scale-down; /* Más pequeño de contain o none */
}
```

---

## 🎨 Variables CSS (Custom Properties)

```css
/* Definir variables */
:root {
    --color-primario: #3498db;
    --color-secundario: #2ecc71;
    --espaciado: 20px;
    --fuente-principal: 'Arial', sans-serif;
}

/* Usar variables */
.boton {
    background-color: var(--color-primario);
    padding: var(--espaciado);
    font-family: var(--fuente-principal);
}

/* Con valor por defecto */
color: var(--color-terciario, #333);

/* Variables en diferentes contextos */
.tema-oscuro {
    --color-fondo: #1a1a1a;
    --color-texto: white;
}

.tema-claro {
    --color-fondo: white;
    --color-texto: #333;
}

body {
    background: var(--color-fondo);
    color: var(--color-texto);
}
```

---

## ✅ Mejores Prácticas

### Nomenclatura

```css
/* ✅ BEM (Block Element Modifier) */
.card { }
.card__title { }
.card__button { }
.card__button--primary { }
.card--featured { }

/* ✅ Nombres descriptivos */
.navigation { }
.hero-section { }
.call-to-action { }

/* ❌ Evitar nombres genéricos */
.div1 { }
.texto { }
.azul { }
```

### Organización del código

```css
/* 1. Reset/Normalize */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* 2. Variables */
:root {
    --color-primario: #3498db;
}

/* 3. Estilos generales */
body {
    font-family: Arial, sans-serif;
}

/* 4. Layout */
.container { }
.grid { }

/* 5. Componentes */
.button { }
.card { }

/* 6. Utilidades */
.text-center { }
.mt-20 { }

/* 7. Media queries al final */
@media (min-width: 768px) { }
```

### Consejos generales

```css
/* ✅ Usar box-sizing en todo */
* {
    box-sizing: border-box;
}

/* ✅ Evitar !important */
/* Solo usar en casos extremos */

/* ✅ Mobile First */
/* Estilos base para móvil, luego media queries para pantallas grandes */

/* ✅ Usar CSS Variables para temas */
:root {
    --color-primario: #3498db;
    --espaciado: 1rem;
}

/* ✅ Comentar secciones complejas */
/* Header Navigation - Complex dropdown menu */

/* ❌ Evitar selectores demasiado específicos */
div.container > div.row > div.col > p.text { } /* Mal */
.text { } /* Mejor */

/* ❌ Evitar IDs en CSS (usar clases) */
#header { }  /* Mal */
.header { }  /* Mejor */
```

---

## 🎯 Snippets Útiles

### Reset básico

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    color: #333;
}

img {
    max-width: 100%;
    height: auto;
    display: block;
}

a {
    text-decoration: none;
    color: inherit;
}

ul {
    list-style: none;
}
```

### Centrar elementos

```css
/* Horizontal con margin */
.elemento {
    width: 300px;
    margin: 0 auto;
}

/* Con Flexbox */
.contenedor {
    display: flex;
    justify-content: center;
    align-items: center;
}

/* Con Grid */
.contenedor {
    display: grid;
    place-items: center;
}

/* Position absolute */
.elemento {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}
```

### Card component

```css
.card {
    background: white;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    padding: 20px;
    transition: transform 0.3s, box-shadow 0.3s;
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 16px rgba(0,0,0,0.15);
}

.card__title {
    font-size: 1.5rem;
    margin-bottom: 10px;
}

.card__content {
    color: #666;
    line-height: 1.6;
}
```

### Button styles

```css
.btn {
    display: inline-block;
    padding: 12px 24px;
    border: none;
    border-radius: 4px;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    text-align: center;
}

.btn-primary {
    background: #3498db;
    color: white;
}

.btn-primary:hover {
    background: #2980b9;
    transform: translateY(-2px);
    box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

.btn-secondary {
    background: #95a5a6;
    color: white;
}

.btn-outline {
    background: transparent;
    border: 2px solid #3498db;
    color: #3498db;
}

.btn-outline:hover {
    background: #3498db;
    color: white;
}
```

### Navbar responsivo

```css
.navbar {
    background: #333;
    padding: 1rem 2rem;
}

.nav-container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.nav-menu {
    display: flex;
    gap: 2rem;
}

.nav-link {
    color: white;
    transition: color 0.3s;
}

.nav-link:hover {
    color: #3498db;
}

/* Móvil */
@media (max-width: 768px) {
    .nav-menu {
        flex-direction: column;
        position: fixed;
        top: 60px;
        left: -100%;
        width: 100%;
        background: #333;
        transition: left 0.3s;
    }
    
    .nav-menu.active {
        left: 0;
    }
}
```

### Grid responsivo

```css
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}

/* O con media queries */
.grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 20px;
}

@media (min-width: 768px) {
    .grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 1024px) {
    .grid {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

### Overlay oscuro

```css
.overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.7);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 1000;
}

.modal {
    background: white;
    padding: 2rem;
    border-radius: 8px;
    max-width: 500px;
    width: 90%;
}
```

### Skeleton loader

```css
.skeleton {
    background: linear-gradient(
        90deg,
        #f0f0f0 25%,
        #e0e0e0 50%,
        #f0f0f0 75%
    );
    background-size: 200% 100%;
    animation: loading 1.5s infinite;
}

@keyframes loading {
    0% {
        background-position: 200% 0;
    }
    100% {
        background-position: -200% 0;
    }
}

.skeleton-text {
    height: 16px;
    border-radius: 4px;
    margin-bottom: 10px;
}

.skeleton-title {
    height: 24px;
    width: 60%;
    border-radius: 4px;
    margin-bottom: 15px;
}
```

---

## 🔍 Debugging CSS

### Trucos para debugging

```css
/* Visualizar todos los elementos */
* {
    outline: 1px solid red;
}

/* Visualizar solo un elemento */
.elemento {
    border: 2px solid red;
}

/* Ver el box model */
* {
    background: rgba(255, 0, 0, 0.1);
}

/* Verificar z-index */
.elemento {
    position: relative;
    z-index: 999;
    background: yellow;
}
```

### DevTools

```
1. Inspeccionar elemento (Click derecho > Inspeccionar)
2. Ver el Box Model en la pestaña Computed
3. Probar cambios en vivo en Styles
4. Toggle clases para testear
5. Ver cascada de estilos aplicados
6. Simular diferentes tamaños de pantalla
7. Throttle para probar animaciones
```

---

## 🚀 CSS Moderno y Futuro

### Container Queries

```css
/* Responsive basado en el contenedor, no en el viewport */
.card-container {
    container-type: inline-size;
}

@container (min-width: 400px) {
    .card {
        display: flex;
    }
}
```

### CSS Nesting (próximamente)

```css
/* Nesting nativo (aún no soportado en todos los navegadores) */
.card {
    background: white;
    padding: 20px;
    
    &__title {
        font-size: 1.5rem;
    }
    
    &:hover {
        background: #f0f0f0;
    }
}
```

### Aspect Ratio

```css
/* Mantener proporción */
.video {
    aspect-ratio: 16 / 9;
}

.cuadrado {
    aspect-ratio: 1 / 1;
}
```

### Gap (funciona fuera de Grid/Flex)

```css
/* Antes solo en Grid/Flex, ahora en cualquier layout */
.contenedor {
    display: block;
    gap: 20px;
}
```

---

## 📚 Frameworks y Preprocesadores

### CSS Frameworks populares

| Framework | Características |
|-----------|----------------|
| **Tailwind CSS** 🎨 | Utility-first, altamente personalizable |
| **Bootstrap** 📘 | Componentes listos, grid system |
| **Bulma** 🎯 | Moderno, solo CSS, sin JavaScript |
| **Foundation** 🏗️ | Responsive, profesional |
| **Material UI** 📱 | Material Design de Google |

### Preprocesadores

| Preprocesador | Características |
|---------------|----------------|
| **Sass/SCSS** 💎 | Variables, nesting, mixins, funciones |
| **Less** 🔷 | Similar a Sass, menor uso |
| **Stylus** 🎨 | Sintaxis flexible, menos popular |

### Ejemplo SCSS

```scss
// Variables
$color-primario: #3498db;
$espaciado: 20px;

// Nesting
.card {
    padding: $espaciado;
    
    &__title {
        color: $color-primario;
    }
    
    &:hover {
        transform: scale(1.05);
    }
}

// Mixins
@mixin flexCenter {
    display: flex;
    justify-content: center;
    align-items: center;
}

.contenedor {
    @include flexCenter;
}

// Funciones
@function calcular-rem($pixels) {
    @return $pixels / 16 * 1rem;
}

.elemento {
    font-size: calcular-rem(24); // 1.5rem
}
```

---

## 💡 Recursos Adicionales

### Herramientas útiles

- 🎨 [Coolors.co](https://coolors.co/) - Generador de paletas de colores
- 🔍 [Can I Use](https://caniuse.com/) - Compatibilidad de navegadores
- 📐 [CSS Grid Generator](https://cssgrid-generator.netlify.app/)
- 🎯 [Flexbox Froggy](https://flexboxfroggy.com/) - Juego para aprender Flexbox
- 🐛 [Grid Garden](https://cssgridgarden.com/) - Juego para aprender Grid
- 🖼️ [CSS Gradient](https://cssgradient.io/) - Generador de gradientes
- 🎭 [Animista](https://animista.net/) - Colección de animaciones CSS
- 📏 [PX to REM Converter](https://nekocalc.com/px-to-rem-converter)

### Documentación y aprendizaje

- 📖 [MDN Web Docs](https://developer.mozilla.org/es/docs/Web/CSS) - Documentación oficial
- 🎓 [CSS Tricks](https://css-tricks.com/) - Tutoriales y guías
- 📚 [W3Schools CSS](https://www.w3schools.com/css/)
- 🎮 [freeCodeCamp](https://www.freecodecamp.org/) - Curso interactivo
- 📺 [Kevin Powell (YouTube)](https://www.youtube.com/@KevinPowell) - Experto en CSS
- 📘 [CSS-Tricks Almanac](https://css-tricks.com/almanac/) - Referencia completa

---

## 🎯 Checklist de Buenas Prácticas

- ✅ Usar `box-sizing: border-box` globalmente
- ✅ Mobile-first approach en media queries
- ✅ Usar unidades relativas (rem, em, %) cuando sea apropiado
- ✅ Evitar !important salvo casos extremos
- ✅ Usar CSS Variables para valores reutilizables
- ✅ Mantener especificidad baja (preferir clases sobre IDs)
- ✅ Organizar el código en secciones lógicas
- ✅ Comentar código complejo
- ✅ Usar nombres de clases descriptivos
- ✅ Probar en diferentes navegadores
- ✅ Validar CSS con herramientas online
- ✅ Optimizar para performance (evitar selectores complejos)
- ✅ Usar autoprefixer para compatibilidad
- ✅ Minificar CSS en producción

---

## 🚀 Siguiente Nivel

Una vez domines CSS, explora:

- 🎨 **Sass/SCSS** - Preprocesador CSS
- 🎯 **CSS-in-JS** - Styled Components, Emotion
- 📦 **Tailwind CSS** - Framework utility-first
- 🎭 **CSS Animations avanzadas** - GSAP, Framer Motion
- 🖼️ **SVG y CSS** - Manipulación de vectores
- 📐 **CSS Architecture** - BEM, ITCSS, SMACSS
- 🔧 **PostCSS** - Transformaciones de CSS
- 🎪 **CSS Houdini** - APIs de bajo nivel de CSS

---

## 🆘 Problemas Comunes y Soluciones

### Centrado vertical no funciona

```css
/* ❌ No funciona con inline elements */
div {
    text-align: center; /* Solo horizontal */
}

/* ✅ Solución con Flexbox */
.contenedor {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}
```

### Margin collapse

```css
/* ❌ Los márgenes se colapsan entre elementos adyacentes */
.elemento1 {
    margin-bottom: 20px;
}
.elemento2 {
    margin-top: 20px;
}
/* El espacio total será 20px, no 40px */

/* ✅ Solución */
.contenedor {
    display: flex;
    flex-direction: column;
    gap: 20px;
}
```

### Z-index no funciona

```css
/* ❌ z-index necesita position */
.elemento {
    z-index: 999; /* No funciona */
}

/* ✅ Solución */
.elemento {
    position: relative; /* o absolute, fixed, sticky */
    z-index: 999;
}
```

### Imagen desborda contenedor

```css
/* ❌ Imagen más grande que contenedor */
img {
    width: 500px;
}

/* ✅ Solución */
img {
    max-width: 100%;
    height: auto;
}
```

### Texto no se corta con ellipsis

```css
/* ❌ Falta white-space */
.texto {
    overflow: hidden;
    text-overflow: ellipsis;
}

/* ✅ Solución */
.texto {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}
```

---

## 🎓 Ejercicios Recomendados

Para practicar CSS:

1. 📱 **Navbar responsivo** con hamburger menu
2. 🎴 **Grid de cards** con hover effects
3. 🖼️ **Galería de imágenes** con overlay
4. 📝 **Formulario estilizado** con validación visual
5. 🎯 **Landing page** completa y responsiva
6. 🎨 **Tema oscuro/claro** con CSS Variables
7. ⏰ **Timeline vertical** con animaciones
8. 🎪 **Modal/Popup** con backdrop
9. 📊 **Dashboard** con sidebar y múltiples secciones
10. 🎮 **Recrear diseño** de sitios famosos

---

## 💎 Tips Profesionales

```css
/* Smooth scroll */
html {
    scroll-behavior: smooth;
}

/* Mejorar legibilidad de texto */
body {
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
}

/* Evitar text overflow en móvil */
body {
    overflow-x: hidden;
}

/* Mejorar performance de animaciones */
.animado {
    will-change: transform;
}

/* Selección de texto personalizada */
::selection {
    background: #3498db;
    color: white;
}

/* Ocultar scrollbar pero mantener funcionalidad */
.contenedor {
    overflow: auto;
    scrollbar-width: none; /* Firefox */
    -ms-overflow-style: none; /* IE */
}

.contenedor::-webkit-scrollbar {
    display: none; /* Chrome, Safari */
}

/* Print styles */
@media print {
    .no-print {
        display: none;
    }
}
```

---

## 🎉 ¡Felicidades!

Has llegado al final de esta guía completa de CSS. Recuerda:

> 💡 **La práctica hace al maestro:** CSS se aprende mejor haciendo proyectos reales. No tengas miedo de experimentar y romper cosas. Los DevTools del navegador son tu mejor amigo.

> 🚀 **Mantente actualizado:** CSS evoluciona constantemente. Sigue blogs, tutoriales y experimenta con nuevas características.

> 🎨 **El diseño importa:** Un buen CSS no solo hace que las cosas se vean bien, sino que también mejora la experiencia del usuario y la accesibilidad.

¡Ahora ve y crea cosas increíbles! 🎨✨