# Tailwind CSS

Última edición: 24 de enero de 2026 19:06

# Tailwind CSS - Guía Rápida y Chuleta de Referencia ⚡

## 🚀 Setup Rápido

```bash
# Con Vite + React
npm create vite@latest mi-app -- --template react
cd mi-app
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

```

**tailwind.config.js:**

```jsx
export default {
  content: ["./index.html", "./src/**/*.{js,jsx,ts,tsx}"],
  theme: { extend: {} },
  plugins: [],
}

```

**src/index.css:**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

```

---

## 📏 Sistema de Escala

| Clase | Valor | Rem | px |
| --- | --- | --- | --- |
| `0` | 0 | 0rem | 0px |
| `px` | 1px | - | 1px |
| `0.5` | 0.125rem | 0.125rem | 2px |
| `1` | 0.25rem | 0.25rem | 4px |
| `2` | 0.5rem | 0.5rem | 8px |
| `3` | 0.75rem | 0.75rem | 12px |
| `4` | 1rem | 1rem | 16px |
| `5` | 1.25rem | 1.25rem | 20px |
| `6` | 1.5rem | 1.5rem | 24px |
| `8` | 2rem | 2rem | 32px |
| `10` | 2.5rem | 2.5rem | 40px |
| `12` | 3rem | 3rem | 48px |
| `16` | 4rem | 4rem | 64px |
| `20` | 5rem | 5rem | 80px |
| `24` | 6rem | 6rem | 96px |

---

## 📦 Layout

```html
<!-- Display -->
block inline-block inline flex grid hidden

<!-- Position -->
static relative absolute fixed sticky

<!-- Top/Right/Bottom/Left -->
top-0 right-0 bottom-0 left-0
inset-0  <!-- todos los lados -->
inset-x-0  <!-- left/right -->
inset-y-0  <!-- top/bottom -->

<!-- Z-Index -->
z-0 z-10 z-20 z-30 z-40 z-50 z-auto

<!-- Overflow -->
overflow-auto overflow-hidden overflow-visible overflow-scroll
overflow-x-auto overflow-y-scroll

```

---

## 📐 Sizing

```html
<!-- Width -->
w-0 w-px w-1 w-full w-screen w-auto w-fit
w-1/2 w-1/3 w-2/3 w-1/4 w-3/4
max-w-xs max-w-sm max-w-md max-w-lg max-w-xl
max-w-2xl max-w-full
min-w-0 min-w-full

<!-- Height -->
h-0 h-px h-full h-screen h-auto
max-h-screen min-h-screen min-h-full

<!-- Valores exactos -->
w-[137px] h-[calc(100vh-64px)]

```

---

## 📝 Tipografía

```html
<!-- Tamaño -->
text-xs text-sm text-base text-lg text-xl
text-2xl text-3xl text-4xl text-5xl text-6xl
text-7xl text-8xl text-9xl

<!-- Peso -->
font-thin font-light font-normal font-medium
font-semibold font-bold font-extrabold font-black

<!-- Alineación -->
text-left text-center text-right text-justify

<!-- Color -->
text-gray-500 text-blue-500 text-red-600
text-white text-black

<!-- Transform -->
uppercase lowercase capitalize normal-case

<!-- Decoración -->
underline line-through no-underline

<!-- Line height -->
leading-none leading-tight leading-normal leading-relaxed leading-loose

<!-- Letter spacing -->
tracking-tighter tracking-tight tracking-normal
tracking-wide tracking-wider tracking-widest

<!-- Truncar -->
truncate  <!-- 1 línea -->
line-clamp-2 line-clamp-3  <!-- múltiples líneas -->

```

---

## 🎨 Colores

```html
<!-- Escala: 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950 -->

<!-- Texto -->
text-gray-500 text-blue-500 text-red-500 text-green-500
text-yellow-500 text-purple-500 text-pink-500 text-indigo-500

<!-- Background -->
bg-white bg-gray-100 bg-blue-500 bg-red-600
bg-transparent

<!-- Opacidad -->
bg-blue-500/50  <!-- 50% opacidad -->
bg-blue-500/75  <!-- 75% opacidad -->
opacity-0 opacity-50 opacity-100

<!-- Gradientes -->
bg-gradient-to-r from-blue-500 to-purple-500
bg-gradient-to-b from-red-500 via-yellow-500 to-green-500
<!-- Direcciones: to-t to-b to-l to-r to-tl to-tr to-bl to-br -->

