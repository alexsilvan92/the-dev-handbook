# Bootstrap - Guía Rápida y Chuleta de Referencia ⚡

## 🚀 Setup Rápido

### CDN
```html
<!-- CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- JS Bundle -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
```

### npm
```bash
npm install bootstrap
```

```jsx
// React
import 'bootstrap/dist/css/bootstrap.min.css';
```

---

## 📏 Breakpoints

| Breakpoint | Class | Width |
|------------|-------|-------|
| Extra small | (ninguno) | <576px |
| Small | `sm` | ≥576px |
| Medium | `md` | ≥768px |
| Large | `lg` | ≥992px |
| Extra large | `xl` | ≥1200px |
| Extra extra large | `xxl` | ≥1400px |

---

## 🔲 Sistema de Grid

```html
<!-- Container -->
<div class="container">12 columnas max-width responsive</div>
<div class="container-fluid">100% width</div>

<!-- Grid básico -->
<div class="row">
  <div class="col">Auto</div>
  <div class="col">Auto</div>
  <div class="col">Auto</div>
</div>

<!-- Columnas específicas (de 12) -->
<div class="row">
  <div class="col-4">4 columnas</div>
  <div class="col-8">8 columnas</div>
</div>

<!-- Responsive -->
<div class="row">
  <div class="col-12 col-md-6 col-lg-4">Responsive</div>
</div>

<!-- Offset -->
<div class="col-6 offset-3">Centrado con offset</div>

<!-- Gutters -->
<div class="row g-0">Sin espaciado</div>
<div class="row g-3">Gutter 3</div>
<div class="row gx-5 gy-3">Horizontal 5, Vertical 3</div>

<!-- Alineación -->
<div class="row align-items-start">Arriba</div>
<div class="row align-items-center">Centro</div>
<div class="row align-items-end">Abajo</div>
<div class="row justify-content-center">Centrado horizontal</div>
```

---

## 📝 Tipografía

```html
<!-- Headings -->
<h1> a <h6> o <p class="h1"> a <p class="h6">

<!-- Display headings -->
<h1 class="display-1">Display 1</h1>
<h1 class="display-6">Display 6</h1>

<!-- Lead -->
<p class="lead">Texto destacado</p>

<!-- Font sizes -->
<p class="fs-1">FS 1 (más grande)</p>
<p class="fs-6">FS 6 (más pequeño)</p>

<!-- Font weight -->
<p class="fw-bold">Negrita</p>
<p class="fw-normal">Normal</p>
<p class="fw-light">Ligera</p>

<!-- Alineación -->
<p class="text-start">Izquierda</p>
<p class="text-center">Centro</p>
<p class="text-end">Derecha</p>

<!-- Transform -->
<p class="text-lowercase">minúsculas</p>
<p class="text-uppercase">MAYÚSCULAS</p>
<p class="text-capitalize">Primera Mayúscula</p>

<!-- Decoración -->
<p class="text-decoration-none">Sin decoración</p>
<p class="text-decoration-underline">Subrayado</p>
<p class="text-decoration-line-through">Tachado</p>

<!-- Truncar -->
<p class="text-truncate">Texto truncado...</p>
```

---

## 🎨 Colores

```html
<!-- Texto -->
text-primary text-secondary text-success text-danger
text-warning text-info text-light text-dark
text-muted text-white text-body

<!-- Background -->
bg-primary bg-secondary bg-success bg-danger
bg-warning bg-info bg-light bg-dark bg-white

<!-- Con opacidad -->
<div class="bg-primary bg-opacity-75">75%</div>
<div class="bg-primary bg-opacity-50">50%</div>
<div class="bg-primary bg-opacity-25">25%</div>

<!-- Gradiente -->
<div class="bg-primary bg-gradient">Gradiente</div>
```

---

## 📏 Espaciado

