# <img src="./cabecera-curso.svg" width="100%" alt="Clase 10 — git log y git status">

<img src="./descripcion-1.svg" width="100%" alt="git log muestra el historial de commits. git status permite revisar la rama actual y los cambios pendientes.">

## Información general

- Curso: Git y GitHub desde cero.
- Plataforma: MoureDev Campus.
- Profesor: Brais Moure.
- Módulo: 02 — Git.
- Fecha de finalización: 11/12/2026.
- Estado: Completada.
- Material descargable: No disponible.

## Objetivos

- Consultar el historial de commits.
- Interpretar el estado actual del repositorio.
- Comprender los identificadores hash.
- Comprender el concepto de HEAD.
- Identificar archivos rastreados y no rastreados.
- Reconocer cambios pendientes de preparación.

## Conceptos estudiados

### git log

Permite consultar el historial de commits de la rama actual.

La información mostrada incluye:

- Hash del commit.
- Autor.
- Fecha.
- Mensaje del commit.
- Referencias asociadas, cuando corresponda.

### git status

Permite consultar el estado actual del repositorio.

Identifica:

- Rama actual.
- Archivos no rastreados (untracked).
- Cambios no preparados (unstaged).
- Cambios preparados (staged).
- Estado limpio del directorio de trabajo.

Un archivo rastreado que ha sido modificado no queda
automáticamente preparado para el próximo commit.

### HEAD

HEAD identifica la posición actual dentro del historial.

Normalmente referencia a la rama activa, que a su vez
apunta a un commit.

### Hash

Identificador asociado a cada commit que permite
referenciarlo dentro del historial.

## Práctica realizada

Repositorio de prácticas:

/home/metre/Development/Hello_Git

Se creó un segundo archivo llamado hellogit2.py.

### Comandos ejecutados

```bash
cd /home/metre/Development/Hello_Git
ls
clear
pwd
git status
git add hellogit2.py
git commit -m "Este es mi segundo commit"
git log
code .
git status
```

### Segundo commit

```text
[main 61f9c20] Este es mi segundo commit
 1 file changed, 1 insertion(+)
 create mode 100644 hellogit2.py
```

### Historial obtenido

| Hash | Mensaje |
|---|---|
| 61f9c20 | Este es mi segundo commit |
| e97ca2d | Este es mi primer commit |

Hashes completos:

- 61f9c200498b89ecdb7ff37fa062079235050e5c
- e97ca2dc7f62bebbe5f2f4af85f76ed6db6fd3ca

HEAD referencia a main, que apunta al segundo commit.

### Modificaciones posteriores

Después de abrir el proyecto en Visual Studio Code,
se modificaron ambos archivos Python.

El último git status mostró:

```text
On branch main
Changes not staged for commit:
    modified:   hellogit.py
    modified:   hellogit2.py

no changes added to commit
```

## Estado final del repositorio de prácticas

- Rama actual: main.
- Commits registrados: 2.
- Último commit: 61f9c20.
- Archivos rastreados: 2.
- Archivos modificados sin preparar: 2.
- Cambios preparados: 0.
- Working tree: con modificaciones pendientes.

Se conservan las modificaciones para continuar
con las próximas prácticas del curso.

## Resultados

- Segundo commit realizado correctamente.
- Historial de commits consultado correctamente.
- Archivos no rastreados identificados.
- Modificaciones pendientes identificadas.
- Clase completada satisfactoriamente.

## Recursos oficiales

- https://git-scm.com/
- https://git-scm.com/book/es/v2
- https://github.com/mouredev/hello-git

## Evidencias de Visual Studio Code

### hellogit.py

```python
print("Ahora estoy editando el fichero")
```

### hellogit2.py

```python
print("Hello Git 2222222!")
```

Ambos archivos contienen modificaciones sin preparar
para un nuevo commit.

Se conserva este estado para continuar con la Clase 11.
