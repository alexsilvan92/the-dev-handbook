# 🚀 Guía Completa de Git

## 📖 ¿Qué es Git?

Git es un **sistema de control de versiones distribuido** creado por Linus Torvalds en 2005. Es la herramienta más utilizada en el mundo del desarrollo de software para rastrear cambios en el código y coordinar el trabajo entre equipos.

---

## ✨ ¿Para qué sirve?

- ⏰ **Guardar el historial completo** de tu proyecto y volver a cualquier versión anterior
- 👥 **Trabajar en equipo** sin que los cambios de otros sobreescriban los tuyos
- 🧪 **Experimentar con seguridad** mediante ramas sin afectar el código principal
- 🔍 **Identificar quién hizo qué cambios** y cuándo
- 🔄 **Sincronizar tu trabajo** entre diferentes computadoras
- ⚔️ **Resolver conflictos** cuando varias personas modifican el mismo archivo
- 💾 **Hacer backup distribuido** del código en múltiples ubicaciones

---

## 🎯 Conceptos Fundamentales

> **Repository (repositorio)**
> Tu proyecto completo con todo su historial de cambios

> **Commit**
> Una "foto" o instantánea de tu proyecto en un momento específico

> **Branch (rama)**
> Una línea independiente de desarrollo

> **Remote (remoto)**
> Versión del repositorio alojada en internet (GitHub, GitLab, Bitbucket)

> **Working Directory**
> Los archivos en los que estás trabajando actualmente

> **Staging Area**
> Área intermedia donde preparas los cambios antes de confirmarlos

---

## 🔄 Flujo de Trabajo Básico

1. 📝 **Modificas archivos** en tu directorio de trabajo
2. ➕ **Añades cambios** al staging area con `git add`
3. ✅ **Confirmas los cambios** con `git commit`
4. ☁️ **Sincronizas** con el repositorio remoto usando `git push`

---

## ⚙️ Configuración Inicial

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
```

---

## 📦 Crear y Clonar Repositorios

```bash
# Iniciar un nuevo repositorio
git init

# Clonar un repositorio existente
git clone <url>
```

---

## 🎨 Comandos del Día a Día

### 📊 Estado y añadir archivos

```bash
# Ver el estado de los archivos
git status

# Añadir archivo específico al staging
git add archivo.txt

# Añadir todos los cambios
git add .
```

### 💾 Confirmar y sincronizar

```bash
# Confirmar cambios con mensaje
git commit -m "mensaje descriptivo"

# Subir commits al remoto
git push

# Descargar y fusionar cambios del remoto
git pull
```

---

## 📚 Historial y Diferencias

```bash
# Ver historial de commits
git log

# Historial resumido en una línea
git log --oneline

# Ver historial con gráfico de ramas
git log --graph --oneline --all

# Ver cambios no añadidos al staging
git diff

# Ver cambios en staging
git diff --staged

# Ver detalles de un commit específico
git show <commit>
```

---

## 🌳 Trabajar con Ramas (Branches)

### Comandos básicos de ramas

```bash
# Listar ramas locales
git branch

# Listar todas las ramas (locales y remotas)
git branch -a

# Crear nueva rama
git branch nombre-rama

# Cambiar a una rama
git checkout nombre-rama

# Crear y cambiar a nueva rama
git checkout -b nombre-rama

# Cambiar de rama (comando moderno)
git switch nombre-rama

# Crear y cambiar de rama (moderno)
git switch -c nombre-rama
```

### Fusionar y eliminar ramas

```bash
# Fusionar rama en la actual
git merge nombre-rama

# Eliminar rama local
git branch -d nombre-rama

# Forzar eliminación de rama
git branch -D nombre-rama
```

---

## ⏮️ Deshacer Cambios

```bash
# Descartar cambios en working directory
git restore archivo.txt

# Quitar archivo del staging
git restore --staged archivo.txt

# Deshacer último commit (mantiene cambios)
git reset HEAD~1

# Deshacer último commit (elimina cambios)
git reset --hard HEAD~1

# Crear nuevo commit que deshace otro
git revert <commit>
```

---

## 🌐 Trabajo con Remotos

```bash
# Ver repositorios remotos
git remote -v

