# ⚡ Guía Completa de JavaScript

## 📖 ¿Qué es JavaScript?

**JavaScript** es un lenguaje de programación interpretado, orientado a objetos y basado en prototipos. Creado en 1995 por Brendan Eich, es el lenguaje de programación de la web y permite crear páginas dinámicas e interactivas.

---

## ✨ ¿Para qué sirve?

- 🌐 **Desarrollo web frontend** - Interactividad en páginas web
- 🖥️ **Desarrollo backend** - Servidores con Node.js
- 📱 **Aplicaciones móviles** - React Native, Ionic
- 🖼️ **Aplicaciones de escritorio** - Electron
- 🎮 **Desarrollo de juegos** - Canvas, WebGL
- 🤖 **Machine Learning** - TensorFlow.js
- 🔧 **Automatización** - Scripts y herramientas
- 📊 **Visualización de datos** - D3.js, Chart.js

---

## 🎯 Conceptos Fundamentales

> **Variable**
> Contenedor que almacena un valor que puede cambiar

> **Función**
> Bloque de código reutilizable que realiza una tarea específica

> **Objeto**
> Colección de propiedades (pares clave-valor)

> **Array**
> Lista ordenada de elementos

> **Callback**
> Función que se pasa como argumento a otra función

> **Promesa**
> Objeto que representa el resultado de una operación asíncrona

> **DOM**
> Document Object Model - Representación de la estructura HTML

---

## 📝 Variables y Tipos de Datos

### Declaración de variables

```javascript
// let - variable que puede cambiar
let nombre = "Juan";
let edad = 25;

// const - constante que no puede cambiar
const PI = 3.14159;
const URL = "https://api.ejemplo.com";

// var - forma antigua (evitar)
var antiguaVariable = "no usar";
```

### Tipos de datos primitivos

```javascript
// String (texto)
let texto = "Hola mundo";
let texto2 = 'Con comillas simples';
let texto3 = `Template literal con ${nombre}`; // Interpolación

// Number (números)
let entero = 42;
let decimal = 3.14;
let negativo = -10;

// Boolean (verdadero/falso)
let esVerdad = true;
let esFalso = false;

// Undefined (no definido)
let sinValor;

// Null (valor nulo intencionado)
let vacio = null;

// Symbol (único e inmutable)
let simbolo = Symbol('descripcion');

// BigInt (números muy grandes)
let numeroGrande = 9007199254740991n;
```

### Verificar tipos

```javascript
typeof "texto"        // "string"
typeof 42            // "number"
typeof true          // "boolean"
typeof undefined     // "undefined"
typeof null          // "object" (peculiaridad de JS)
typeof []            // "object"
typeof {}            // "object"

// Verificar si es array
Array.isArray([])    // true
```

---

## 🔢 Operadores

### Operadores aritméticos

```javascript
let suma = 5 + 3;           // 8
let resta = 10 - 4;         // 6
let multiplicacion = 6 * 7; // 42
let division = 20 / 4;      // 5
let modulo = 10 % 3;        // 1 (resto)
let potencia = 2 ** 3;      // 8 (2³)

// Incremento y decremento
let x = 5;
x++;                        // x = 6
x--;                        // x = 5
```

### Operadores de comparación

```javascript
5 == "5"        // true (igualdad débil)
5 === "5"       // false (igualdad estricta)
5 != "5"        // false
5 !== "5"       // true
5 > 3           // true
5 < 3           // false
5 >= 5          // true
5 <= 4          // false
```

### Operadores lógicos

```javascript
true && false   // false (AND)
true || false   // true (OR)
!true           // false (NOT)

// Ejemplos prácticos
edad >= 18 && tieneLicencia  // Ambos deben ser true
esAdmin || esModerador       // Al menos uno true
```

### Operador ternario

```javascript
let resultado = condicion ? valorSiTrue : valorSiFalse;

// Ejemplo
let mensaje = edad >= 18 ? "Mayor de edad" : "Menor de edad";
```

---

## 🔀 Control de Flujo

### Condicionales

