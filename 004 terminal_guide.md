# 💻 Guía Completa de Terminal/Consola

## 📖 ¿Qué es la Terminal?

La **terminal** (también llamada consola, shell o línea de comandos) es una interfaz de texto que te permite comunicarte directamente con tu sistema operativo mediante comandos escritos. Es una herramienta fundamental para desarrolladores y usuarios avanzados.

---

## ✨ ¿Para qué sirve?

- ⚡ **Más rápida y eficiente** que usar interfaces gráficas para muchas tareas
- 🔧 **Automatizar tareas** repetitivas mediante scripts
- 🎮 **Control total** sobre tu sistema operativo
- 🛠️ **Instalar y gestionar software** de forma sencilla
- 📁 **Manipular archivos y carpetas** masivamente
- 🌐 **Conectarte a servidores remotos** vía SSH
- 🔍 **Buscar y filtrar información** de forma poderosa
- 🚀 **Ejecutar programas y herramientas** de desarrollo

---

## 🎯 Conceptos Fundamentales

> **Terminal/Consola**
> La aplicación que ejecuta el shell (ej: Terminal en Mac, Command Prompt en Windows)

> **Shell**
> El intérprete de comandos (Bash, Zsh, PowerShell, etc.)

> **Directorio (Carpeta)**
> Un contenedor de archivos y otros directorios

> **Ruta (Path)**
> La ubicación de un archivo o directorio en el sistema

> **Directorio de trabajo actual**
> La carpeta en la que te encuentras actualmente

> **Comando**
> Una instrucción que le das al sistema operativo

> **Argumentos y flags**
> Parámetros que modifican el comportamiento de un comando

---

## 🖥️ Tipos de Terminal

| Sistema | Terminal por defecto | Shell común |
|---------|---------------------|-------------|
| **macOS** 🍎 | Terminal.app | Zsh (antes Bash) |
| **Linux** 🐧 | GNOME Terminal, Konsole | Bash |
| **Windows** 🪟 | Command Prompt, PowerShell | CMD, PowerShell |

> 💡 **Recomendación para Windows:** Instala **Windows Terminal** desde la Microsoft Store para una mejor experiencia, o usa **Git Bash** o **WSL** (Windows Subsystem for Linux)

---

## 📂 Navegación Básica

### Entender dónde estás

```bash
# Ver la ruta actual (Print Working Directory)
pwd

# Listar archivos y carpetas
ls                    # Listado simple
ls -l                # Listado detallado
ls -la               # Incluye archivos ocultos
ls -lh               # Tamaños legibles (KB, MB, GB)

# En Windows (CMD)
dir                  # Listar contenido
cd                   # Ver ruta actual
```

### Moverse entre directorios

```bash
# Cambiar de directorio
cd nombre-carpeta              # Entrar en una carpeta
cd ..                         # Subir un nivel
cd ../..                      # Subir dos niveles
cd ~                          # Ir al directorio home
cd -                          # Volver al directorio anterior
cd /ruta/completa            # Ir a ruta absoluta

# Ejemplos prácticos
cd Documents/proyectos        # Navegar a subcarpeta
cd ~/Desktop                  # Ir al escritorio
```

---

## 📁 Gestión de Archivos y Carpetas

### Crear

```bash
# Crear carpeta
mkdir nombre-carpeta
mkdir -p carpeta/subcarpeta/otra    # Crear estructura completa

# Crear archivo vacío
touch archivo.txt
touch archivo1.txt archivo2.txt     # Múltiples archivos

# En Windows (CMD)
mkdir nombre-carpeta
type nul > archivo.txt
```

### Copiar y mover

```bash
# Copiar archivo
cp origen.txt destino.txt
cp archivo.txt /ruta/destino/
cp -r carpeta/ destino/              # Copiar carpeta completa

# Mover/Renombrar
mv archivo.txt nueva-ubicacion/
mv nombre-viejo.txt nombre-nuevo.txt # Renombrar

# En Windows (CMD)
copy origen.txt destino.txt
move archivo.txt destino\
ren nombre-viejo.txt nombre-nuevo.txt
```

