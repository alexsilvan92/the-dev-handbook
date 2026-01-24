# JavaScript

Última edición: 8 de noviembre de 2025 22:13

# 📌 JAVASCRIPT – Resumen práctico

## 1️⃣ Sintaxis y estructura básica

- Cada instrucción termina en `;` (no obligatorio, pero recomendable).
- Comentarios:

```jsx
// Comentario de una línea
/* Comentario
de varias líneas */
```

- Bloques: se agrupan con `{ }`
- Identación clara y nombres descriptivos.

## 2️⃣ Variables y tipos de datos

- Declarar variables:

```jsx
let nombre = "Alex";
const edad = 30;
```

- Tipos primitivos: `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`
- Tipos complejos: `object`, `array`, `function`
- Tipado dinámico: no se define tipo al declarar.

## 3️⃣ Operadores

- **Aritméticos** → `+`, , , `/`, `%`, `*`
- **Comparación** → `===`, `!==`, `<`, `>`, `<=`, `>=`
- **Lógicos** → `&&`, `||`, `!`
- **Asignación** → `=`, `+=`, `=`, `=`, `/=`
- **Concatenación de strings** →

```jsx
"Hola " + nombre
`Hola ${nombre}`  // Template literal
```

## 4️⃣ Control de flujo

- Condicionales:

```jsx
if (condición) { ... }
else if (...) { ... }
else { ... }
```

- Switch:

```jsx
switch (valor) {
  case 1: ...; break;
  default: ...;
}
```

- Bucles:

```jsx
for (let i = 0; i < 5; i++) { ... }
while (condición) { ... }
do { ... } while (condición);
```

## 5️⃣ Funciones

- Tradicional:

```jsx
function sumar(a, b) {
  return a + b;
}
```

- Flecha:

```jsx
const sumar = (a, b) => a + b;
```

- Parámetros por defecto:

```jsx
function saludar(nombre = "invitado") { ... }
```

## 6️⃣ Arrays

- Declaración: `[1, 2, 3]`
- Acceso: `arr[0]`
- Propiedades: `arr.length`
- Métodos básicos:
    - `push()`, `pop()`, `shift()`, `unshift()`
    - `slice()`, `splice()`, `concat()`, `join()`
    - `indexOf()`, `includes()`
- Métodos avanzados:
    - `filter()`, `map()`, `reduce()`
    - `find()`, `some()`, `every()`

## 7️⃣ Objetos

- Declaración:

```jsx
const persona = { nombre: "Alex", edad: 30 };
```

- Acceso:

```jsx
persona.nombre
persona["edad"]
```

- Agregar o borrar propiedades:

```jsx
persona.altura = 180;
delete persona.edad;
```

- Recorrer:

```jsx
for (let key in persona) { console.log(key, persona[key]); }
```

## 8️⃣ Métodos útiles y globales

- `Math` → `Math.random()`, `Math.floor()`, `Math.max()`
- `Date` → `new Date()`
- `JSON.parse()` y `JSON.stringify()`
- `Object.keys()`, `Object.values()`, `Object.entries()`

## 9️⃣ Buenas prácticas

- Usar `===` en lugar de `==`
- Siempre usar `let` o `const`
- Nombres descriptivos
- No mutar arrays u objetos si no es necesario
- Usar `console.log()` para depurar
- Escribir código limpio y legible

## 🔟 Trucos rápidos para improvisar

- `.filter()`, `.map()`, `.reduce()` siempre reciben una **función callback**
- Si no recuerdas un método → busca en **MDN**
- `console.table()` para ver arrays/objetos en formato tabla
- `typeof variable` para comprobar el tipo
- Copiar un array sin modificarlo:

```jsx
const copia = arr.slice();
```

---