```html
<!-- Sintaxis: {propiedad}{lado}-{tamaño} -->
<!-- Propiedades: m (margin), p (padding) -->
<!-- Lados: t b s e x y (o ninguno para todos) -->
<!-- Tamaños: 0 1 2 3 4 5 auto -->

<!-- Margin -->
m-0 m-1 m-2 m-3 m-4 m-5
mt-3 mb-3 ms-3 me-3
mx-3 my-3
mx-auto  <!-- centrar -->

<!-- Padding -->
p-0 p-1 p-2 p-3 p-4 p-5
pt-3 pb-3 ps-3 pe-3
px-3 py-3

<!-- Responsive -->
<div class="mt-3 mt-md-4 mt-lg-5">Margin responsive</div>

<!-- Margin negativo -->
<div class="mt-n3">Margin negativo</div>
```

---

## 🔘 Botones

```html
<!-- Estilos -->
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-success">Success</button>
<button class="btn btn-danger">Danger</button>
<button class="btn btn-warning">Warning</button>
<button class="btn btn-info">Info</button>
<button class="btn btn-light">Light</button>
<button class="btn btn-dark">Dark</button>
<button class="btn btn-link">Link</button>

<!-- Outline -->
<button class="btn btn-outline-primary">Outline</button>

<!-- Tamaños -->
<button class="btn btn-primary btn-lg">Large</button>
<button class="btn btn-primary">Normal</button>
<button class="btn btn-primary btn-sm">Small</button>

<!-- Estados -->
<button class="btn btn-primary active">Activo</button>
<button class="btn btn-primary" disabled>Deshabilitado</button>

<!-- Block (full width) -->
<div class="d-grid">
  <button class="btn btn-primary">Block</button>
</div>
```

---

## 🃏 Cards

```html
<!-- Card básica -->
<div class="card" style="width: 18rem;">
  <img src="..." class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Título</h5>
    <p class="card-text">Contenido</p>
    <a href="#" class="btn btn-primary">Button</a>
  </div>
</div>

<!-- Con header y footer -->
<div class="card">
  <div class="card-header">Header</div>
  <div class="card-body">Body</div>
  <div class="card-footer">Footer</div>
</div>

<!-- Colores -->
<div class="card text-white bg-primary">...</div>
<div class="card border-primary">...</div>
```

---

## 🚨 Alerts

```html
<div class="alert alert-primary">Primary alert</div>
<div class="alert alert-success">Success alert</div>
<div class="alert alert-danger">Danger alert</div>

<!-- Dismissible -->
<div class="alert alert-warning alert-dismissible fade show">
  Alerta cerrable
  <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
</div>

<!-- Con contenido -->
<div class="alert alert-info">
  <h4 class="alert-heading">Título</h4>
  <p>Contenido...</p>
  <hr>
  <p class="mb-0">Más info</p>
</div>
```

---

## 🏷️ Badges

```html
<span class="badge bg-primary">Primary</span>
<span class="badge bg-secondary">Secondary</span>
<span class="badge bg-success">Success</span>

<!-- Pill -->
<span class="badge rounded-pill bg-primary">Pill</span>

<!-- En botón -->
<button class="btn btn-primary">
  Notificaciones <span class="badge bg-secondary">4</span>
</button>
```

---

## 📋 Formularios

