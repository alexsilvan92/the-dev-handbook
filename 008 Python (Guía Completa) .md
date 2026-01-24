# Python - Guía Completa y Profunda

## 📚 Tabla de Contenidos

1. [Introducción a Python](#introducción-a-python)
2. [Tipos de Datos](#tipos-de-datos)
3. [Variables y Operadores](#variables-y-operadores)
4. [Estructuras de Control](#estructuras-de-control)
5. [Funciones](#funciones)
6. [Listas y Estructuras de Datos](#listas-y-estructuras-de-datos)
7. [Programación Orientada a Objetos](#programación-orientada-a-objetos)
8. [Flask - Backend Web](#flask-backend-web)
9. [Buenas Prácticas (PEP 8)](#buenas-prácticas-pep-8)

---

## Introducción a Python

### ¿Qué es Python?

Python es un lenguaje de programación de alto nivel, interpretado y de propósito general, creado por **Guido van Rossum** en **1991**. Su filosofía enfatiza:

- **Legibilidad del código**: Sintaxis clara y limpia
- **Simplicidad**: Fácil de aprender y usar
- **Versatilidad**: Útil en múltiples dominios

### Áreas de Aplicación

- Desarrollo web (Django, Flask)
- Ciencia de datos y análisis
- Inteligencia artificial y Machine Learning
- Automatización y scripting
- Desarrollo de APIs

### Rendimiento: Python vs JavaScript

Aunque Python es interpretado, muchas operaciones se ejecutan mediante código compilado en C, lo que lo hace eficiente. La velocidad real depende más de **cómo se programa** que del lenguaje en sí.

**Ejemplo eficiente:**
```python
# Usando funciones nativas (rápido)
suma = sum(lista)
```

**Ejemplo menos eficiente:**
```python
# Bucle manual con operaciones innecesarias (más lento)
suma = 0
for x in lista:
    suma += x
```

---

## Tipos de Datos

### Tipos Básicos

| Tipo | Descripción | Ejemplo | Equivalente JS |
|------|-------------|---------|----------------|
| `int` | Números enteros | `42`, `-7` | `number` |
| `float` | Números decimales | `3.14`, `-0.5` | `number` |
| `str` | Cadenas de texto | `"hola"`, `'mundo'` | `string` |
| `bool` | Valores booleanos | `True`, `False` | `boolean` |
| `None` | Valor nulo | `None` | `null`/`undefined` |

### Colecciones

| Tipo | Descripción | Mutable | Ejemplo |
|------|-------------|---------|---------|
| `list` | Lista ordenada | ✅ | `[1, 2, 3]` |
| `tuple` | Tupla inmutable | ❌ | `(1, 2, 3)` |
| `dict` | Diccionario (clave-valor) | ✅ | `{"a": 1}` |
| `set` | Conjunto único | ✅ | `{1, 2, 3}` |

### Ejemplos de Declaración

```python
# Tipos básicos
entero = 10
decimal = 3.14
texto = "Hola mundo"
booleano = True
nulo = None

# Colecciones
lista = [1, 2, 3, 4, 5]
tupla = (10, 20, 30)
diccionario = {"nombre": "Ana", "edad": 25}
conjunto = {1, 2, 3, 3, 3}  # Los duplicados se eliminan automáticamente

# Verificar tipo
print(type(entero))  # <class 'int'>
print(type(lista))   # <class 'list'>
```

---

## Variables y Operadores

### Declaración de Variables

A diferencia de JavaScript, no se usa `let`, `const` o `var`:

```python
# Python
x = 5
nombre = "Carlos"
PI = 3.14159  # Convención: MAYÚSCULAS para constantes

# JavaScript (comparación)
# let x = 5;
# const nombre = "Carlos";
```

### Operadores de Comparación

| Operador | Descripción | Ejemplo | Resultado |
|----------|-------------|---------|-----------|
| `==` | Igual a | `5 == 5` | `True` |
| `!=` | Distinto de | `5 != 3` | `True` |
| `<` | Menor que | `3 < 5` | `True` |
| `>` | Mayor que | `5 > 3` | `True` |
| `<=` | Menor o igual | `5 <= 5` | `True` |
| `>=` | Mayor o igual | `5 >= 3` | `True` |

### Operadores de Identidad

```python
x = None
print(x is None)      # True - Verifica si es el mismo objeto
print(x is not None)  # False
```

### Operadores de Pertenencia

```python
lista = [1, 2, 3, 4, 5]
print(3 in lista)        # True - Está en la lista
print(10 not in lista)   # True - No está en la lista

texto = "Python"
print("Py" in texto)     # True - Subcadena presente
```

### Operadores Lógicos

| Operador | Descripción | Ejemplo |
|----------|-------------|---------|
| `and` | Y lógico | `True and False` → `False` |
| `or` | O lógico | `True or False` → `True` |
| `not` | Negación | `not True` → `False` |

```python
edad = 20
es_estudiante = True

# AND - Ambas deben ser verdaderas
if edad >= 18 and es_estudiante:
    print("Eres mayor de edad Y estudiante")

# OR - Al menos una debe ser verdadera
if edad < 18 or not es_estudiante:
    print("Eres menor de edad O no eres estudiante")

# NOT - Invierte el valor
if not es_estudiante:
    print("No eres estudiante")
```

---

## Estructuras de Control

### Condicionales: if, elif, else

**Sintaxis básica:**
```python
if condicion:
    # Código si es verdadero
elif otra_condicion:
    # Código si la segunda condición es verdadera
else:
    # Código si ninguna es verdadera
```

**Ejemplo práctico:**
```python
edad = 18

if edad >= 18:
    print("Eres mayor de edad")
    print("Puedes votar")
elif edad >= 13:
    print("Eres adolescente")
else:
    print("Eres niño")
```

⚠️ **Importante**: Python usa **indentación** (4 espacios) para definir bloques, no llaves `{}`.

### Switch/Match (Python 3.10+)

```python
def procesar_dia(dia):
    match dia:
        case 1:
            return "Lunes"
        case 2:
            return "Martes"
        case 3:
            return "Miércoles"
        case 4:
            return "Jueves"
        case 5:
            return "Viernes"
        case 6 | 7:  # Múltiples casos
            return "Fin de semana"
        case _:  # Default
            return "Día inválido"

print(procesar_dia(1))  # Lunes
print(procesar_dia(6))  # Fin de semana
```

### Bucles: for

**Iterar sobre listas:**
```python
frutas = ["manzana", "plátano", "cereza"]

for fruta in frutas:
    print(fruta)
```

**Usar range() para contar:**
```python
# range(inicio, fin, paso)
for i in range(5):        # 0, 1, 2, 3, 4
    print(i)

for i in range(2, 10, 2): # 2, 4, 6, 8
    print(i)

# Iterar con índice
for i in range(len(frutas)):
    print(f"Índice {i}: {frutas[i]}")
```

**enumerate() - Índice y valor juntos:**
```python
for indice, fruta in enumerate(frutas):
    print(f"{indice}: {fruta}")
# 0: manzana
# 1: plátano
# 2: cereza
```

### Bucles: while

```python
contador = 0
while contador < 5:
    print(contador)
    contador += 1

# Con control de flujo
while True:
    respuesta = input("¿Continuar? (s/n): ")
    if respuesta == 'n':
        break  # Salir del bucle
    if respuesta != 's':
        continue  # Saltar a la siguiente iteración
    print("Continuando...")
```

---

## Funciones

### Funciones con def

**Sintaxis básica:**
```python
def nombre_funcion(parametros):
    """Docstring: descripción de la función"""
    # Código
    return valor
```

**Ejemplos:**
```python
# Función simple
def saludar():
    print("¡Hola!")

# Función con parámetros
def suma(a, b):
    return a + b

resultado = suma(5, 3)  # 8

# Función con valores por defecto
def saludar(nombre="Mundo"):
    return f"Hola, {nombre}!"

print(saludar())         # Hola, Mundo!
print(saludar("Ana"))    # Hola, Ana!

# Función que retorna múltiples valores
def operaciones(a, b):
    suma = a + b
    resta = a - b
    multiplicacion = a * b
    return suma, resta, multiplicacion

s, r, m = operaciones(10, 5)
print(s, r, m)  # 15 5 50
```

### Funciones Lambda (Anónimas)

Las funciones lambda son útiles para operaciones simples de una sola línea:

```python
# Sintaxis: lambda parametros: expresion

# Función normal
def cuadrado(x):
    return x ** 2

# Equivalente con lambda
cuadrado_lambda = lambda x: x ** 2

print(cuadrado_lambda(4))  # 16

# Uso con map (aplicar función a todos los elementos)
numeros = [1, 2, 3, 4, 5]
cuadrados = list(map(lambda x: x ** 2, numeros))
print(cuadrados)  # [1, 4, 9, 16, 25]

# Uso con filter (filtrar elementos)
pares = list(filter(lambda x: x % 2 == 0, numeros))
print(pares)  # [2, 4]

# Uso con sorted (ordenar con criterio personalizado)
palabras = ["python", "js", "java", "c"]
ordenadas = sorted(palabras, key=lambda x: len(x))
print(ordenadas)  # ['c', 'js', 'java', 'python']
```

### Comparación: def vs lambda

| Aspecto | def | lambda |
|---------|-----|--------|
| Líneas | Múltiples | Una sola |
| Nombre | Sí | Anónima (pero se puede asignar) |
| Complejidad | Alta | Baja (operaciones simples) |
| Documentación | Sí (docstrings) | No |
| Uso típico | Funciones reutilizables | Callbacks, map, filter |

---

## Listas y Estructuras de Datos

### Listas (Arrays)

**Creación y acceso:**
```python
mi_lista = [1, 2, 3, 4, 5]

# Acceso por índice (comienza en 0)
print(mi_lista[0])   # 1
print(mi_lista[-1])  # 5 (último elemento)

# Slicing (rebanado)
print(mi_lista[1:4])   # [2, 3, 4] (índice 1 al 3)
print(mi_lista[:3])    # [1, 2, 3] (desde el inicio)
print(mi_lista[2:])    # [3, 4, 5] (hasta el final)
print(mi_lista[::2])   # [1, 3, 5] (saltos de 2)

# Longitud
print(len(mi_lista))  # 5
```

**Modificación:**
```python
mi_lista[0] = 99          # Cambiar elemento
print(mi_lista)           # [99, 2, 3, 4, 5]

mi_lista.append(6)        # Añadir al final
print(mi_lista)           # [99, 2, 3, 4, 5, 6]

mi_lista.insert(1, 100)   # Insertar en posición
print(mi_lista)           # [99, 100, 2, 3, 4, 5, 6]

mi_lista.extend([7, 8])   # Añadir múltiples elementos
print(mi_lista)           # [99, 100, 2, 3, 4, 5, 6, 7, 8]
```

**Eliminación:**
```python
mi_lista = [1, 2, 3, 4, 5]

elemento = mi_lista.pop()      # Elimina y devuelve el último
print(elemento)                # 5

elemento = mi_lista.pop(1)     # Elimina en índice 1
print(elemento)                # 2

mi_lista.remove(3)             # Elimina por valor (primera aparición)

del mi_lista[0]                # Elimina por índice (no devuelve)
```

**Métodos útiles:**
```python
lista = [3, 1, 4, 1, 5, 9, 2]

lista.sort()              # Ordena in-place
print(lista)              # [1, 1, 2, 3, 4, 5, 9]

lista_ordenada = sorted(lista)  # Devuelve nueva lista ordenada

lista.reverse()           # Invierte in-place
print(lista)              # [9, 5, 4, 3, 2, 1, 1]

print(lista.count(1))     # 2 (cuántas veces aparece)
print(lista.index(5))     # Índice de la primera aparición

# Comprensión de listas (list comprehension)
cuadrados = [x**2 for x in range(10)]
print(cuadrados)  # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

pares = [x for x in range(20) if x % 2 == 0]
print(pares)  # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```

### Tuplas (Inmutables)

```python
mi_tupla = (1, 2, 3)

# No se pueden modificar
# mi_tupla[0] = 99  # ❌ Error!

# Se puede acceder igual que listas
print(mi_tupla[0])  # 1

# Útiles para datos que no deben cambiar
coordenadas = (40.7128, -74.0060)  # Lat, Long de NYC

# Desempaquetado
x, y = coordenadas
print(f"Latitud: {x}, Longitud: {y}")
```

### Diccionarios (Objetos)

```python
# Creación
persona = {
    "nombre": "Ana",
    "edad": 25,
    "ciudad": "Madrid"
}

# Acceso
print(persona["nombre"])     # Ana
print(persona.get("edad"))   # 25
print(persona.get("pais", "España"))  # España (valor por defecto)

# Modificación
persona["edad"] = 26
persona["profesion"] = "Ingeniera"  # Añadir nueva clave

# Eliminación
del persona["ciudad"]
profesion = persona.pop("profesion")  # Elimina y devuelve

# Métodos útiles
print(persona.keys())        # dict_keys(['nombre', 'edad'])
print(persona.values())      # dict_values(['Ana', 26])
print(persona.items())       # dict_items([('nombre', 'Ana'), ...])

# Iterar
for clave, valor in persona.items():
    print(f"{clave}: {valor}")

# Comprensión de diccionarios
cuadrados = {x: x**2 for x in range(5)}
print(cuadrados)  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

### Sets (Conjuntos)

```python
mi_set = {1, 2, 3, 3, 3}  # Duplicados eliminados automáticamente
print(mi_set)  # {1, 2, 3}

# Operaciones de conjuntos
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

print(a | b)   # Unión: {1, 2, 3, 4, 5, 6}
print(a & b)   # Intersección: {3, 4}
print(a - b)   # Diferencia: {1, 2}
print(a ^ b)   # Diferencia simétrica: {1, 2, 5, 6}

# Métodos
mi_set.add(4)
mi_set.remove(2)
print(3 in mi_set)  # True
```

---

## Programación Orientada a Objetos

### Clases Básicas

```python
class Persona:
    def __init__(self, nombre, edad):
        """Constructor - se ejecuta al crear un objeto"""
        self.nombre = nombre
        self.edad = edad
    
    def saludar(self):
        """Método de instancia"""
        return f"Hola, soy {self.nombre} y tengo {self.edad} años"
    
    def cumplir_anos(self):
        self.edad += 1

# Crear instancias
persona1 = Persona("Ana", 25)
persona2 = Persona("Carlos", 30)

print(persona1.saludar())  # Hola, soy Ana y tengo 25 años
persona1.cumplir_anos()
print(persona1.edad)  # 26
```

### Herencia

```python
class Empleado(Persona):
    def __init__(self, nombre, edad, salario):
        super().__init__(nombre, edad)  # Llamar al constructor padre
        self.salario = salario
    
    def saludar(self):
        """Override del método padre"""
        return f"{super().saludar()} y gano {self.salario}€"

empleado = Empleado("Luis", 28, 30000)
print(empleado.saludar())
# Hola, soy Luis y tengo 28 años y gano 30000€
```

---

## Flask - Backend Web

### Instalación

```bash
pip install flask
```

### Aplicación Básica

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello_world():
    return '¡Hola, mundo!'

@app.route('/saludo/<nombre>')
def saludo(nombre):
    return f'¡Hola, {nombre}!'

if __name__ == '__main__':
    app.run(debug=True)
```

### API REST con JSON

```python
from flask import Flask, jsonify, request, abort

app = Flask(__name__)

# Base de datos simulada
usuarios = [
    {"id": 1, "nombre": "Ana", "edad": 25},
    {"id": 2, "nombre": "Carlos", "edad": 30}
]

# GET - Obtener todos los usuarios
@app.route('/api/usuarios', methods=['GET'])
def obtener_usuarios():
    return jsonify(usuarios), 200

# GET - Obtener un usuario específico
@app.route('/api/usuarios/<int:id>', methods=['GET'])
def obtener_usuario(id):
    usuario = next((u for u in usuarios if u['id'] == id), None)
    if usuario is None:
        abort(404, description="Usuario no encontrado")
    return jsonify(usuario), 200

# POST - Crear usuario
@app.route('/api/usuarios', methods=['POST'])
def crear_usuario():
    datos = request.get_json()
    
    # Validaciones
    if not datos or 'nombre' not in datos or 'edad' not in datos:
        abort(400, description="Faltan campos requeridos")
    
    nuevo_usuario = {
        'id': len(usuarios) + 1,
        'nombre': datos['nombre'],
        'edad': datos['edad']
    }
    usuarios.append(nuevo_usuario)
    return jsonify(nuevo_usuario), 201

# PUT - Actualizar usuario
@app.route('/api/usuarios/<int:id>', methods=['PUT'])
def actualizar_usuario(id):
    usuario = next((u for u in usuarios if u['id'] == id), None)
    if usuario is None:
        abort(404, description="Usuario no encontrado")
    
    datos = request.get_json()
    usuario['nombre'] = datos.get('nombre', usuario['nombre'])
    usuario['edad'] = datos.get('edad', usuario['edad'])
    
    return jsonify(usuario), 200

# DELETE - Eliminar usuario
@app.route('/api/usuarios/<int:id>', methods=['DELETE'])
def eliminar_usuario(id):
    global usuarios
    usuarios = [u for u in usuarios if u['id'] != id]
    return '', 204

# Manejo de errores personalizado
@app.errorhandler(404)
def not_found(error):
    return jsonify({'error': str(error)}), 404

@app.errorhandler(400)
def bad_request(error):
    return jsonify({'error': str(error)}), 400

if __name__ == '__main__':
    app.run(debug=True)
```

### Múltiples Métodos en un Endpoint

```python
@app.route('/api/recurso', methods=['GET', 'POST', 'PUT'])
def manejar_recurso():
    if request.method == 'GET':
        return jsonify({'mensaje': 'GET ejecutado'}), 200
    
    elif request.method == 'POST':
        datos = request.get_json()
        return jsonify({'mensaje': 'POST ejecutado', 'datos': datos}), 201
    
    elif request.method == 'PUT':
        datos = request.get_json()
        return jsonify({'mensaje': 'PUT ejecutado', 'datos': datos}), 200
```

### Manejo de Excepciones

```python
@app.route('/api/dividir', methods=['POST'])
def dividir():
    try:
        datos = request.get_json()
        a = datos['a']
        b = datos['b']
        
        if b == 0:
            raise ValueError("No se puede dividir por cero")
        
        resultado = a / b
        return jsonify({'resultado': resultado}), 200
    
    except KeyError:
        abort(400, description="Faltan parámetros 'a' o 'b'")
    except ValueError as e:
        abort(400, description=str(e))
    except Exception as e:
        abort(500, description=f"Error interno: {str(e)}")
```

---

## Buenas Prácticas (PEP 8)

### Nomenclatura

```python
# Variables y funciones: snake_case (minúsculas con guiones bajos)
mi_variable = 10
nombre_completo = "Ana García"

def calcular_promedio():
    pass

# Constantes: MAYÚSCULAS
PI = 3.14159
MAX_USUARIOS = 100

# Clases: PascalCase (cada palabra con mayúscula)
class MiClase:
    pass

class UsuarioActivo:
    pass
```

### Espaciado

```python
# ✅ Correcto: espacio antes y después de operadores
resultado = a + b
es_mayor = x > y

# ❌ Incorrecto
resultado=a+b

# ✅ Correcto: sin espacios en llamadas a funciones
funcion(arg1, arg2)
lista[0]

# ❌ Incorrecto
funcion (arg1, arg2)
lista [0]
```

### Comentarios

```python
# ✅ Comentarios en línea: dos espacios, luego #, luego un espacio
x = x + 1  # Incrementar x

# ❌ Incorrecto
x = x + 1# Incrementar x

# Docstrings para funciones
def mi_funcion(param):
    """
    Descripción de la función.
    
    Args:
        param: Descripción del parámetro
    
    Returns:
        Descripción del valor de retorno
    """
    return param * 2
```

### Longitud de Línea

```python
# Máximo 79 caracteres por línea
# Si una línea es muy larga, dividirla:

# ✅ Correcto
resultado = (primera_variable + segunda_variable
             - tercera_variable + cuarta_variable)

lista_larga = [
    'elemento1', 'elemento2', 'elemento3',
    'elemento4', 'elemento5'
]
```

### Importaciones

```python
# ✅ Correcto: una por línea, agrupadas
import os
import sys

from flask import Flask, jsonify
from datetime import datetime

# ❌ Incorrecto
import os, sys
```

---

## 📖 Recursos Adicionales

- **Documentación oficial**: https://docs.python.org/
- **PEP 8 completo**: https://pep8.org/
- **Flask documentation**: https://flask.palletsprojects.com/
- **Real Python**: https://realpython.com/

---

## 🎯 Consejos Finales

1. **Practica constantemente**: La mejor forma de aprender es escribiendo código
2. **Lee código de otros**: Aprende de proyectos open source
3. **Usa un linter**: Herramientas como `pylint` o `flake8` ayudan a mantener buenas prácticas
4. **Comenta tu código**: Tu yo del futuro te lo agradecerá
5. **Maneja errores**: Siempre usa try/except donde sea apropiado