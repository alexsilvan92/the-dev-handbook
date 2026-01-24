# Python

Última edición: 24 de enero de 2026 18:58

# Python - Guía Rápida y Chuleta de Referencia ⚡

## 🚀 Inicio Rápido

### De JavaScript a Python

| JavaScript | Python | Nota |
| --- | --- | --- |
| `let x = 5;` | `x = 5` | Sin palabras clave |
| `const PI = 3.14;` | `PI = 3.14` | Convención: MAYÚSCULAS |
| `console.log(x)` | `print(x)` | Salida por consola |
| `typeof x` | `type(x)` | Verificar tipo |
| `{...}` | Indentación (4 espacios) | Bloques de código |
| `;` | Nada | Sin punto y coma |

---

## 📦 Tipos de Datos Esenciales

```python
# Números
entero = 42
decimal = 3.14

# Textos
texto = "Hola"
multilinea = """Varias
líneas"""

# Booleanos
verdadero = True
falso = False

# Nulo
nulo = None

# Colecciones
lista = [1, 2, 3]              # Mutable
tupla = (1, 2, 3)              # Inmutable
diccionario = {"a": 1, "b": 2} # Clave-valor
conjunto = {1, 2, 3}           # Únicos

```

---

## 🔧 Operadores Comunes

### Comparación

```python
==  !=  <  >  <=  >=    # Básicos
is  is not              # Identidad (para None)
in  not in              # Pertenencia

```

### Lógicos

```python
and  or  not            # En lugar de &&  ||  !

```

### Ejemplos Prácticos

```python
# Verificar None
if x is None:
    pass

# Verificar en lista
if elemento in lista:
    pass

# Combinar condiciones
if edad >= 18 and tiene_permiso:
    pass

```

---

## 🎯 Condicionales Rápidas

```python
# Básico
if condicion:
    codigo
elif otra:
    codigo
else:
    codigo

# Ternario (inline)
resultado = "mayor" if edad >= 18 else "menor"

# Match (Python 3.10+)
match valor:
    case 1:
        accion1()
    case 2 | 3:  # Múltiples casos
        accion2()
    case _:      # Default
        accion_default()

```

---

## 🔄 Bucles Esenciales

### For Loop

```python
# Iterar lista
for item in lista:
    print(item)

# Rango numérico
for i in range(5):           # 0 a 4
    print(i)

for i in range(2, 10, 2):    # 2, 4, 6, 8
    print(i)

# Con índice
for i, item in enumerate(lista):
    print(f"{i}: {item}")

# Iterar diccionario
for clave, valor in dict.items():
    print(f"{clave} = {valor}")

```

### While Loop

```python
while condicion:
    codigo

# Control de flujo
while True:
    if condicion:
        break     # Salir
    if otra:
        continue  # Siguiente iteración

```

---

## 🧩 Funciones

### Definición

```python
# Básica
def funcion(param):
    return resultado

# Con valores por defecto
def funcion(a, b=10):
    return a + b

# Múltiples retornos
def funcion():
    return valor1, valor2

# Lambda (anónima)
cuadrado = lambda x: x ** 2

```

### Uso Común de Lambda

```python
# Map: aplicar función
list(map(lambda x: x*2, [1,2,3]))  # [2, 4, 6]

# Filter: filtrar
list(filter(lambda x: x>2, [1,2,3,4]))  # [3, 4]

# Sorted: ordenar
sorted(palabras, key=lambda x: len(x))

```

---

## 📋 Listas - Chuleta Completa

### Creación y Acceso

```python
lista = [1, 2, 3, 4, 5]

# Acceso
lista[0]      # Primer elemento
lista[-1]     # Último elemento
lista[1:4]    # Slice: índices 1,2,3
lista[:3]     # Primeros 3
lista[2:]     # Desde índice 2
lista[::2]    # Saltos de 2

# Longitud
len(lista)

```

### Modificación

