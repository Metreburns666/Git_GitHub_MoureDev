# <img src="./cabecera-curso.svg" width="100%" alt="Clase 16 — Desplazamiento en una rama">

- Módulo: 02 — Git.
- Fecha: 11/12/2026.
- Estado: Completada.
- Material adjunto: No disponible.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Comprender el control de versiones y desplazarse entre diferentes commits sin modificar el historial existente.">

<!-- Fuente de la tarjeta
## Objetivo

Comprender el control de versiones y desplazarse entre
diferentes commits sin modificar el historial existente.
-->

## Comandos oficiales

| Comando | Función | Ejecutado |
|---|---|---|
| `git checkout <hash>` | Desplazarse a un commit específico | Sí |
| `git checkout HEAD -- .` | Restaurar archivos rastreados desde HEAD | No |

## Comandos complementarios ejecutados

- `git log`
- `git tree`
- `git status`
- `git checkout hellogit.py`
- `git checkout`
- `git checkout HEAD`
- `code .`

## Práctica realizada

Repositorio: `/home/metre/Development/Hello_Git`.

Historial inicial:

```text
* 74485a7 (HEAD -> main) Se añade el .gitignore
* e714f7c Se actualiza el texto del print
* 61f9c20 Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

El primer intento de desplazamiento fue rechazado por Git
debido a una modificación pendiente en hellogit.py.

Se descartó dicha modificación mediante:

```bash
git checkout hellogit.py
```

Posteriormente se accedió al primer commit:

```bash
git checkout e97ca2d
```

Git informó que HEAD se encontraba en estado detached HEAD.

Se comprobó que git log mostraba el historial alcanzable
desde HEAD, mientras que git tree mostraba también
los commits posteriores referenciados por main.

Se realizaron desplazamientos entre el primer y último commit:

```bash
git checkout 74485a7
git checkout e97ca2d
git checkout 74485a7
```

## Conceptos aprendidos

- Cada commit representa una versión del proyecto.
- HEAD indica la posición actual.
- Detached HEAD permite consultar un commit sin estar
  asociado directamente a una rama.
- Desplazarse entre commits no elimina el historial.
- Git puede impedir un checkout para proteger cambios locales.
- Posicionarse en el último commit mediante su hash
  no equivale a volver a la rama main.

## Aclaración técnica

`git checkout HEAD -- .` restaura los archivos rastreados
del directorio actual y sus descendientes desde HEAD,
actualizando tanto el índice como el directorio de trabajo.

Puede descartar cambios preparados y no preparados.
No vuelve automáticamente a la rama main.

Este comando fue estudiado, pero no ejecutado.

## Estado final

```text
HEAD detached at 74485a7
nothing to commit, working tree clean
```

- Commits existentes: 4.
- Nuevos commits: 0.
- Rama main: permanece en 74485a7.
- HEAD: separado en 74485a7.
- Directorio de trabajo: limpio.
- Práctica completada correctamente.