```javascript
// if...else
if (edad >= 18) {
    console.log("Eres mayor de edad");
} else if (edad >= 13) {
    console.log("Eres adolescente");
} else {
    console.log("Eres menor");
}

// switch
switch (dia) {
    case 1:
        console.log("Lunes");
        break;
    case 2:
        console.log("Martes");
        break;
    default:
        console.log("Otro día");
}
```

### Bucles

```javascript
// for
for (let i = 0; i < 5; i++) {
    console.log(i); // 0, 1, 2, 3, 4
}

// while
let i = 0;
while (i < 5) {
    console.log(i);
    i++;
}

// do...while (ejecuta al menos una vez)
do {
    console.log(i);
    i++;
} while (i < 5);

// for...of (iterar arrays)
const numeros = [1, 2, 3, 4, 5];
for (const num of numeros) {
    console.log(num);
}

// for...in (iterar propiedades de objeto)
const persona = { nombre: "Ana", edad: 25 };
for (const key in persona) {
    console.log(key, persona[key]);
}
```

### Control de bucles

```javascript
// break - salir del bucle
for (let i = 0; i < 10; i++) {
    if (i === 5) break;
    console.log(i); // 0, 1, 2, 3, 4
}

// continue - saltar iteración
for (let i = 0; i < 5; i++) {
    if (i === 2) continue;
    console.log(i); // 0, 1, 3, 4
}
```

---

## 🔧 Funciones

### Declaración de funciones

```javascript
// Función tradicional
function saludar(nombre) {
    return `Hola, ${nombre}!`;
}

// Expresión de función
const despedir = function(nombre) {
    return `Adiós, ${nombre}!`;
};

// Función flecha (arrow function)
const multiplicar = (a, b) => a * b;

// Arrow function con más líneas
const calcular = (a, b) => {
    const suma = a + b;
    return suma * 2;
};

// Arrow function sin parámetros
const obtenerFecha = () => new Date();
```

### Parámetros

```javascript
// Parámetros por defecto
function saludar(nombre = "Invitado") {
    return `Hola, ${nombre}`;
}

// Rest parameters (múltiples argumentos)
function sumar(...numeros) {
    return numeros.reduce((total, num) => total + num, 0);
}
sumar(1, 2, 3, 4); // 10

// Destructuring en parámetros
function imprimirPersona({ nombre, edad }) {
    console.log(`${nombre} tiene ${edad} años`);
}
```

### Callbacks

```javascript
function procesarUsuario(usuario, callback) {
    console.log(`Procesando ${usuario}`);
    callback();
}

procesarUsuario("Ana", function() {
    console.log("Usuario procesado");
});

// Con arrow function
procesarUsuario("Luis", () => console.log("Completado"));
```

---

## 📦 Arrays (Arreglos)

### Crear y acceder

```javascript
// Crear arrays
const numeros = [1, 2, 3, 4, 5];
const mixto = [1, "texto", true, null];
const vacio = [];

// Acceder a elementos
numeros[0];           // 1 (primer elemento)
numeros[numeros.length - 1]; // 5 (último elemento)
```

### Métodos básicos

```javascript
// Añadir elementos
numeros.push(6);           // Añadir al final
numeros.unshift(0);        // Añadir al inicio

// Eliminar elementos
numeros.pop();             // Eliminar último
numeros.shift();           // Eliminar primero

// Otros métodos útiles
numeros.length;            // Tamaño del array
numeros.includes(3);       // true si contiene 3
numeros.indexOf(3);        // Índice de 3 (-1 si no existe)
numeros.reverse();         // Invertir orden
numeros.sort();            // Ordenar
```

### Métodos de iteración

```javascript
const numeros = [1, 2, 3, 4, 5];

// forEach - ejecutar función para cada elemento
numeros.forEach(num => console.log(num));

// map - transformar cada elemento
const dobles = numeros.map(num => num * 2); // [2, 4, 6, 8, 10]

// filter - filtrar elementos
const pares = numeros.filter(num => num % 2 === 0); // [2, 4]

// find - encontrar primer elemento que cumple condición
const mayor = numeros.find(num => num > 3); // 4

// reduce - reducir a un solo valor
const suma = numeros.reduce((total, num) => total + num, 0); // 15

// some - al menos uno cumple condición
const hayPares = numeros.some(num => num % 2 === 0); // true

// every - todos cumplen condición
const todosPares = numeros.every(num => num % 2 === 0); // false
```

