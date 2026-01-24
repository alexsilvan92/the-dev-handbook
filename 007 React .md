# React

Última edición: 24 de enero de 2026 11:52

# React - Guía Rápida y Chuleta de Referencia ⚡

## 🚀 Setup Rápido

```bash
# Crear proyecto (Vite - Recomendado)
npm create vite@latest mi-app -- --template react
cd mi-app
npm install
npm run dev

# Alternativa (Create React App)
npx create-react-app mi-app
cd mi-app
npm start

```

---

## 📦 Componente Básico

```jsx
import { useState } from 'react';

function MiComponente() {
  const [estado, setEstado] = useState(valor);

  const manejarClick = () => {
    // lógica
  };

  return (
    <div>
      <h1>Hola</h1>
      <button onClick={manejarClick}>Click</button>
    </div>
  );
}

export default MiComponente;

```

---

## 🎨 JSX - Reglas Esenciales

```jsx
// ✅ Un elemento raíz
return (
  <div>
    <h1>Título</h1>
    <p>Párrafo</p>
  </div>
);

// ✅ Fragment (sin nodo DOM)
return (
  <>
    <h1>Título</h1>
    <p>Párrafo</p>
  </>
);

// ✅ className, no class
<div className="container">Contenido</div>

// ✅ Cerrar todas las etiquetas
<img src="foto.jpg" />
<input type="text" />

// ✅ camelCase en atributos
<button onClick={func}>Click</button>
<div onMouseEnter={func}>Hover</div>

// ✅ Expresiones JS con {}
<h1>Hola, {nombre}</h1>
<p>{edad >= 18 ? "Mayor" : "Menor"}</p>

// ✅ Estilos inline
<div style={{ color: 'red', fontSize: '20px' }}>Texto</div>

```

---

## 📝 Props

```jsx
// Pasar props
<Saludo nombre="Ana" edad={25} activo={true} />
<Card titulo="Mi Card">{children}</Card>

// Recibir props (destructuring)
function Saludo({ nombre, edad = 18 }) {
  return <h1>Hola, {nombre}</h1>;
}

// Children
function Card({ children, titulo }) {
  return (
    <div>
      <h2>{titulo}</h2>
      {children}
    </div>
  );
}

// Función como prop
<Boton onClick={() => alert('Hola')} />

function Boton({ onClick }) {
  return <button onClick={onClick}>Click</button>;
}

```

---

## 🔄 useState - Estado

```jsx
import { useState } from 'react';

// Tipos básicos
const [numero, setNumero] = useState(0);
const [texto, setTexto] = useState("");
const [booleano, setBooleano] = useState(false);
const [array, setArray] = useState([]);
const [objeto, setObjeto] = useState({});

// Actualizar estado
setNumero(5);                    // Valor directo
setNumero(prev => prev + 1);     // Callback (recomendado)

// Array
setArray([...array, nuevoItem]);           // Añadir
setArray(array.filter((_, i) => i !== 2)); // Eliminar
setArray(array.map((item, i) =>            // Actualizar
  i === indice ? nuevoValor : item
));

// Objeto
setObjeto({ ...objeto, nombre: 'Ana' });
setObjeto(prev => ({ ...prev, edad: 26 }));

// Estado de objeto completo
const [form, setForm] = useState({
  nombre: '',
  email: ''
});

const handleChange = (e) => {
  const { name, value } = e.target;
  setForm({ ...form, [name]: value });
};

```

---

## ⚡ useEffect - Efectos

```jsx
import { useEffect } from 'react';

// Se ejecuta en cada render
useEffect(() => {
  console.log('Cada render');
});

// Solo al montar
useEffect(() => {
  console.log('Montado');
}, []);

// Cuando cambia una dependencia
useEffect(() => {
  console.log('Contador cambió');
}, [contador]);

// Con cleanup (limpieza)
useEffect(() => {
  const timer = setInterval(() => {}, 1000);

  return () => clearInterval(timer);
}, []);

// Fetch de datos
useEffect(() => {
  const fetchData = async () => {
    try {
      const res = await fetch('url');
      const data = await res.json();
      setData(data);
    } catch (error) {
      setError(error);
    } finally {
      setLoading(false);
    }
  };
  fetchData();
}, []);

```

