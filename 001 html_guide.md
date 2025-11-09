# 🌐 Guía Completa de HTML

## 📖 ¿Qué es HTML?

**HTML** (HyperText Markup Language / Lenguaje de Marcado de Hipertexto) es el lenguaje estándar para crear páginas web. Fue creado por Tim Berners-Lee en 1991 y define la estructura y el contenido de las páginas web.

---

## ✨ ¿Para qué sirve?

- 📄 **Estructurar contenido** web (texto, imágenes, enlaces)
- 🏗️ **Definir la semántica** de los elementos de una página
- 🔗 **Crear hipervínculos** entre páginas y recursos
- 📝 **Crear formularios** para capturar información
- 🎥 **Insertar multimedia** (imágenes, videos, audio)
- 📱 **Base para aplicaciones web** y móviles
- ♿ **Mejorar la accesibilidad** con marcado semántico
- 🔍 **Optimizar para buscadores** (SEO)

---

## 🎯 Conceptos Fundamentales

> **Etiqueta (Tag)**
> Marca que define un elemento HTML, escrita entre `< >`

> **Elemento**
> Conjunto formado por etiqueta de apertura, contenido y etiqueta de cierre

> **Atributo**
> Información adicional sobre un elemento (ej: `class`, `id`, `src`)

> **Anidamiento**
> Elementos contenidos dentro de otros elementos

> **Semántica**
> Uso de etiquetas que describen el significado del contenido

> **DOM**
> Document Object Model - Estructura en árbol del documento HTML

---

## 📝 Estructura Básica

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Descripción de la página">
    <title>Título de la Página</title>
    <link rel="stylesheet" href="estilos.css">
</head>
<body>
    <!-- Contenido visible de la página -->
    <h1>Hola Mundo</h1>
    
    <script src="script.js"></script>
</body>
</html>
```

### Explicación de la estructura

```html
<!DOCTYPE html>              <!-- Declara HTML5 -->
<html lang="es">             <!-- Idioma del documento -->
<head>                       <!-- Metadatos no visibles -->
    <meta charset="UTF-8">   <!-- Codificación de caracteres -->
    <title>Título</title>    <!-- Título en la pestaña -->
</head>
<body>                       <!-- Contenido visible -->
</body>
</html>
```

---

## 📋 Etiquetas de Texto

### Encabezados

```html
<h1>Encabezado nivel 1</h1>  <!-- Más importante -->
<h2>Encabezado nivel 2</h2>
<h3>Encabezado nivel 3</h3>
<h4>Encabezado nivel 4</h4>
<h5>Encabezado nivel 5</h5>
<h6>Encabezado nivel 6</h6>  <!-- Menos importante -->
```

> ⚠️ **Importante:** Usar solo un `<h1>` por página para SEO

### Párrafos y texto

```html
<!-- Párrafo -->
<p>Este es un párrafo de texto.</p>

<!-- Salto de línea -->
<p>Primera línea<br>Segunda línea</p>

<!-- Línea horizontal -->
<hr>

<!-- Texto preformateado -->
<pre>
    Conserva    espacios
    y saltos de línea
</pre>

<!-- Citas -->
<blockquote>
    Cita larga en bloque
</blockquote>

<q>Cita corta inline</q>
```

### Formato de texto

```html
<!-- Negrita (énfasis fuerte) -->
<strong>Texto importante</strong>
<b>Texto en negrita (visual)</b>

<!-- Cursiva (énfasis) -->
<em>Texto enfatizado</em>
<i>Texto en cursiva (visual)</i>

<!-- Subrayado -->
<u>Texto subrayado</u>

<!-- Tachado -->
<s>Texto tachado</s>
<del>Texto eliminado</del>

<!-- Marcado/resaltado -->
<mark>Texto resaltado</mark>

<!-- Pequeño -->
<small>Texto pequeño</small>

<!-- Subíndice y superíndice -->
H<sub>2</sub>O
E=mc<sup>2</sup>

<!-- Código -->
<code>const x = 10;</code>

<!-- Abreviatura -->
<abbr title="HyperText Markup Language">HTML</abbr>
```

---

## 🔗 Enlaces (Links)

```html
<!-- Enlace básico -->
<a href="https://ejemplo.com">Visitar sitio</a>

<!-- Abrir en nueva pestaña -->
<a href="https://ejemplo.com" target="_blank">Abrir en nueva pestaña</a>

<!-- Enlace a sección de la misma página -->
<a href="#seccion">Ir a sección</a>
<h2 id="seccion">Sección destino</h2>

<!-- Enlace a email -->
<a href="mailto:correo@ejemplo.com">Enviar email</a>

<!-- Enlace a teléfono -->
<a href="tel:+34123456789">Llamar</a>

<!-- Enlace de descarga -->
<a href="archivo.pdf" download>Descargar PDF</a>

<!-- Enlace relativo -->
<a href="./pagina.html">Página local</a>
<a href="../carpeta/pagina.html">Carpeta superior</a>

<!-- Atributos adicionales -->
<a href="https://ejemplo.com" 
   target="_blank" 
   rel="noopener noreferrer"
   title="Descripción del enlace">
   Enlace seguro
</a>
```

### Valores de target

```html
target="_self"     <!-- Misma ventana (por defecto) -->
target="_blank"    <!-- Nueva ventana/pestaña -->
target="_parent"   <!-- Marco padre -->
target="_top"      <!-- Ventana completa -->
```

---

## 🖼️ Imágenes

```html
<!-- Imagen básica -->
<img src="imagen.jpg" alt="Descripción de la imagen">

