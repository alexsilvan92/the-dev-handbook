# Tailwind CSS - Guía Completa y Profunda

## 📚 Tabla de Contenidos

1. [Introducción a Tailwind CSS](#introducción-a-tailwind-css)
2. [Instalación y Configuración](#instalación-y-configuración)
3. [Utility-First CSS](#utility-first-css)
4. [Layout y Estructura](#layout-y-estructura)
5. [Tipografía](#tipografía)
6. [Colores y Backgrounds](#colores-y-backgrounds)
7. [Espaciado (Padding y Margin)](#espaciado-padding-y-margin)
8. [Bordes y Sombras](#bordes-y-sombras)
9. [Flexbox](#flexbox)
10. [Grid](#grid)
11. [Responsive Design](#responsive-design)
12. [Estados Interactivos](#estados-interactivos)
13. [Transiciones y Animaciones](#transiciones-y-animaciones)
14. [Personalización](#personalización)
15. [Componentes Reutilizables](#componentes-reutilizables)
16. [Optimización](#optimización)
17. [Buenas Prácticas](#buenas-prácticas)

---

## Introducción a Tailwind CSS

### ¿Qué es Tailwind CSS?

Tailwind CSS es un **framework CSS utility-first** que proporciona clases de utilidad de bajo nivel para construir diseños personalizados sin escribir CSS personalizado.

### Filosofía Utility-First

En lugar de escribir CSS tradicional:

```css
/* CSS tradicional */
.btn-primary {
  background-color: blue;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
}
```

Con Tailwind usas clases de utilidad:

```html
<!-- Tailwind -->
<button class="bg-blue-500 text-white px-4 py-2 rounded">
  Button
</button>
```

### Ventajas de Tailwind

- ✅ **No inventar nombres de clases**: Usa utilidades predefinidas
- ✅ **CSS más pequeño**: Solo incluye lo que usas
- ✅ **Consistencia**: Sistema de diseño integrado
- ✅ **Responsive fácil**: Breakpoints incorporados
- ✅ **Desarrollo rápido**: No cambiar entre archivos
- ✅ **Mantenible**: Todo en el HTML

### Desventajas a Considerar

- ⚠️ HTML más verboso
- ⚠️ Curva de aprendizaje inicial
- ⚠️ Necesita configuración de build

---

## Instalación y Configuración

### Con Vite (Recomendado para React)

```bash
# Crear proyecto React con Vite
npm create vite@latest mi-proyecto -- --template react
cd mi-proyecto

# Instalar Tailwind
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

**tailwind.config.js:**
```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

**src/index.css:**
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### Con Create React App

```bash
npm install -D tailwindcss
npx tailwindcss init
```

Mismo proceso de configuración que con Vite.

### CDN (Solo para Pruebas)

```html
<!-- No recomendado para producción -->
<script src="https://cdn.tailwindcss.com"></script>
```

---

## Utility-First CSS

### Concepto Fundamental

Cada clase hace **una sola cosa**. Combinas clases para crear diseños complejos.

```html
<!-- Cada clase tiene un propósito específico -->
<div class="
  w-full          <!-- width: 100% -->
  max-w-md        <!-- max-width: 28rem -->
  mx-auto         <!-- margin-left/right: auto -->
  p-6             <!-- padding: 1.5rem -->
  bg-white        <!-- background-color: white -->
  rounded-lg      <!-- border-radius: 0.5rem -->
  shadow-lg       <!-- box-shadow: large -->
">
  Contenido
</div>
```

### Sistema de Escala

Tailwind usa una escala numérica consistente:

| Clase | Valor | Rem | Píxeles |
|-------|-------|-----|---------|
| `p-0` | 0 | 0rem | 0px |
| `p-1` | 0.25rem | 0.25rem | 4px |
| `p-2` | 0.5rem | 0.5rem | 8px |
| `p-3` | 0.75rem | 0.75rem | 12px |
| `p-4` | 1rem | 1rem | 16px |
| `p-5` | 1.25rem | 1.25rem | 20px |
| `p-6` | 1.5rem | 1.5rem | 24px |
| `p-8` | 2rem | 2rem | 32px |
| `p-10` | 2.5rem | 2.5rem | 40px |
| `p-12` | 3rem | 3rem | 48px |
| `p-16` | 4rem | 4rem | 64px |
| `p-20` | 5rem | 5rem | 80px |
| `p-24` | 6rem | 6rem | 96px |

---

## Layout y Estructura

### Display

```html
<!-- Display types -->
<div class="block">Block</div>
<div class="inline-block">Inline-block</div>
<div class="inline">Inline</div>
<div class="flex">Flex</div>
<div class="grid">Grid</div>
<div class="hidden">Hidden</div>

<!-- Inline-flex e inline-grid -->
<div class="inline-flex">Inline flex</div>
<div class="inline-grid">Inline grid</div>
```

### Width (Ancho)

```html
<!-- Anchos fijos -->
<div class="w-0">width: 0px</div>
<div class="w-px">width: 1px</div>
<div class="w-1">width: 0.25rem (4px)</div>
<div class="w-64">width: 16rem (256px)</div>
<div class="w-96">width: 24rem (384px)</div>

<!-- Anchos relativos -->
<div class="w-1/2">width: 50%</div>
<div class="w-1/3">width: 33.333%</div>
<div class="w-2/3">width: 66.666%</div>
<div class="w-1/4">width: 25%</div>
<div class="w-3/4">width: 75%</div>

<!-- Anchos especiales -->
<div class="w-full">width: 100%</div>
<div class="w-screen">width: 100vw</div>
<div class="w-auto">width: auto</div>
<div class="w-fit">width: fit-content</div>

<!-- Max/Min width -->
<div class="max-w-xs">max-width: 20rem</div>
<div class="max-w-sm">max-width: 24rem</div>
<div class="max-w-md">max-width: 28rem</div>
<div class="max-w-lg">max-width: 32rem</div>
<div class="max-w-xl">max-width: 36rem</div>
<div class="max-w-2xl">max-width: 42rem</div>
<div class="max-w-full">max-width: 100%</div>

<div class="min-w-0">min-width: 0</div>
<div class="min-w-full">min-width: 100%</div>
```

### Height (Alto)

```html
<!-- Alturas fijas -->
<div class="h-64">height: 16rem</div>
<div class="h-96">height: 24rem</div>

<!-- Alturas relativas -->
<div class="h-full">height: 100%</div>
<div class="h-screen">height: 100vh</div>
<div class="h-auto">height: auto</div>

<!-- Max/Min height -->
<div class="max-h-screen">max-height: 100vh</div>
<div class="min-h-screen">min-height: 100vh</div>
<div class="min-h-full">min-height: 100%</div>
```

### Position

```html
<!-- Position types -->
<div class="static">position: static</div>
<div class="relative">position: relative</div>
<div class="absolute">position: absolute</div>
<div class="fixed">position: fixed</div>
<div class="sticky">position: sticky</div>

<!-- Positioning (con relative/absolute/fixed) -->
<div class="absolute top-0 left-0">Top-left</div>
<div class="absolute top-0 right-0">Top-right</div>
<div class="absolute bottom-0 left-0">Bottom-left</div>
<div class="absolute bottom-0 right-0">Bottom-right</div>

<!-- Centrado absoluto -->
<div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2">
  Centrado
</div>

<!-- Inset (shorthand) -->
<div class="absolute inset-0">top/right/bottom/left: 0</div>
<div class="absolute inset-x-0">left/right: 0</div>
<div class="absolute inset-y-0">top/bottom: 0</div>
```

### Z-Index

```html
<div class="z-0">z-index: 0</div>
<div class="z-10">z-index: 10</div>
<div class="z-20">z-index: 20</div>
<div class="z-30">z-index: 30</div>
<div class="z-40">z-index: 40</div>
<div class="z-50">z-index: 50</div>
<div class="z-auto">z-index: auto</div>
```

### Overflow

```html
<div class="overflow-auto">overflow: auto</div>
<div class="overflow-hidden">overflow: hidden</div>
<div class="overflow-visible">overflow: visible</div>
<div class="overflow-scroll">overflow: scroll</div>

<!-- Overflow por eje -->
<div class="overflow-x-auto">overflow-x: auto</div>
<div class="overflow-y-scroll">overflow-y: scroll</div>
```

---

## Tipografía

### Tamaño de Fuente

```html
<p class="text-xs">font-size: 0.75rem (12px)</p>
<p class="text-sm">font-size: 0.875rem (14px)</p>
<p class="text-base">font-size: 1rem (16px)</p>
<p class="text-lg">font-size: 1.125rem (18px)</p>
<p class="text-xl">font-size: 1.25rem (20px)</p>
<p class="text-2xl">font-size: 1.5rem (24px)</p>
<p class="text-3xl">font-size: 1.875rem (30px)</p>
<p class="text-4xl">font-size: 2.25rem (36px)</p>
<p class="text-5xl">font-size: 3rem (48px)</p>
<p class="text-6xl">font-size: 3.75rem (60px)</p>
<p class="text-7xl">font-size: 4.5rem (72px)</p>
<p class="text-8xl">font-size: 6rem (96px)</p>
<p class="text-9xl">font-size: 8rem (128px)</p>
```

### Peso de Fuente

```html
<p class="font-thin">font-weight: 100</p>
<p class="font-extralight">font-weight: 200</p>
<p class="font-light">font-weight: 300</p>
<p class="font-normal">font-weight: 400</p>
<p class="font-medium">font-weight: 500</p>
<p class="font-semibold">font-weight: 600</p>
<p class="font-bold">font-weight: 700</p>
<p class="font-extrabold">font-weight: 800</p>
<p class="font-black">font-weight: 900</p>
```

### Alineación de Texto

```html
<p class="text-left">Alineado izquierda</p>
<p class="text-center">Centrado</p>
<p class="text-right">Alineado derecha</p>
<p class="text-justify">Justificado</p>
```

### Transformación de Texto

```html
<p class="uppercase">MAYÚSCULAS</p>
<p class="lowercase">minúsculas</p>
<p class="capitalize">Primera Letra Mayúscula</p>
<p class="normal-case">Normal</p>
```

### Decoración de Texto

```html
<p class="underline">Subrayado</p>
<p class="line-through">Tachado</p>
<p class="no-underline">Sin decoración</p>
<p class="overline">Línea superior</p>
```

### Altura de Línea

```html
<p class="leading-none">line-height: 1</p>
<p class="leading-tight">line-height: 1.25</p>
<p class="leading-snug">line-height: 1.375</p>
<p class="leading-normal">line-height: 1.5</p>
<p class="leading-relaxed">line-height: 1.625</p>
<p class="leading-loose">line-height: 2</p>
```

### Espaciado de Letras

```html
<p class="tracking-tighter">letter-spacing: -0.05em</p>
<p class="tracking-tight">letter-spacing: -0.025em</p>
<p class="tracking-normal">letter-spacing: 0</p>
<p class="tracking-wide">letter-spacing: 0.025em</p>
<p class="tracking-wider">letter-spacing: 0.05em</p>
<p class="tracking-widest">letter-spacing: 0.1em</p>
```

### Truncar Texto

```html
<!-- Truncar en una línea -->
<p class="truncate">Texto muy largo que se cortará...</p>

<!-- Múltiples líneas -->
<p class="line-clamp-2">
  Texto que se limitará a 2 líneas y mostrará...
</p>
<p class="line-clamp-3">Limitado a 3 líneas...</p>
```

---

## Colores y Backgrounds

### Colores de Texto

Tailwind tiene una paleta con escalas del 50 al 950:

```html
<!-- Grises -->
<p class="text-gray-50">Gris muy claro</p>
<p class="text-gray-100">Gris claro</p>
<p class="text-gray-500">Gris medio</p>
<p class="text-gray-900">Gris oscuro</p>

<!-- Colores principales -->
<p class="text-red-500">Rojo</p>
<p class="text-blue-500">Azul</p>
<p class="text-green-500">Verde</p>
<p class="text-yellow-500">Amarillo</p>
<p class="text-purple-500">Púrpura</p>
<p class="text-pink-500">Rosa</p>
<p class="text-indigo-500">Índigo</p>

<!-- Blanco y negro -->
<p class="text-white">Blanco</p>
<p class="text-black">Negro</p>
```

### Colores de Fondo

```html
<div class="bg-white">Fondo blanco</div>
<div class="bg-gray-100">Fondo gris claro</div>
<div class="bg-blue-500">Fondo azul</div>
<div class="bg-red-600">Fondo rojo oscuro</div>

<!-- Transparente -->
<div class="bg-transparent">Transparente</div>
```

### Opacidad

```html
<!-- Opacidad de color -->
<div class="bg-blue-500/50">50% opacidad</div>
<div class="bg-blue-500/75">75% opacidad</div>
<div class="bg-blue-500/100">100% opacidad</div>

<!-- Opacidad del elemento -->
<div class="opacity-0">opacity: 0</div>
<div class="opacity-25">opacity: 0.25</div>
<div class="opacity-50">opacity: 0.5</div>
<div class="opacity-75">opacity: 0.75</div>
<div class="opacity-100">opacity: 1</div>
```

### Gradientes

```html
<!-- Dirección del gradiente -->
<div class="bg-gradient-to-r from-blue-500 to-purple-500">
  Gradiente horizontal
</div>

<div class="bg-gradient-to-b from-red-500 to-yellow-500">
  Gradiente vertical
</div>

<div class="bg-gradient-to-br from-green-400 via-blue-500 to-purple-600">
  Gradiente diagonal con 3 colores
</div>

<!-- Direcciones disponibles -->
bg-gradient-to-t    <!-- arriba -->
bg-gradient-to-b    <!-- abajo -->
bg-gradient-to-l    <!-- izquierda -->
bg-gradient-to-r    <!-- derecha -->
bg-gradient-to-tl   <!-- arriba-izquierda -->
bg-gradient-to-tr   <!-- arriba-derecha -->
bg-gradient-to-bl   <!-- abajo-izquierda -->
bg-gradient-to-br   <!-- abajo-derecha -->
```

### Imágenes de Fondo

```html
<!-- Background image -->
<div class="bg-[url('/img/hero.jpg')]">Imagen de fondo</div>

<!-- Background size -->
<div class="bg-cover">background-size: cover</div>
<div class="bg-contain">background-size: contain</div>
<div class="bg-auto">background-size: auto</div>

<!-- Background position -->
<div class="bg-center">background-position: center</div>
<div class="bg-top">background-position: top</div>
<div class="bg-bottom">background-position: bottom</div>
<div class="bg-left">background-position: left</div>
<div class="bg-right">background-position: right</div>

<!-- Background repeat -->
<div class="bg-repeat">background-repeat: repeat</div>
<div class="bg-no-repeat">background-repeat: no-repeat</div>
<div class="bg-repeat-x">background-repeat: repeat-x</div>
<div class="bg-repeat-y">background-repeat: repeat-y</div>
```

---

## Espaciado (Padding y Margin)

### Padding (Relleno Interno)

```html
<!-- Padding en todos los lados -->
<div class="p-0">padding: 0</div>
<div class="p-4">padding: 1rem (16px)</div>
<div class="p-8">padding: 2rem (32px)</div>

<!-- Padding horizontal (left + right) -->
<div class="px-4">padding-left/right: 1rem</div>

<!-- Padding vertical (top + bottom) -->
<div class="py-4">padding-top/bottom: 1rem</div>

<!-- Padding individual -->
<div class="pt-4">padding-top: 1rem</div>
<div class="pr-4">padding-right: 1rem</div>
<div class="pb-4">padding-bottom: 1rem</div>
<div class="pl-4">padding-left: 1rem</div>

<!-- Combinaciones -->
<div class="px-6 py-3">Horizontal 24px, Vertical 12px</div>
```

### Margin (Margen Externo)

```html
<!-- Margin en todos los lados -->
<div class="m-4">margin: 1rem</div>

<!-- Margin horizontal/vertical -->
<div class="mx-4">margin-left/right: 1rem</div>
<div class="my-4">margin-top/bottom: 1rem</div>

<!-- Margin individual -->
<div class="mt-4">margin-top: 1rem</div>
<div class="mr-4">margin-right: 1rem</div>
<div class="mb-4">margin-bottom: 1rem</div>
<div class="ml-4">margin-left: 1rem</div>

<!-- Margin auto (centrar) -->
<div class="mx-auto">margin-left/right: auto</div>

<!-- Margin negativo -->
<div class="-mt-4">margin-top: -1rem</div>
<div class="-ml-2">margin-left: -0.5rem</div>
```

### Space Between (Espaciado entre Hijos)

```html
<!-- Espacio horizontal entre elementos -->
<div class="flex space-x-4">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>

<!-- Espacio vertical entre elementos -->
<div class="flex flex-col space-y-4">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

---

## Bordes y Sombras

### Bordes

```html
<!-- Ancho de borde -->
<div class="border">border: 1px</div>
<div class="border-0">border: 0</div>
<div class="border-2">border: 2px</div>
<div class="border-4">border: 4px</div>
<div class="border-8">border: 8px</div>

<!-- Borde por lado -->
<div class="border-t">border-top</div>
<div class="border-r">border-right</div>
<div class="border-b">border-bottom</div>
<div class="border-l">border-left</div>

<!-- Color de borde -->
<div class="border border-gray-300">Borde gris</div>
<div class="border border-blue-500">Borde azul</div>

<!-- Estilo de borde -->
<div class="border border-solid">Sólido</div>
<div class="border border-dashed">Discontinuo</div>
<div class="border border-dotted">Punteado</div>
<div class="border border-double">Doble</div>
<div class="border-none">Sin borde</div>
```

### Border Radius (Esquinas Redondeadas)

```html
<!-- Todos los lados -->
<div class="rounded-none">border-radius: 0</div>
<div class="rounded-sm">border-radius: 0.125rem (2px)</div>
<div class="rounded">border-radius: 0.25rem (4px)</div>
<div class="rounded-md">border-radius: 0.375rem (6px)</div>
<div class="rounded-lg">border-radius: 0.5rem (8px)</div>
<div class="rounded-xl">border-radius: 0.75rem (12px)</div>
<div class="rounded-2xl">border-radius: 1rem (16px)</div>
<div class="rounded-3xl">border-radius: 1.5rem (24px)</div>
<div class="rounded-full">border-radius: 9999px (círculo)</div>

<!-- Por esquina -->
<div class="rounded-t-lg">Top redondeado</div>
<div class="rounded-r-lg">Derecha redondeada</div>
<div class="rounded-b-lg">Bottom redondeado</div>
<div class="rounded-l-lg">Izquierda redondeada</div>

<div class="rounded-tl-lg">Top-left redondeado</div>
<div class="rounded-tr-lg">Top-right redondeado</div>
<div class="rounded-br-lg">Bottom-right redondeado</div>
<div class="rounded-bl-lg">Bottom-left redondeado</div>
```

### Box Shadow (Sombras)

```html
<div class="shadow-sm">Sombra pequeña</div>
<div class="shadow">Sombra normal</div>
<div class="shadow-md">Sombra media</div>
<div class="shadow-lg">Sombra grande</div>
<div class="shadow-xl">Sombra extra grande</div>
<div class="shadow-2xl">Sombra 2xl</div>
<div class="shadow-inner">Sombra interior</div>
<div class="shadow-none">Sin sombra</div>

<!-- Sombra con color -->
<div class="shadow-lg shadow-blue-500/50">Sombra azul</div>
```

### Outline (Contorno)

```html
<div class="outline outline-2 outline-blue-500">Outline azul</div>
<div class="outline-dashed outline-red-500">Outline discontinuo</div>
<div class="outline-offset-2">Outline con offset</div>
```

---

## Flexbox

### Crear Contenedor Flex

```html
<div class="flex">Flex container</div>
<div class="inline-flex">Inline flex container</div>
```

### Dirección

```html
<div class="flex flex-row">Fila (default)</div>
<div class="flex flex-row-reverse">Fila inversa</div>
<div class="flex flex-col">Columna</div>
<div class="flex flex-col-reverse">Columna inversa</div>
```

### Justify Content (Eje Principal)

```html
<div class="flex justify-start">Inicio</div>
<div class="flex justify-end">Final</div>
<div class="flex justify-center">Centrado</div>
<div class="flex justify-between">Space between</div>
<div class="flex justify-around">Space around</div>
<div class="flex justify-evenly">Space evenly</div>
```

### Align Items (Eje Transversal)

```html
<div class="flex items-start">Inicio</div>
<div class="flex items-end">Final</div>
<div class="flex items-center">Centrado</div>
<div class="flex items-baseline">Baseline</div>
<div class="flex items-stretch">Stretch (default)</div>
```

### Centrado Perfecto

```html
<!-- Centrado horizontal y vertical -->
<div class="flex justify-center items-center h-screen">
  <div>Contenido centrado</div>
</div>
```

### Flex Wrap

```html
<div class="flex flex-wrap">Wrap</div>
<div class="flex flex-wrap-reverse">Wrap reverse</div>
<div class="flex flex-nowrap">No wrap (default)</div>
```

### Flex Grow/Shrink

```html
<!-- Grow -->
<div class="flex">
  <div class="flex-1">Crece igual</div>
  <div class="flex-1">Crece igual</div>
</div>

<div class="flex">
  <div class="flex-none">No crece</div>
  <div class="flex-1">Crece</div>
</div>

<!-- Shrink -->
<div class="flex-shrink">Puede encogerse</div>
<div class="flex-shrink-0">No se encoge</div>
```

### Gap (Espaciado entre Items)

```html
<div class="flex gap-4">Gap de 1rem</div>
<div class="flex gap-x-4">Gap horizontal</div>
<div class="flex gap-y-4">Gap vertical</div>

<div class="flex flex-col gap-2">Gap vertical pequeño</div>
```

### Ejemplo Completo de Layout Flex

```html
<div class="flex flex-col md:flex-row gap-6 p-6">
  <!-- Sidebar -->
  <aside class="w-full md:w-64 bg-gray-100 p-4 rounded-lg">
    Sidebar
  </aside>
  
  <!-- Main content -->
  <main class="flex-1 bg-white p-6 rounded-lg shadow">
    <div class="flex justify-between items-center mb-4">
      <h1 class="text-2xl font-bold">Título</h1>
      <button class="px-4 py-2 bg-blue-500 text-white rounded">
        Acción
      </button>
    </div>
    <p>Contenido principal...</p>
  </main>
</div>
```

---

## Grid

### Crear Contenedor Grid

```html
<div class="grid">Grid container</div>
<div class="inline-grid">Inline grid container</div>
```

### Grid Template Columns

```html
<!-- Número de columnas -->
<div class="grid grid-cols-1">1 columna</div>
<div class="grid grid-cols-2">2 columnas</div>
<div class="grid grid-cols-3">3 columnas</div>
<div class="grid grid-cols-4">4 columnas</div>
<div class="grid grid-cols-5">5 columnas</div>
<div class="grid grid-cols-6">6 columnas</div>
<div class="grid grid-cols-12">12 columnas</div>

<!-- Auto-fit/fill -->
<div class="grid grid-cols-[repeat(auto-fit,minmax(200px,1fr))]">
  Responsive automático
</div>
```

### Grid Template Rows

```html
<div class="grid grid-rows-3">3 filas</div>
<div class="grid grid-rows-4">4 filas</div>
```

### Gap

```html
<div class="grid grid-cols-3 gap-4">Gap de 1rem</div>
<div class="grid grid-cols-3 gap-x-4">Gap horizontal</div>
<div class="grid grid-cols-3 gap-y-4">Gap vertical</div>
```

### Column Span (Ocupar Columnas)

```html
<div class="grid grid-cols-6 gap-4">
  <div class="col-span-1">1 columna</div>
  <div class="col-span-2">2 columnas</div>
  <div class="col-span-3">3 columnas</div>
  <div class="col-span-4">4 columnas</div>
  <div class="col-span-6">6 columnas (full)</div>
  <div class="col-span-full">Todas las columnas</div>
</div>
```

### Row Span (Ocupar Filas)

```html
<div class="grid grid-rows-3 gap-4">
  <div class="row-span-1">1 fila</div>
  <div class="row-span-2">2 filas</div>
  <div class="row-span-3">3 filas</div>
  <div class="row-span-full">Todas las filas</div>
</div>
```

### Grid Auto Flow

```html
<div class="grid grid-flow-row">Por filas (default)</div>
<div class="grid grid-flow-col">Por columnas</div>
<div class="grid grid-flow-row-dense">Dense row</div>
<div class="grid grid-flow-col-dense">Dense col</div>
```

### Ejemplo Completo de Grid Layout

```html
<!-- Dashboard layout -->
<div class="grid grid-cols-12 grid-rows-6 gap-4 h-screen p-4">
  <!-- Header -->
  <header class="col-span-12 bg-blue-500 text-white p-4 rounded-lg">
    Header
  </header>
  
  <!-- Sidebar -->
  <aside class="col-span-3 row-span-4 bg-gray-100 p-4 rounded-lg">
    Sidebar
  </aside>
  
  <!-- Main content -->
  <main class="col-span-9 row-span-4 bg-white p-6 rounded-lg shadow">
    <div class="grid grid-cols-3 gap-4 mb-6">
      <div class="bg-green-100 p-4 rounded">Card 1</div>
      <div class="bg-blue-100 p-4 rounded">Card 2</div>
      <div class="bg-purple-100 p-4 rounded">Card 3</div>
    </div>
    <p>Contenido principal...</p>
  </main>
  
  <!-- Footer -->
  <footer class="col-span-12 bg-gray-800 text-white p-4 rounded-lg">
    Footer
  </footer>
</div>
```

---

## Responsive Design

### Breakpoints de Tailwind

| Breakpoint | Min Width | CSS |
|------------|-----------|-----|
| `sm:` | 640px | `@media (min-width: 640px)` |
| `md:` | 768px | `@media (min-width: 768px)` |
| `lg:` | 1024px | `@media (min-width: 1024px)` |
| `xl:` | 1280px | `@media (min-width: 1280px)` |
| `2xl:` | 1536px | `@media (min-width: 1536px)` |

### Mobile-First Approach

```html
<!-- Mobile: 1 columna, Tablet: 2 columnas, Desktop: 3 columnas -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>

<!-- Ocultar en móvil, mostrar en desktop -->
<div class="hidden lg:block">
  Visible solo en desktop
</div>

<!-- Mostrar en móvil, ocultar en desktop -->
<div class="block lg:hidden">
  Visible solo en móvil
</div>
```

### Ejemplos Responsive

```html
<!-- Padding responsive -->
<div class="p-4 md:p-6 lg:p-8">
  Padding crece con el tamaño de pantalla
</div>

<!-- Texto responsive -->
<h1 class="text-2xl md:text-4xl lg:text-6xl">
  Título responsive
</h1>

<!-- Flexbox responsive -->
<div class="flex flex-col md:flex-row gap-4">
  <div>Columna en móvil, fila en desktop</div>
  <div>Columna en móvil, fila en desktop</div>
</div>

<!-- Width responsive -->
<div class="w-full md:w-1/2 lg:w-1/3">
  Ancho responsive
</div>
```

### Container

```html
<!-- Container con max-width responsive -->
<div class="container mx-auto px-4">
  Contenido con márgenes automáticos
</div>

<!-- Container custom -->
<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
  Contenedor con padding responsive
</div>
```

---

## Estados Interactivos

### Hover (Al Pasar el Mouse)

```html
<button class="bg-blue-500 hover:bg-blue-700 text-white">
  Cambia color al hover
</button>

<div class="opacity-50 hover:opacity-100">
  Opacidad en hover
</div>

<a class="text-blue-500 hover:underline">
  Subrayado en hover
</a>

<div class="scale-100 hover:scale-110 transition">
  Escala en hover
</div>
```

### Focus (Al Enfocar)

```html
<input 
  class="border border-gray-300 focus:border-blue-500 focus:ring focus:ring-blue-200"
  type="text"
/>

<button class="focus:outline-none focus:ring-2 focus:ring-blue-500">
  Ring en focus
</button>
```

### Active (Al Hacer Click)

```html
<button class="bg-blue-500 active:bg-blue-800">
  Color más oscuro al click
</button>

<div class="scale-100 active:scale-95 transition">
  Se encoge al hacer click
</div>
```

### Disabled

```html
<button 
  class="bg-blue-500 text-white disabled:bg-gray-400 disabled:cursor-not-allowed"
  disabled
>
  Botón deshabilitado
</button>

<input 
  class="disabled:opacity-50 disabled:cursor-not-allowed"
  disabled
/>
```

### Group Hover (Hover del Padre)

```html
<div class="group">
  <div class="bg-white group-hover:bg-gray-100">
    Cambia cuando el padre tiene hover
  </div>
  <p class="text-gray-500 group-hover:text-gray-900">
    También cambia
  </p>
</div>
```

### Peer (Estado del Hermano)

```html
<div>
  <input type="checkbox" class="peer" />
  <label class="peer-checked:text-blue-500">
    Se pone azul cuando el checkbox está marcado
  </label>
</div>
```

### Combinando Estados

```html
<button class="
  bg-blue-500 
  hover:bg-blue-600 
  active:bg-blue-700 
  focus:ring-2 
  focus:ring-blue-300
  disabled:bg-gray-400 
  disabled:cursor-not-allowed
  transition
">
  Botón con múltiples estados
</button>
```

---

## Transiciones y Animaciones

### Transition

```html
<!-- Transition básica -->
<div class="transition">Transición básica</div>

<!-- Propiedades específicas -->
<div class="transition-colors">Solo colores</div>
<div class="transition-opacity">Solo opacidad</div>
<div class="transition-shadow">Solo sombra</div>
<div class="transition-transform">Solo transform</div>
<div class="transition-all">Todas las propiedades</div>

<!-- Duración -->
<div class="transition duration-75">75ms</div>
<div class="transition duration-100">100ms</div>
<div class="transition duration-150">150ms</div>
<div class="transition duration-200">200ms</div>
<div class="transition duration-300">300ms</div>
<div class="transition duration-500">500ms</div>
<div class="transition duration-700">700ms</div>
<div class="transition duration-1000">1000ms</div>

<!-- Timing function (easing) -->
<div class="transition ease-linear">Linear</div>
<div class="transition ease-in">Ease in</div>
<div class="transition ease-out">Ease out</div>
<div class="transition ease-in-out">Ease in-out</div>

<!-- Delay -->
<div class="transition delay-75">Delay 75ms</div>
<div class="transition delay-100">Delay 100ms</div>
<div class="transition delay-150">Delay 150ms</div>
```

### Transform

```html
<!-- Scale (Escala) -->
<div class="scale-0">scale: 0</div>
<div class="scale-50">scale: 0.5</div>
<div class="scale-75">scale: 0.75</div>
<div class="scale-90">scale: 0.9</div>
<div class="scale-95">scale: 0.95</div>
<div class="scale-100">scale: 1 (normal)</div>
<div class="scale-105">scale: 1.05</div>
<div class="scale-110">scale: 1.1</div>
<div class="scale-125">scale: 1.25</div>
<div class="scale-150">scale: 1.5</div>

<!-- Rotate (Rotar) -->
<div class="rotate-0">0 grados</div>
<div class="rotate-45">45 grados</div>
<div class="rotate-90">90 grados</div>
<div class="rotate-180">180 grados</div>
<div class="-rotate-45">-45 grados</div>

<!-- Translate (Mover) -->
<div class="translate-x-4">Mover derecha 1rem</div>
<div class="-translate-x-4">Mover izquierda 1rem</div>
<div class="translate-y-4">Mover abajo 1rem</div>
<div class="-translate-y-4">Mover arriba 1rem</div>

<!-- Skew (Inclinar) -->
<div class="skew-x-12">Inclinar X</div>
<div class="skew-y-12">Inclinar Y</div>
```

### Ejemplos de Animaciones

```html
<!-- Botón con efecto hover -->
<button class="
  bg-blue-500 text-white px-6 py-3 rounded-lg
  transform transition duration-200
  hover:scale-105 hover:shadow-lg
  active:scale-95
">
  Hover Me
</button>

<!-- Card con hover -->
<div class="
  bg-white p-6 rounded-lg shadow-md
  transform transition duration-300
  hover:-translate-y-2 hover:shadow-xl
">
  Card con efecto lift
</div>

<!-- Spinner loader -->
<div class="animate-spin h-8 w-8 border-4 border-blue-500 border-t-transparent rounded-full">
</div>

<!-- Pulse -->
<div class="animate-pulse bg-gray-300 h-4 w-full rounded"></div>

<!-- Bounce -->
<div class="animate-bounce bg-blue-500 w-12 h-12 rounded-full"></div>

<!-- Ping -->
<div class="relative">
  <div class="animate-ping absolute h-4 w-4 bg-blue-400 rounded-full opacity-75"></div>
  <div class="relative h-4 w-4 bg-blue-500 rounded-full"></div>
</div>
```

---

## Personalización

### tailwind.config.js

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      // Colores personalizados
      colors: {
        'brand': {
          50: '#f0f9ff',
          100: '#e0f2fe',
          500: '#0ea5e9',
          900: '#0c4a6e',
        },
        'primary': '#3490dc',
        'secondary': '#ffed4e',
        'danger': '#e3342f',
      },
      
      // Fuentes personalizadas
      fontFamily: {
        'sans': ['Inter', 'system-ui', 'sans-serif'],
        'serif': ['Merriweather', 'serif'],
        'mono': ['Fira Code', 'monospace'],
      },
      
      // Espaciado personalizado
      spacing: {
        '128': '32rem',
        '144': '36rem',
      },
      
      // Border radius personalizado
      borderRadius: {
        '4xl': '2rem',
      },
      
      // Animations personalizadas
      animation: {
        'fade-in': 'fadeIn 0.5s ease-in-out',
        'slide-in': 'slideIn 0.3s ease-out',
      },
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideIn: {
          '0%': { transform: 'translateX(-100%)' },
          '100%': { transform: 'translateX(0)' },
        },
      },
      
      // Breakpoints personalizados
      screens: {
        'xs': '475px',
        '3xl': '1600px',
      },
    },
  },
  plugins: [],
}
```

### Valores Arbitrarios

```html
<!-- Puedes usar valores exactos con [] -->
<div class="w-[137px]">Ancho exacto</div>
<div class="h-[calc(100vh-64px)]">Altura calculada</div>
<div class="bg-[#1da1f2]">Color exacto</div>
<div class="text-[14px]">Tamaño exacto</div>
<div class="top-[117px]">Posición exacta</div>
<div class="grid-cols-[200px_1fr_1fr]">Grid custom</div>
```

---

## Componentes Reutilizables

### Con @apply (en CSS)

```css
/* styles.css */
@layer components {
  .btn {
    @apply px-4 py-2 rounded font-semibold transition;
  }
  
  .btn-primary {
    @apply btn bg-blue-500 text-white hover:bg-blue-600;
  }
  
  .btn-secondary {
    @apply btn bg-gray-200 text-gray-800 hover:bg-gray-300;
  }
  
  .card {
    @apply bg-white rounded-lg shadow-md p-6;
  }
  
  .input {
    @apply w-full px-3 py-2 border border-gray-300 rounded-md
           focus:outline-none focus:ring-2 focus:ring-blue-500;
  }
}
```

```html
<!-- Uso -->
<button class="btn-primary">Primary Button</button>
<div class="card">Card content</div>
<input class="input" type="text" />
```

### Con Componentes React

```jsx
// Button.jsx
export function Button({ variant = 'primary', children, ...props }) {
  const baseClasses = "px-4 py-2 rounded font-semibold transition";
  
  const variants = {
    primary: "bg-blue-500 text-white hover:bg-blue-600",
    secondary: "bg-gray-200 text-gray-800 hover:bg-gray-300",
    danger: "bg-red-500 text-white hover:bg-red-600",
  };
  
  return (
    <button 
      className={`${baseClasses} ${variants[variant]}`}
      {...props}
    >
      {children}
    </button>
  );
}

// Uso
<Button variant="primary">Click me</Button>
<Button variant="danger">Delete</Button>
```

---

## Optimización

### Purge CSS (Producción)

Tailwind automáticamente elimina clases no utilizadas en producción gracias a la configuración en `tailwind.config.js`:

```javascript
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  // ...
}
```

### JIT (Just-In-Time) Mode

Tailwind v3+ usa JIT por defecto, generando estilos bajo demanda:

- ✅ Build más rápido
- ✅ Todas las variantes disponibles
- ✅ Valores arbitrarios sin configuración

---

## Buenas Prácticas

### 1. Orden Consistente de Clases

```html
<!-- Orden recomendado -->
<div class="
  <!-- Layout -->
  container mx-auto
  <!-- Display -->
  flex items-center justify-between
  <!-- Spacing -->
  p-4 gap-4
  <!-- Sizing -->
  w-full max-w-7xl
  <!-- Typography -->
  text-lg font-bold
  <!-- Colors -->
  bg-white text-gray-900
  <!-- Borders -->
  border border-gray-200 rounded-lg
  <!-- Effects -->
  shadow-lg
  <!-- Interactions -->
  hover:shadow-xl transition
">
  Contenido
</div>
```

### 2. Extraer Componentes

```jsx
// ❌ Evitar repetición
<button class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
  Button 1
</button>
<button class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
  Button 2
</button>

// ✅ Mejor: Componente reutilizable
function Button({ children }) {
  return (
    <button class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
      {children}
    </button>
  );
}
```

### 3. Usar @layer para Custom CSS

```css
@layer components {
  .my-component {
    @apply /* clases de Tailwind */;
  }
}

@layer utilities {
  .my-utility {
    @apply /* clases de Tailwind */;
  }
}
```

### 4. Responsive Mobile-First

```html
<!-- ✅ Correcto: Mobile primero -->
<div class="text-sm md:text-base lg:text-lg">
  Texto responsive
</div>

<!-- ❌ Evitar: Desktop primero requiere más clases -->
```

### 5. Combinar con CSS Modules (Opcional)

```jsx
// Component.module.css
.container {
  @apply max-w-7xl mx-auto px-4;
}

// Component.jsx
import styles from './Component.module.css';

<div className={styles.container}>
  Contenido
</div>
```

---

## 📖 Recursos Adicionales

- **Documentación oficial**: https://tailwindcss.com/docs
- **Tailwind UI**: https://tailwindui.com/ (componentes premium)
- **Headless UI**: https://headlessui.com/ (componentes accesibles)
- **Tailwind Toolbox**: https://www.tailwindtoolbox.com/
- **Play CDN**: https://tailwindcss.com/docs/installation/play-cdn

---

## 🎯 Consejos Finales

1. **Aprende los patrones comunes**: Flexbox, Grid, Responsive
2. **Usa la documentación**: Es excelente y con búsqueda rápida
3. **Instala extensiones**: Tailwind CSS IntelliSense para VS Code
4. **Practica con ejemplos reales**: Copia diseños que te gusten
5. **Personaliza cuando sea necesario**: No tengas miedo de extender
6. **Mantén el HTML limpio**: Extrae componentes cuando sea muy largo
7. **Usa dark mode**: Tailwind lo soporta nativamente con `dark:`
8. **Optimiza para producción**: El purge automático lo hace por ti