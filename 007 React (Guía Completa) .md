# React - Guía Completa y Profunda

## 📚 Tabla de Contenidos

1. [Introducción a React](#introducción-a-react)
2. [Configuración del Entorno](#configuración-del-entorno)
3. [Componentes](#componentes)
4. [JSX - JavaScript XML](#jsx-javascript-xml)
5. [Props - Propiedades](#props-propiedades)
6. [State - Estado](#state-estado)
7. [Hooks Fundamentales](#hooks-fundamentales)
8. [Eventos en React](#eventos-en-react)
9. [Renderizado Condicional](#renderizado-condicional)
10. [Listas y Keys](#listas-y-keys)
11. [Formularios](#formularios)
12. [Hooks Avanzados](#hooks-avanzados)
13. [Context API](#context-api)
14. [Custom Hooks](#custom-hooks)
15. [Ciclo de Vida](#ciclo-de-vida)
16. [Optimización y Performance](#optimización-y-performance)
17. [React Router](#react-router)
18. [Buenas Prácticas](#buenas-prácticas)

---

## Introducción a React

### ¿Qué es React?

React es una **biblioteca de JavaScript** creada por **Facebook (Meta)** en 2013 para construir interfaces de usuario interactivas y dinámicas. No es un framework completo (como Angular), sino una biblioteca enfocada en la capa de vista.

### Características Principales

- **Componentes**: Todo se construye con componentes reutilizables
- **Virtual DOM**: Actualiza eficientemente solo lo necesario
- **Unidireccional**: Flujo de datos de padre a hijo
- **JSX**: Sintaxis que combina JavaScript y HTML
- **Declarativo**: Describes cómo debe verse la UI

### ¿Por qué React?

- ✅ Componentes reutilizables
- ✅ Gran ecosistema y comunidad
- ✅ Performance optimizado
- ✅ React Native para apps móviles
- ✅ Ampliamente usado en la industria

---

## Configuración del Entorno

### Crear una Aplicación con Vite (Recomendado)

```bash
# Crear proyecto
npm create vite@latest mi-app -- --template react

# Entrar al directorio
cd mi-app

# Instalar dependencias
npm install

# Ejecutar en desarrollo
npm run dev
```

### Estructura de Carpetas Básica

```
mi-app/
├── node_modules/
├── public/
├── src/
│   ├── components/      # Componentes reutilizables
│   ├── pages/          # Páginas/vistas
│   ├── hooks/          # Custom hooks
│   ├── context/        # Context API
│   ├── utils/          # Funciones auxiliares
│   ├── App.jsx         # Componente principal
│   └── main.jsx        # Punto de entrada
├── index.html
├── package.json
└── vite.config.js
```

### Alternativa: Create React App (Tradicional)

```bash
npx create-react-app mi-app
cd mi-app
npm start
```

---

## Componentes

### Tipos de Componentes

React tiene dos formas principales de crear componentes:

#### 1. Componentes Funcionales (Modernos - Recomendados)

```jsx
// Componente simple
function Saludo() {
  return <h1>¡Hola, mundo!</h1>;
}

// Arrow function
const Saludo = () => {
  return <h1>¡Hola, mundo!</h1>;
};

// Return implícito (una sola línea)
const Saludo = () => <h1>¡Hola, mundo!</h1>;

// Export por defecto
export default Saludo;
```

#### 2. Componentes de Clase (Antiguos - Legacy)

```jsx
import React, { Component } from 'react';

class Saludo extends Component {
  render() {
    return <h1>¡Hola, mundo!</h1>;
  }
}

export default Saludo;
```

⚠️ **Nota**: Los componentes funcionales con Hooks son el estándar actual.

### Estructura de un Componente Funcional

```jsx
import React from 'react';
import './MiComponente.css';

const MiComponente = () => {
  // 1. Hooks y estado
  const [contador, setContador] = React.useState(0);
  
  // 2. Funciones auxiliares
  const incrementar = () => {
    setContador(contador + 1);
  };
  
  // 3. JSX de retorno
  return (
    <div className="mi-componente">
      <h1>Contador: {contador}</h1>
      <button onClick={incrementar}>Incrementar</button>
    </div>
  );
};

export default MiComponente;
```

### Importar y Usar Componentes

```jsx
// App.jsx
import Saludo from './components/Saludo';
import Contador from './components/Contador';

function App() {
  return (
    <div className="App">
      <Saludo />
      <Contador />
    </div>
  );
}

export default App;
```

---

## JSX - JavaScript XML

### ¿Qué es JSX?

JSX es una extensión de sintaxis para JavaScript que permite escribir código similar a HTML dentro de JavaScript.

```jsx
// JSX
const elemento = <h1>Hola, mundo</h1>;

// Se compila a JavaScript puro
const elemento = React.createElement('h1', null, 'Hola, mundo');
```

### Reglas de JSX

#### 1. Un Solo Elemento Raíz

```jsx
// ❌ Error: Múltiples elementos raíz
return (
  <h1>Título</h1>
  <p>Párrafo</p>
);

// ✅ Correcto: Envueltos en un div
return (
  <div>
    <h1>Título</h1>
    <p>Párrafo</p>
  </div>
);

// ✅ Correcto: Fragment (no añade nodo al DOM)
return (
  <>
    <h1>Título</h1>
    <p>Párrafo</p>
  </>
);
```

#### 2. className en lugar de class

```jsx
// ❌ Incorrecto
<div class="container">Contenido</div>

// ✅ Correcto
<div className="container">Contenido</div>
```

#### 3. Cerrar Todas las Etiquetas

```jsx
// ❌ Incorrecto
<img src="foto.jpg">
<input type="text">

// ✅ Correcto
<img src="foto.jpg" />
<input type="text" />
```

#### 4. camelCase para Atributos

```jsx
// HTML tradicional
<button onclick="handleClick()">Click</button>

// JSX
<button onClick={handleClick}>Click</button>
```

### Expresiones JavaScript en JSX

```jsx
const nombre = "Ana";
const edad = 25;

return (
  <div>
    <h1>Hola, {nombre}</h1>
    <p>Tienes {edad} años</p>
    <p>El doble de tu edad es {edad * 2}</p>
    <p>{edad >= 18 ? "Eres mayor" : "Eres menor"}</p>
  </div>
);
```

### Estilos en JSX

```jsx
// Objeto de estilos
const estilos = {
  color: 'blue',
  fontSize: '20px',
  backgroundColor: 'lightgray'
};

// Inline styles
<div style={estilos}>Texto estilizado</div>

// Directamente
<div style={{ color: 'red', padding: '10px' }}>
  Texto
</div>
```

---

## Props - Propiedades

### ¿Qué son las Props?

Las **props** (propiedades) son datos que se pasan de un componente padre a un componente hijo. Son **inmutables** (solo lectura).

### Pasar Props

```jsx
// Componente padre
function App() {
  return (
    <div>
      <Saludo nombre="Ana" edad={25} />
      <Saludo nombre="Carlos" edad={30} />
    </div>
  );
}
```

### Recibir Props

```jsx
// Opción 1: Objeto props
function Saludo(props) {
  return (
    <div>
      <h1>Hola, {props.nombre}</h1>
      <p>Tienes {props.edad} años</p>
    </div>
  );
}

// Opción 2: Destructuring (Recomendado)
function Saludo({ nombre, edad }) {
  return (
    <div>
      <h1>Hola, {nombre}</h1>
      <p>Tienes {edad} años</p>
    </div>
  );
}
```

### Props por Defecto

```jsx
function Saludo({ nombre = "Invitado", edad = 0 }) {
  return (
    <div>
      <h1>Hola, {nombre}</h1>
      <p>Tienes {edad} años</p>
    </div>
  );
}

// Uso
<Saludo />  // nombre="Invitado", edad=0
```

### Props Children

```jsx
// Componente contenedor
function Card({ children, titulo }) {
  return (
    <div className="card">
      <h2>{titulo}</h2>
      <div className="card-body">
        {children}
      </div>
    </div>
  );
}

// Uso
<Card titulo="Mi Tarjeta">
  <p>Este es el contenido de la tarjeta</p>
  <button>Click aquí</button>
</Card>
```

### Pasar Funciones como Props

```jsx
// Padre
function App() {
  const manejarClick = (mensaje) => {
    alert(mensaje);
  };
  
  return <Boton onClick={manejarClick} />;
}

// Hijo
function Boton({ onClick }) {
  return (
    <button onClick={() => onClick("¡Hola!")}>
      Saludar
    </button>
  );
}
```

---

## State - Estado

### ¿Qué es el State?

El **state** es un objeto que almacena datos que pueden cambiar durante el ciclo de vida del componente. Cuando el estado cambia, el componente se re-renderiza.

### useState Hook

```jsx
import { useState } from 'react';

function Contador() {
  // [valor, función para actualizar]
  const [contador, setContador] = useState(0);
  
  return (
    <div>
      <p>Contador: {contador}</p>
      <button onClick={() => setContador(contador + 1)}>
        Incrementar
      </button>
    </div>
  );
}
```

### Estado con Diferentes Tipos

```jsx
function Ejemplos() {
  // Número
  const [edad, setEdad] = useState(25);
  
  // String
  const [nombre, setNombre] = useState("Ana");
  
  // Boolean
  const [activo, setActivo] = useState(true);
  
  // Array
  const [items, setItems] = useState([1, 2, 3]);
  
  // Objeto
  const [usuario, setUsuario] = useState({
    nombre: "Ana",
    edad: 25
  });
  
  return <div>Estados diversos</div>;
}
```

### Actualizar Estado Correctamente

```jsx
function Contador() {
  const [contador, setContador] = useState(0);
  
  // ❌ Incorrecto: No mutar directamente
  // contador = contador + 1;
  
  // ✅ Correcto: Usar la función setter
  const incrementar = () => {
    setContador(contador + 1);
  };
  
  // ✅ Mejor: Función callback (para valores previos)
  const incrementarConCallback = () => {
    setContador(prev => prev + 1);
  };
  
  // Múltiples actualizaciones
  const incrementarVarias = () => {
    // ❌ Esto solo incrementa 1 vez
    setContador(contador + 1);
    setContador(contador + 1);
    setContador(contador + 1);
    
    // ✅ Esto incrementa 3 veces
    setContador(prev => prev + 1);
    setContador(prev => prev + 1);
    setContador(prev => prev + 1);
  };
  
  return (
    <div>
      <p>{contador}</p>
      <button onClick={incrementarConCallback}>+1</button>
    </div>
  );
}
```

### Actualizar Arrays en el Estado

```jsx
function ListaTareas() {
  const [tareas, setTareas] = useState(['Tarea 1', 'Tarea 2']);
  
  // Agregar elemento
  const agregarTarea = () => {
    setTareas([...tareas, 'Nueva tarea']);
  };
  
  // Eliminar elemento
  const eliminarTarea = (indice) => {
    setTareas(tareas.filter((_, i) => i !== indice));
  };
  
  // Actualizar elemento
  const actualizarTarea = (indice, nuevoTexto) => {
    setTareas(tareas.map((tarea, i) => 
      i === indice ? nuevoTexto : tarea
    ));
  };
  
  return (
    <div>
      {tareas.map((tarea, i) => (
        <div key={i}>
          <span>{tarea}</span>
          <button onClick={() => eliminarTarea(i)}>Eliminar</button>
        </div>
      ))}
      <button onClick={agregarTarea}>Agregar</button>
    </div>
  );
}
```

### Actualizar Objetos en el Estado

```jsx
function Perfil() {
  const [usuario, setUsuario] = useState({
    nombre: 'Ana',
    edad: 25,
    ciudad: 'Madrid'
  });
  
  // Actualizar una propiedad
  const actualizarNombre = (nuevoNombre) => {
    setUsuario({
      ...usuario,
      nombre: nuevoNombre
    });
  };
  
  // Actualizar múltiples propiedades
  const actualizarDatos = () => {
    setUsuario({
      ...usuario,
      edad: 26,
      ciudad: 'Barcelona'
    });
  };
  
  return (
    <div>
      <p>{usuario.nombre} - {usuario.edad} - {usuario.ciudad}</p>
      <button onClick={() => actualizarNombre('Carlos')}>
        Cambiar nombre
      </button>
    </div>
  );
}
```

---

## Hooks Fundamentales

### useEffect

El hook `useEffect` permite ejecutar **efectos secundarios** en componentes funcionales (llamadas a APIs, suscripciones, timers, etc.).

```jsx
import { useState, useEffect } from 'react';

function Ejemplo() {
  const [contador, setContador] = useState(0);
  
  // Se ejecuta después de cada render
  useEffect(() => {
    console.log('Componente renderizado');
  });
  
  // Se ejecuta solo al montar el componente
  useEffect(() => {
    console.log('Componente montado');
  }, []);
  
  // Se ejecuta cuando 'contador' cambia
  useEffect(() => {
    console.log(`Contador cambió a: ${contador}`);
  }, [contador]);
  
  // Cleanup (limpieza)
  useEffect(() => {
    const timer = setInterval(() => {
      console.log('Tick');
    }, 1000);
    
    // Función de limpieza
    return () => {
      clearInterval(timer);
    };
  }, []);
  
  return <div>{contador}</div>;
}
```

### Casos de Uso de useEffect

#### Fetch de Datos

```jsx
function Usuarios() {
  const [usuarios, setUsuarios] = useState([]);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    const fetchUsuarios = async () => {
      try {
        const response = await fetch('https://api.example.com/users');
        const data = await response.json();
        setUsuarios(data);
      } catch (error) {
        console.error('Error:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchUsuarios();
  }, []);
  
  if (loading) return <p>Cargando...</p>;
  
  return (
    <ul>
      {usuarios.map(usuario => (
        <li key={usuario.id}>{usuario.nombre}</li>
      ))}
    </ul>
  );
}
```

#### Actualizar Título del Documento

```jsx
function Contador() {
  const [contador, setContador] = useState(0);
  
  useEffect(() => {
    document.title = `Clicks: ${contador}`;
  }, [contador]);
  
  return (
    <button onClick={() => setContador(contador + 1)}>
      Click me ({contador})
    </button>
  );
}
```

#### Suscripción a Eventos

```jsx
function TamañoVentana() {
  const [ancho, setAncho] = useState(window.innerWidth);
  
  useEffect(() => {
    const manejarResize = () => {
      setAncho(window.innerWidth);
    };
    
    window.addEventListener('resize', manejarResize);
    
    // Cleanup: remover el listener
    return () => {
      window.removeEventListener('resize', manejarResize);
    };
  }, []);
  
  return <p>Ancho: {ancho}px</p>;
}
```

---

## Eventos en React

### Manejo de Eventos

```jsx
function Eventos() {
  // Función manejadora
  const manejarClick = () => {
    console.log('¡Click!');
  };
  
  // Con parámetros
  const manejarClickConParam = (nombre) => {
    console.log(`Hola, ${nombre}`);
  };
  
  // Evento del navegador
  const manejarClickEvento = (e) => {
    console.log('Tipo de evento:', e.type);
    console.log('Elemento:', e.target);
  };
  
  return (
    <div>
      {/* Función directa */}
      <button onClick={manejarClick}>Click simple</button>
      
      {/* Arrow function inline */}
      <button onClick={() => console.log('Inline')}>
        Click inline
      </button>
      
      {/* Con parámetros */}
      <button onClick={() => manejarClickConParam('Ana')}>
        Click con parámetro
      </button>
      
      {/* Con evento */}
      <button onClick={manejarClickEvento}>
        Click con evento
      </button>
    </div>
  );
}
```

### Eventos Comunes

```jsx
function EventosComunes() {
  return (
    <div>
      {/* Click */}
      <button onClick={() => console.log('Click')}>Click</button>
      
      {/* Doble click */}
      <button onDoubleClick={() => console.log('Doble click')}>
        Doble Click
      </button>
      
      {/* Mouse over/out */}
      <div 
        onMouseEnter={() => console.log('Mouse entró')}
        onMouseLeave={() => console.log('Mouse salió')}
      >
        Pasa el mouse
      </div>
      
      {/* Input change */}
      <input 
        type="text"
        onChange={(e) => console.log(e.target.value)}
        placeholder="Escribe..."
      />
      
      {/* Submit */}
      <form onSubmit={(e) => {
        e.preventDefault();
        console.log('Formulario enviado');
      }}>
        <button type="submit">Enviar</button>
      </form>
      
      {/* Teclado */}
      <input
        onKeyDown={(e) => console.log('Tecla:', e.key)}
        onKeyUp={(e) => console.log('Tecla soltada')}
      />
      
      {/* Focus */}
      <input
        onFocus={() => console.log('Focus')}
        onBlur={() => console.log('Blur')}
      />
    </div>
  );
}
```

### Prevenir Comportamiento por Defecto

```jsx
function FormularioEjemplo() {
  const manejarSubmit = (e) => {
    e.preventDefault(); // Prevenir recarga de página
    console.log('Formulario procesado sin recargar');
  };
  
  const manejarClick = (e) => {
    e.stopPropagation(); // Detener propagación del evento
    console.log('Click detenido');
  };
  
  return (
    <form onSubmit={manejarSubmit}>
      <input type="text" />
      <button type="submit">Enviar</button>
    </form>
  );
}
```

---

## Renderizado Condicional

### If/Else con Variables

```jsx
function Saludo({ estaLogueado }) {
  let mensaje;
  
  if (estaLogueado) {
    mensaje = <h1>Bienvenido de vuelta</h1>;
  } else {
    mensaje = <h1>Por favor inicia sesión</h1>;
  }
  
  return <div>{mensaje}</div>;
}
```

### Operador Ternario

```jsx
function Saludo({ estaLogueado }) {
  return (
    <div>
      {estaLogueado ? (
        <h1>Bienvenido de vuelta</h1>
      ) : (
        <h1>Por favor inicia sesión</h1>
      )}
    </div>
  );
}
```

### AND Lógico (&&)

```jsx
function Mensajes({ mensajes }) {
  return (
    <div>
      {mensajes.length > 0 && (
        <p>Tienes {mensajes.length} mensajes nuevos</p>
      )}
      
      {/* Cuidado con valores falsy */}
      {mensajes.length > 0 && <p>Hay mensajes</p>}
    </div>
  );
}
```

### Múltiples Condiciones

```jsx
function Estado({ estado }) {
  return (
    <div>
      {estado === 'cargando' && <p>Cargando...</p>}
      {estado === 'error' && <p>Error al cargar</p>}
      {estado === 'exitoso' && <p>Datos cargados</p>}
    </div>
  );
}
```

### Early Return

```jsx
function Usuario({ usuario }) {
  // Retorno temprano si no hay usuario
  if (!usuario) {
    return <p>No hay usuario</p>;
  }
  
  // Código principal
  return (
    <div>
      <h1>{usuario.nombre}</h1>
      <p>{usuario.email}</p>
    </div>
  );
}
```

---

## Listas y Keys

### Renderizar Listas

```jsx
function ListaNumeros() {
  const numeros = [1, 2, 3, 4, 5];
  
  return (
    <ul>
      {numeros.map((numero) => (
        <li key={numero}>{numero}</li>
      ))}
    </ul>
  );
}
```

### Lista de Objetos

```jsx
function ListaUsuarios() {
  const usuarios = [
    { id: 1, nombre: 'Ana', edad: 25 },
    { id: 2, nombre: 'Carlos', edad: 30 },
    { id: 3, nombre: 'Eva', edad: 22 }
  ];
  
  return (
    <ul>
      {usuarios.map((usuario) => (
        <li key={usuario.id}>
          {usuario.nombre} - {usuario.edad} años
        </li>
      ))}
    </ul>
  );
}
```

### Importancia de Keys

```jsx
// ❌ Incorrecto: Usar índice como key (solo si la lista nunca cambia)
{items.map((item, index) => (
  <li key={index}>{item}</li>
))}

// ✅ Correcto: Usar ID único
{items.map((item) => (
  <li key={item.id}>{item.nombre}</li>
))}

// ⚠️ Aceptable: Si no hay ID y la lista es estática
{items.map((item, index) => (
  <li key={`item-${index}`}>{item}</li>
))}
```

### Componentes en Listas

```jsx
function TarjetaUsuario({ usuario }) {
  return (
    <div className="tarjeta">
      <h3>{usuario.nombre}</h3>
      <p>{usuario.email}</p>
    </div>
  );
}

function ListaUsuarios() {
  const usuarios = [
    { id: 1, nombre: 'Ana', email: 'ana@email.com' },
    { id: 2, nombre: 'Carlos', email: 'carlos@email.com' }
  ];
  
  return (
    <div>
      {usuarios.map((usuario) => (
        <TarjetaUsuario key={usuario.id} usuario={usuario} />
      ))}
    </div>
  );
}
```

### Filtrar y Mapear

```jsx
function ListaFiltrada() {
  const productos = [
    { id: 1, nombre: 'Laptop', precio: 1000, disponible: true },
    { id: 2, nombre: 'Mouse', precio: 20, disponible: false },
    { id: 3, nombre: 'Teclado', precio: 50, disponible: true }
  ];
  
  return (
    <ul>
      {productos
        .filter(p => p.disponible)
        .map(producto => (
          <li key={producto.id}>
            {producto.nombre} - ${producto.precio}
          </li>
        ))
      }
    </ul>
  );
}
```

---

## Formularios

### Formulario Controlado (Recomendado)

```jsx
function Formulario() {
  const [nombre, setNombre] = useState('');
  const [email, setEmail] = useState('');
  
  const manejarSubmit = (e) => {
    e.preventDefault();
    console.log({ nombre, email });
  };
  
  return (
    <form onSubmit={manejarSubmit}>
      <input
        type="text"
        value={nombre}
        onChange={(e) => setNombre(e.target.value)}
        placeholder="Nombre"
      />
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
      />
      <button type="submit">Enviar</button>
    </form>
  );
}
```

### Formulario con Objeto de Estado

```jsx
function FormularioCompleto() {
  const [formulario, setFormulario] = useState({
    nombre: '',
    email: '',
    edad: '',
    pais: 'España'
  });
  
  const manejarCambio = (e) => {
    const { name, value } = e.target;
    setFormulario({
      ...formulario,
      [name]: value
    });
  };
  
  const manejarSubmit = (e) => {
    e.preventDefault();
    console.log(formulario);
  };
  
  return (
    <form onSubmit={manejarSubmit}>
      <input
        type="text"
        name="nombre"
        value={formulario.nombre}
        onChange={manejarCambio}
        placeholder="Nombre"
      />
      <input
        type="email"
        name="email"
        value={formulario.email}
        onChange={manejarCambio}
        placeholder="Email"
      />
      <input
        type="number"
        name="edad"
        value={formulario.edad}
        onChange={manejarCambio}
        placeholder="Edad"
      />
      <select
        name="pais"
        value={formulario.pais}
        onChange={manejarCambio}
      >
        <option value="España">España</option>
        <option value="México">México</option>
        <option value="Argentina">Argentina</option>
      </select>
      <button type="submit">Enviar</button>
    </form>
  );
}
```

### Checkbox y Radio

```jsx
function FormularioOpciones() {
  const [aceptado, setAceptado] = useState(false);
  const [genero, setGenero] = useState('');
  const [hobbies, setHobbies] = useState([]);
  
  const manejarHobby = (e) => {
    const { value, checked } = e.target;
    if (checked) {
      setHobbies([...hobbies, value]);
    } else {
      setHobbies(hobbies.filter(h => h !== value));
    }
  };
  
  return (
    <div>
      {/* Checkbox simple */}
      <label>
        <input
          type="checkbox"
          checked={aceptado}
          onChange={(e) => setAceptado(e.target.checked)}
        />
        Acepto términos y condiciones
      </label>
      
      {/* Radio buttons */}
      <div>
        <label>
          <input
            type="radio"
            value="masculino"
            checked={genero === 'masculino'}
            onChange={(e) => setGenero(e.target.value)}
          />
          Masculino
        </label>
        <label>
          <input
            type="radio"
            value="femenino"
            checked={genero === 'femenino'}
            onChange={(e) => setGenero(e.target.value)}
          />
          Femenino
        </label>
      </div>
      
      {/* Múltiples checkboxes */}
      <div>
        <label>
          <input
            type="checkbox"
            value="leer"
            onChange={manejarHobby}
          />
          Leer
        </label>
        <label>
          <input
            type="checkbox"
            value="deportes"
            onChange={manejarHobby}
          />
          Deportes
        </label>
      </div>
    </div>
  );
}
```

### Validación de Formularios

```jsx
function FormularioValidado() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errores, setErrores] = useState({});
  
  const validar = () => {
    const nuevosErrores = {};
    
    if (!email) {
      nuevosErrores.email = 'El email es requerido';
    } else if (!/\S+@\S+\.\S+/.test(email)) {
      nuevosErrores.email = 'Email inválido';
    }
    
    if (!password) {
      nuevosErrores.password = 'La contraseña es requerida';
    } else if (password.length < 6) {
      nuevosErrores.password = 'Mínimo 6 caracteres';
    }
    
    return nuevosErrores;
  };
  
  const manejarSubmit = (e) => {
    e.preventDefault();
    const nuevosErrores = validar();
    
    if (Object.keys(nuevosErrores).length > 0) {
      setErrores(nuevosErrores);
    } else {
      setErrores({});
      console.log('Formulario válido', { email, password });
    }
  };
  
  return (
    <form onSubmit={manejarSubmit}>
      <div>
        <input
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          placeholder="Email"
        />
        {errores.email && <span className="error">{errores.email}</span>}
      </div>
      
      <div>
        <input
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          placeholder="Contraseña"
        />
        {errores.password && <span className="error">{errores.password}</span>}
      </div>
      
      <button type="submit">Enviar</button>
    </form>
  );
}
```

---

## Hooks Avanzados

### useRef

Permite crear referencias a elementos DOM o mantener valores mutables que no causan re-renders.

```jsx
import { useRef, useEffect } from 'react';

function EjemploRef() {
  const inputRef = useRef(null);
  const contadorRef = useRef(0);
  
  useEffect(() => {
    // Focus automático al montar
    inputRef.current.focus();
  }, []);
  
  const manejarClick = () => {
    // Acceder al input
    console.log(inputRef.current.value);
    
    // Incrementar sin re-render
    contadorRef.current += 1;
    console.log('Clicks:', contadorRef.current);
  };
  
  return (
    <div>
      <input ref={inputRef} type="text" />
      <button onClick={manejarClick}>Click</button>
    </div>
  );
}
```

### useMemo

Memoriza valores calculados para evitar cálculos costosos en cada render.

```jsx
import { useState, useMemo } from 'react';

function EjemploMemo() {
  const [numero, setNumero] = useState(0);
  const [contador, setContador] = useState(0);
  
  // Se recalcula solo cuando 'numero' cambia
  const factorial = useMemo(() => {
    console.log('Calculando factorial...');
    let resultado = 1;
    for (let i = 1; i <= numero; i++) {
      resultado *= i;
    }
    return resultado;
  }, [numero]);
  
  return (
    <div>
      <input
        type="number"
        value={numero}
        onChange={(e) => setNumero(Number(e.target.value))}
      />
      <p>Factorial: {factorial}</p>
      
      <button onClick={() => setContador(contador + 1)}>
        Contador: {contador}
      </button>
    </div>
  );
}
```

### useCallback

Memoriza funciones para evitar recrearlas en cada render.

```jsx
import { useState, useCallback } from 'react';

function Padre() {
  const [contador, setContador] = useState(0);
  
  // Se recrea solo cuando cambian las dependencias
  const incrementar = useCallback(() => {
    setContador(c => c + 1);
  }, []);
  
  return (
    <div>
      <p>Contador: {contador}</p>
      <Hijo onClick={incrementar} />
    </div>
  );
}

function Hijo({ onClick }) {
  console.log('Hijo renderizado');
  return <button onClick={onClick}>Incrementar</button>;
}
```

### useReducer

Alternativa a useState para estado complejo con lógica de actualización.

```jsx
import { useReducer } from 'react';

// Reducer function
const reducer = (state, action) => {
  switch (action.type) {
    case 'incrementar':
      return { contador: state.contador + 1 };
    case 'decrementar':
      return { contador: state.contador - 1 };
    case 'reset':
      return { contador: 0 };
    default:
      return state;
  }
};

function Contador() {
  const [state, dispatch] = useReducer(reducer, { contador: 0 });
  
  return (
    <div>
      <p>Contador: {state.contador}</p>
      <button onClick={() => dispatch({ type: 'incrementar' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrementar' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}
```

---

## Context API

Permite compartir datos entre componentes sin pasar props manualmente en cada nivel.

### Crear Context

```jsx
// UserContext.js
import { createContext, useState } from 'react';

export const UserContext = createContext();

export function UserProvider({ children }) {
  const [usuario, setUsuario] = useState(null);
  
  const login = (nombre) => {
    setUsuario({ nombre });
  };
  
  const logout = () => {
    setUsuario(null);
  };
  
  const value = {
    usuario,
    login,
    logout
  };
  
  return (
    <UserContext.Provider value={value}>
      {children}
    </UserContext.Provider>
  );
}
```

### Usar Context

```jsx
// App.js
import { UserProvider } from './UserContext';

function App() {
  return (
    <UserProvider>
      <Navbar />
      <Perfil />
    </UserProvider>
  );
}
```

```jsx
// Navbar.js
import { useContext } from 'react';
import { UserContext } from './UserContext';

function Navbar() {
  const { usuario, logout } = useContext(UserContext);
  
  return (
    <nav>
      {usuario ? (
        <>
          <span>Hola, {usuario.nombre}</span>
          <button onClick={logout}>Cerrar sesión</button>
        </>
      ) : (
        <span>No logueado</span>
      )}
    </nav>
  );
}
```

---

## Custom Hooks

Permiten reutilizar lógica con estado entre componentes.

### Ejemplo: useFetch

```jsx
import { useState, useEffect } from 'react';

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true);
        const response = await fetch(url);
        const json = await response.json();
        setData(json);
      } catch (err) {
        setError(err);
      } finally {
        setLoading(false);
      }
    };
    
    fetchData();
  }, [url]);
  
  return { data, loading, error };
}

// Uso
function App() {
  const { data, loading, error } = useFetch('https://api.example.com/users');
  
  if (loading) return <p>Cargando...</p>;
  if (error) return <p>Error: {error.message}</p>;
  
  return (
    <ul>
      {data.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

### Ejemplo: useLocalStorage

```jsx
import { useState, useEffect } from 'react';

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });
  
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);
  
  return [value, setValue];
}

// Uso
function App() {
  const [nombre, setNombre] = useLocalStorage('nombre', '');
  
  return (
    <input
      value={nombre}
      onChange={(e) => setNombre(e.target.value)}
    />
  );
}
```

---

## Ciclo de Vida

### Equivalencias con Hooks

| Clase | Hooks (useEffect) |
|-------|-------------------|
| componentDidMount | `useEffect(() => {}, [])` |
| componentDidUpdate | `useEffect(() => {}, [deps])` |
| componentWillUnmount | `useEffect(() => { return () => {} }, [])` |

```jsx
function Componente() {
  // componentDidMount
  useEffect(() => {
    console.log('Componente montado');
  }, []);
  
  // componentDidUpdate
  useEffect(() => {
    console.log('Componente actualizado');
  });
  
  // componentWillUnmount
  useEffect(() => {
    return () => {
      console.log('Componente desmontado');
    };
  }, []);
  
  return <div>Componente</div>;
}
```

---

## Optimización y Performance

### React.memo

Evita re-renders innecesarios de componentes.

```jsx
import React from 'react';

const Hijo = React.memo(({ nombre }) => {
  console.log('Hijo renderizado');
  return <p>{nombre}</p>;
});

function Padre() {
  const [contador, setContador] = useState(0);
  
  return (
    <div>
      <Hijo nombre="Ana" />
      <button onClick={() => setContador(c => c + 1)}>
        {contador}
      </button>
    </div>
  );
}
```

### Lazy Loading

Carga componentes solo cuando se necesitan.

```jsx
import { lazy, Suspense } from 'react';

const ComponentePesado = lazy(() => import('./ComponentePesado'));

function App() {
  return (
    <Suspense fallback={<div>Cargando...</div>}>
      <ComponentePesado />
    </Suspense>
  );
}
```

---

## React Router

### Instalación

```bash
npm install react-router-dom
```

### Configuración Básica

```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Inicio</Link>
        <Link to="/about">Acerca</Link>
        <Link to="/contacto">Contacto</Link>
      </nav>
      
      <Routes>
        <Route path="/" element={<Inicio />} />
        <Route path="/about" element={<About />} />
        <Route path="/contacto" element={<Contacto />} />
        <Route path="*" element={<NoEncontrado />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### Parámetros de Ruta

```jsx
import { useParams } from 'react-router-dom';

function Usuario() {
  const { id } = useParams();
  return <h1>Usuario ID: {id}</h1>;
}

// En Routes
<Route path="/usuario/:id" element={<Usuario />} />
```

### Navegación Programática

```jsx
import { useNavigate } from 'react-router-dom';

function Login() {
  const navigate = useNavigate();
  
  const manejarLogin = () => {
    // Lógica de login
    navigate('/dashboard');
  };
  
  return <button onClick={manejarLogin}>Login</button>;
}
```

---

## Buenas Prácticas

### Estructura de Archivos

```
src/
├── components/
│   ├── Button/
│   │   ├── Button.jsx
│   │   ├── Button.css
│   │   └── index.js
│   └── Card/
├── pages/
│   ├── Home.jsx
│   └── About.jsx
├── hooks/
│   └── useFetch.js
├── context/
│   └── UserContext.jsx
├── utils/
│   └── helpers.js
└── App.jsx
```

### Nomenclatura

```jsx
// Componentes: PascalCase
function MiComponente() {}

// Funciones: camelCase
const manejarClick = () => {};

// Constantes: MAYÚSCULAS
const API_URL = 'https://api.example.com';

// Archivos de componentes: PascalCase.jsx
// Button.jsx, UserCard.jsx
```

### Props Destructuring

```jsx
// ✅ Recomendado
function Saludo({ nombre, edad }) {
  return <p>{nombre} - {edad}</p>;
}

// ❌ Evitar
function Saludo(props) {
  return <p>{props.nombre} - {props.edad}</p>;
}
```

### Fragmentos

```jsx
// ✅ Usar fragmentos
return (
  <>
    <h1>Título</h1>
    <p>Párrafo</p>
  </>
);

// ❌ Evitar divs innecesarios
return (
  <div>
    <h1>Título</h1>
    <p>Párrafo</p>
  </div>
);
```

### Separar Lógica y Presentación

```jsx
// Componente contenedor (lógica)
function UsuariosContainer() {
  const [usuarios, setUsuarios] = useState([]);
  
  useEffect(() => {
    fetch('/api/usuarios')
      .then(res => res.json())
      .then(setUsuarios);
  }, []);
  
  return <UsuariosList usuarios={usuarios} />;
}

// Componente presentacional
function UsuariosList({ usuarios }) {
  return (
    <ul>
      {usuarios.map(u => (
        <li key={u.id}>{u.nombre}</li>
      ))}
    </ul>
  );
}
```

---

## 📖 Recursos Adicionales

- **Documentación oficial**: https://react.dev/
- **React Router**: https://reactrouter.com/
- **Awesome React**: https://github.com/enaqx/awesome-react
- **React Patterns**: https://reactpatterns.com/

---

## 🎯 Consejos Finales

1. **Practica constantemente**: Construye proyectos reales
2. **Lee la documentación oficial**: Es excelente y actualizada
3. **Usa las DevTools de React**: Para debugging
4. **Aprende los hooks**: Son fundamentales en React moderno
5. **Mantén componentes pequeños**: Un componente, una responsabilidad
6. **Evita prop drilling**: Usa Context API cuando sea necesario
7. **Optimiza cuando sea necesario**: No prematuramente
8. **Escribe código limpio**: Legible y mantenible