### Métodos modernos

```javascript
// slice - extraer porción
const porcion = numeros.slice(1, 3); // [2, 3]

// splice - modificar array (añadir/eliminar)
numeros.splice(2, 1);        // Eliminar 1 elemento en posición 2
numeros.splice(2, 0, 99);    // Añadir 99 en posición 2

// concat - unir arrays
const unidos = [1, 2].concat([3, 4]); // [1, 2, 3, 4]

// join - convertir a string
const texto = numeros.join(", "); // "1, 2, 3, 4, 5"

// Spread operator
const copia = [...numeros];
const combinado = [...arr1, ...arr2];
```

---

## 🎨 Objetos

### Crear y acceder

```javascript
// Crear objeto
const persona = {
    nombre: "Ana",
    edad: 25,
    ciudad: "Madrid",
    saludar: function() {
        return `Hola, soy ${this.nombre}`;
    }
};

// Acceder a propiedades
persona.nombre;           // "Ana"
persona["edad"];          // 25

// Modificar propiedades
persona.edad = 26;
persona["ciudad"] = "Barcelona";

// Añadir propiedades
persona.profesion = "Desarrolladora";

// Eliminar propiedades
delete persona.ciudad;
```

### Métodos de objetos

```javascript
// Object.keys - array de claves
Object.keys(persona);     // ["nombre", "edad", "ciudad"]

// Object.values - array de valores
Object.values(persona);   // ["Ana", 25, "Madrid"]

// Object.entries - array de pares [clave, valor]
Object.entries(persona);  // [["nombre", "Ana"], ["edad", 25], ...]

// Object.assign - copiar propiedades
const copia = Object.assign({}, persona);

// Spread operator
const copia2 = { ...persona };
const combinado = { ...obj1, ...obj2 };
```

### Destructuring

```javascript
// Destructuring de objetos
const { nombre, edad } = persona;
console.log(nombre); // "Ana"

// Con alias
const { nombre: nombrePersona } = persona;

// Con valores por defecto
const { pais = "España" } = persona;

// Destructuring de arrays
const [primero, segundo, ...resto] = [1, 2, 3, 4, 5];
// primero = 1, segundo = 2, resto = [3, 4, 5]
```

### Métodos abreviados

```javascript
// Método abreviado
const persona = {
    nombre: "Ana",
    saludar() {  // En vez de saludar: function()
        return `Hola, soy ${this.nombre}`;
    }
};

// Propiedad abreviada
const nombre = "Luis";
const edad = 30;
const usuario = { nombre, edad }; // { nombre: "Luis", edad: 30 }
```

---

## 🎭 Strings (Cadenas de texto)

### Métodos básicos

```javascript
const texto = "Hola Mundo";

// Longitud
texto.length;                  // 10

// Mayúsculas/minúsculas
texto.toLowerCase();           // "hola mundo"
texto.toUpperCase();           // "HOLA MUNDO"

// Buscar
texto.includes("Mundo");       // true
texto.startsWith("Hola");      // true
texto.endsWith("Mundo");       // true
texto.indexOf("Mundo");        // 5

// Reemplazar
texto.replace("Mundo", "JS");  // "Hola JS"
texto.replaceAll("o", "0");    // "H0la Mund0"

// Extraer
texto.slice(0, 4);             // "Hola"
texto.substring(5, 10);        // "Mundo"
texto.charAt(0);               // "H"

// Dividir
texto.split(" ");              // ["Hola", "Mundo"]

// Eliminar espacios
"  texto  ".trim();            // "texto"
"  texto  ".trimStart();       // "texto  "
"  texto  ".trimEnd();         // "  texto"

// Repetir
"ja".repeat(3);                // "jajaja"

// Rellenar
"5".padStart(3, "0");          // "005"
"5".padEnd(3, "0");            // "500"
```

### Template literals