### Eliminar

```bash
# Eliminar archivo
rm archivo.txt
rm archivo1.txt archivo2.txt         # Múltiples archivos
rm *.txt                             # Todos los archivos .txt

# Eliminar carpeta
rm -r carpeta/                       # Eliminar carpeta y contenido
rm -rf carpeta/                      # Forzar eliminación sin preguntar

# En Windows (CMD)
del archivo.txt
rmdir /s carpeta
```

> ⚠️ **CUIDADO:** Los archivos eliminados con `rm` NO van a la papelera, se borran permanentemente

---

## 📄 Ver y Editar Archivos

```bash
# Ver contenido completo
cat archivo.txt
cat archivo1.txt archivo2.txt        # Ver múltiples archivos

# Ver con paginación
less archivo.txt                     # Navegar con flechas, salir con 'q'
more archivo.txt

# Ver primeras/últimas líneas
head archivo.txt                     # Primeras 10 líneas
head -n 20 archivo.txt              # Primeras 20 líneas
tail archivo.txt                     # Últimas 10 líneas
tail -f archivo.log                  # Seguir cambios en tiempo real

# Editar archivos
nano archivo.txt                     # Editor simple (Ctrl+X para salir)
vim archivo.txt                      # Editor avanzado (:wq para guardar y salir)
code archivo.txt                     # Abrir en VS Code

# En Windows (CMD)
type archivo.txt
notepad archivo.txt
```

---

## 🔍 Buscar y Filtrar

### Buscar archivos

```bash
# Buscar por nombre
find . -name "archivo.txt"
find /ruta -name "*.js"              # Todos los archivos .js
find . -type d -name "node_modules"  # Buscar directorios

# Buscar archivos modificados recientemente
find . -mtime -7                     # Modificados últimos 7 días

# En Windows (CMD)
dir /s archivo.txt
```

### Buscar contenido en archivos

```bash
# Buscar texto en archivo
grep "texto" archivo.txt
grep -i "texto" archivo.txt          # Ignorar mayúsculas
grep -r "texto" .                    # Buscar recursivamente en carpeta
grep -n "texto" archivo.txt          # Mostrar número de línea

# Buscar con expresiones regulares
grep -E "patrón|otro" archivo.txt
```

---

## 🔗 Comandos de Sistema

### Información del sistema

```bash
# Ver información del sistema
uname -a                    # Info del sistema (Linux/Mac)
hostname                    # Nombre del equipo
whoami                      # Usuario actual
date                        # Fecha y hora
uptime                      # Tiempo encendido

# Espacio en disco
df -h                       # Espacio disponible
du -sh carpeta/             # Tamaño de carpeta

# En Windows (CMD)
systeminfo
hostname
echo %username%
date
time
```

### Procesos

```bash
# Ver procesos activos
ps aux                      # Todos los procesos
ps aux | grep nombre        # Buscar proceso específico
top                         # Monitor en tiempo real (salir con 'q')
htop                        # Versión mejorada de top

# Matar proceso
kill PID                    # PID = ID del proceso
kill -9 PID                 # Forzar cierre
killall nombre-proceso      # Matar por nombre

# En Windows (CMD/PowerShell)
tasklist
taskkill /PID 1234 /F
```

---

## 🌐 Red y Conectividad

```bash
# Verificar conexión
ping google.com
ping -c 4 google.com        # Solo 4 paquetes

# Ver configuración de red
ifconfig                    # Linux/Mac viejo
ip addr                     # Linux moderno
ipconfig                    # Windows

# Descargar archivos
curl https://ejemplo.com
wget https://ejemplo.com/archivo.zip

# Conectarse por SSH
ssh usuario@servidor.com
ssh -p 2222 usuario@ip      # Puerto específico
```

