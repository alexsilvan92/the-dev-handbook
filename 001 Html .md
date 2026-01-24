# Html

Última edición: 8 de noviembre de 2025 22:14

# 📌 HTML – Resumen práctico

## 1️⃣ Sintaxis básica

- La estructura de CSS es **selector + bloque de reglas**:
    
    ```html
    <tag>Contenido</tag>
    ```
    
- Algunas etiquetas son **autocontenidas (self-closing)**:
    
    ```html
    <img src="imagen.jpg" alt="Descripción" />
    <br />
    <hr />
    ```
    
- Comentarios:
    
    ```html
    <!-- Esto es un comentario -->
    ```
    
- Estructura mínima:
    
    ```html
    <!DOCTYPE html>
    <html lang="es">
      <head>
        <meta charset="UTF-8" />
        <title>Mi página</title>
      </head>
      <body>
        <!-- Contenido visible -->
      </body>
    </html>
    ```
    

## 2️⃣ Etiquetas básicas

- **Texto y estructura**:
    - `<h1>` … `<h6>`
    - `<p>`
    - `<strong>`, `<b>`, `<em>`, `<i>`
    - `<br>`
    - `<div>`, `<section>`, `<article>`
    - Listas:
        
        ```html
        <ul>
          <li>Elemento</li>
        </ul>
        <ol>
          <li>Elemento</li>
        </ol>
        ```
        
- **Enlaces y medios**:
    
    ```html
    <a href="url">Texto</a>
    <img src="ruta.jpg" alt="Descripción" />
    <audio src="audio.mp3" controls></audio>
    <video src="video.mp4" controls></video>
    ```
    
- **Formularios y controles**:
    
    ```html
    <form action="/submit" method="post">
      <input type="text" name="nombre" />
      <input type="password" name="pass" />
      <textarea name="mensaje"></textarea>
      <button type="submit">Enviar</button>
    </form>
    ```
    
- **Tablas**:
    
    ```html
    <table>
      <tr>
        <th>Encabezado</th>
        <th>Encabezado</th>
      </tr>
      <tr>
        <td>Dato</td>
        <td>Dato</td>
      </tr>
    </table>
    ```
    

## 3️⃣ Atributos importantes

- Comunes: `id`, `class`, `style`, `title`
- Específicos:
    - `<a>` → `href`, `target="_blank"`
    - `<img>` → `src`, `alt`, `width`, `height`
    - `<input>` → `type`, `name`, `value`, `placeholder`, `required`, `checked`
    - `<form>` → `action`, `method`

## 4️⃣ Buenas prácticas

- Siempre usar `<!DOCTYPE html>` y `<meta charset="UTF-8">`
- Etiquetas semánticas: `<header>`, `<nav>`, `<main>`, `<footer>`
- Usar nombres claros para `id` y `class`
- Alternativa textual para imágenes: siempre usar `alt`
- Evitar atributos de estilo en línea: usar CSS

## 5️⃣ Trucos y tips de improvisación

- Estructura básica HTML → plantilla rápida
- Probar cambios rápido → abrir en navegador + inspección
- Agrupar secciones con `<div>` o `<section>` según contexto
- Consultar MDN para etiquetas menos comunes
- Formularios: definir siempre `name` para inputs

# Html (Estructura y Etiquetas)

## Estructura básica de un HTML con explicaciones de Etiquetas(Tags)

```html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Título</title>
	<link rel="stylesheet" type="text/css" href="styles.css">
</head>

<body>
    ...
</body>

</html>
```

