# Bootstrap - Guía Completa y Profunda

## 📚 Tabla de Contenidos

1. [Introducción a Bootstrap](#introducción-a-bootstrap)
2. [Instalación y Configuración](#instalación-y-configuración)
3. [Sistema de Grid](#sistema-de-grid)
4. [Tipografía](#tipografía)
5. [Colores y Utilidades](#colores-y-utilidades)
6. [Espaciado (Margin y Padding)](#espaciado-margin-y-padding)
7. [Componentes de Contenido](#componentes-de-contenido)
8. [Componentes de Formularios](#componentes-de-formularios)
9. [Componentes de Navegación](#componentes-de-navegación)
10. [Componentes Interactivos](#componentes-interactivos)
11. [Utilidades](#utilidades)
12. [Responsive Design](#responsive-design)
13. [Personalización](#personalización)
14. [JavaScript y Plugins](#javascript-y-plugins)
15. [Buenas Prácticas](#buenas-prácticas)

---

## Introducción a Bootstrap

### ¿Qué es Bootstrap?

Bootstrap es el **framework CSS más popular del mundo**, creado por **Twitter** en 2011. Proporciona componentes pre-diseñados, un sistema de grid responsive y utilidades CSS para construir sitios web rápidamente.

### Versión Actual

Bootstrap 5 (lanzado en 2021) es la versión más reciente y **no requiere jQuery**.

### Características Principales

- ✅ **Componentes listos**: Botones, cards, modals, navbar, etc.
- ✅ **Sistema de Grid**: Layout responsive de 12 columnas
- ✅ **Mobile-First**: Diseñado para dispositivos móviles primero
- ✅ **Personalizable**: Variables Sass para personalizar
- ✅ **Sin jQuery**: Bootstrap 5 usa JavaScript vanilla
- ✅ **Iconos**: Bootstrap Icons integrado

### Bootstrap vs Tailwind

| Aspecto | Bootstrap | Tailwind |
|---------|-----------|----------|
| Enfoque | Componentes | Utilidades |
| Curva aprendizaje | Más fácil | Más difícil |
| Personalización | Limitada | Total |
| Tamaño | Más grande | Más pequeño (con purge) |
| Diseño | Predefinido | Desde cero |

---

## Instalación y Configuración

### CDN (Más Rápido)

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mi Proyecto Bootstrap</title>
  
  <!-- Bootstrap CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
  
  <h1>¡Hola Bootstrap!</h1>
  
  <!-- Bootstrap JS Bundle (incluye Popper) -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### Con npm (React/Vite)

```bash
npm install bootstrap
```

```jsx
// main.jsx o App.jsx
import 'bootstrap/dist/css/bootstrap.min.css';
import 'bootstrap/dist/js/bootstrap.bundle.min.js';
```

### Con Sass (Personalización)

```bash
npm install bootstrap sass
```

```scss
// custom.scss
@import "bootstrap/scss/bootstrap";
```

---

## Sistema de Grid

### Conceptos Básicos

Bootstrap usa un sistema de **12 columnas** flexible y responsive.

```html
<div class="container">
  <div class="row">
    <div class="col">Columna 1</div>
    <div class="col">Columna 2</div>
    <div class="col">Columna 3</div>
  </div>
</div>
```

### Container

```html
<!-- Container fijo (max-width responsive) -->
<div class="container">
  Contenido
</div>

<!-- Container fluido (100% width) -->
<div class="container-fluid">
  Contenido full-width
</div>

<!-- Container responsive -->
<div class="container-sm">Max-width en small y superior</div>
<div class="container-md">Max-width en medium y superior</div>
<div class="container-lg">Max-width en large y superior</div>
<div class="container-xl">Max-width en extra-large y superior</div>
<div class="container-xxl">Max-width en xxl y superior</div>
```

### Breakpoints

| Breakpoint | Class | Dimensiones |
|------------|-------|-------------|
| Extra small | (ninguno) | <576px |
| Small | `sm` | ≥576px |
| Medium | `md` | ≥768px |
| Large | `lg` | ≥992px |
| Extra large | `xl` | ≥1200px |
| Extra extra large | `xxl` | ≥1400px |

### Columnas Básicas

```html
<!-- Columnas iguales -->
<div class="row">
  <div class="col">1 de 3</div>
  <div class="col">2 de 3</div>
  <div class="col">3 de 3</div>
</div>

<!-- Columnas con tamaño específico (12 columnas totales) -->
<div class="row">
  <div class="col-4">4 columnas de ancho</div>
  <div class="col-8">8 columnas de ancho</div>
</div>

<!-- Mezcla de tamaños -->
<div class="row">
  <div class="col-6">6 columnas</div>
  <div class="col">Auto (resto del espacio)</div>
  <div class="col-3">3 columnas</div>
</div>
```

### Grid Responsive

```html
<!-- Mobile: 1 columna, Tablet: 2 columnas, Desktop: 4 columnas -->
<div class="row">
  <div class="col-12 col-md-6 col-lg-3">Columna 1</div>
  <div class="col-12 col-md-6 col-lg-3">Columna 2</div>
  <div class="col-12 col-md-6 col-lg-3">Columna 3</div>
  <div class="col-12 col-md-6 col-lg-3">Columna 4</div>
</div>

<!-- Diferentes layouts por tamaño -->
<div class="row">
  <div class="col-sm-8 col-md-6 col-lg-4">Responsive</div>
  <div class="col-sm-4 col-md-6 col-lg-8">Responsive</div>
</div>
```

### Offset (Desplazamiento)

```html
<!-- Desplazar columnas -->
<div class="row">
  <div class="col-md-4 offset-md-4">Centrado con offset</div>
</div>

<div class="row">
  <div class="col-md-3 offset-md-3">Columna 1</div>
  <div class="col-md-3 offset-md-3">Columna 2</div>
</div>
```

### Gutters (Espaciado entre Columnas)

```html
<!-- Sin gutters -->
<div class="row g-0">
  <div class="col">Sin espacio</div>
  <div class="col">Sin espacio</div>
</div>

<!-- Gutters personalizados -->
<div class="row g-3">
  <div class="col">Gutter 3</div>
  <div class="col">Gutter 3</div>
</div>

<!-- Gutters por eje -->
<div class="row gx-5 gy-3">
  <div class="col">Horizontal 5, Vertical 3</div>
  <div class="col">Horizontal 5, Vertical 3</div>
</div>
```

### Alineación Vertical

```html
<!-- Alineación de filas -->
<div class="row align-items-start">Arriba</div>
<div class="row align-items-center">Centro</div>
<div class="row align-items-end">Abajo</div>

<!-- Alineación individual -->
<div class="row">
  <div class="col align-self-start">Arriba</div>
  <div class="col align-self-center">Centro</div>
  <div class="col align-self-end">Abajo</div>
</div>
```

### Alineación Horizontal

```html
<div class="row justify-content-start">Inicio</div>
<div class="row justify-content-center">Centro</div>
<div class="row justify-content-end">Final</div>
<div class="row justify-content-between">Space between</div>
<div class="row justify-content-around">Space around</div>
<div class="row justify-content-evenly">Space evenly</div>
```

---

## Tipografía

### Encabezados

```html
<!-- Clases h1-h6 (sin etiqueta semántica) -->
<p class="h1">h1. Bootstrap heading</p>
<p class="h2">h2. Bootstrap heading</p>
<p class="h3">h3. Bootstrap heading</p>
<p class="h4">h4. Bootstrap heading</p>
<p class="h5">h5. Bootstrap heading</p>
<p class="h6">h6. Bootstrap heading</p>

<!-- Display headings (más grandes) -->
<h1 class="display-1">Display 1</h1>
<h1 class="display-2">Display 2</h1>
<h1 class="display-3">Display 3</h1>
<h1 class="display-4">Display 4</h1>
<h1 class="display-5">Display 5</h1>
<h1 class="display-6">Display 6</h1>
```

### Texto

```html
<!-- Lead (destacar párrafo) -->
<p class="lead">
  Este es un párrafo destacado.
</p>

<!-- Tamaños de fuente -->
<p class="fs-1">Font size 1 (más grande)</p>
<p class="fs-2">Font size 2</p>
<p class="fs-3">Font size 3</p>
<p class="fs-4">Font size 4</p>
<p class="fs-5">Font size 5</p>
<p class="fs-6">Font size 6 (más pequeño)</p>

<!-- Peso de fuente -->
<p class="fw-bold">Negrita</p>
<p class="fw-bolder">Más negrita</p>
<p class="fw-semibold">Semi-negrita</p>
<p class="fw-normal">Normal</p>
<p class="fw-light">Ligera</p>
<p class="fw-lighter">Más ligera</p>

<!-- Estilo -->
<p class="fst-italic">Cursiva</p>
<p class="fst-normal">Normal</p>
```

### Transformación de Texto

```html
<p class="text-lowercase">TEXTO EN MINÚSCULAS</p>
<p class="text-uppercase">texto en mayúsculas</p>
<p class="text-capitalize">primera letra mayúscula</p>
```

### Alineación de Texto

```html
<p class="text-start">Alineado a la izquierda</p>
<p class="text-center">Centrado</p>
<p class="text-end">Alineado a la derecha</p>

<!-- Responsive -->
<p class="text-sm-start text-md-center text-lg-end">
  Alineación responsive
</p>
```

### Decoración de Texto

```html
<p class="text-decoration-none">Sin decoración</p>
<p class="text-decoration-underline">Subrayado</p>
<p class="text-decoration-line-through">Tachado</p>
```

### Truncar Texto

```html
<!-- Truncar en una línea -->
<p class="text-truncate" style="max-width: 150px;">
  Este texto largo se cortará con puntos suspensivos...
</p>
```

---

## Colores y Utilidades

### Colores de Texto

```html
<!-- Colores temáticos -->
<p class="text-primary">Primary</p>
<p class="text-secondary">Secondary</p>
<p class="text-success">Success</p>
<p class="text-danger">Danger</p>
<p class="text-warning">Warning</p>
<p class="text-info">Info</p>
<p class="text-light">Light</p>
<p class="text-dark">Dark</p>
<p class="text-muted">Muted</p>
<p class="text-white">White</p>
<p class="text-body">Body (default)</p>
<p class="text-black-50">Black 50% opacity</p>
<p class="text-white-50">White 50% opacity</p>
```

### Colores de Fondo

```html
<div class="bg-primary text-white">Background Primary</div>
<div class="bg-secondary text-white">Background Secondary</div>
<div class="bg-success text-white">Background Success</div>
<div class="bg-danger text-white">Background Danger</div>
<div class="bg-warning text-dark">Background Warning</div>
<div class="bg-info text-dark">Background Info</div>
<div class="bg-light text-dark">Background Light</div>
<div class="bg-dark text-white">Background Dark</div>
<div class="bg-white text-dark">Background White</div>
<div class="bg-transparent">Background Transparent</div>

<!-- Colores con opacidad -->
<div class="bg-primary bg-opacity-75">75% opacity</div>
<div class="bg-primary bg-opacity-50">50% opacity</div>
<div class="bg-primary bg-opacity-25">25% opacity</div>
<div class="bg-primary bg-opacity-10">10% opacity</div>
```

### Gradientes

```html
<div class="bg-primary bg-gradient">Gradiente</div>
```

---

## Espaciado (Margin y Padding)

### Sintaxis

Formato: `{propiedad}{lados}-{tamaño}`

**Propiedades:**
- `m` = margin
- `p` = padding

**Lados:**
- `t` = top
- `b` = bottom
- `s` = start (left en LTR)
- `e` = end (right en LTR)
- `x` = horizontal (left + right)
- `y` = vertical (top + bottom)
- (ninguno) = todos los lados

**Tamaños:** 0, 1, 2, 3, 4, 5, auto

### Ejemplos de Margin

```html
<div class="m-0">Margin 0</div>
<div class="m-1">Margin pequeño</div>
<div class="m-2">Margin medio-pequeño</div>
<div class="m-3">Margin medio</div>
<div class="m-4">Margin medio-grande</div>
<div class="m-5">Margin grande</div>

<!-- Por lados -->
<div class="mt-3">Margin top</div>
<div class="mb-3">Margin bottom</div>
<div class="ms-3">Margin start (left)</div>
<div class="me-3">Margin end (right)</div>
<div class="mx-3">Margin horizontal</div>
<div class="my-3">Margin vertical</div>

<!-- Auto (centrar) -->
<div class="mx-auto" style="width: 200px;">Centrado</div>

<!-- Margin negativo -->
<div class="mt-n3">Margin top negativo</div>
```

### Ejemplos de Padding

```html
<div class="p-0">Padding 0</div>
<div class="p-1">Padding pequeño</div>
<div class="p-2">Padding medio-pequeño</div>
<div class="p-3">Padding medio</div>
<div class="p-4">Padding medio-grande</div>
<div class="p-5">Padding grande</div>

<!-- Por lados -->
<div class="pt-3">Padding top</div>
<div class="pb-3">Padding bottom</div>
<div class="ps-3">Padding start</div>
<div class="pe-3">Padding end</div>
<div class="px-3">Padding horizontal</div>
<div class="py-3">Padding vertical</div>
```

### Responsive

```html
<div class="mt-3 mt-md-4 mt-lg-5">
  Margin top responsive
</div>

<div class="p-2 p-md-3 p-lg-4">
  Padding responsive
</div>
```

---

## Componentes de Contenido

### Buttons (Botones)

```html
<!-- Estilos de botones -->
<button type="button" class="btn btn-primary">Primary</button>
<button type="button" class="btn btn-secondary">Secondary</button>
<button type="button" class="btn btn-success">Success</button>
<button type="button" class="btn btn-danger">Danger</button>
<button type="button" class="btn btn-warning">Warning</button>
<button type="button" class="btn btn-info">Info</button>
<button type="button" class="btn btn-light">Light</button>
<button type="button" class="btn btn-dark">Dark</button>
<button type="button" class="btn btn-link">Link</button>

<!-- Outline buttons -->
<button type="button" class="btn btn-outline-primary">Outline Primary</button>
<button type="button" class="btn btn-outline-secondary">Outline Secondary</button>

<!-- Tamaños -->
<button type="button" class="btn btn-primary btn-lg">Large</button>
<button type="button" class="btn btn-primary">Normal</button>
<button type="button" class="btn btn-primary btn-sm">Small</button>

<!-- Estados -->
<button type="button" class="btn btn-primary active">Activo</button>
<button type="button" class="btn btn-primary" disabled>Deshabilitado</button>

<!-- Block button (full width) -->
<div class="d-grid gap-2">
  <button class="btn btn-primary">Block button</button>
</div>
```

### Cards (Tarjetas)

```html
<div class="card" style="width: 18rem;">
  <img src="image.jpg" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Título de la Card</h5>
    <p class="card-text">
      Contenido de la card con texto descriptivo.
    </p>
    <a href="#" class="btn btn-primary">Ir a algún lugar</a>
  </div>
</div>

<!-- Card con header y footer -->
<div class="card">
  <div class="card-header">
    Header
  </div>
  <div class="card-body">
    <h5 class="card-title">Título</h5>
    <p class="card-text">Contenido</p>
  </div>
  <div class="card-footer text-muted">
    Footer
  </div>
</div>

<!-- Card horizontal -->
<div class="card mb-3">
  <div class="row g-0">
    <div class="col-md-4">
      <img src="image.jpg" class="img-fluid rounded-start" alt="...">
    </div>
    <div class="col-md-8">
      <div class="card-body">
        <h5 class="card-title">Título</h5>
        <p class="card-text">Contenido</p>
      </div>
    </div>
  </div>
</div>
```

### Alerts (Alertas)

```html
<div class="alert alert-primary" role="alert">
  Alerta primary
</div>
<div class="alert alert-success" role="alert">
  Alerta success
</div>
<div class="alert alert-danger" role="alert">
  Alerta danger
</div>

<!-- Alerta con dismiss -->
<div class="alert alert-warning alert-dismissible fade show" role="alert">
  Alerta que se puede cerrar
  <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
</div>

<!-- Alerta con contenido adicional -->
<div class="alert alert-success">
  <h4 class="alert-heading">¡Bien hecho!</h4>
  <p>Contenido de la alerta.</p>
  <hr>
  <p class="mb-0">Más información aquí.</p>
</div>
```

### Badges

```html
<h1>Título <span class="badge bg-secondary">New</span></h1>

<span class="badge bg-primary">Primary</span>
<span class="badge bg-secondary">Secondary</span>
<span class="badge bg-success">Success</span>
<span class="badge bg-danger">Danger</span>

<!-- Pill badges (redondeados) -->
<span class="badge rounded-pill bg-primary">Primary</span>

<!-- Badge en botón -->
<button type="button" class="btn btn-primary">
  Notificaciones <span class="badge bg-secondary">4</span>
</button>
```

### Breadcrumb (Migas de Pan)

```html
<nav aria-label="breadcrumb">
  <ol class="breadcrumb">
    <li class="breadcrumb-item"><a href="#">Home</a></li>
    <li class="breadcrumb-item"><a href="#">Library</a></li>
    <li class="breadcrumb-item active" aria-current="page">Data</li>
  </ol>
</nav>
```

### Pagination

```html
<nav>
  <ul class="pagination">
    <li class="page-item disabled">
      <a class="page-link" href="#">Previous</a>
    </li>
    <li class="page-item"><a class="page-link" href="#">1</a></li>
    <li class="page-item active"><a class="page-link" href="#">2</a></li>
    <li class="page-item"><a class="page-link" href="#">3</a></li>
    <li class="page-item">
      <a class="page-link" href="#">Next</a>
    </li>
  </ul>
</nav>

<!-- Tamaños -->
<ul class="pagination pagination-lg">...</ul>
<ul class="pagination pagination-sm">...</ul>
```

---

## Componentes de Formularios

### Input Básico

```html
<div class="mb-3">
  <label for="exampleInput" class="form-label">Email</label>
  <input type="email" class="form-control" id="exampleInput" placeholder="name@example.com">
</div>

<!-- Input con texto de ayuda -->
<div class="mb-3">
  <label for="password" class="form-label">Password</label>
  <input type="password" class="form-control" id="password">
  <div class="form-text">Mínimo 8 caracteres</div>
</div>

<!-- Tamaños -->
<input class="form-control form-control-lg" type="text" placeholder="Large">
<input class="form-control" type="text" placeholder="Normal">
<input class="form-control form-control-sm" type="text" placeholder="Small">

<!-- Readonly -->
<input class="form-control" type="text" value="Readonly" readonly>

<!-- Disabled -->
<input class="form-control" type="text" value="Disabled" disabled>
```

### Textarea

```html
<div class="mb-3">
  <label for="textarea" class="form-label">Comentarios</label>
  <textarea class="form-control" id="textarea" rows="3"></textarea>
</div>
```

### Select

```html
<select class="form-select" aria-label="Default select">
  <option selected>Abrir para seleccionar</option>
  <option value="1">Opción 1</option>
  <option value="2">Opción 2</option>
  <option value="3">Opción 3</option>
</select>

<!-- Múltiple -->
<select class="form-select" multiple>
  <option>Opción 1</option>
  <option>Opción 2</option>
  <option>Opción 3</option>
</select>

<!-- Tamaños -->
<select class="form-select form-select-lg">...</select>
<select class="form-select form-select-sm">...</select>
```

### Checkboxes y Radios

```html
<!-- Checkbox -->
<div class="form-check">
  <input class="form-check-input" type="checkbox" value="" id="check1">
  <label class="form-check-label" for="check1">
    Opción de checkbox
  </label>
</div>

<!-- Checkbox checked -->
<div class="form-check">
  <input class="form-check-input" type="checkbox" value="" id="check2" checked>
  <label class="form-check-label" for="check2">
    Checkbox marcado
  </label>
</div>

<!-- Radio -->
<div class="form-check">
  <input class="form-check-input" type="radio" name="radio" id="radio1">
  <label class="form-check-label" for="radio1">
    Opción 1
  </label>
</div>
<div class="form-check">
  <input class="form-check-input" type="radio" name="radio" id="radio2" checked>
  <label class="form-check-label" for="radio2">
    Opción 2
  </label>
</div>

<!-- Inline -->
<div class="form-check form-check-inline">
  <input class="form-check-input" type="checkbox" id="inline1">
  <label class="form-check-label" for="inline1">1</label>
</div>
<div class="form-check form-check-inline">
  <input class="form-check-input" type="checkbox" id="inline2">
  <label class="form-check-label" for="inline2">2</label>
</div>

<!-- Switch -->
<div class="form-check form-switch">
  <input class="form-check-input" type="checkbox" id="switch">
  <label class="form-check-label" for="switch">Switch</label>
</div>
```

### Input Groups

```html
<!-- Input con addon -->
<div class="input-group mb-3">
  <span class="input-group-text">@</span>
  <input type="text" class="form-control" placeholder="Username">
</div>

<!-- Input con botón -->
<div class="input-group mb-3">
  <input type="text" class="form-control" placeholder="Buscar">
  <button class="btn btn-outline-secondary" type="button">Buscar</button>
</div>

<!-- Multiple inputs -->
<div class="input-group">
  <span class="input-group-text">Nombre</span>
  <input type="text" class="form-control" placeholder="Nombre">
  <input type="text" class="form-control" placeholder="Apellido">
</div>
```

### Validación

```html
<form class="needs-validation" novalidate>
  <div class="mb-3">
    <label for="validationCustom01" class="form-label">Nombre</label>
    <input type="text" class="form-control" id="validationCustom01" required>
    <div class="valid-feedback">
      ¡Se ve bien!
    </div>
    <div class="invalid-feedback">
      Por favor ingresa un nombre.
    </div>
  </div>
  <button class="btn btn-primary" type="submit">Enviar</button>
</form>

<!-- Validación con clases -->
<input type="text" class="form-control is-valid" value="Válido">
<input type="text" class="form-control is-invalid" value="Inválido">
```

---

## Componentes de Navegación

### Navbar

```html
<nav class="navbar navbar-expand-lg navbar-light bg-light">
  <div class="container-fluid">
    <a class="navbar-brand" href="#">Navbar</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
      <ul class="navbar-nav">
        <li class="nav-item">
          <a class="nav-link active" href="#">Home</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#">Features</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#">Pricing</a>
        </li>
      </ul>
    </div>
  </div>
</nav>

<!-- Navbar dark -->
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <!-- contenido -->
</nav>

<!-- Navbar con formulario -->
<nav class="navbar navbar-light bg-light">
  <div class="container-fluid">
    <form class="d-flex">
      <input class="form-control me-2" type="search" placeholder="Search">
      <button class="btn btn-outline-success" type="submit">Search</button>
    </form>
  </div>
</nav>
```

### Nav Tabs

```html
<ul class="nav nav-tabs">
  <li class="nav-item">
    <a class="nav-link active" href="#">Active</a>
  </li>
  <li class="nav-item">
    <a class="nav-link" href="#">Link</a>
  </li>
  <li class="nav-item">
    <a class="nav-link" href="#">Link</a>
  </li>
  <li class="nav-item">
    <a class="nav-link disabled">Disabled</a>
  </li>
</ul>

<!-- Nav Pills -->
<ul class="nav nav-pills">
  <li class="nav-item">
    <a class="nav-link active" href="#">Active</a>
  </li>
  <li class="nav-item">
    <a class="nav-link" href="#">Link</a>
  </li>
</ul>
```

---

## Componentes Interactivos

### Modal (Ventana Emergente)

```html
<!-- Botón que abre el modal -->
<button type="button" class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#myModal">
  Abrir Modal
</button>

<!-- Modal -->
<div class="modal fade" id="myModal" tabindex="-1">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title">Título del Modal</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body">
        Contenido del modal aquí...
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Cerrar</button>
        <button type="button" class="btn btn-primary">Guardar</button>
      </div>
    </div>
  </div>
</div>

<!-- Modal tamaños -->
<div class="modal-dialog modal-sm">Modal pequeño</div>
<div class="modal-dialog modal-lg">Modal grande</div>
<div class="modal-dialog modal-xl">Modal extra grande</div>

<!-- Modal centrado -->
<div class="modal-dialog modal-dialog-centered">Modal centrado</div>

<!-- Modal scrollable -->
<div class="modal-dialog modal-dialog-scrollable">Modal scrollable</div>
```

### Accordion (Acordeón)

```html
<div class="accordion" id="accordionExample">
  <div class="accordion-item">
    <h2 class="accordion-header">
      <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#collapseOne">
        Accordion Item #1
      </button>
    </h2>
    <div id="collapseOne" class="accordion-collapse collapse show" data-bs-parent="#accordionExample">
      <div class="accordion-body">
        Contenido del primer item del acordeón.
      </div>
    </div>
  </div>
  
  <div class="accordion-item">
    <h2 class="accordion-header">
      <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseTwo">
        Accordion Item #2
      </button>
    </h2>
    <div id="collapseTwo" class="accordion-collapse collapse" data-bs-parent="#accordionExample">
      <div class="accordion-body">
        Contenido del segundo item.
      </div>
    </div>
  </div>
</div>

<!-- Accordion sin cerrar otros items -->
<div class="accordion" id="accordionFlush">
  <!-- Eliminar data-bs-parent para permitir múltiples abiertos -->
</div>
```

### Dropdown (Menú Desplegable)

```html
<!-- Dropdown básico -->
<div class="dropdown">
  <button class="btn btn-secondary dropdown-toggle" type="button" data-bs-toggle="dropdown">
    Dropdown button
  </button>
  <ul class="dropdown-menu">
    <li><a class="dropdown-item" href="#">Action</a></li>
    <li><a class="dropdown-item" href="#">Another action</a></li>
    <li><a class="dropdown-item" href="#">Something else</a></li>
  </ul>
</div>

<!-- Dropdown con separadores -->
<ul class="dropdown-menu">
  <li><a class="dropdown-item" href="#">Action</a></li>
  <li><a class="dropdown-item" href="#">Another action</a></li>
  <li><hr class="dropdown-divider"></li>
  <li><a class="dropdown-item" href="#">Separated link</a></li>
</ul>

<!-- Dropdown con header -->
<ul class="dropdown-menu">
  <li><h6 class="dropdown-header">Dropdown header</h6></li>
  <li><a class="dropdown-item" href="#">Action</a></li>
</ul>

<!-- Dropup, Dropend, Dropstart -->
<div class="dropup">...</div>
<div class="dropend">...</div>
<div class="dropstart">...</div>
```

### Collapse

```html
<!-- Botón para colapsar -->
<button class="btn btn-primary" type="button" data-bs-toggle="collapse" data-bs-target="#collapseExample">
  Toggle Collapse
</button>

<!-- Contenido colapsable -->
<div class="collapse" id="collapseExample">
  <div class="card card-body">
    Este contenido se puede mostrar u ocultar.
  </div>
</div>
```

### Tooltips

```html
<!-- Requiere JavaScript para inicializar -->
<button type="button" class="btn btn-secondary" 
        data-bs-toggle="tooltip" 
        data-bs-placement="top" 
        title="Tooltip on top">
  Tooltip on top
</button>

<button type="button" class="btn btn-secondary" 
        data-bs-toggle="tooltip" 
        data-bs-placement="right" 
        title="Tooltip on right">
  Tooltip on right
</button>

<!-- Inicialización en JavaScript -->
<script>
  var tooltipTriggerList = [].slice.call(document.querySelectorAll('[data-bs-toggle="tooltip"]'))
  var tooltipList = tooltipTriggerList.map(function (tooltipTriggerEl) {
    return new bootstrap.Tooltip(tooltipTriggerEl)
  })
</script>
```

### Popovers

```html
<button type="button" class="btn btn-lg btn-danger" 
        data-bs-toggle="popover" 
        title="Popover title" 
        data-bs-content="Contenido del popover">
  Click to toggle popover
</button>

<!-- Inicialización en JavaScript -->
<script>
  var popoverTriggerList = [].slice.call(document.querySelectorAll('[data-bs-toggle="popover"]'))
  var popoverList = popoverTriggerList.map(function (popoverTriggerEl) {
    return new bootstrap.Popover(popoverTriggerEl)
  })
</script>
```

### Toast (Notificaciones)

```html
<div class="toast" role="alert">
  <div class="toast-header">
    <strong class="me-auto">Bootstrap</strong>
    <small>11 mins ago</small>
    <button type="button" class="btn-close" data-bs-dismiss="toast"></button>
  </div>
  <div class="toast-body">
    Hello, world! This is a toast message.
  </div>
</div>

<!-- Toast container -->
<div class="toast-container position-fixed bottom-0 end-0 p-3">
  <div class="toast" role="alert">
    <!-- contenido del toast -->
  </div>
</div>
```

### Carousel (Carrusel)

```html
<div id="carouselExample" class="carousel slide" data-bs-ride="carousel">
  <!-- Indicators -->
  <div class="carousel-indicators">
    <button type="button" data-bs-target="#carouselExample" data-bs-slide-to="0" class="active"></button>
    <button type="button" data-bs-target="#carouselExample" data-bs-slide-to="1"></button>
    <button type="button" data-bs-target="#carouselExample" data-bs-slide-to="2"></button>
  </div>
  
  <!-- Slides -->
  <div class="carousel-inner">
    <div class="carousel-item active">
      <img src="slide1.jpg" class="d-block w-100" alt="...">
      <div class="carousel-caption d-none d-md-block">
        <h5>First slide label</h5>
        <p>Descripción del primer slide.</p>
      </div>
    </div>
    <div class="carousel-item">
      <img src="slide2.jpg" class="d-block w-100" alt="...">
    </div>
    <div class="carousel-item">
      <img src="slide3.jpg" class="d-block w-100" alt="...">
    </div>
  </div>
  
  <!-- Controls -->
  <button class="carousel-control-prev" type="button" data-bs-target="#carouselExample" data-bs-slide="prev">
    <span class="carousel-control-prev-icon"></span>
  </button>
  <button class="carousel-control-next" type="button" data-bs-target="#carouselExample" data-bs-slide="next">
    <span class="carousel-control-next-icon"></span>
  </button>
</div>
```

### Spinner (Cargando)

```html
<!-- Spinner border -->
<div class="spinner-border" role="status">
  <span class="visually-hidden">Loading...</span>
</div>

<!-- Spinner grow -->
<div class="spinner-grow" role="status">
  <span class="visually-hidden">Loading...</span>
</div>

<!-- Colores -->
<div class="spinner-border text-primary"></div>
<div class="spinner-border text-success"></div>
<div class="spinner-border text-danger"></div>

<!-- Tamaños -->
<div class="spinner-border spinner-border-sm"></div>
<div class="spinner-border"></div>

<!-- Spinner en botón -->
<button class="btn btn-primary" type="button" disabled>
  <span class="spinner-border spinner-border-sm"></span>
  Loading...
</button>
```

### Progress Bar

```html
<!-- Progress básico -->
<div class="progress">
  <div class="progress-bar" role="progressbar" style="width: 25%"></div>
</div>

<!-- Con label -->
<div class="progress">
  <div class="progress-bar" role="progressbar" style="width: 25%">25%</div>
</div>

<!-- Colores -->
<div class="progress">
  <div class="progress-bar bg-success" style="width: 25%"></div>
</div>

<!-- Múltiples barras -->
<div class="progress">
  <div class="progress-bar" style="width: 15%"></div>
  <div class="progress-bar bg-success" style="width: 30%"></div>
  <div class="progress-bar bg-info" style="width: 20%"></div>
</div>

<!-- Striped -->
<div class="progress">
  <div class="progress-bar progress-bar-striped" style="width: 50%"></div>
</div>

<!-- Animated -->
<div class="progress">
  <div class="progress-bar progress-bar-striped progress-bar-animated" style="width: 75%"></div>
</div>
```

---

## Utilidades

### Display

```html
<div class="d-none">Oculto</div>
<div class="d-inline">Inline</div>
<div class="d-inline-block">Inline-block</div>
<div class="d-block">Block</div>
<div class="d-flex">Flex</div>
<div class="d-inline-flex">Inline-flex</div>
<div class="d-grid">Grid</div>

<!-- Responsive -->
<div class="d-none d-md-block">Oculto en móvil, visible en md+</div>
<div class="d-block d-md-none">Visible en móvil, oculto en md+</div>
```

### Flexbox

```html
<!-- Flex container -->
<div class="d-flex">Flex container</div>

<!-- Dirección -->
<div class="d-flex flex-row">Fila</div>
<div class="d-flex flex-row-reverse">Fila inversa</div>
<div class="d-flex flex-column">Columna</div>
<div class="d-flex flex-column-reverse">Columna inversa</div>

<!-- Justify content -->
<div class="d-flex justify-content-start">Inicio</div>
<div class="d-flex justify-content-end">Final</div>
<div class="d-flex justify-content-center">Centro</div>
<div class="d-flex justify-content-between">Between</div>
<div class="d-flex justify-content-around">Around</div>
<div class="d-flex justify-content-evenly">Evenly</div>

<!-- Align items -->
<div class="d-flex align-items-start">Inicio</div>
<div class="d-flex align-items-end">Final</div>
<div class="d-flex align-items-center">Centro</div>
<div class="d-flex align-items-baseline">Baseline</div>
<div class="d-flex align-items-stretch">Stretch</div>

<!-- Wrap -->
<div class="d-flex flex-wrap">Wrap</div>
<div class="d-flex flex-wrap-reverse">Wrap reverse</div>
<div class="d-flex flex-nowrap">No wrap</div>

<!-- Gap -->
<div class="d-flex gap-1">Gap 1</div>
<div class="d-flex gap-2">Gap 2</div>
<div class="d-flex gap-3">Gap 3</div>

<!-- Flex grow/shrink -->
<div class="flex-grow-1">Grow</div>
<div class="flex-shrink-1">Shrink</div>
```

### Sizing

```html
<!-- Width -->
<div class="w-25">Width 25%</div>
<div class="w-50">Width 50%</div>
<div class="w-75">Width 75%</div>
<div class="w-100">Width 100%</div>
<div class="w-auto">Width auto</div>

<!-- Max width -->
<div class="mw-100">Max width 100%</div>

<!-- Height -->
<div class="h-25">Height 25%</div>
<div class="h-50">Height 50%</div>
<div class="h-75">Height 75%</div>
<div class="h-100">Height 100%</div>
<div class="h-auto">Height auto</div>

<!-- Viewport -->
<div class="vw-100">Width 100vw</div>
<div class="vh-100">Height 100vh</div>
```

### Bordes

```html
<!-- Agregar bordes -->
<div class="border">Todos los bordes</div>
<div class="border-top">Borde superior</div>
<div class="border-end">Borde derecho</div>
<div class="border-bottom">Borde inferior</div>
<div class="border-start">Borde izquierdo</div>

<!-- Quitar bordes -->
<div class="border-0">Sin bordes</div>

<!-- Colores de borde -->
<div class="border border-primary">Border primary</div>
<div class="border border-danger">Border danger</div>

<!-- Border radius -->
<div class="rounded">Redondeado</div>
<div class="rounded-top">Redondeado arriba</div>
<div class="rounded-end">Redondeado derecha</div>
<div class="rounded-bottom">Redondeado abajo</div>
<div class="rounded-start">Redondeado izquierda</div>
<div class="rounded-circle">Círculo</div>
<div class="rounded-pill">Píldora</div>

<!-- Tamaños de border radius -->
<div class="rounded-0">Sin redondeo</div>
<div class="rounded-1">Redondeo 1</div>
<div class="rounded-2">Redondeo 2</div>
<div class="rounded-3">Redondeo 3</div>
```

### Sombras

```html
<div class="shadow-none">Sin sombra</div>
<div class="shadow-sm">Sombra pequeña</div>
<div class="shadow">Sombra normal</div>
<div class="shadow-lg">Sombra grande</div>
```

### Posición

```html
<div class="position-static">Static</div>
<div class="position-relative">Relative</div>
<div class="position-absolute">Absolute</div>
<div class="position-fixed">Fixed</div>
<div class="position-sticky">Sticky</div>

<!-- Positioning -->
<div class="position-absolute top-0 start-0">Top-Left</div>
<div class="position-absolute top-0 end-0">Top-Right</div>
<div class="position-absolute bottom-0 start-0">Bottom-Left</div>
<div class="position-absolute bottom-0 end-0">Bottom-Right</div>

<!-- Centrado -->
<div class="position-absolute top-50 start-50 translate-middle">
  Centrado
</div>
```

### Overflow

```html
<div class="overflow-auto">Auto</div>
<div class="overflow-hidden">Hidden</div>
<div class="overflow-visible">Visible</div>
<div class="overflow-scroll">Scroll</div>
```

### Visibilidad

```html
<div class="visible">Visible</div>
<div class="invisible">Invisible (ocupa espacio)</div>

<!-- Visually hidden (accesible para lectores de pantalla) -->
<span class="visually-hidden">Solo para lectores de pantalla</span>
```

---

## Responsive Design

### Breakpoints Responsive

```html
<!-- Mostrar/ocultar según breakpoint -->
<div class="d-none d-sm-block">Visible desde SM</div>
<div class="d-block d-md-none">Visible solo en XS y SM</div>

<!-- Grid responsive -->
<div class="col-12 col-sm-6 col-md-4 col-lg-3">
  Responsive grid
</div>

<!-- Texto responsive -->
<p class="text-center text-md-start">
  Centrado en móvil, alineado a la izquierda en MD+
</p>

<!-- Margin/Padding responsive -->
<div class="mt-3 mt-md-4 mt-lg-5">
  Margin top responsive
</div>
```

### Utilidades Responsive

| Clase | XS | SM | MD | LG | XL | XXL |
|-------|----|----|----|----|----|----|
| `.col-` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `.col-sm-` | | ✅ | ✅ | ✅ | ✅ | ✅ |
| `.col-md-` | | | ✅ | ✅ | ✅ | ✅ |
| `.col-lg-` | | | | ✅ | ✅ | ✅ |
| `.col-xl-` | | | | | ✅ | ✅ |
| `.col-xxl-` | | | | | | ✅ |

---

## Personalización

### Variables CSS (Custom Properties)

```html
<style>
  :root {
    --bs-primary: #0d6efd;
    --bs-secondary: #6c757d;
    --bs-success: #198754;
    /* etc. */
  }
  
  /* Usar variables */
  .mi-elemento {
    background-color: var(--bs-primary);
  }
</style>
```

### Sass Variables

```scss
// custom.scss

// Cambiar colores primarios
$primary: #0074d9;
$secondary: #ff851b;
$success: #2ecc40;
$danger: #ff4136;

// Cambiar fuentes
$font-family-base: 'Roboto', sans-serif;

// Cambiar espaciado
$spacer: 1rem;

// Cambiar breakpoints
$grid-breakpoints: (
  xs: 0,
  sm: 576px,
  md: 768px,
  lg: 992px,
  xl: 1200px,
  xxl: 1400px
);

// Importar Bootstrap
@import "bootstrap/scss/bootstrap";
```

### Personalizar Componentes

```scss
// Personalizar botones
$btn-padding-y: 0.5rem;
$btn-padding-x: 1rem;
$btn-border-radius: 0.25rem;

// Personalizar cards
$card-border-radius: 0.5rem;
$card-spacer-y: 1.5rem;

@import "bootstrap/scss/bootstrap";
```

---

## JavaScript y Plugins

### Inicializar Componentes

```javascript
// Tooltips
const tooltipTriggerList = document.querySelectorAll('[data-bs-toggle="tooltip"]')
const tooltipList = [...tooltipTriggerList].map(tooltipTriggerEl => new bootstrap.Tooltip(tooltipTriggerEl))

// Popovers
const popoverTriggerList = document.querySelectorAll('[data-bs-toggle="popover"]')
const popoverList = [...popoverTriggerList].map(popoverTriggerEl => new bootstrap.Popover(popoverTriggerEl))

// Toast
const toastElList = document.querySelectorAll('.toast')
const toastList = [...toastElList].map(toastEl => new bootstrap.Toast(toastEl))
```

### Usar Componentes Programáticamente

```javascript
// Modal
const myModal = new bootstrap.Modal(document.getElementById('myModal'))
myModal.show()
myModal.hide()

// Toast
const myToast = bootstrap.Toast.getOrCreateInstance(document.getElementById('myToast'))
myToast.show()

// Collapse
const myCollapse = new bootstrap.Collapse(document.getElementById('myCollapse'))
myCollapse.toggle()

// Dropdown
const myDropdown = new bootstrap.Dropdown(document.getElementById('myDropdown'))
myDropdown.show()
```

### Event Listeners

```javascript
// Modal events
const myModalEl = document.getElementById('myModal')
myModalEl.addEventListener('shown.bs.modal', event => {
  console.log('Modal mostrado')
})

myModalEl.addEventListener('hidden.bs.modal', event => {
  console.log('Modal ocultado')
})

// Carousel events
const myCarousel = document.getElementById('myCarousel')
myCarousel.addEventListener('slide.bs.carousel', event => {
  console.log('Carousel deslizándose')
})
```

---

## Buenas Prácticas

### 1. Usar Clases Semánticas

```html
<!-- ✅ Bueno -->
<button class="btn btn-primary">Submit</button>

<!-- ❌ Evitar estilos inline innecesarios -->
<button class="btn" style="background: blue;">Submit</button>
```

### 2. Mobile-First

```html
<!-- ✅ Correcto: Diseño móvil primero -->
<div class="col-12 col-md-6 col-lg-4">
  Content
</div>

<!-- ❌ Evitar: Desktop primero -->
<div class="col-lg-4 col-md-6 col-12">
  Content
</div>
```

### 3. No Mezclar Sistemas de Grid

```html
<!-- ❌ Evitar mezclar con otros frameworks -->
<div class="container">
  <div class="row">
    <div class="col-md-6 flex"><!-- Mezcla Bootstrap con Tailwind -->
    </div>
  </div>
</div>
```

### 4. Aprovechar Utilidades

```html
<!-- ✅ Usar utilidades de Bootstrap -->
<div class="mt-3 mb-4 text-center">
  Content
</div>

<!-- ❌ No reinventar la rueda -->
<div style="margin-top: 1rem; margin-bottom: 1.5rem; text-align: center;">
  Content
</div>
```

### 5. Personalizar con Sass

```scss
// ✅ Bueno: Personalizar variables
$primary: #007bff;
@import "bootstrap/scss/bootstrap";

// ❌ Evitar: Sobrescribir con CSS después
.btn-primary {
  background-color: #007bff !important;
}
```

---

## 📖 Recursos Adicionales

- **Documentación oficial**: https://getbootstrap.com/docs/
- **Bootstrap Icons**: https://icons.getbootstrap.com/
- **Examples**: https://getbootstrap.com/docs/5.3/examples/
- **Themes**: https://themes.getbootstrap.com/

---

## 🎯 Consejos Finales

1. **Lee la documentación**: Es completa y con ejemplos
2. **Usa el sistema de grid**: Es muy poderoso
3. **Personaliza con Sass**: No uses Bootstrap tal cual
4. **Optimiza el bundle**: Solo importa lo que necesitas
5. **Accesibilidad**: Bootstrap incluye buenas prácticas ARIA
6. **No abuses de !important**: Usa especificidad CSS correctamente
7. **Combina con JavaScript**: Los componentes son más potentes
8. **Mobile-first siempre**: Diseña para móvil primero