<!-- Imagen con dimensiones -->
<img src="imagen.jpg" 
     alt="Descripción" 
     width="300" 
     height="200">

<!-- Imagen responsiva -->
<img src="imagen.jpg" 
     alt="Descripción"
     style="max-width: 100%; height: auto;">

<!-- Imagen con enlace -->
<a href="https://ejemplo.com">
    <img src="imagen.jpg" alt="Descripción">
</a>

<!-- Picture - múltiples fuentes -->
<picture>
    <source media="(min-width: 800px)" srcset="imagen-grande.jpg">
    <source media="(min-width: 400px)" srcset="imagen-mediana.jpg">
    <img src="imagen-pequeña.jpg" alt="Descripción">
</picture>

<!-- Imagen con lazy loading -->
<img src="imagen.jpg" alt="Descripción" loading="lazy">

<!-- Figure con caption -->
<figure>
    <img src="imagen.jpg" alt="Descripción">
    <figcaption>Pie de foto</figcaption>
</figure>
```

### Formatos de imagen recomendados

| Formato | Uso |
|---------|-----|
| **JPG/JPEG** | Fotografías, imágenes con muchos colores |
| **PNG** | Imágenes con transparencia, logos |
| **SVG** | Gráficos vectoriales, iconos |
| **WebP** | Formato moderno, mejor compresión |
| **GIF** | Animaciones simples |

---

## 📝 Listas

### Lista desordenada

```html
<ul>
    <li>Elemento 1</li>
    <li>Elemento 2</li>
    <li>Elemento 3</li>
</ul>
```

### Lista ordenada

```html
<ol>
    <li>Primer elemento</li>
    <li>Segundo elemento</li>
    <li>Tercer elemento</li>
</ol>

<!-- Con atributos -->
<ol start="5">           <!-- Empezar en 5 -->
    <li>Elemento 5</li>
    <li>Elemento 6</li>
</ol>

<ol type="A">            <!-- A, B, C -->
<ol type="a">            <!-- a, b, c -->
<ol type="I">            <!-- I, II, III -->
<ol type="i">            <!-- i, ii, iii -->
<ol type="1">            <!-- 1, 2, 3 (por defecto) -->
```

### Lista de definiciones

```html
<dl>
    <dt>HTML</dt>
    <dd>Lenguaje de marcado de hipertexto</dd>
    
    <dt>CSS</dt>
    <dd>Hojas de estilo en cascada</dd>
    
    <dt>JavaScript</dt>
    <dd>Lenguaje de programación web</dd>
</dl>
```

### Listas anidadas

```html
<ul>
    <li>Elemento 1
        <ul>
            <li>Subelemento 1.1</li>
            <li>Subelemento 1.2</li>
        </ul>
    </li>
    <li>Elemento 2</li>
</ul>
```

---

## 📊 Tablas

### Tabla básica

```html
<table>
    <thead>
        <tr>
            <th>Nombre</th>
            <th>Edad</th>
            <th>Ciudad</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Ana</td>
            <td>25</td>
            <td>Madrid</td>
        </tr>
        <tr>
            <td>Luis</td>
            <td>30</td>
            <td>Barcelona</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td colspan="3">Total: 2 personas</td>
        </tr>
    </tfoot>
</table>
```

### Tabla con atributos

```html
<table border="1">
    <caption>Título de la tabla</caption>
    <tr>
        <th>Cabecera 1</th>
        <th>Cabecera 2</th>
    </tr>
    <tr>
        <td>Dato 1</td>
        <td>Dato 2</td>
    </tr>
    <tr>
        <td colspan="2">Celda que ocupa 2 columnas</td>
    </tr>
    <tr>
        <td rowspan="2">Celda que ocupa 2 filas</td>
        <td>Dato</td>
    </tr>
    <tr>
        <td>Dato</td>
    </tr>
</table>
```

---

## 📝 Formularios

### Estructura básica

```html
<form action="/procesar" method="POST">
    
    <!-- Input de texto -->
    <label for="nombre">Nombre:</label>
    <input type="text" id="nombre" name="nombre" required>
    
    <!-- Botón de envío -->
    <button type="submit">Enviar</button>
    
</form>
```

### Tipos de input

```html
<!-- Texto -->
<input type="text" name="texto" placeholder="Escribe aquí">

<!-- Email -->
<input type="email" name="email" placeholder="email@ejemplo.com">

<!-- Password -->
<input type="password" name="password">

<!-- Número -->
<input type="number" name="edad" min="0" max="120">

<!-- Tel -->
<input type="tel" name="telefono">

<!-- URL -->
<input type="url" name="sitio-web">

<!-- Búsqueda -->
<input type="search" name="buscar">

<!-- Fecha -->
<input type="date" name="fecha">

<!-- Hora -->
<input type="time" name="hora">

<!-- Datetime-local -->
<input type="datetime-local" name="fecha-hora">

<!-- Color -->
<input type="color" name="color-favorito">

<!-- Archivo -->
<input type="file" name="archivo">
<input type="file" name="archivos" multiple>
<input type="file" name="imagen" accept="image/*">

<!-- Checkbox -->
<input type="checkbox" id="acepto" name="acepto" value="si">
<label for="acepto">Acepto términos</label>