```javascript
const nombre = "Ana";
const edad = 25;

// Interpolación
const mensaje = `Hola, me llamo ${nombre} y tengo ${edad} años`;

// Multilínea
const parrafo = `
    Esta es una línea
    Esta es otra línea
    Y esta es la tercera
`;

// Expresiones
const resultado = `La suma es ${5 + 3}`;
```

---

## ⏱️ Asincronía

### Callbacks

```javascript
function obtenerDatos(callback) {
    setTimeout(() => {
        callback("Datos recibidos");
    }, 1000);
}

obtenerDatos((datos) => {
    console.log(datos);
});
```

### Promesas

```javascript
// Crear promesa
const promesa = new Promise((resolve, reject) => {
    const exito = true;
    if (exito) {
        resolve("¡Éxito!");
    } else {
        reject("Error");
    }
});

// Usar promesa
promesa
    .then(resultado => console.log(resultado))
    .catch(error => console.error(error))
    .finally(() => console.log("Finalizado"));

// Encadenar promesas
fetch("https://api.ejemplo.com/datos")
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));
```

### Async/Await

```javascript
// Función asíncrona
async function obtenerUsuario() {
    try {
        const response = await fetch("https://api.ejemplo.com/usuario");
        const data = await response.json();
        return data;
    } catch (error) {
        console.error("Error:", error);
    }
}

// Usar función async
obtenerUsuario().then(usuario => console.log(usuario));

// Múltiples promesas en paralelo
async function obtenerMultiple() {
    const [usuarios, posts] = await Promise.all([
        fetch("/api/usuarios").then(r => r.json()),
        fetch("/api/posts").then(r => r.json())
    ]);
    return { usuarios, posts };
}
```

---

## 🌐 DOM (Document Object Model)

### Seleccionar elementos

```javascript
// Por ID
const elemento = document.getElementById("miId");

// Por clase
const elementos = document.getElementsByClassName("miClase");

// Por etiqueta
const parrafos = document.getElementsByTagName("p");

// Query selector (recomendado)
const primero = document.querySelector(".clase");
const todos = document.querySelectorAll(".clase");
```

### Manipular elementos

```javascript
// Cambiar contenido
elemento.textContent = "Nuevo texto";
elemento.innerHTML = "<strong>HTML</strong>";

// Cambiar estilos
elemento.style.color = "red";
elemento.style.backgroundColor = "blue";

// Añadir/quitar clases
elemento.classList.add("nueva-clase");
elemento.classList.remove("clase-vieja");
elemento.classList.toggle("activo");
elemento.classList.contains("clase");

// Atributos
elemento.getAttribute("href");
elemento.setAttribute("href", "https://ejemplo.com");
elemento.removeAttribute("disabled");
```

### Crear y eliminar elementos

```javascript
// Crear elemento
const div = document.createElement("div");
div.textContent = "Nuevo div";
div.classList.add("mi-clase");

// Añadir al DOM
document.body.appendChild(div);
elemento.insertBefore(nuevoElemento, elementoReferencia);

// Eliminar elemento
elemento.remove();
padre.removeChild(hijo);
```

### Eventos

```javascript
// addEventListener
boton.addEventListener("click", function() {
    console.log("Click!");
});

// Arrow function
boton.addEventListener("click", () => {
    console.log("Click con arrow function!");
});

// Con parámetro event
input.addEventListener("input", (e) => {
    console.log(e.target.value);
});

// Eventos comunes
elemento.addEventListener("click", handler);      // Click
elemento.addEventListener("dblclick", handler);   // Doble click
elemento.addEventListener("mouseenter", handler); // Mouse entra
elemento.addEventListener("mouseleave", handler); // Mouse sale
elemento.addEventListener("keydown", handler);    // Tecla presionada
elemento.addEventListener("submit", handler);     // Envío de formulario
elemento.addEventListener("change", handler);     // Cambio en input
elemento.addEventListener("focus", handler);      // Elemento enfocado
elemento.addEventListener("blur", handler);       // Elemento desenfocado

// Remover evento
elemento.removeEventListener("click", handler);

// Prevenir comportamiento por defecto
form.addEventListener("submit", (e) => {
    e.preventDefault();
    // Tu código
});
```