---

## 🎯 Eventos

```jsx
// Click
<button onClick={() => console.log('Click')}>Click</button>
<button onClick={handleClick}>Click</button>

// Con parámetros
<button onClick={() => handleClick('Ana')}>Click</button>

// Con evento
const handleClick = (e) => {
  console.log(e.target);
};

// Eventos comunes
onClick         // Click
onDoubleClick   // Doble click
onChange        // Input cambió
onSubmit        // Submit form
onMouseEnter    // Mouse sobre
onMouseLeave    // Mouse fuera
onKeyDown       // Tecla presionada
onKeyUp         // Tecla soltada
onFocus         // Input enfocado
onBlur          // Input desenfocado

// Prevenir default
const handleSubmit = (e) => {
  e.preventDefault();
  // código
};

// Detener propagación
const handleClick = (e) => {
  e.stopPropagation();
};

```

---

## 🔀 Renderizado Condicional

```jsx
// Ternario
{isLoggedIn ? <Dashboard /> : <Login />}

// AND lógico
{messages.length > 0 && <p>{messages.length} mensajes</p>}

// Variable
let content;
if (isLoading) {
  content = <Spinner />;
} else if (error) {
  content = <Error />;
} else {
  content = <Data />;
}
return <div>{content}</div>;

// Early return
if (!user) return <p>No hay usuario</p>;

return <div>{user.name}</div>;

// Switch con objeto
const components = {
  loading: <Spinner />,
  error: <Error />,
  success: <Data />
};

return <div>{components[status]}</div>;

```

---

## 📋 Listas y Keys

```jsx
// Lista simple
const numeros = [1, 2, 3, 4, 5];
{numeros.map(num => <li key={num}>{num}</li>)}

// Lista de objetos
const users = [
  { id: 1, name: 'Ana' },
  { id: 2, name: 'Carlos' }
];

{users.map(user => (
  <li key={user.id}>{user.name}</li>
))}

// Con componente
{users.map(user => (
  <UserCard key={user.id} user={user} />
))}

// Filtrar y mapear
{products
  .filter(p => p.available)
  .map(p => (
    <Product key={p.id} product={p} />
  ))
}

// ⚠️ Keys
// ✅ Usar ID único
key={item.id}

// ❌ Evitar índice (solo si estática)
key={index}

```

---

## 📝 Formularios

```jsx
// Input controlado
const [value, setValue] = useState('');

<input
  type="text"
  value={value}
  onChange={(e) => setValue(e.target.value)}
  placeholder="Nombre"
/>

// Múltiples inputs
const [form, setForm] = useState({ name: '', email: '' });

const handleChange = (e) => {
  const { name, value } = e.target;
  setForm({ ...form, [name]: value });
};

<input name="name" value={form.name} onChange={handleChange} />
<input name="email" value={form.email} onChange={handleChange} />

// Select
<select value={selected} onChange={(e) => setSelected(e.target.value)}>
  <option value="1">Opción 1</option>
  <option value="2">Opción 2</option>
</select>

// Checkbox
<input
  type="checkbox"
  checked={checked}
  onChange={(e) => setChecked(e.target.checked)}
/>

// Radio
<input
  type="radio"
  value="option1"
  checked={selected === 'option1'}
  onChange={(e) => setSelected(e.target.value)}
/>

// Submit
<form onSubmit={(e) => {
  e.preventDefault();
  console.log(form);
}}>
  {/* inputs */}
  <button type="submit">Enviar</button>
</form>

```

---

## 🎣 Hooks Comunes

### useRef

```jsx
import { useRef, useEffect } from 'react';

const inputRef = useRef(null);
const counterRef = useRef(0);

// Focus automático
useEffect(() => {
  inputRef.current.focus();
}, []);

// Acceder al elemento
<input ref={inputRef} />

// Valor que no causa re-render
counterRef.current += 1;

```

### useMemo

```jsx
import { useMemo } from 'react';

// Memorizar cálculo costoso
const resultado = useMemo(() => {
  return calcularAlgoComplejo(valor);
}, [valor]); // Solo recalcula si 'valor' cambia

```

### useCallback