<!-- Radio -->
<input type="radio" id="opcion1" name="opciones" value="1">
<label for="opcion1">Opción 1</label>
<input type="radio" id="opcion2" name="opciones" value="2">
<label for="opcion2">Opción 2</label>

<!-- Range -->
<input type="range" name="volumen" min="0" max="100" value="50">

<!-- Hidden -->
<input type="hidden" name="id-usuario" value="12345">
```

### Textarea

```html
<label for="mensaje">Mensaje:</label>
<textarea id="mensaje" name="mensaje" rows="5" cols="30">
Texto por defecto
</textarea>
```

### Select (desplegable)

```html
<!-- Select básico -->
<label for="pais">País:</label>
<select id="pais" name="pais">
    <option value="">Selecciona un país</option>
    <option value="es">España</option>
    <option value="mx">México</option>
    <option value="ar">Argentina</option>
</select>

<!-- Select con opción seleccionada -->
<select name="color">
    <option value="rojo">Rojo</option>
    <option value="azul" selected>Azul</option>
    <option value="verde">Verde</option>
</select>

<!-- Select múltiple -->
<select name="idiomas" multiple size="4">
    <option value="es">Español</option>
    <option value="en">Inglés</option>
    <option value="fr">Francés</option>
    <option value="de">Alemán</option>
</select>

<!-- Select con grupos -->
<select name="ubicacion">
    <optgroup label="Europa">
        <option value="es">España</option>
        <option value="fr">Francia</option>
    </optgroup>
    <optgroup label="América">
        <option value="mx">México</option>
        <option value="ar">Argentina</option>
    </optgroup>
</select>
```

### Botones

```html
<!-- Botón de envío -->
<button type="submit">Enviar</button>
<input type="submit" value="Enviar">

<!-- Botón de reset -->
<button type="reset">Limpiar</button>
<input type="reset" value="Limpiar">

<!-- Botón normal -->
<button type="button">Click</button>
<input type="button" value="Click">
```

### Fieldset y Legend

```html
<form>
    <fieldset>
        <legend>Información Personal</legend>
        
        <label for="nombre">Nombre:</label>
        <input type="text" id="nombre" name="nombre">
        
        <label for="edad">Edad:</label>
        <input type="number" id="edad" name="edad">
    </fieldset>
    
    <fieldset>
        <legend>Contacto</legend>
        
        <label for="email">Email:</label>
        <input type="email" id="email" name="email">
        
        <label for="telefono">Teléfono:</label>
        <input type="tel" id="telefono" name="telefono">
    </fieldset>
</form>
```

### Atributos de validación

```html
<!-- Requerido -->
<input type="text" name="nombre" required>

<!-- Longitud mínima y máxima -->
<input type="text" name="usuario" minlength="3" maxlength="20">

<!-- Valor mínimo y máximo (números) -->
<input type="number" name="edad" min="18" max="100">

<!-- Patrón (expresión regular) -->
<input type="text" name="codigo" pattern="[A-Z]{3}[0-9]{3}">

<!-- Placeholder -->
<input type="text" name="nombre" placeholder="Escribe tu nombre">

<!-- Readonly (solo lectura) -->
<input type="text" name="id" value="12345" readonly>

<!-- Disabled (deshabilitado) -->
<input type="text" name="campo" disabled>

<!-- Autofocus -->
<input type="text" name="buscar" autofocus>

<!-- Autocomplete -->
<input type="text" name="nombre" autocomplete="name">
<input type="email" name="email" autocomplete="email">
```

### Datalist

```html
<label for="navegador">Elige un navegador:</label>
<input list="navegadores" id="navegador" name="navegador">
<datalist id="navegadores">
    <option value="Chrome">
    <option value="Firefox">
    <option value="Safari">
    <option value="Edge">
</datalist>
```

---

## 🎬 Multimedia

### Video

```html
<!-- Video básico -->
<video src="video.mp4" controls>
    Tu navegador no soporta video.
</video>

<!-- Video con atributos -->
<video width="640" height="360" controls autoplay muted loop>
    <source src="video.mp4" type="video/mp4">
    <source src="video.webm" type="video/webm">
    Tu navegador no soporta video.
</video>

<!-- Video con poster -->
<video src="video.mp4" controls poster="miniatura.jpg">
</video>
```

### Audio

```html
<!-- Audio básico -->
<audio src="audio.mp3" controls>
    Tu navegador no soporta audio.
</audio>

<!-- Audio con múltiples fuentes -->
<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    <source src="audio.ogg" type="audio/ogg">
    Tu navegador no soporta audio.
</audio>
```

### Iframe

```html
<!-- Incrustar otra página -->
<iframe src="https://ejemplo.com" width="600" height="400">
</iframe>

<!-- YouTube -->
<iframe width="560" height="315" 
        src="https://www.youtube.com/embed/VIDEO_ID" 
        frameborder="0" 
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
        allowfullscreen>
</iframe>

<!-- Google Maps -->
<iframe src="https://www.google.com/maps/embed?pb=..." 
        width="600" height="450" 
        style="border:0;" 
        allowfullscreen="" 
        loading="lazy">
</iframe>
```

---

## 🏗️ Elementos Semánticos

```html
<!-- Header -->
<header>
    <nav>
        <ul>
            <li><a href="#inicio">Inicio</a></li>
            <li><a href="#acerca">Acerca</a></li>
            <li><a href="#contacto">Contacto</a></li>
        </ul>
    </nav>
</header>