```html
<!DOCTYPE html> <!-- Indica que el documento es HTML5 -->

<html lang="es"> <!-- Raíz del documento, idioma: español -->
  
  <head> <!-- Contiene la información "invisible" de la página -->
    
    <!-- Codificación de caracteres -->
    <meta charset="UTF-8" />
    
    <!-- Escalado responsivo -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    
    <!-- Título que aparece en la pestaña -->
    <title>Ejemplo de todas las etiquetas básicas</title>
    
    <!-- Bootstrap -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous"/>
    <script defer src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js" integrity="sha384-FKyoEForCGlyvwx9Hj09JcYn3nv7wiPVlz7YYwJrWVcXK/BmnVDxM+D2scQbITxI" crossorigin="anonymous"></script>

    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.0.1/css/all.min.css"/>
    
    <!-- Link al Css -->
    <link rel="stylesheet" type="text/css" href="styles.css" />
    
  </head>

  <body> <!-- Contenido visible en la página -->
    

    <!-- Encabezados -->
    <h1>Encabezado principal (h1)</h1>
    <h2>Encabezado secundario (h2)</h2>
    <h3>Encabezado nivel 3 (h3)</h3>
    <h4>Encabezado nivel 4 (h4)</h4>
    <h5>Encabezado nivel 5 (h5)</h5>
    <h6>Encabezado nivel 6 (h6)</h6>

    <!-- Párrafo -->
    <p>Este es un párrafo de texto.</p>

    <!-- Texto en línea -->
    <span>Span es un contenedor en línea.</span>
    <strong>Texto en negrita.</strong>
    <em>Texto en cursiva.</em>
    <mark>Texto resaltado.</mark>
    <a href="https://www.google.com">Esto es un enlace</a>

    <!-- Imagen -->
    <img src="https://picsum.photos/200/150" alt="Imagen aleatoria" />

    <!-- Lista desordenada -->
    <ul>
      <li>Elemento de lista 1</li>
      <li>Elemento de lista 2</li>
    </ul>

    <!-- Lista ordenada -->
    <ol>
      <li>Primer elemento</li>
      <li>Segundo elemento</li>
    </ol>

    <!-- Tabla -->
    <table border="1">
      <thead>
        <tr>
          <th>Cabecera 1</th>
          <th>Cabecera 2</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Celda 1</td>
          <td>Celda 2</td>
        </tr>
      </tbody>
    </table>

    <!-- Formulario -->
    <form action="#" method="post">
      <label for="nombre">Nombre:</label>
      <input type="text" id="nombre" name="nombre" />

      <label for="email">Correo:</label>
      <input type="email" id="email" name="email" />

      <input type="submit" value="Enviar" />
    </form>

    <!-- Agrupadores -->
    <div>Div: bloque genérico</div>
    <section>Sección de contenido</section>
    <article>Artículo independiente</article>
    <aside>Contenido secundario</aside>
    <nav>Menú de navegación</nav>
    <footer>Pie de página</footer>

    <!-- Multimedia -->
    <video controls width="300">
      <source src="video.mp4" type="video/mp4" />
      Tu navegador no soporta el video.
    </video>

    <audio controls>
      <source src="audio.mp3" type="audio/mpeg" />
      Tu navegador no soporta el audio.
    </audio>

    <!-- Elementos interactivos -->
    <button>Botón</button>
    <details>
      <summary>Haz clic para ver más</summary>
      <p>Texto oculto que aparece al desplegar.</p>
    </details>
  </body>
</html>
```

## **Lista de tags (etiquetas) HTML  más usadas:**

| Etiqueta | Uso principal |
| --- | --- |
| `<!DOCTYPE>` | Indica que es HTML5. |
| `<html>`, `<head>`, `<body>` | Estructura base del documento. |
| `<meta>`, `<title>`, `<link>` | Configuración, título y estilos. |
| `<h1>`–`<h6>` | Encabezados. |
| `<p>` | Párrafos de texto. |
| `<a>` | Enlaces. |
| `<img>` | Imágenes. |
| `<ul>`, `<ol>`, `<li>` | Listas. |
| `<div>`, `<span>` | Contenedores genéricos. |
| `<header>`, `<main>`, `<footer>`, `<section>`, `<article>`, `<nav>` | Estructura semántica. |
| `<form>`, `<input>`, `<label>`, `<button>`, `<textarea>`, `<select>`, `<option>` | Formularios. |
| `<table>`, `<tr>`, `<th>`, `<td>` | Tablas. |
| `<strong>`, `<em>`, `<mark>` | Estilos de texto importantes. |
| `<video>`, `<audio>` | Multimedia. |
| `<br>`, `<hr>` | Saltos de línea y separadores. |

## **Lista completa de tags (etiquetas) HTML :**