```jsx
import { useCallback } from 'react';

// Memorizar función
const handleClick = useCallback(() => {
  console.log('Click');
}, []); // Solo se crea una vez

```

### useReducer

```jsx
import { useReducer } from 'react';

const reducer = (state, action) => {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    default:
      return state;
  }
};

const [state, dispatch] = useReducer(reducer, { count: 0 });

<button onClick={() => dispatch({ type: 'increment' })}>+</button>

```

---

## 🌐 Context API

```jsx
// Crear contexto
import { createContext, useState, useContext } from 'react';

const UserContext = createContext();

// Provider
export function UserProvider({ children }) {
  const [user, setUser] = useState(null);

  const login = (userData) => setUser(userData);
  const logout = () => setUser(null);

  return (
    <UserContext.Provider value={{ user, login, logout }}>
      {children}
    </UserContext.Provider>
  );
}

// Usar en App
<UserProvider>
  <App />
</UserProvider>

// Consumir
function Navbar() {
  const { user, logout } = useContext(UserContext);

  return (
    <nav>
      {user ? (
        <>
          <span>{user.name}</span>
          <button onClick={logout}>Logout</button>
        </>
      ) : (
        <span>Guest</span>
      )}
    </nav>
  );
}

```

---

## 🔧 Custom Hooks

```jsx
// useFetch
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
  }, [url]);

  return { data, loading, error };
}

// Uso
const { data, loading, error } = useFetch('/api/users');

// useLocalStorage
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
const [name, setName] = useLocalStorage('name', '');

// useToggle
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = () => setValue(v => !v);
  return [value, toggle];
}

// Uso
const [isOpen, toggle] = useToggle();

```

---

## 🛣️ React Router

```bash
npm install react-router-dom

```

```jsx
import {
  BrowserRouter,
  Routes,
  Route,
  Link,
  useParams,
  useNavigate
} from 'react-router-dom';

// Setup básico
function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
        <Link to="/users/1">User 1</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users/:id" element={<User />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}

// Parámetros de ruta
function User() {
  const { id } = useParams();
  return <h1>User {id}</h1>;
}

// Navegación programática
function Login() {
  const navigate = useNavigate();

  const handleLogin = () => {
    // lógica
    navigate('/dashboard');
  };

  return <button onClick={handleLogin}>Login</button>;
}

// Navegación con estado
navigate('/dashboard', { state: { from: 'login' } });

// Regresar
navigate(-1);

```

---

## ⚡ Performance

```jsx
// React.memo - Evita re-renders innecesarios
import React from 'react';

const MiComponente = React.memo(({ prop }) => {
  return <div>{prop}</div>;
});

// Lazy loading
import { lazy, Suspense } from 'react';

const Heavy = lazy(() => import('./Heavy'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Heavy />
    </Suspense>
  );
}

// Code splitting por ruta
const Home = lazy(() => import('./pages/Home'));
const About = lazy(() => import('./pages/About'));

<Suspense fallback={<Spinner />}>
  <Routes>
    <Route path="/" element={<Home />} />
    <Route path="/about" element={<About />} />
  </Routes>
</Suspense>

```

---

## 📁 Estructura de Proyecto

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
│   ├── useFetch.js
│   └── useAuth.js
├── context/
│   └── UserContext.jsx
├── utils/
│   └── helpers.js
├── services/
│   └── api.js
├── App.jsx
├── main.jsx
└── index.css

```

---

## 🎯 Patrones Comunes

### Container/Presentational

```jsx
// Container (lógica)
function UsersContainer() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetchUsers().then(setUsers);
  }, []);

  return <UsersList users={users} />;
}

// Presentational (UI)
function UsersList({ users }) {
  return (
    <ul>
      {users.map(u => <li key={u.id}>{u.name}</li>)}
    </ul>
  );
}

```

### Render Props

```jsx
function DataProvider({ render, url }) {
  const { data, loading } = useFetch(url);
  return render({ data, loading });
}

<DataProvider
  url="/api/users"
  render={({ data, loading }) => (
    loading ? <Spinner /> : <List data={data} />
  )}
/>

```

### Compound Components

```jsx
function Tabs({ children }) {
  const [active, setActive] = useState(0);
  return <div>{children(active, setActive)}</div>;
}