<!-- Main -->
<main>
    <!-- Article -->
    <article>
        <header>
            <h2>Título del artículo</h2>
            <time datetime="2024-01-15">15 de enero de 2024</time>
        </header>
        <p>Contenido del artículo...</p>
        <footer>
            <p>Autor: Juan Pérez</p>
        </footer>
    </article>
    
    <!-- Section -->
    <section>
        <h2>Sección de la página</h2>
        <p>Contenido de la sección...</p>
    </section>
    
    <!-- Aside -->
    <aside>
        <h3>Contenido relacionado</h3>
        <p>Información complementaria...</p>
    </aside>
</main>

<!-- Footer -->
<footer>
    <p>&copy; 2024 Mi Sitio Web. Todos los derechos reservados.</p>
</footer>
```

### Diferencias entre elementos semánticos

| Elemento | Uso |
|----------|-----|
| `<header>` | Encabezado de página o sección |
| `<nav>` | Navegación principal |
| `<main>` | Contenido principal (único por página) |
| `<article>` | Contenido independiente y reutilizable |
| `<section>` | Sección temática de contenido |
| `<aside>` | Contenido relacionado o complementario |
| `<footer>` | Pie de página o sección |

---

## 📦 Contenedores Genéricos

```html
<!-- Div - Contenedor de bloque -->
<div class="contenedor">
    <p>Contenido</p>
</div>

<!-- Span - Contenedor inline -->
<p>Este es un <span class="destacado">texto destacado</span> en el párrafo.</p>
```

> 💡 **Tip:** Usa elementos semánticos (`<header>`, `<nav>`, `<section>`, etc.) en lugar de `<div>` siempre que sea posible

---

## 🎯 Atributos Globales

### Atributos comunes

```html
<!-- ID (único en la página) -->
<div id="principal"></div>

<!-- Class (reutilizable) -->
<p class="texto destacado"></p>

<!-- Style (estilos inline) -->
<p style="color: red; font-size: 18px;">Texto</p>

<!-- Title (tooltip) -->
<abbr title="HyperText Markup Language">HTML</abbr>

<!-- Data attributes (datos personalizados) -->
<div data-user-id="12345" data-role="admin"></div>

<!-- Lang (idioma) -->
<p lang="en">Hello World</p>

<!-- Hidden (ocultar elemento) -->
<div hidden>Contenido oculto</div>

<!-- Contenteditable (editable) -->
<p contenteditable="true">Este texto es editable</p>

<!-- Draggable -->
<img src="imagen.jpg" draggable="true">

<!-- Tabindex (orden de tabulación) -->
<input type="text" tabindex="1">
<input type="text" tabindex="2">
```

---

## 🔤 Caracteres Especiales (Entidades HTML)

```html
<!-- Espacios -->
&nbsp;   <!-- Espacio en blanco -->

<!-- Símbolos -->
&lt;     <!-- < -->
&gt;     <!-- > -->
&amp;    <!-- & -->
&quot;   <!-- " -->
&apos;   <!-- ' -->

<!-- Copyright y marcas -->
&copy;   <!-- © -->
&reg;    <!-- ® -->
&trade;  <!-- ™ -->

<!-- Monedas -->
&euro;   <!-- € -->
&pound;  <!-- £ -->
&yen;    <!-- ¥ -->

<!-- Matemáticas -->
&times;  <!-- × -->
&divide; <!-- ÷ -->
&plusmn; <!-- ± -->
&ne;     <!-- ≠ -->

<!-- Flechas -->
&larr;   <!-- ← -->
&rarr;   <!-- → -->
&uarr;   <!-- ↑ -->
&darr;   <!-- ↓ -->

<!-- Otros -->
&hearts; <!-- ♥ -->
&spades; <!-- ♠ -->
&clubs;  <!-- ♣ -->
&diams;  <!-- ♦ -->
```

---

## 📱 Meta Tags Importantes

```html
<head>
    <!-- Charset -->
    <meta charset="UTF-8">
    
    <!-- Viewport (responsive) -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- Descripción (SEO) -->
    <meta name="description" content="Descripción de la página para buscadores">
    
    <!-- Keywords (menos importante ahora) -->
    <meta name="keywords" content="html, web, desarrollo">
    
    <!-- Autor -->
    <meta name="author" content="Tu Nombre">
    
    <!-- Robots (indexación) -->
    <meta name="robots" content="index, follow">
    
    <!-- Refresh/Redirect -->
    <meta http-equiv="refresh" content="5;url=https://ejemplo.com">
    
    <!-- Open Graph (redes sociales) -->
    <meta property="og:title" content="Título">
    <meta property="og:description" content="Descripción">
    <meta property="og:image" content="imagen.jpg">
    <meta property="og:url" content="https://ejemplo.com">
    
    <!-- Twitter Card -->
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Título">
    <meta name="twitter:description" content="Descripción">
    
    <!-- Favicon -->
    <link rel="icon" type="image/png" href="favicon.png">
    <link rel="apple-touch-icon" href="apple-touch-icon.png">
</head>
```

---

## 🎨 Enlazar CSS y JavaScript

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <!-- CSS externo -->
    <link rel="stylesheet" href="estilos.css">
    
    <!-- CSS interno -->
    <style>
        body {
            background-color: #f0f0f0;
        }
    </style>
    
    <!-- JavaScript en head (con defer) -->
    <script src="script.js" defer></script>
</head>
<body>
    <h1>Mi Página</h1>
    
    <!-- JavaScript antes de cerrar body -->
    <script src="script.js"></script>
    
    <!-- JavaScript inline -->
    <script>
        console.log('Hola desde HTML');
    </script>
</body>
</html>
```