---

## 🔥 ES6+ Características Modernas

### Let y Const

```javascript
// let - scope de bloque
if (true) {
    let x = 10;
    // x solo existe aquí
}

// const - no puede reasignarse
const PI = 3.14159;
// PI = 3.14; // Error!

// Pero los objetos/arrays const pueden mutar
const arr = [1, 2, 3];
arr.push(4); // Válido
```

### Arrow Functions

```javascript
// Función tradicional
function suma(a, b) {
    return a + b;
}

// Arrow function
const suma = (a, b) => a + b;

// Si solo hay un parámetro
const doble = x => x * 2;

// Sin parámetros
const saludar = () => console.log("Hola");
```

### Destructuring

```javascript
// Arrays
const [a, b, c] = [1, 2, 3];

// Objetos
const { nombre, edad } = persona;

// En funciones
function imprimir({ nombre, edad }) {
    console.log(nombre, edad);
}
```

### Spread y Rest

```javascript
// Spread - expandir elementos
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5]; // [1, 2, 3, 4, 5]

const obj1 = { a: 1, b: 2 };
const obj2 = { ...obj1, c: 3 }; // { a: 1, b: 2, c: 3 }

// Rest - agrupar elementos
function sumar(...numeros) {
    return numeros.reduce((a, b) => a + b, 0);
}
```

### Template Literals

```javascript
const nombre = "Ana";
const mensaje = `Hola, ${nombre}!`;

const html = `
    <div>
        <h1>${titulo}</h1>
        <p>${contenido}</p>
    </div>
`;
```

### Módulos (Import/Export)

```javascript
// Exportar (archivo utils.js)
export const PI = 3.14159;
export function sumar(a, b) {
    return a + b;
}

// Export por defecto
export default function multiplicar(a, b) {
    return a * b;
}

// Importar (en otro archivo)
import multiplicar, { PI, sumar } from './utils.js';
```

### Optional Chaining

```javascript
// Sin optional chaining
const ciudad = persona && persona.direccion && persona.direccion.ciudad;

// Con optional chaining
const ciudad = persona?.direccion?.ciudad;
```

### Nullish Coalescing

```javascript
// Valor por defecto solo si es null o undefined
const valor = variable ?? "valor por defecto";

// vs OR que considera falsy (0, "", false)
const valor = variable || "valor por defecto";
```

---

## 💡 Consejos y Mejores Prácticas

### Nomenclatura

```javascript
// camelCase para variables y funciones
const miVariable = "valor";
function obtenerDatos() {}

// PascalCase para clases y constructores
class MiClase {}

// UPPERCASE para constantes globales
const API_URL = "https://api.ejemplo.com";
const MAX_INTENTOS = 3;

// Nombres descriptivos
// ❌ Mal
const d = new Date();
const x = calcular();

// ✅ Bien
const fechaActual = new Date();
const precioTotal = calcularPrecio();
```

### Buenas prácticas

```javascript
// ✅ Usa const por defecto, let solo si necesitas reasignar
const edad = 25;
let contador = 0;

// ✅ Usa === en vez de ==
if (valor === 5) {}  // Comparación estricta

// ✅ Usa arrow functions para callbacks
array.map(item => item * 2);

// ✅ Maneja errores
try {
    // código que puede fallar
} catch (error) {
    console.error(error);
}

// ✅ Usa async/await en vez de .then()
async function obtenerDatos() {
    const response = await fetch(url);
    const data = await response.json();
    return data;
}

// ✅ Destructuring para código más limpio
const { nombre, edad } = persona;

// ✅ Evita anidar demasiado
// ❌ Mal
if (condicion1) {
    if (condicion2) {
        if (condicion3) {
            // código
        }
    }
}

// ✅ Bien
if (!condicion1) return;
if (!condicion2) return;
if (!condicion3) return;
// código
```

---

## 🐛 Debugging

### Console