---

## 🔐 Permisos (Linux/Mac)

```bash
# Ver permisos
ls -l

# Cambiar permisos
chmod 755 script.sh         # rwxr-xr-x
chmod +x script.sh          # Hacer ejecutable
chmod -R 755 carpeta/       # Recursivo

# Cambiar propietario
chown usuario:grupo archivo.txt
chown -R usuario carpeta/

# Ejecutar como superusuario
sudo comando                # Ejecutar con permisos de root
sudo su                     # Cambiar a usuario root
```

### Explicación de permisos

| Número | Permisos | Significado |
|--------|----------|-------------|
| **7** | rwx | Lectura, escritura, ejecución |
| **6** | rw- | Lectura y escritura |
| **5** | r-x | Lectura y ejecución |
| **4** | r-- | Solo lectura |

---

## 🎨 Trucos y Atajos

### Atajos de teclado

| Atajo | Función |
|-------|---------|
| **Ctrl + C** | Cancelar comando actual |
| **Ctrl + D** | Cerrar terminal/logout |
| **Ctrl + L** | Limpiar pantalla |
| **Ctrl + A** | Ir al inicio de la línea |
| **Ctrl + E** | Ir al final de la línea |
| **Ctrl + U** | Borrar hasta el inicio |
| **Ctrl + K** | Borrar hasta el final |
| **Ctrl + R** | Buscar en historial |
| **Tab** | Autocompletar |
| **↑ / ↓** | Navegar historial de comandos |

### Símbolos útiles

```bash
# Redirección y tuberías
comando > archivo.txt        # Guardar salida en archivo (sobrescribe)
comando >> archivo.txt       # Añadir al final del archivo
comando1 | comando2          # Pasar salida de cmd1 a cmd2
comando 2> errores.txt       # Guardar solo errores

# Ejecutar múltiples comandos
comando1 ; comando2          # Ejecutar secuencialmente
comando1 && comando2         # cmd2 solo si cmd1 tiene éxito
comando1 || comando2         # cmd2 solo si cmd1 falla

# Comando en segundo plano
comando &                    # Ejecutar en background

# Variables de entorno
echo $HOME                   # Ver variable
export MI_VAR="valor"        # Crear variable
```

---

## 📦 Gestión de Paquetes

### macOS (Homebrew)

```bash
# Instalar Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Usar Homebrew
brew install nombre-paquete
brew update                  # Actualizar Homebrew
brew upgrade                 # Actualizar paquetes
brew list                    # Ver paquetes instalados
```

### Linux (APT - Ubuntu/Debian)

```bash
sudo apt update              # Actualizar lista de paquetes
sudo apt upgrade             # Actualizar paquetes instalados
sudo apt install paquete     # Instalar paquete
sudo apt remove paquete      # Desinstalar
sudo apt search nombre       # Buscar paquete
```

### Windows (Chocolatey/Winget)

```powershell
# Chocolatey
choco install nombre-paquete
choco upgrade all

# Winget (incluido en Windows 10/11)
winget install nombre-paquete
winget upgrade --all
```

---

## 🛠️ Comandos Útiles del Día a Día

```bash
# Limpiar pantalla
clear                        # Linux/Mac
cls                          # Windows

# Ver historial de comandos
history
history | grep "comando"     # Buscar en historial

# Contar líneas, palabras, caracteres
wc archivo.txt
wc -l archivo.txt            # Solo líneas

# Comprimir y descomprimir
tar -czf archivo.tar.gz carpeta/     # Comprimir
tar -xzf archivo.tar.gz              # Descomprimir
zip -r archivo.zip carpeta/          # Crear ZIP
unzip archivo.zip                    # Extraer ZIP

# Comparar archivos
diff archivo1.txt archivo2.txt

# Crear alias (atajos)
alias ll='ls -la'
alias gs='git status'
# Agregar a ~/.bashrc o ~/.zshrc para que sean permanentes

# Ver manual de un comando
man ls                       # Manual completo
comando --help               # Ayuda rápida
```