### Diferencia entre defer y async

```html
<!-- defer: Carga en paralelo, ejecuta después del HTML -->
<script src="script.js" defer></script>

<!-- async: Carga y ejecuta apenas esté listo -->
<script src="script.js" async></script>

<!-- Sin atributo: Bloquea el HTML hasta cargar y ejecutar -->
<script src="script.js"></script>
```

---

## ♿ Accesibilidad

### ARIA (Accessible Rich Internet Applications)

```html
<!-- Roles -->
<nav role="navigation">
    <ul>
        <li><a href="/">Inicio</a></li>
    </ul>
</nav>

<!-- Labels -->
<button aria-label="Cerrar menú">✕</button>

<!-- Estados -->
<button aria-pressed="true">Activado</button>
<div aria-hidden="true">Oculto para lectores</div>
<input aria-required="true" type="text">
<div aria-live="polite">Contenido que se actualiza</div>

<!-- Describedby -->
<input type="text" aria-describedby="ayuda">
<span id="ayuda">Ingresa tu nombre completo</span>

<!-- Labelledby -->
<h2 id="titulo-seccion">Mis Proyectos</h2>
<div aria-labelledby="titulo-seccion">
    <!-- contenido -->
</div>
```

### Buenas prácticas de accesibilidad

```html
<!-- ✅ Usar alt en imágenes -->
<img src="foto.jpg" alt="Descripción detallada">

<!-- ✅ Usar labels en formularios -->
<label for="email">Email:</label>
<input type="email" id="email" name="email">

<!-- ✅ Estructura de encabezados lógica -->
<h1>Título principal</h1>
<h2>Subtítulo</h2>
<h3>Sub-subtítulo</h3>

<!-- ✅ Skip links para navegación por teclado -->
<a href="#contenido-principal" class="skip-link">
    Saltar al contenido principal
</a>

<!-- ✅ Contraste de colores adecuado -->
<!-- ✅ Navegación por teclado -->
<!-- ✅ Texto alternativo para contenido no textual -->
```

---

## 🎯 HTML5 APIs

### LocalStorage

```html
<script>
// Guardar
localStorage.setItem('nombre', 'Ana');

// Obtener
const nombre = localStorage.getItem('nombre');

// Eliminar
localStorage.removeItem('nombre');

// Limpiar todo
localStorage.clear();
</script>
```

### Geolocation

```html
<script>
if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(function(position) {
        console.log('Latitud:', position.coords.latitude);
        console.log('Longitud:', position.coords.longitude);
    });
}
</script>
```

### Canvas

```html
<canvas id="miCanvas" width="400" height="300"></canvas>

<script>
const canvas = document.getElementById('miCanvas');
const ctx = canvas.getContext('2d');

// Dibujar rectángulo
ctx.fillStyle = 'blue';
ctx.fillRect(10, 10, 100, 50);

// Dibujar círculo
ctx.beginPath();
ctx.arc(200, 150, 50, 0, 2 * Math.PI);
ctx.fill();
</script>
```

---

## 📋 Plantillas Útiles

### Plantilla básica moderna

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Descripción de tu sitio">
    <meta name="keywords" content="palabras, clave">
    <meta name="author" content="Tu Nombre">
    <title>Tu Sitio Web</title>
    <link rel="icon" type="image/png" href="favicon.png">
    <link rel="stylesheet" href="css/estilos.css">
</head>
<body>
    <header>
        <nav>
            <a href="#inicio">Inicio</a>
            <a href="#acerca">Acerca</a>
            <a href="#contacto">Contacto</a>
        </nav>
    </header>
    
    <main>
        <section id="inicio">
            <h1>Bienvenido</h1>
            <p>Contenido principal</p>
        </section>
        
        <section id="acerca">
            <h2>Acerca de</h2>
            <p>Información sobre el sitio</p>
        </section>
        
        <section id="contacto">
            <h2>Contacto</h2>
            <form>
                <input type="email" placeholder="Tu email" required>
                <button type="submit">Enviar</button>
            </form>
        </section>
    </main>
    
    <footer>
        <p>&copy; 2024 Tu Sitio. Todos los derechos reservados.</p>
    </footer>
    
    <script src="js/script.js"></script>
</body>
</html>
```

### Landing Page

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Landing Page</title>
    <link rel="stylesheet" href="estilos.css">
</head>
<body>
    <!-- Hero Section -->
    <section class="hero">
        <h1>Tu Título Impactante</h1>
        <p>Subtítulo o descripción breve</p>
        <button>Llamada a la acción</button>
    </section>
    
    <!-- Features -->
    <section class="features">
        <h2>Características</h2>
        <div class="feature-grid">
            <article>
                <h3>Feature 1</h3>
                <p>Descripción</p>
            </article>
            <article>
                <h3>Feature 2</h3>
                <p>Descripción</p>
            </article>
            <article>
                <h3>Feature 3</h3>
                <p>Descripción</p>
            </article>
        </div>
    </section>
    
    <!-- Testimonials -->
    <section class="testimonials">
        <h2>Lo que dicen nuestros clientes</h2>
        <blockquote>
            <p>"Excelente servicio"</p>
            <footer>- Cliente Satisfecho</footer>
        </blockquote>
    </section>
    
    <!-- CTA Final -->
    <section class="cta">
        <h2>¿Listo para empezar?</h2>
        <button>Comienza ahora</button>
    </section>
    
    <footer>
        <p>&copy; 2024 Tu Empresa</p>
    </footer>
</body>
</html>
```