```html
<!-- Input -->
<div class="mb-3">
  <label for="input1" class="form-label">Email</label>
  <input type="email" class="form-control" id="input1">
  <div class="form-text">Texto de ayuda</div>
</div>

<!-- Tamaños -->
<input class="form-control form-control-lg" type="text">
<input class="form-control" type="text">
<input class="form-control form-control-sm" type="text">

<!-- Select -->
<select class="form-select">
  <option selected>Seleccionar...</option>
  <option value="1">Opción 1</option>
  <option value="2">Opción 2</option>
</select>

<!-- Textarea -->
<textarea class="form-control" rows="3"></textarea>

<!-- Checkbox -->
<div class="form-check">
  <input class="form-check-input" type="checkbox" id="check1">
  <label class="form-check-label" for="check1">Checkbox</label>
</div>

<!-- Radio -->
<div class="form-check">
  <input class="form-check-input" type="radio" name="radio" id="radio1">
  <label class="form-check-label" for="radio1">Opción 1</label>
</div>

<!-- Switch -->
<div class="form-check form-switch">
  <input class="form-check-input" type="checkbox" id="switch">
  <label class="form-check-label" for="switch">Switch</label>
</div>

<!-- Input group -->
<div class="input-group">
  <span class="input-group-text">@</span>
  <input type="text" class="form-control" placeholder="Username">
</div>

<!-- Validación -->
<input type="text" class="form-control is-valid">
<input type="text" class="form-control is-invalid">
<div class="invalid-feedback">Error message</div>
```

---

## 🧭 Navbar

```html
<nav class="navbar navbar-expand-lg navbar-light bg-light">
  <div class="container-fluid">
    <a class="navbar-brand" href="#">Brand</a>
    <button class="navbar-toggler" data-bs-toggle="collapse" data-bs-target="#navbarNav">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
      <ul class="navbar-nav">
        <li class="nav-item">
          <a class="nav-link active" href="#">Home</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#">Link</a>
        </li>
      </ul>
    </div>
  </div>
</nav>

<!-- Dark navbar -->
<nav class="navbar navbar-dark bg-dark">...</nav>
```

---

## 📑 Nav Tabs/Pills

```html
<!-- Tabs -->
<ul class="nav nav-tabs">
  <li class="nav-item">
    <a class="nav-link active" href="#">Active</a>
  </li>
  <li class="nav-item">
    <a class="nav-link" href="#">Link</a>
  </li>
</ul>

<!-- Pills -->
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

## 🪟 Modal

```html
<!-- Trigger -->
<button class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#myModal">
  Abrir Modal
</button>

<!-- Modal -->
<div class="modal fade" id="myModal" tabindex="-1">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title">Título</h5>
        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
      </div>
      <div class="modal-body">
        Contenido...
      </div>
      <div class="modal-footer">
        <button class="btn btn-secondary" data-bs-dismiss="modal">Cerrar</button>
        <button class="btn btn-primary">Guardar</button>
      </div>
    </div>
  </div>
</div>

<!-- Tamaños -->
<div class="modal-dialog modal-sm">Small</div>
<div class="modal-dialog modal-lg">Large</div>
<div class="modal-dialog modal-xl">Extra Large</div>

<!-- Centrado -->
<div class="modal-dialog modal-dialog-centered">Centrado</div>
```

---

## 🪗 Accordion

```html
<div class="accordion" id="accordionExample">
  <div class="accordion-item">
    <h2 class="accordion-header">
      <button class="accordion-button" data-bs-toggle="collapse" data-bs-target="#collapseOne">
        Item #1
      </button>
    </h2>
    <div id="collapseOne" class="accordion-collapse collapse show" data-bs-parent="#accordionExample">
      <div class="accordion-body">
        Contenido del item 1
      </div>
    </div>
  </div>
</div>
```

---

## 📜 Dropdown

```html
<div class="dropdown">
  <button class="btn btn-secondary dropdown-toggle" data-bs-toggle="dropdown">
    Dropdown
  </button>
  <ul class="dropdown-menu">
    <li><a class="dropdown-item" href="#">Action</a></li>
    <li><a class="dropdown-item" href="#">Another</a></li>
    <li><hr class="dropdown-divider"></li>
    <li><a class="dropdown-item" href="#">Separated</a></li>
  </ul>
</div>
```

---

## 🎠 Carousel

```html
<div id="carousel" class="carousel slide" data-bs-ride="carousel">
  <div class="carousel-inner">
    <div class="carousel-item active">
      <img src="..." class="d-block w-100" alt="...">
    </div>
    <div class="carousel-item">
      <img src="..." class="d-block w-100" alt="...">
    </div>
  </div>
  <button class="carousel-control-prev" data-bs-target="#carousel" data-bs-slide="prev">
    <span class="carousel-control-prev-icon"></span>
  </button>
  <button class="carousel-control-next" data-bs-target="#carousel" data-bs-slide="next">
    <span class="carousel-control-next-icon"></span>
  </button>