```python
# Añadir
lista.append(6)           # Al final
lista.insert(0, 99)       # En posición
lista.extend([7, 8])      # Múltiples

# Eliminar
lista.pop()               # Último (devuelve)
lista.pop(2)              # Índice específico
lista.remove(3)           # Por valor
del lista[0]              # Por índice (sin return)

# Actualizar
lista[0] = 100

```

### Métodos Útiles

```python
lista.sort()              # Ordenar (modifica)
sorted(lista)             # Ordenar (nueva lista)
lista.reverse()           # Invertir
lista.count(3)            # Contar apariciones
lista.index(5)            # Índice del elemento
lista.clear()             # Vaciar

```

### List Comprehension

```python
# Sintaxis: [expresion for item in iterable if condicion]

cuadrados = [x**2 for x in range(10)]
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

pares = [x for x in range(20) if x % 2 == 0]
# [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

mayusculas = [s.upper() for s in palabras]

```

---

## 📚 Diccionarios - Chuleta

```python
dict = {"clave": "valor"}

# Acceso
dict["clave"]                # Error si no existe
dict.get("clave")            # None si no existe
dict.get("clave", "default") # Valor por defecto

# Modificar/Añadir
dict["nueva"] = "valor"
dict.update({"a": 1, "b": 2})

# Eliminar
del dict["clave"]
valor = dict.pop("clave")    # Devuelve valor

# Métodos
dict.keys()                  # Todas las claves
dict.values()                # Todos los valores
dict.items()                 # Pares (clave, valor)

# Iterar
for clave in dict:
    pass

for clave, valor in dict.items():
    pass

# Dict comprehension
{k: v**2 for k, v in dict.items()}

```

---

## 🎨 Strings - Trucos Rápidos

```python
# F-strings (Python 3.6+)
nombre = "Ana"
edad = 25
print(f"Me llamo {nombre} y tengo {edad} años")
print(f"Operación: {2 + 2}")

# Métodos comunes
texto.upper()              # Mayúsculas
texto.lower()              # Minúsculas
texto.strip()              # Quitar espacios
texto.replace("a", "b")    # Reemplazar
texto.split(",")           # Dividir en lista
",".join(lista)            # Unir lista

# Verificaciones
texto.startswith("Hola")
texto.endswith("!")
"sub" in texto

```

---

## 🏗️ Clases - Plantilla Básica

```python
class MiClase:
    # Variable de clase (compartida)
    contador = 0

    def __init__(self, param1, param2):
        """Constructor"""
        self.param1 = param1
        self.param2 = param2
        MiClase.contador += 1

    def metodo(self):
        """Método de instancia"""
        return self.param1

    @staticmethod
    def metodo_estatico():
        """No necesita instancia"""
        return "Soy estático"

    @classmethod
    def metodo_clase(cls):
        """Accede a variables de clase"""
        return cls.contador

    def __str__(self):
        """Representación en string"""
        return f"MiClase({self.param1})"

# Uso
obj = MiClase("val1", "val2")
print(obj.metodo())
print(MiClase.metodo_estatico())

```

### Herencia

```python
class Hija(Padre):
    def __init__(self, param1, param2, param3):
        super().__init__(param1, param2)
        self.param3 = param3

```

---

## 🌐 Flask - Chuleta API REST

### Setup Básico

```python
from flask import Flask, jsonify, request, abort

app = Flask(__name__)

if __name__ == '__main__':
    app.run(debug=True)

```

### Endpoints Comunes

### GET

```python
@app.route('/api/items', methods=['GET'])
def obtener_items():
    return jsonify(items), 200

@app.route('/api/items/<int:id>', methods=['GET'])
def obtener_item(id):
    item = next((i for i in items if i['id'] == id), None)
    if not item:
        abort(404, description="Item no encontrado")
    return jsonify(item), 200

```

### POST

```python
@app.route('/api/items', methods=['POST'])
def crear_item():
    datos = request.get_json()

    # Validar
    if not datos or 'nombre' not in datos:
        abort(400, description="Faltan campos")

    nuevo = {'id': len(items) + 1, 'nombre': datos['nombre']}
    items.append(nuevo)
    return jsonify(nuevo), 201

```