---

## 🎯 Comandos Esenciales Rápidos

| Comando | Descripción |
|---------|-------------|
| `pwd` | Ver directorio actual |
| `ls` / `dir` | Listar archivos |
| `cd` | Cambiar directorio |
| `mkdir` | Crear carpeta |
| `touch` | Crear archivo |
| `cp` | Copiar |
| `mv` | Mover/Renombrar |
| `rm` | Eliminar |
| `cat` | Ver contenido |
| `grep` | Buscar texto |
| `find` | Buscar archivos |
| `chmod` | Cambiar permisos |
| `sudo` | Ejecutar como admin |
| `clear` | Limpiar pantalla |
| `exit` | Cerrar terminal |

---

## ✅ Buenas Prácticas

- 🎯 **Tab para autocompletar** - Ahorra tiempo y evita errores
- 📚 **Lee los manuales** - `man comando` es tu mejor amigo
- ⚠️ **Ten cuidado con `rm -rf`** - Puede borrar todo sin posibilidad de recuperación
- 💾 **Usa control de versiones** - Git para tus proyectos importantes
- 🔒 **No uses `sudo` innecesariamente** - Solo cuando realmente lo necesites
- 📝 **Usa alias** - Para comandos que usas frecuentemente
- 🔍 **Verifica antes de ejecutar** - Especialmente con comandos destructivos
- 💡 **Usa la flecha ↑** - Para reutilizar comandos anteriores
- 📖 **Aprende expresiones regulares** - Harán grep y find mucho más poderosos

---

## 🎓 Consejos para Principiantes

> 💡 **No tengas miedo de experimentar:** La terminal puede parecer intimidante al principio, pero con práctica se vuelve natural. Empieza con comandos básicos y ve avanzando gradualmente.

> 🛡️ **Haz copias de seguridad:** Antes de probar comandos nuevos en archivos importantes, haz una copia.

> 📚 **Usa `--help`:** Casi todos los comandos tienen una opción `--help` que muestra información útil.

> 🔍 **Google es tu amigo:** Si algo no funciona, busca el error. Probablemente alguien más ya lo solucionó.

---

## 🆘 Comandos de Emergencia

```bash
# ¿Comando bloqueado?
Ctrl + C                     # Cancelar proceso actual

# ¿Terminal llena de texto?
clear                        # Limpiar pantalla
reset                        # Reiniciar terminal

# ¿Perdido en directorios?
cd ~                         # Volver a home
pwd                          # Ver dónde estás

# ¿Olvidaste un comando?
history | grep "palabra"     # Buscar en historial

# ¿Proceso que no responde?
ps aux | grep nombre         # Encontrar PID
kill -9 PID                  # Forzar cierre

# ¿Permisos denegados?
sudo !!                      # Repetir último comando con sudo
```

---

## 📚 Recursos Adicionales

- 📖 [ExplainShell.com](https://explainshell.com/) - Explica qué hace cada parte de un comando
- 🎮 [OverTheWire](https://overthewire.org/wargames/) - Juegos para aprender comandos
- 📕 [The Linux Command Line](http://linuxcommand.org/tlcl.php) - Libro gratuito
- 🎓 [Bash Scripting Tutorial](https://linuxconfig.org/bash-scripting-tutorial) - Para automatización

---

## 🚀 Siguiente Nivel

Una vez domines estos comandos básicos, puedes explorar:

- 🔧 **Bash Scripting** - Automatiza tareas repetitivas
- 🐚 **Zsh con Oh-My-Zsh** - Terminal más potente y bonita
- 💻 **Tmux** - Multiplexor de terminal para sesiones múltiples
- 🎨 **Vim/Neovim** - Editor de texto profesional
- 🔍 **awk y sed** - Procesamiento avanzado de texto
- 🐳 **Docker** - Contenedores desde la terminal