<!-- Valores exactos -->
bg-[#1da1f2] text-[#333333]

```

---

## 📏 Espaciado

```html
<!-- Padding -->
p-0 p-1 p-2 p-4 p-6 p-8 p-12
px-4  <!-- horizontal -->
py-4  <!-- vertical -->
pt-4 pr-4 pb-4 pl-4  <!-- individual -->

<!-- Margin -->
m-0 m-1 m-2 m-4 m-6 m-8 m-12
mx-4  <!-- horizontal -->
my-4  <!-- vertical -->
mt-4 mr-4 mb-4 ml-4  <!-- individual -->
mx-auto  <!-- centrar -->

<!-- Margin negativo -->
-m-4 -mt-2 -ml-4

<!-- Space between -->
space-x-4  <!-- horizontal -->
space-y-4  <!-- vertical -->

```

---

## 🔲 Bordes

```html
<!-- Ancho -->
border border-0 border-2 border-4 border-8
border-t border-r border-b border-l

<!-- Color -->
border-gray-300 border-blue-500

<!-- Estilo -->
border-solid border-dashed border-dotted border-none

<!-- Border radius -->
rounded-none rounded-sm rounded rounded-md rounded-lg
rounded-xl rounded-2xl rounded-3xl rounded-full
rounded-t-lg rounded-r-lg rounded-b-lg rounded-l-lg

<!-- Outline -->
outline outline-2 outline-blue-500 outline-dashed
outline-offset-2

```

---

## 💫 Sombras

```html
<!-- Box shadow -->
shadow-sm shadow shadow-md shadow-lg shadow-xl shadow-2xl
shadow-inner shadow-none

<!-- Con color -->
shadow-lg shadow-blue-500/50

<!-- Drop shadow (para imágenes/SVG) -->
drop-shadow-sm drop-shadow drop-shadow-md
drop-shadow-lg drop-shadow-xl drop-shadow-2xl

```

---

## 🔄 Flexbox

```html
<!-- Contenedor flex -->
flex inline-flex

<!-- Dirección -->
flex-row flex-row-reverse flex-col flex-col-reverse

<!-- Justify (eje principal) -->
justify-start justify-end justify-center
justify-between justify-around justify-evenly

<!-- Align items (eje transversal) -->
items-start items-end items-center items-baseline items-stretch

<!-- Align self -->
self-auto self-start self-end self-center self-stretch

<!-- Wrap -->
flex-wrap flex-wrap-reverse flex-nowrap

<!-- Grow/Shrink -->
flex-1 flex-auto flex-initial flex-none
grow shrink shrink-0

<!-- Gap -->
gap-0 gap-1 gap-2 gap-4 gap-6 gap-8
gap-x-4 gap-y-4

<!-- Centrado perfecto -->
<div class="flex justify-center items-center h-screen">
  Centrado
</div>

```

---

## 📊 Grid

```html
<!-- Contenedor grid -->
grid inline-grid

<!-- Columnas -->
grid-cols-1 grid-cols-2 grid-cols-3 grid-cols-4
grid-cols-5 grid-cols-6 grid-cols-12

<!-- Filas -->
grid-rows-1 grid-rows-2 grid-rows-3 grid-rows-4

<!-- Column span -->
col-span-1 col-span-2 col-span-3 col-span-full

<!-- Row span -->
row-span-1 row-span-2 row-span-3 row-span-full

<!-- Gap -->
gap-0 gap-1 gap-2 gap-4 gap-6 gap-8
gap-x-4 gap-y-4

<!-- Grid flow -->
grid-flow-row grid-flow-col

<!-- Ejemplo responsive -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  <div>Item</div>
</div>

```

---

## 📱 Responsive

```html
<!-- Breakpoints -->
sm:   <!-- ≥640px -->
md:   <!-- ≥768px -->
lg:   <!-- ≥1024px -->
xl:   <!-- ≥1280px -->
2xl:  <!-- ≥1536px -->

<!-- Mobile-first -->
<div class="text-sm md:text-base lg:text-lg">
  Texto responsive
</div>

<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
  Grid responsive
</div>

<!-- Ocultar/Mostrar -->
<div class="hidden lg:block">Solo desktop</div>
<div class="block lg:hidden">Solo móvil</div>

<!-- Container -->
container  <!-- max-width responsive automático -->
<div class="container mx-auto px-4">Contenido</div>

```

---

## 🎭 Estados Interactivos

```html
<!-- Hover -->
hover:bg-blue-600 hover:text-white hover:scale-105
hover:shadow-lg hover:underline

<!-- Focus -->
focus:outline-none focus:ring-2 focus:ring-blue-500
focus:border-blue-500

<!-- Active -->
active:bg-blue-800 active:scale-95

<!-- Disabled -->
disabled:opacity-50 disabled:cursor-not-allowed

<!-- Group hover (padre) -->
<div class="group">
  <div class="group-hover:text-blue-500">Cambia</div>
</div>

<!-- Peer (hermano) -->
<input type="checkbox" class="peer" />
<label class="peer-checked:text-blue-500">Label</label>

<!-- Combinación -->
<button class="
  bg-blue-500 text-white
  hover:bg-blue-600
  active:bg-blue-700
  focus:ring-2 focus:ring-blue-300
  disabled:bg-gray-400
  transition
">
  Botón completo
</button>

```

---

## ✨ Transiciones y Animaciones

```html
<!-- Transition -->
transition  <!-- todas las propiedades -->
transition-colors transition-opacity transition-shadow
transition-transform transition-all

<!-- Duración -->
duration-75 duration-100 duration-150 duration-200
duration-300 duration-500 duration-700 duration-1000

<!-- Timing -->
ease-linear ease-in ease-out ease-in-out

<!-- Delay -->
delay-75 delay-100 delay-150 delay-200

<!-- Transform -->
scale-0 scale-50 scale-75 scale-90 scale-95 scale-100
scale-105 scale-110 scale-125 scale-150

rotate-0 rotate-45 rotate-90 rotate-180 -rotate-45

translate-x-4 -translate-x-4 translate-y-4 -translate-y-4

skew-x-12 skew-y-12

<!-- Animaciones predef -->
animate-spin animate-ping animate-pulse animate-bounce

<!-- Ejemplos -->
<button class="
  transform transition duration-200
  hover:scale-105 hover:shadow-lg
  active:scale-95
">
  Hover me
</button>

<div class="animate-spin h-8 w-8 border-4 border-blue-500
            border-t-transparent rounded-full">
</div>

```

---

## 🖼️ Backgrounds

```html
<!-- Image -->
bg-[url('/img/hero.jpg')]

<!-- Size -->
bg-cover bg-contain bg-auto

<!-- Position -->
bg-center bg-top bg-bottom bg-left bg-right

<!-- Repeat -->
bg-repeat bg-no-repeat bg-repeat-x bg-repeat-y

<!-- Attachment -->
bg-fixed bg-local bg-scroll

<!-- Ejemplo -->
<div class="
  bg-[url('/hero.jpg')]
  bg-cover bg-center bg-no-repeat
  h-screen
">
  Hero section
</div>

```

---

## 🎯 Patrones Comunes

### Botón

```html
<button class="
  px-4 py-2
  bg-blue-500 text-white
  rounded-lg
  hover:bg-blue-600
  active:bg-blue-700
  focus:outline-none focus:ring-2 focus:ring-blue-300
  transition duration-200
">
  Button
</button>

```

### Card

```html
<div class="
  bg-white
  rounded-lg shadow-md
  p-6
  hover:shadow-xl
  transition duration-300
">
  Card content
</div>

```

### Input

```html
<input
  type="text"
  class="
    w-full px-4 py-2
    border border-gray-300 rounded-lg
    focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent
  "
  placeholder="Enter text"
/>

```

### Navbar

```html
<nav class="bg-white shadow-lg">
  <div class="container mx-auto px-4">
    <div class="flex justify-between items-center h-16">
      <div class="text-xl font-bold">Logo</div>
      <div class="hidden md:flex space-x-8">
        <a href="#" class="text-gray-700 hover:text-blue-500">Home</a>
        <a href="#" class="text-gray-700 hover:text-blue-500">About</a>
      </div>
    </div>
  </div>
</nav>

```

### Modal Overlay

```html
<div class="
  fixed inset-0
  bg-black/50
  flex items-center justify-center
  z-50
">
  <div class="
    bg-white
    rounded-lg shadow-xl
    p-6
    max-w-md w-full
  ">
    Modal content
  </div>
</div>

```

### Centrar Absoluto

```html
<div class="
  absolute
  top-1/2 left-1/2
  -translate-x-1/2 -translate-y-1/2
">
  Centrado
</div>

```

### Grid Dashboard

```html
<div class="grid grid-cols-12 gap-4 p-4">
  <!-- Header -->
  <header class="col-span-12 bg-blue-500 text-white p-4">
    Header
  </header>

  <!-- Sidebar -->
  <aside class="col-span-3 bg-gray-100 p-4">
    Sidebar
  </aside>

  <!-- Main -->
  <main class="col-span-9 bg-white p-6">
    Main content
  </main>
</div>

```

### Hero Section

```html
<section class="
  relative
  bg-gradient-to-r from-blue-500 to-purple-600
  text-white
  py-20
">
  <div class="container mx-auto px-4 text-center">
    <h1 class="text-5xl font-bold mb-4">
      Welcome
    </h1>
    <p class="text-xl mb-8">
      Subtitle here
    </p>
    <button class="
      px-8 py-3
      bg-white text-blue-500
      rounded-full
      font-semibold
      hover:bg-gray-100
      transition
    ">
      Get Started
    </button>
  </div>
</section>

```

---

## 🔧 Personalización

### Valores Arbitrarios

```html
<div class="w-[137px]">Ancho exacto</div>
<div class="h-[calc(100vh-64px)]">Alto calculado</div>
<div class="bg-[#1da1f2]">Color exacto</div>
<div class="text-[14px]">Tamaño exacto</div>
<div class="top-[117px]">Posición exacta</div>
<div class="grid-cols-[200px_1fr_1fr]">Grid custom</div>

```

### tailwind.config.js

```jsx
export default {
  theme: {
    extend: {
      colors: {
        'brand': '#3490dc',
        'primary': {
          50: '#f0f9ff',
          500: '#0ea5e9',
          900: '#0c4a6e',
        },
      },
      fontFamily: {
        'sans': ['Inter', 'sans-serif'],
      },
      spacing: {
        '128': '32rem',
      },
      animation: {
        'fade-in': 'fadeIn 0.5s ease-in',
      },
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
      },
    },
  },
}