### PUT

```python
@app.route('/api/items/<int:id>', methods=['PUT'])
def actualizar_item(id):
    item = next((i for i in items if i['id'] == id), None)
    if not item:
        abort(404)

    datos = request.get_json()
    item.update(datos)
    return jsonify(item), 200

```

### DELETE

```python
@app.route('/api/items/<int:id>', methods=['DELETE'])
def eliminar_item(id):
    global items
    items = [i for i in items if i['id'] != id]
    return '', 204

```

### Múltiples Métodos

```python
@app.route('/api/recurso', methods=['GET', 'POST'])
def recurso():
    if request.method == 'GET':
        return jsonify({'data': data}), 200
    elif request.method == 'POST':
        datos = request.get_json()
        return jsonify(datos), 201

```

### Manejo de Errores

```python
# En endpoint
try:
    # código
    if error:
        raise ValueError("Mensaje de error")
except ValueError as e:
    abort(400, description=str(e))
except Exception as e:
    abort(500, description=str(e))

# Globales
@app.errorhandler(404)
def not_found(error):
    return jsonify({'error': str(error)}), 404

@app.errorhandler(400)
def bad_request(error):
    return jsonify({'error': str(error)}), 400

```

---

## 📝 PEP 8 - Reglas Esenciales

### Nomenclatura

```python
# Variables/funciones: snake_case
mi_variable = 10
def mi_funcion():
    pass

# Constantes: MAYÚSCULAS
PI = 3.14159
MAX_SIZE = 100

# Clases: PascalCase
class MiClase:
    pass

```

### Espaciado

```python
# ✅ Correcto
x = y + z
lista = [1, 2, 3]
funcion(a, b)

# ❌ Incorrecto
x=y+z
lista=[1,2,3]
funcion (a,b)

# Operadores
resultado = a + b  # Espacio antes y después
x = x + 1  # No: x=x+1

# Comentarios inline
codigo  # Dos espacios, luego #, luego uno más

```

### Longitud de Línea

```python
# Máximo 79 caracteres
# Si es larga, dividir:
resultado = (primera_var + segunda_var
             - tercera_var)

lista = [
    'elem1', 'elem2',
    'elem3', 'elem4'
]

```

---

## 💡 Trucos y Consejos Útiles

### Swap de Variables

```python
a, b = b, a  # ¡Intercambio instantáneo!

```

### Múltiples Asignaciones

```python
x, y, z = 1, 2, 3
nombre, edad = "Ana", 25

```

### Desempaquetado

```python
primero, *resto = [1, 2, 3, 4, 5]
# primero = 1, resto = [2, 3, 4, 5]

primero, *medio, ultimo = [1, 2, 3, 4, 5]
# primero = 1, medio = [2, 3, 4], ultimo = 5

```

### Any / All

```python
numeros = [2, 4, 6, 8]
all(x % 2 == 0 for x in numeros)  # True (todos pares)
any(x > 5 for x in numeros)       # True (alguno > 5)

```

### Enumerate con Índice Personalizado

```python
for i, item in enumerate(lista, start=1):
    print(f"{i}. {item}")  # Empieza en 1

```

### Zip - Combinar Listas

```python
nombres = ['Ana', 'Luis', 'Eva']
edades = [25, 30, 22]

for nombre, edad in zip(nombres, edades):
    print(f"{nombre} tiene {edad} años")

```

### Diccionario con Valores por Defecto

```python
from collections import defaultdict

# Auto-inicializa listas vacías
contador = defaultdict(list)
contador['key'].append(valor)  # No error si 'key' no existe

```

### Context Managers (with)

```python
# Archivos
with open('archivo.txt', 'r') as f:
    contenido = f.read()
# Se cierra automáticamente

```

---

## 🎓 Patrones Comunes

### Validación de Datos

```python
def validar_usuario(datos):
    campos_requeridos = ['nombre', 'email', 'edad']

    for campo in campos_requeridos:
        if campo not in datos:
            raise ValueError(f"Falta el campo: {campo}")

    if not isinstance(datos['edad'], int):
        raise ValueError("La edad debe ser un número")

    return True

```