### Blog Post

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Título del Post - Mi Blog</title>
    <meta name="description" content="Descripción del artículo">
</head>
<body>
    <header>
        <nav>
            <a href="/">Inicio</a>
            <a href="/blog">Blog</a>
            <a href="/about">Acerca</a>
        </nav>
    </header>
    
    <main>
        <article>
            <header>
                <h1>Título del Artículo</h1>
                <p>
                    Por <span class="author">Nombre Autor</span> |
                    <time datetime="2024-01-15">15 de enero, 2024</time>
                </p>
                <img src="featured-image.jpg" alt="Imagen destacada">
            </header>
            
            <section>
                <h2>Introducción</h2>
                <p>Contenido del artículo...</p>
            </section>
            
            <section>
                <h2>Desarrollo</h2>
                <p>Más contenido...</p>
                
                <figure>
                    <img src="imagen.jpg" alt="Descripción">
                    <figcaption>Pie de imagen</figcaption>
                </figure>
            </section>
            
            <section>
                <h2>Conclusión</h2>
                <p>Conclusiones del artículo...</p>
            </section>
            
            <footer>
                <p>Tags: 
                    <a href="/tag/html">#HTML</a>
                    <a href="/tag/web">#Web</a>
                </p>
            </footer>
        </article>
        
        <aside>
            <h3>Artículos relacionados</h3>
            <ul>
                <li><a href="/post1">Artículo 1</a></li>
                <li><a href="/post2">Artículo 2</a></li>
            </ul>
        </aside>
    </main>
    
    <footer>
        <p>&copy; 2024 Mi Blog</p>
    </footer>
</body>
</html>
```

---

## ✅ Mejores Prácticas

### Estructura y semántica

```html
<!-- ✅ Usar HTML5 semántico -->
<header>
    <nav><!-- menú --></nav>
</header>
<main>
    <article><!-- contenido --></article>
</main>
<footer><!-- pie de página --></footer>

<!-- ❌ Evitar divs innecesarios -->
<div class="header">
    <div class="nav"><!-- mal --></div>
</div>

<!-- ✅ Un solo h1 por página -->
<h1>Título Principal</h1>

<!-- ✅ Jerarquía lógica de encabezados -->
<h1>Título</h1>
  <h2>Subtítulo</h2>
    <h3>Sub-subtítulo</h3>

<!-- ❌ No saltar niveles -->
<h1>Título</h1>
  <h3>Mal - saltó h2</h3>
```

### Accesibilidad

```html
<!-- ✅ Alt en todas las imágenes -->
<img src="foto.jpg" alt="Descripción clara y específica">

<!-- ✅ Labels asociados a inputs -->
<label for="email">Email:</label>
<input type="email" id="email" name="email">

<!-- ✅ Títulos descriptivos en enlaces -->
<a href="/about" title="Más información sobre nosotros">Acerca</a>

<!-- ✅ Contraste adecuado de colores -->
<!-- ✅ Navegación por teclado -->
<!-- ✅ ARIA cuando sea necesario -->
```

### Performance

```html
<!-- ✅ Lazy loading de imágenes -->
<img src="imagen.jpg" alt="Descripción" loading="lazy">

<!-- ✅ Defer/async en scripts -->
<script src="script.js" defer></script>

<!-- ✅ Preload de recursos críticos -->
<link rel="preload" href="fuente.woff2" as="font" type="font/woff2" crossorigin>

<!-- ✅ Minificar HTML en producción -->
<!-- ✅ Comprimir imágenes -->
<!-- ✅ Usar formatos modernos (WebP) -->
```

### SEO

```html
<!-- ✅ Meta tags importantes -->
<meta name="description" content="Descripción concisa y atractiva">
<meta name="robots" content="index, follow">

<!-- ✅ Open Graph -->
<meta property="og:title" content="Título">
<meta property="og:description" content="Descripción">
<meta property="og:image" content="imagen.jpg">

<!-- ✅ Structured Data (JSON-LD) -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Título del artículo",
  "author": "Nombre del autor"
}
</script>

<!-- ✅ URLs amigables -->
<!-- ✅ Títulos descriptivos -->
<!-- ✅ Contenido de calidad -->
```

---

## 🎯 Validación HTML

### Validar tu HTML

```
1. W3C Validator: https://validator.w3.org/
2. HTML Validator (extensión de navegador)
3. Herramientas de desarrollo del navegador
4. Linters en tu editor de código
```

### Errores comunes

```html
<!-- ❌ Etiquetas no cerradas -->
<p>Texto sin cerrar

<!-- ✅ Siempre cerrar etiquetas -->
<p>Texto correctamente cerrado</p>

<!-- ❌ Atributos sin comillas -->
<img src=imagen.jpg alt=foto>

<!-- ✅ Usar comillas en atributos -->
<img src="imagen.jpg" alt="foto">

<!-- ❌ Elementos anidados incorrectamente -->
<p><div>Mal anidado</div></p>

<!-- ✅ Anidamiento correcto -->
<div><p>Bien anidado</p></div>