```

---

## 🧩 Componentes con @apply

```css
/* styles.css */
@layer components {
  .btn {
    @apply px-4 py-2 rounded font-semibold transition;
  }

  .btn-primary {
    @apply btn bg-blue-500 text-white hover:bg-blue-600;
  }

  .card {
    @apply bg-white rounded-lg shadow-md p-6;
  }
}

```

```html
<!-- Uso -->
<button class="btn-primary">Button</button>
<div class="card">Content</div>

```

---

## 💡 Tips Útiles

### Dark Mode

```html
<!-- Activar en config -->
module.exports = {
  darkMode: 'class', // o 'media'
}

<!-- Uso -->
<div class="bg-white dark:bg-gray-800 text-black dark:text-white">
  Contenido
</div>

```

### Ordenar Clases (Prettier)

```bash
npm install -D prettier prettier-plugin-tailwindcss

```

### IntelliSense (VS Code)

```
Extensión: Tailwind CSS IntelliSense

```

### Dividir Clases Largas (React)

```jsx
const buttonClasses = `
  px-4 py-2
  bg-blue-500 text-white
  rounded-lg
  hover:bg-blue-600
  transition duration-200
`;

<button className={buttonClasses}>Button</button>

```

### Clases Condicionales (React)

```jsx
<div className={`
  base-class
  ${isActive ? 'bg-blue-500' : 'bg-gray-500'}
  ${isLarge ? 'text-xl' : 'text-sm'}
`}>
  Content