| Tag o Etiqueta | Explicación |
| --- | --- |
| `<!DOCTYPE>` | Define el tipo de documento (HTML5). |
| `<html>` | Raíz del documento HTML. |
| `<head>` | Contiene metadatos e información del documento. |
| `<title>` | Título de la página (pestaña del navegador). |
| `<meta>` | Define metadatos (charset, viewport, etc.). |
| `<link>` | Relaciona archivos externos (CSS, iconos, etc.). |
| `<style>` | CSS interno dentro del documento. |
| `<script>` | Código JavaScript. |
| `<body>` | Contenido visible de la página. |
| `<h1> – <h6>` | Encabezados (de mayor a menor importancia). |
| `<p>` | Párrafo de texto. |
| `<span>` | Contenedor en línea sin estilo por defecto. |
| `<div>` | Contenedor genérico en bloque. |
| `<a>` | Enlace. |
| `<img>` | Imagen. |
| `<figure>` | Contenedor semántico para imágenes. |
| `<figcaption>` | Pie de foto para una imagen. |
| `<ul>` | Lista desordenada. |
| `<ol>` | Lista ordenada. |
| `<li>` | Elemento de lista. |
| `<table>` | Tabla. |
| `<thead>` | Cabecera de tabla. |
| `<tbody>` | Cuerpo de tabla. |
| `<tfoot>` | Pie de tabla. |
| `<tr>` | Fila de tabla. |
| `<th>` | Celda de cabecera de tabla. |
| `<td>` | Celda normal de tabla. |
| `<form>` | Formulario. |
| `<input>` | Campo de entrada (texto, email, etc.). |
| `<textarea>` | Área de texto. |
| `<button>` | Botón. |
| `<label>` | Etiqueta de formulario asociada a un input. |
| `<select>` | Lista desplegable. |
| `<option>` | Opción de un <select>. |
| `<optgroup>` | Agrupa opciones dentro de un <select>. |
| `<fieldset>` | Agrupa campos de un formulario. |
| `<legend>` | Título de un <fieldset>. |
| `<section>` | Sección genérica de contenido. |
| `<article>` | Contenido independiente (artículo, post). |
| `<aside>` | Contenido lateral o secundario. |
| `<nav>` | Navegación principal. |
| `<header>` | Encabezado de una sección o página. |
| `<footer>` | Pie de página o sección. |
| `<main>` | Contenido principal del documento. |
| `<address>` | Información de contacto. |
| `<hr>` | Línea divisoria horizontal. |
| `<br>` | Salto de línea. |
| `<pre>` | Texto preformateado (respeta espacios y saltos). |
| `<code>` | Fragmento de código. |
| `<kbd>` | Entrada de teclado. |
| `<samp>` | Salida de programa. |
| `<var>` | Variable en código o matemáticas. |
| `<abbr>` | Abreviatura. |
| `<cite>` | Referencia a una obra. |
| `<blockquote>` | Cita en bloque. |
| `<q>` | Cita en línea. |
| `<small>` | Texto pequeño. |
| `<mark>` | Texto resaltado. |
| `<em>` | Texto enfatizado (cursiva). |
| `<strong>` | Texto importante (negrita). |
| `<b>` | Texto en negrita sin importancia semántica. |
| `<i>` | Texto en cursiva sin importancia semántica. |
| `<u>` | Texto subrayado. |
| `<s>` | Texto tachado. |
| `<del>` | Texto eliminado. |
| `<ins>` | Texto insertado. |
| `<time>` | Fecha u hora. |
| `<progress>` | Barra de progreso. |
| `<meter>` | Medidor (ejemplo: puntuación). |
| `<details>` | Caja desplegable. |
| `<summary>` | Título de un <details>. |
| `<dialog>` | Cuadro de diálogo emergente. |
| `<canvas>` | Dibujo dinámico con JavaScript. |
| `<svg>` | Gráficos vectoriales. |
| `<audio>` | Audio embebido. |
| `<video>` | Video embebido. |
| `<source>` | Fuente de audio o video. |
| `<track>` | Subtítulos para video/audio. |
| `<iframe>` | Incrusta otra página web. |
| `<embed>` | Incrusta contenido externo (flash, pdf). |
| `<object>` | Objeto externo. |
| `<param>` | Parámetro para <object>. |
| `<noscript>` | Contenido mostrado si JS está desactivado. |
| `<template>` | Fragmento de contenido reutilizable oculto. |
| `<slot>` | Marcador de posición en Web Components. |