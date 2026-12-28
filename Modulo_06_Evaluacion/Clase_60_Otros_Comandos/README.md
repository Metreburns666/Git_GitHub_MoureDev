# <img src="./cabecera-curso.svg" width="100%" alt="Clase 60 — Otros comandos">

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Conocer herramientas adicionales de Git para investigar cambios, revertir modificaciones, consultar el historial y diagnosticar errores.">

<!-- Fuente de la tarjeta
## Objetivo

Conocer herramientas adicionales de Git para investigar cambios,
revertir modificaciones, consultar el historial y diagnosticar errores.
-->

## Comandos estudiados

### 1. Git blame

```bash
git blame archivo.py
```

Identifica el commit y autor asociados a cada línea del archivo.
Es útil para investigar el contexto histórico de una modificación.

### 2. Git revert

```bash
git revert HASH
```

Crea un nuevo commit que revierte los cambios introducidos por otro.
Es especialmente útil cuando el historial ya fue compartido.

### 3. Git archive

```bash
git archive --format=zip --output=proyecto.zip HEAD
```

Exporta los archivos versionados del árbol seleccionado sin incluir
el directorio interno .git.

### 4. Git clean

```bash
git clean -nd
git clean -fd
```

La opción -n permite previsualizar las eliminaciones.
La opción -f fuerza la operación y -d incluye directorios.

Puede eliminar archivos no rastreados de manera irreversible.
Revisar siempre la simulación antes de ejecutar la eliminación.

### 5. Git diff staged

```bash
git diff --staged
git diff --cached
```

Ambas variantes permiten revisar los cambios preparados en el índice
respecto al último commit.

### 6. Git log follow

```bash
git log --follow -- archivo.py
```

Consulta el historial de un archivo siguiendo sus renombramientos.

### 7. Git show

```bash
git show HEAD~1:archivo.py
```

Muestra el contenido de un archivo en una revisión anterior sin
modificar el directorio de trabajo.

### 8. Git log grep

```bash
git log --grep="correccion"
```

Busca commits cuyos mensajes coinciden con una expresión.

### 9. Git shortlog

```bash
git shortlog
git shortlog -sn HEAD
```

Agrupa los commits por autor. Las opciones -s y -n permiten
mostrar cantidades ordenadas por número de commits.

### 10. Git bisect

Permite localizar mediante búsqueda binaria el commit que
introdujo un comportamiento incorrecto.

```bash
git bisect start
git bisect bad
git bisect good HASH
```

Después de comprobar cada revisión:

```bash
git bisect good
git bisect bad
```

Al finalizar:

```bash
git bisect reset
```

## Otros comandos recomendados

- `git restore`: restaurar archivos o modificar el índice.
- `git submodule`: gestionar repositorios vinculados.
- `git commit --amend`: modificar el último commit.
- `git reset`: mover referencias y modificar el índice según el modo.

## Aclaraciones técnicas complementarias

- Git revert conserva el historial existente.
- Git reset y commit --amend pueden reescribir el historial.
- Git archive exporta el árbol seleccionado; .gitignore no
  excluye automáticamente archivos que ya están versionados.
- Git clean requiere especial precaución.
- Git bisect necesita revisiones conocidas como buenas y malas.

## Estado

Clase teórica completada el 16/12/2026.
Los comandos se documentan como referencia de aprendizaje.
No se realizaron prácticas adicionales.