</div>

// O con librería clsx
import clsx from 'clsx';

<div className={clsx(
  'base-class',
  isActive && 'bg-blue-500',
  isLarge && 'text-xl'
)}>

```

---

## 🚨 Errores Comunes

### 1. Clases dinámicas no funcionan

```jsx
// ❌ Mal (no funciona con purge)
<div className={`text-${color}-500`}>

// ✅ Bien
<div className={color === 'blue' ? 'text-blue-500' : 'text-red-500'}>

```

### 2. No agregar archivos al content

```jsx
// tailwind.config.js
content: [
  "./index.html",
  "./src/**/*.{js,jsx,ts,tsx}", // ¡Importante!
]

```

### 3. Olvidar importar CSS

```jsx
// main.jsx o App.jsx
import './index.css' // ¡Necesario!

```

### 4. No reiniciar servidor después de config

```bash
# Detener y reiniciar después de cambiar tailwind.config.js
npm run dev

```

---

## ✅ Checklist

- [ ]  Tailwind instalado y configurado
- [ ]  `@tailwind` directives en CSS principal
- [ ]  Archivos en `content` del config
- [ ]  IntelliSense instalado
- [ ]  Mobile-first approach
- [ ]  Componentes para clases repetidas
- [ ]  Usar `@apply` para estilos reutilizables
- [ ]  Optimización automática en producción

---

## 📚 Recursos

- **Docs**: https://tailwindcss.com/docs
- **Playground**: https://play.tailwindcss.com/
- **Cheatsheet**: https://nerdcave.com/tailwind-cheat-sheet
- **Components**: https://tailwindui.com/
- **Headless UI**: https://headlessui.com/

---

**🎨 ¡Practica y construye interfaces hermosas con Tailwind!**