# Añadir remoto
git remote add origin <url>

# Descargar cambios sin fusionar
git fetch

# Push y establecer upstream
git push -u origin main

# Eliminar rama remota
git push origin --delete nombre-rama

# Cambiar URL del remoto
git remote set-url origin <nueva-url>
```

---

## 🛠️ Otros Comandos Útiles

```bash
# Guardar cambios temporalmente
git stash

# Guardar con mensaje descriptivo
git stash save "mensaje"

# Ver lista de stashes
git stash list

# Recuperar último stash
git stash pop

# Recuperar stash específico
git stash apply stash@{0}

# Crear etiqueta
git tag v1.0

# Ver quién modificó cada línea
git blame archivo.txt

# Eliminar archivos no rastreados
git clean -fd

# Ver configuración actual
git config --list
```

---

## ⚔️ Resolver Conflictos de Fusión

Los conflictos ocurren cuando dos personas modifican las mismas líneas. Git marca los conflictos así:

```
<<<<<<< HEAD
tu código
=======
código de otro
>>>>>>> rama-a-fusionar
```

**Pasos para resolver:**

1. 🔍 Abrir el archivo con conflicto
2. ✏️ Editar manualmente y elegir qué código mantener
3. 🗑️ Eliminar las marcas `<<<<<<<`, `=======`, `>>>>>>>`
4. ➕ Hacer `git add` del archivo
5. ✅ Hacer `git commit` para completar la fusión

---

## ✅ Buenas Prácticas

- 📝 **Commits frecuentes y pequeños** con mensajes descriptivos
- 🌿 **Usa ramas** para nuevas características o experimentos
- 🔄 **Sincroniza regularmente** con `git pull` antes de empezar a trabajar
- 💬 **Mensajes de commit claros**: "Añade validación de email" mejor que "cambios"
- 🔒 **No hagas commit de archivos sensibles** (contraseñas, claves API)
- 🚫 **Usa `.gitignore`** para excluir archivos innecesarios (logs, dependencias, etc.)
- 🎯 **Revisa antes de hacer commit** con `git status` y `git diff`
- 🏷️ **Usa tags** para marcar versiones importantes

---

## 📋 Estructura de un buen mensaje de commit

```
Tipo: Resumen corto (50 caracteres max)

Descripción más detallada si es necesaria.
Explica el "qué" y el "por qué", no el "cómo".

- Puedes usar viñetas
- Para listar cambios específicos
```

**Tipos comunes:**
- `feat:` Nueva característica
- `fix:` Corrección de bug
- `docs:` Cambios en documentación
- `style:` Formato, puntos y comas, etc.
- `refactor:` Refactorización de código
- `test:` Añadir o modificar tests
- `chore:` Mantenimiento, dependencias

---

## 🌟 Plataformas Populares

| Plataforma | Características |
|------------|----------------|
| **GitHub** 🐙 | La más popular, excelente para código abierto |
| **GitLab** 🦊 | Con CI/CD integrado, self-hosting disponible |
| **Bitbucket** 🪣 | Popular en empresas, integra con Jira |

---

## 📚 Recursos Adicionales

- 📖 [Documentación oficial](https://git-scm.com)
- 🎓 GitHub Learning Lab para práctica interactiva
- 📕 Libro "Pro Git" (gratuito online)
- 🎮 [Learn Git Branching](https://learngitbranching.js.org/) - Tutorial interactivo

---

## 🎓 Consejos Finales

> 💡 **Recuerda:** Git puede parecer complejo al principio, pero dominando estos comandos básicos estarás cubierto para el 90% de situaciones cotidianas. Lo importante es practicar y no tener miedo a experimentar: ¡siempre puedes volver atrás!

---

## 🆘 Comandos de Emergencia

```bash
# ¿Rompiste algo? Vuelve al último commit
git reset --hard HEAD

# ¿Hiciste commit en la rama equivocada?
git cherry-pick <commit-hash>

# ¿Quieres ver qué cambió en los últimos commits?
git log -p -2

# ¿Perdiste un commit? (muestra historial completo)
git reflog
```