<!-- ❌ IDs duplicados -->
<div id="box"></div>
<div id="box"></div> <!-- Error: ID duplicado -->

<!-- ✅ IDs únicos -->
<div id="box1"></div>
<div id="box2"></div>
```

---

## 🔍 Debugging HTML

### Herramientas de desarrollo

```
F12 o Click derecho > Inspeccionar

Funciones útiles:
- Inspeccionar elementos
- Ver estructura del DOM
- Modificar HTML en tiempo real
- Ver estilos aplicados
- Console para errores
- Network para recursos
- Lighthouse para auditorías
```

### Técnicas de debugging

```html
<!-- Comentar secciones para aislar problemas -->
<!-- 
<div>
    Sección problemática
</div>
-->

<!-- Usar fondos de colores temporales -->
<div style="background: red;">
    Elemento para identificar
</div>

<!-- Verificar en la consola -->
<script>
    console.log('Página cargada');
</script>
```

---

## 🚀 HTML Moderno (HTML5+)

### Nuevas características

```html
<!-- Dialog -->
<dialog id="miDialog">
    <p>Contenido del diálogo</p>
    <button onclick="document.getElementById('miDialog').close()">
        Cerrar
    </button>
</dialog>
<button onclick="document.getElementById('miDialog').showModal()">
    Abrir diálogo
</button>

<!-- Details y Summary -->
<details>
    <summary>Click para expandir</summary>
    <p>Contenido oculto que se muestra al expandir</p>
</details>

<!-- Progress -->
<progress value="70" max="100">70%</progress>

<!-- Meter -->
<meter value="6" min="0" max="10">6 de 10</meter>

<!-- Output -->
<form oninput="result.value=parseInt(a.value)+parseInt(b.value)">
    <input type="number" id="a" value="0"> +
    <input type="number" id="b" value="0"> =
    <output name="result" for="a b">0</output>
</form>

<!-- Template -->
<template id="miTemplate">
    <div class="card">
        <h3>Título</h3>
        <p>Contenido</p>
    </div>
</template>
```

---

## 📚 Recursos Adicionales

### Documentación y referencias

- 📖 [MDN Web Docs](https://developer.mozilla.org/es/docs/Web/HTML) - Documentación oficial
- 📘 [W3Schools HTML](https://www.w3schools.com/html/) - Tutoriales y ejemplos
- 📕 [HTML Living Standard](https://html.spec.whatwg.org/) - Especificación oficial
- 🎓 [freeCodeCamp](https://www.freecodecamp.org/) - Cursos interactivos
- 📺 [Web Dev Simplified (YouTube)](https://www.youtube.com/@WebDevSimplified) - Tutoriales

### Herramientas útiles

- 🔍 [W3C Validator](https://validator.w3.org/) - Validar HTML
- 🎨 [CodePen](https://codepen.io/) - Playground online
- 🖼️ [Placeholder.com](https://placeholder.com/) - Imágenes placeholder
- 📝 [Emmet](https://emmet.io/) - Atajos para escribir HTML
- 🔧 [HTML Formatter](https://www.freeformatter.com/html-formatter.html) - Formatear código
- 📊 [Can I Use](https://caniuse.com/) - Compatibilidad de navegadores
- 🎯 [HTML5 Boilerplate](https://html5boilerplate.com/) - Plantilla profesional

### Generadores y helpers

- 📋 [HTML Tables Generator](https://www.tablesgenerator.com/html_tables)
- 📝 [Lorem Ipsum Generator](https://loremipsum.io/)
- 🎨 [Favicon Generator](https://favicon.io/)
- 📱 [Meta Tags Generator](https://metatags.io/)

---

## 🎯 Atajos de Emmet

```html
<!-- div con clase -->
div.clase
<!-- <div class="clase"></div> -->

<!-- div con ID -->
div#identificador
<!-- <div id="identificador"></div> -->

<!-- Múltiples elementos -->
ul>li*3
<!-- 
<ul>
    <li></li>
    <li></li>
    <li></li>
</ul>
-->

<!-- Elementos hermanos -->
header+main+footer
<!-- 
<header></header>
<main></main>
<footer></footer>
-->

<!-- Atributos personalizados -->
a[href="https://ejemplo.com" target="_blank"]
<!-- <a href="https://ejemplo.com" target="_blank"></a> -->

<!-- Texto en elementos -->
p{Hola mundo}
<!-- <p>Hola mundo</p> -->

<!-- Combinación completa -->
nav>ul>li.item*3>a{Link $}
<!-- 
<nav>
    <ul>
        <li class="item"><a href="">Link 1</a></li>
        <li class="item"><a href="">Link 2</a></li>
        <li class="item"><a href="">Link 3</a></li>
    </ul>
</nav>
-->

<!-- Plantilla HTML5 -->
!
<!-- Genera estructura HTML5 completa -->
```

---

## 💡 Consejos Profesionales

### Organización del proyecto

```
mi-proyecto/
│
├── index.html
├── about.html
├── contact.html
│
├── css/
│   ├── estilos.css
│   └── reset.css
│
├── js/
│   └── script.js
│
├── img/
│   ├── logo.png
│   └── hero.jpg
│
├── assets/
│   ├── fonts/
│   └── icons/
│
└── README.md
```

### Comentarios útiles

```html
<!-- ========== HEADER ========== -->
<header>
    <!-- Navegación principal -->
    <nav>
        <!-- ... -->
    </nav>
</header>