### Try-Except Completo

```python
try:
    # Código que puede fallar
    resultado = operacion_arriesgada()
except ValueError as e:
    # Error específico
    print(f"Error de valor: {e}")
except KeyError as e:
    # Otro error específico
    print(f"Clave no encontrada: {e}")
except Exception as e:
    # Cualquier otro error
    print(f"Error inesperado: {e}")
else:
    # Se ejecuta si NO hay errores
    print("Todo salió bien")
finally:
    # SIEMPRE se ejecuta
    cleanup()

```

### Generators (Ahorro de Memoria)

```python
# Lista normal (carga todo en memoria)
numeros = [x**2 for x in range(1000000)]

# Generator (calcula bajo demanda)
numeros = (x**2 for x in range(1000000))

for n in numeros:
    print(n)  # Se calcula uno a la vez

```

---

## 🔍 Debugging Rápido

```python
# Print con variable name
x = 10
print(f"{x=}")  # x=10

# Pretty print para estructuras
from pprint import pprint
pprint(diccionario_complejo)

# Verificar tipo
assert isinstance(x, int), "x debe ser entero"

# Breakpoint (Python 3.7+)
breakpoint()  # Pausa ejecución aquí

```

---

## 📦 Gestión de Paquetes

```bash
# Instalar
pip install nombre_paquete

# Instalar versión específica
pip install nombre_paquete==1.2.3

# Listar instalados
pip list

# Guardar dependencias
pip freeze > requirements.txt

# Instalar desde requirements
pip install -r requirements.txt

# Actualizar paquete
pip install --upgrade nombre_paquete

```

---

## ⚡ Comandos Python Útiles

```bash
# Ejecutar script
python script.py

# Ejecutar módulo
python -m nombre_modulo

# Intérprete interactivo
python

# Verificar versión
python --version

# Ayuda en intérprete
>>> help(funcion)
>>> dir(objeto)  # Ver métodos disponibles

```

---

## 🎯 Checklist de Buenas Prácticas

- [ ]  Nombres descriptivos en snake_case
- [ ]  Constantes en MAYÚSCULAS
- [ ]  Indentación de 4 espacios
- [ ]  Líneas máximo 79 caracteres
- [ ]  Docstrings en funciones importantes
- [ ]  Manejo de errores con try-except
- [ ]  Validar datos de entrada
- [ ]  Usar f-strings para formato
- [ ]  List comprehensions para listas simples
- [ ]  Evitar código duplicado (DRY)

---

## 🚨 Errores Comunes

### 1. IndentationError

```python
# ❌ Mal
if True:
print("Hola")

# ✅ Bien
if True:
    print("Hola")

```

### 2. NameError

```python
# ❌ Variable no definida
print(variable_inexistente)

# ✅ Definir primero
variable = "valor"
print(variable)

```

### 3. TypeError

```python
# ❌ Operación inválida
"5" + 5

# ✅ Convertir tipos
int("5") + 5  # 10
"5" + str(5)  # "55"

```

### 4. KeyError

```python
# ❌ Clave inexistente
dict = {"a": 1}
print(dict["b"])

# ✅ Usar get()
print(dict.get("b", "default"))

```

### 5. IndexError

```python
# ❌ Índice fuera de rango
lista = [1, 2, 3]
print(lista[10])

# ✅ Verificar longitud
if len(lista) > 10:
    print(lista[10])

```

---

## 📚 Recursos Rápidos

- **Docs oficiales**: [https://docs.python.org/](https://docs.python.org/)
- **PEP 8**: [https://pep8.org/](https://pep8.org/)
- **Flask**: [https://flask.palletsprojects.com/](https://flask.palletsprojects.com/)
- **Real Python**: [https://realpython.com/](https://realpython.com/)
- **Python Tutor** (visualizar código): [https://pythontutor.com/](https://pythontutor.com/)

---

**💪 ¡Practica diariamente y dominarás Python en poco tiempo!**