</div>
```

---

## ⏳ Spinner

```html
<!-- Border -->
<div class="spinner-border"></div>
<div class="spinner-border text-primary"></div>

<!-- Grow -->
<div class="spinner-grow"></div>

<!-- Tamaños -->
<div class="spinner-border spinner-border-sm"></div>

<!-- En botón -->
<button class="btn btn-primary" disabled>
  <span class="spinner-border spinner-border-sm"></span>
  Loading...
</button>
```

---

## 📊 Progress

```html
<div class="progress">
  <div class="progress-bar" style="width: 25%"></div>
</div>

<!-- Con label -->
<div class="progress">
  <div class="progress-bar" style="width: 25%">25%</div>
</div>

<!-- Colores -->
<div class="progress">
  <div class="progress-bar bg-success" style="width: 50%"></div>
</div>

<!-- Striped -->
<div class="progress">
  <div class="progress-bar progress-bar-striped" style="width: 75%"></div>
</div>

<!-- Animated -->
<div class="progress">
  <div class="progress-bar progress-bar-striped progress-bar-animated" style="width: 100%"></div>
</div>
```

---

## 🔧 Utilidades

### Display
```html
d-none d-inline d-inline-block d-block
d-flex d-inline-flex d-grid

<!-- Responsive -->
d-none d-md-block  <!-- Oculto en móvil, visible en md+ -->
d-block d-md-none  <!-- Visible en móvil, oculto en md+ -->
```

### Flexbox
```html
<!-- Container -->
d-flex d-inline-flex

<!-- Dirección -->
flex-row flex-row-reverse flex-column flex-column-reverse

<!-- Justify -->
justify-content-start justify-content-end justify-content-center
justify-content-between justify-content-around justify-content-evenly

<!-- Align items -->
align-items-start align-items-end align-items-center
align-items-baseline align-items-stretch

<!-- Wrap -->
flex-wrap flex-wrap-reverse flex-nowrap

<!-- Gap -->
gap-0 gap-1 gap-2 gap-3 gap-4 gap-5

<!-- Grow/Shrink -->
flex-grow-1 flex-shrink-1
```

### Sizing
```html
<!-- Width -->
w-25 w-50 w-75 w-100 w-auto
mw-100  <!-- max-width -->

<!-- Height -->
h-25 h-50 h-75 h-100 h-auto
mh-100  <!-- max-height -->

<!-- Viewport -->
vw-100 vh-100
```

### Bordes
```html
<!-- Agregar -->
border border-top border-end border-bottom border-start

<!-- Quitar -->
border-0

<!-- Colores -->
border-primary border-secondary border-success border-danger

<!-- Radius -->
rounded rounded-top rounded-end rounded-bottom rounded-start
rounded-circle rounded-pill
rounded-0 rounded-1 rounded-2 rounded-3
```

### Sombras
```html
shadow-none shadow-sm shadow shadow-lg
```

### Posición
```html
position-static position-relative position-absolute
position-fixed position-sticky

<!-- Positioning -->
top-0 top-50 top-100
bottom-0 start-0 end-0

<!-- Centrado absoluto -->
<div class="position-absolute top-50 start-50 translate-middle">
  Centrado
</div>
```

### Overflow
```html
overflow-auto overflow-hidden overflow-visible overflow-scroll
```

### Visibilidad
```html
visible invisible
visually-hidden  <!-- accesible para lectores -->
```

---

## 🎯 Patrones Comunes

### Hero Section
```html
<div class="bg-light p-5 rounded-lg">
  <h1 class="display-4">Hola, mundo!</h1>
  <p class="lead">Este es un simple hero unit...</p>
  <hr class="my-4">
  <p>Más información...</p>
  <a class="btn btn-primary btn-lg" href="#" role="button">
    Learn more
  </a>