<Tabs>
  {(active, setActive) => (
    <>
      <TabList active={active} setActive={setActive} />
      <TabPanel active={active} />
    </>
  )}
</Tabs>

```

---

## 💡 Tips y Trucos

```jsx
// Desestructurar props con resto
function Component({ title, ...rest }) {
  return <div {...rest}>{title}</div>;
}

// Operador de coalescencia nula
const value = data ?? 'default';

// Encadenamiento opcional
const name = user?.profile?.name;

// Múltiples estados a la vez
const [{ loading, error, data }, setState] = useState({
  loading: true,
  error: null,
  data: null
});

// Toggle booleano
setIsOpen(prev => !prev);

// Resetear formulario
const resetForm = () => {
  setForm({ name: '', email: '' });
};

// Evitar recrear funciones
const handleClick = useCallback(() => {
  console.log(value);
}, [value]);

// Debugear renders
useEffect(() => {
  console.log('Component rendered');
});

```

---

## 🚨 Errores Comunes

### 1. Mutar estado directamente

```jsx
// ❌ Mal
state.push(item);
setState(state);

// ✅ Bien
setState([...state, item]);

```

### 2. Olvidar dependencias en useEffect

```jsx
// ❌ Mal
useEffect(() => {
  fetchData(id);
}, []); // 'id' debería estar en deps

// ✅ Bien
useEffect(() => {
  fetchData(id);
}, [id]);

```

### 3. Keys en listas

```jsx
// ❌ Mal
{items.map((item, i) => <div key={i}>{item}</div>)}

// ✅ Bien
{items.map(item => <div key={item.id}>{item.name}</div>)}

```

### 4. Actualizar estado basado en estado anterior

```jsx
// ❌ Mal (puede ser inconsistente)
setCount(count + 1);

// ✅ Bien
setCount(prev => prev + 1);

```

### 5. Olvidar preventDefault

```jsx
// ❌ Mal
<form onSubmit={handleSubmit}>

// ✅ Bien
<form onSubmit={(e) => {
  e.preventDefault();
  handleSubmit();
}}>

```

---

## 🎨 Styling

```jsx
// CSS Modules
import styles from './Component.module.css';
<div className={styles.container}>Content</div>

// Inline styles
<div style={{ color: 'red', fontSize: 20 }}>Text</div>

// Conditional classes
<div className={`base ${isActive ? 'active' : ''}`}>

// Múltiples clases condicionales
<div className={[
  'base',
  isActive && 'active',
  isDisabled && 'disabled'
].filter(Boolean).join(' ')}>

// Template literals
<div className={`base ${isActive ? 'active' : 'inactive'}`}>

```

---

## 📦 Librerías Útiles

```bash
# Routing
npm install react-router-dom

# Forms
npm install react-hook-form

# Estado global
npm install zustand
npm install redux @reduxjs/toolkit

# UI Components
npm install @mui/material
npm install @chakra-ui/react

# HTTP requests
npm install axios

# Date handling
npm install date-fns

# Animaciones
npm install framer-motion

# Icons
npm install react-icons
npm install lucide-react

```

---

## ✅ Checklist de Buenas Prácticas

- [ ]  Componentes pequeños y enfocados
- [ ]  Usar destructuring en props
- [ ]  Memorizar callbacks costosos (useCallback)
- [ ]  Memorizar cálculos pesados (useMemo)
- [ ]  Keys únicas en listas
- [ ]  Evitar lógica en JSX
- [ ]  Separar lógica de presentación
- [ ]  Nombrar componentes con PascalCase
- [ ]  Usar fragmentos en lugar de divs innecesarios
- [ ]  Cleanup en useEffect cuando sea necesario
- [ ]  Validar propTypes o usar TypeScript
- [ ]  Evitar prop drilling excesivo
- [ ]  Extraer custom hooks para lógica reutilizable

---

## 🔗 Recursos

- **Docs**: https://react.dev/
- **Router**: https://reactrouter.com/
- **Patterns**: https://reactpatterns.com/
- **DevTools**: Chrome/Firefox extension

---

**🚀 ¡Practica y construye proyectos para dominar React!**