```javascript
// Básico
console.log("Mensaje");
console.log(variable);
console.log("Texto", variable, objeto);

// Otros métodos
console.error("Error!");
console.warn("Advertencia");
console.info("Información");
console.table([{a: 1, b: 2}, {a: 3, b: 4}]); // Tabla

// Agrupar
console.group("Grupo");
console.log("Mensaje 1");
console.log("Mensaje 2");
console.groupEnd();

// Tiempo
console.time("operacion");
// código
console.timeEnd("operacion"); // "operacion: 0.123ms"
```

### Debugger

```javascript
function calcular(x, y) {
    debugger; // El navegador pausará aquí
    return x + y;
}
```

---

## 📚 Recursos Adicionales

- 📖 [MDN Web Docs](https://developer.mozilla.org/es/) - Documentación oficial
- 🎓 [JavaScript.info](https://javascript.info/) - Tutorial completo
- 💪 [Ejercicios en Codewars](https://www.codewars.com/)
- 🎮 [freeCodeCamp](https://www.freecodecamp.org/) - Cursos interactivos
- 📕 "Eloquent JavaScript" - Libro gratuito
- 🔍 [Can I Use](https://caniuse.com/) - Compatibilidad de características

---

## 🚀 Siguiente Nivel

Una vez domines JavaScript básico, explora:

- ⚛️ **React** - Librería para interfaces de usuario
- 📦 **Node.js** - JavaScript en el servidor
- 📘 **TypeScript** - JavaScript con tipos estáticos
- 🎨 **Framework CSS** - Tailwind, Bootstrap
- 🧪 **Testing** - Jest, Testing Library
- 📦 **Build Tools** - Webpack, Vite
- 🔄 **State Management** - Redux, Zustand
- 🌐 **APIs** - REST, GraphQL

---

## ⚡ Atajos de Código Útiles

```javascript
// Convertir a número
+"42"                    // 42
Number("42")             // 42

// Convertir a string
42 + ""                  // "42"
String(42)               // "42"

// Convertir a boolean
!!"texto"                // true
Boolean("texto")         // true

// Valores por defecto
const nombre = input || "Invitado";
const edad = valor ?? 18;

// Condicional inline
const mensaje = esAdmin && "Bienvenido Admin";

// Intercambiar variables
[a, b] = [b, a];

// Eliminar duplicados de array
const unicos = [...new Set(array)];

// Generar array de números
const numeros = Array.from({ length: 5 }, (_, i) => i + 1); // [1,2,3,4,5]
const numeros2 = [...Array(5)].map((_, i) => i + 1);

// Objeto desde arrays
const obj = Object.fromEntries([["a", 1], ["b", 2]]); // {a: 1, b: 2}
```

---

## 🎯 Ejercicios Recomendados

Para practicar JavaScript:

1. 🎮 Crear un juego simple (tres en raya, memoria)
2. 📝 Lista de tareas (TODO list)
3. 🔍 Buscador que filtre en tiempo real
4. 🎨 Galería de imágenes con modal
5. ⏰ Cronómetro o temporizador
6. 🌡️ App del clima usando API
7. 📊 Calculadora
8. 🎲 Generador de números aleatorios
9. 📋 Formulario con validación
10. 🔄 Consumir API y mostrar datos

---

## 🆘 Errores Comunes

```javascript
// ❌ Olvidar return en arrow function
const suma = (a, b) => { a + b }; // undefined
// ✅
const suma = (a, b) => a + b;
// o
const suma = (a, b) => { return a + b; };

// ❌ Modificar array durante iteración
array.forEach((item, index) => {
    array.splice(index, 1); // ¡Problema!
});
// ✅
const filtrado = array.filter(condicion);

// ❌ Comparación con ==
"5" == 5  // true (convierte tipos)
// ✅
"5" === 5  // false (estricto)

// ❌ Olvidar await
const data = obtenerDatos(); // Promise pendiente
// ✅
const data = await obtenerDatos();

// ❌ this en arrow function
const obj = {
    nombre: "Ana",
    saludar: () => {
        console.log(this.nombre); // undefined
    }
};
// ✅
const obj = {
    nombre: "Ana",
    saludar() {
        console.log(this.nombre); // "Ana"
    }
};
```