</div>
```

### Card Grid
```html
<div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
  <div class="col">
    <div class="card h-100">
      <img src="..." class="card-img-top" alt="...">
      <div class="card-body">
        <h5 class="card-title">Card 1</h5>
        <p class="card-text">Contenido</p>
      </div>
    </div>
  </div>
  <!-- Más cards -->
</div>
```

### Centered Container
```html
<div class="container">
  <div class="row justify-content-center">
    <div class="col-md-6">
      Contenido centrado
    </div>
  </div>
</div>
```

### Sticky Footer
```html
<div class="d-flex flex-column min-vh-100">
  <header>Header</header>
  <main class="flex-grow-1">Main content</main>
  <footer class="bg-dark text-white p-3">Footer</footer>
</div>
```

---

## 💡 Tips Útiles

### JavaScript
```javascript
// Inicializar tooltips
const tooltips = document.querySelectorAll('[data-bs-toggle="tooltip"]')
[...tooltips].map(el => new bootstrap.Tooltip(el))

// Inicializar popovers
const popovers = document.querySelectorAll('[data-bs-toggle="popover"]')
[...popovers].map(el => new bootstrap.Popover(el))

// Controlar modal
const modal = new bootstrap.Modal(document.getElementById('myModal'))
modal.show()
modal.hide()

// Event listeners
document.getElementById('myModal').addEventListener('shown.bs.modal', () => {
  console.log('Modal mostrado')
})
```

### Personalización Sass
```scss
// custom.scss
$primary: #007bff;
$secondary: #6c757d;

@import "bootstrap/scss/bootstrap";
```

### React
```jsx
// No necesitas React-Bootstrap, puedes usar Bootstrap vanilla
import 'bootstrap/dist/css/bootstrap.min.css';
import 'bootstrap/dist/js/bootstrap.bundle.min.js';

function MyComponent() {
  return (
    <div className="container">
      <button className="btn btn-primary">Button</button>
    </div>
  );
}
```

---

## 🚨 Errores Comunes

### 1. Olvidar JavaScript
```html
<!-- ❌ Modal no funciona sin el JS -->
<link href="bootstrap.min.css" rel="stylesheet">

<!-- ✅ Incluir el bundle JS -->
<script src="bootstrap.bundle.min.js"></script>
```

### 2. Estructura de grid incorrecta
```html
<!-- ❌ Mal -->
<div class="container">
  <div class="col-6">Content</div>
</div>

<!-- ✅ Bien -->
<div class="container">
  <div class="row">
    <div class="col-6">Content</div>
  </div>
</div>
```

### 3. No inicializar componentes JS
```javascript
// ❌ Tooltips no funcionan sin inicializar
<button data-bs-toggle="tooltip" title="Hi">Hover</button>

// ✅ Inicializar
const tooltips = [...document.querySelectorAll('[data-bs-toggle="tooltip"]')]
tooltips.map(el => new bootstrap.Tooltip(el))
```

---

## ✅ Checklist

- [ ] Bootstrap CSS y JS incluidos
- [ ] Viewport meta tag presente
- [ ] Grid dentro de containers
- [ ] Rows contienen columns
- [ ] Componentes JS inicializados
- [ ] Clases responsive utilizadas
- [ ] Colores temáticos personalizados (si aplica)
- [ ] Accesibilidad (roles ARIA)

---

## 📚 Recursos

- **Docs**: https://getbootstrap.com/docs/
- **Icons**: https://icons.getbootstrap.com/
- **Examples**: https://getbootstrap.com/docs/5.3/examples/
- **Cheatsheet**: https://bootstrap-cheatsheet.themeselection.com/

---

**💪 ¡Construye sitios responsive rápidamente con Bootstrap!**