<!-- ========== MAIN CONTENT ========== -->
<main>
    <!-- Hero Section -->
    <section class="hero">
        <!-- ... -->
    </section>
    
    <!-- TODO: Añadir sección de testimonios -->
    
    <!-- FIXME: El formulario no valida correctamente -->
</main>

<!-- ========== FOOTER ========== -->
<footer>
    <!-- ... -->
</footer>
```

### Nomenclatura consistente

```html
<!-- ✅ Usar kebab-case para clases y IDs -->
<div class="main-container"></div>
<div id="user-profile"></div>

<!-- ✅ Nombres descriptivos -->
<section class="hero-section"></section>
<button class="btn-primary"></button>

<!-- ❌ Evitar nombres genéricos o crípticos -->
<div class="div1"></div>
<button class="btn2"></button>
```

---

## 🎓 Ejercicios Recomendados

Para practicar HTML:

1. 📄 **Página personal** - CV/Portfolio básico
2. 📝 **Blog simple** - Lista de artículos con detalles
3. 🍕 **Menú de restaurante** - Tabla o lista con items
4. 📋 **Formulario de registro** - Validación completa
5. 🖼️ **Galería de imágenes** - Grid de fotos
6. 🎬 **Página de película** - Info, trailer, reparto
7. 📰 **Landing page** - Hero, features, CTA
8. 📚 **Tabla de contenidos** - Navegación con anclas
9. 🎨 **Recrear una página existente** - Solo estructura HTML
10. 📱 **Layout responsivo** - Header, main, sidebar, footer

---

## 🆘 Errores Comunes y Soluciones

### Problema: Imagen no se muestra

```html
<!-- ❌ Ruta incorrecta -->
<img src="imagen.jpg">

<!-- ✅ Verificar ruta correcta -->
<img src="./img/imagen.jpg" alt="Descripción">
<img src="../img/imagen.jpg" alt="Descripción">
```

### Problema: Formulario no envía datos

```html
<!-- ❌ Falta atributo name -->
<form action="/submit" method="POST">
    <input type="text" id="nombre">
    <button type="submit">Enviar</button>
</form>

<!-- ✅ Añadir name a los inputs -->
<form action="/submit" method="POST">
    <input type="text" id="nombre" name="nombre">
    <button type="submit">Enviar</button>
</form>
```

### Problema: Enlace no funciona

```html
<!-- ❌ Falta http:// o https:// -->
<a href="ejemplo.com">Enlace</a>

<!-- ✅ Incluir protocolo completo -->
<a href="https://ejemplo.com">Enlace</a>

<!-- O para enlaces internos -->
<a href="./pagina.html">Enlace interno</a>
```

### Problema: Video no se reproduce

```html
<!-- ❌ Formato no compatible -->
<video src="video.avi" controls></video>

<!-- ✅ Usar formatos web (MP4, WebM) -->
<video controls>
    <source src="video.mp4" type="video/mp4">
    <source src="video.webm" type="video/webm">
    Tu navegador no soporta video.
</video>
```

---

## 🎯 Checklist de Calidad HTML

- ✅ DOCTYPE declarado (`<!DOCTYPE html>`)
- ✅ Atributo `lang` en `<html>`
- ✅ Meta charset UTF-8
- ✅ Meta viewport para responsive
- ✅ Título descriptivo y único por página
- ✅ Meta description para SEO
- ✅ Favicon incluido
- ✅ Estructura semántica (header, main, footer)
- ✅ Solo un `<h1>` por página
- ✅ Jerarquía lógica de encabezados
- ✅ Alt en todas las imágenes
- ✅ Labels asociados a inputs en formularios
- ✅ Links con texto descriptivo
- ✅ HTML válido (sin errores de sintaxis)
- ✅ Indentación correcta y legible
- ✅ Sin IDs duplicados
- ✅ Comentarios en secciones complejas
- ✅ Accesibilidad básica implementada
- ✅ Scripts con defer/async cuando corresponda

---

## 🚀 Siguiente Nivel

Una vez domines HTML, explora:

- 🎨 **CSS** - Estilizar tu HTML
- ⚡ **JavaScript** - Añadir interactividad
- 📱 **Responsive Design** - Diseño adaptable
- ♿ **Accesibilidad Web (WCAG)** - Web para todos
- 🔍 **SEO** - Optimización para buscadores
- 🎭 **SVG** - Gráficos vectoriales en HTML
- 📊 **Canvas y WebGL** - Gráficos 2D/3D
- 🎬 **Web Components** - Componentes reutilizables
- 📦 **Frameworks** - React, Vue, Angular
- 🛠️ **Build Tools** - Webpack, Vite

---

## 🎉 ¡Felicidades!

Has completado la guía completa de HTML. Recuerda:

> 💡 **HTML es la base de todo:** Dominar HTML es esencial para cualquier desarrollador web. Un HTML bien estructurado hace que CSS y JavaScript sean mucho más fáciles de implementar.

> 🏗️ **La semántica importa:** Usa las etiquetas correctas para el contenido correcto. No solo ayuda a los buscadores y lectores de pantalla, sino que hace tu código más mantenible.

> ♿ **Piensa en accesibilidad desde el inicio:** No es algo que se añade al final. Un web accesible es mejor para todos.

> 📚 **Nunca dejes de aprender:** HTML evoluciona constantemente. Mantente actualizado con las nuevas características y mejores prácticas.

¡Ahora ve y construye cosas increíbles! 🌐✨