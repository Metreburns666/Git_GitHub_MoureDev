# <img src="./cabecera-curso.svg" width="100%" alt="Clase 42 — Resolución de conflictos en GitHub">

- Módulo: 03 — GitHub.
- Fecha: 16/12/2026.
- Estado: Completada.
- Modalidad: Teórica y práctica.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Comprender cómo aparecen los conflictos de fusión en Pull Requests y aprender a resolverlos mediante el editor web de GitHub.">

<!-- Fuente de la tarjeta
## Objetivo

Comprender cómo aparecen los conflictos de fusión en Pull Requests
y aprender a resolverlos mediante el editor web de GitHub.
-->

## Colaboración y Pull Requests

Un Pull Request propone incorporar cambios de una rama de origen
(head) en una rama de destino (base).

Mientras una propuesta permanece abierta, otros desarrolladores
pueden modificar la rama base. Esto puede generar incompatibilidades
entre ambas versiones.

## Conflictos de fusión

Un conflicto aparece cuando Git no puede determinar automáticamente
cómo combinar cambios incompatibles.

Modificar el mismo archivo no implica necesariamente un conflicto.
Tampoco depende exclusivamente del número de línea: Git analiza
los cambios y su contexto respecto al ancestro común.

Ejemplo:

Dos colaboradores agregan usuarios en la misma región de hello.md.
Si una contribución se integra primero, otra propuesta puede
necesitar una resolución manual.

## Marcadores de conflicto

```text
    <<<<<<< clase42/contribucion
Estado: en revision
    =======
Estado: aprobado
    >>>>>>> clase42/base
```

- <<<<<<<: inicio de una versión.
- =======: separación entre versiones.
- >>>>>>>: final de la otra versión.

Resolver un conflicto permite conservar una versión, ambas
o escribir una solución nueva según los requisitos del proyecto.

## Resolución mediante GitHub

1. Abrir el Pull Request afectado.
2. Identificar los archivos en conflicto.
3. Presionar Resolve conflicts.
4. Analizar ambas versiones.
5. Editar el contenido y eliminar los marcadores.
6. Presionar Mark as resolved.
7. Presionar Commit merge.
8. Verificar que no existan conflictos pendientes.
9. Revisar y fusionar el Pull Request cuando corresponda.

El editor utilizado ofrece las opciones:

- Accept current change: conservar el cambio actual.
- Accept incoming change: conservar el cambio entrante.
- Accept both changes: conservar ambas versiones.

En esta práctica se eligió una resolución manual.

## Diferencias entre las operaciones

Mark as resolved marca el archivo como resuelto.

Commit merge registra la resolución incorporando la rama base
en la rama de origen del Pull Request.

Merge pull request integra finalmente la contribución en la rama
de destino.

Resolver conflictos no equivale a aprobar un Pull Request.
Pueden existir revisiones, pruebas y requisitos adicionales.

GitHub también permite resolver conflictos localmente mediante
Git. Los conflictos demasiado complejos para el editor web
deben resolverse mediante herramientas locales.

## Práctica realizada

Repositorio privado: Metreburns666/Hello_Git.

Ramas:

- main: rama principal protegida durante el ejercicio.
- clase42/base: destino de la práctica.
- clase42/contribucion: origen de la propuesta.

Archivo: conflicto_clase42.md.

Estado inicial común: pendiente.

Cambios incompatibles:

- Rama base: aprobado.
- Rama contribución: en revision.

Se publicaron ambas ramas mediante SSH y se creó el Pull Request:

https://github.com/Metreburns666/Hello_Git/pull/1

GitHub detectó el conflicto y bloqueó la fusión automática.

La resolución manual elegida fue:

```markdown
# Practica de conflictos

Estado: aprobado tras revision
```

Después de registrar la resolución, GitHub habilitó el merge.
El Pull Request fue fusionado mediante un merge commit.

## Commits reales

| Commit | Descripción |
|---|---|
| dd467f8 | Creación del archivo común |
| 51bbb33 | Modificación desde la rama base |
| c72a9c2 | Modificación desde la contribución |
| 3b90cf6 | Merge de resolución del conflicto |
| 1621105 | Merge definitivo del Pull Request |

## Sincronización local

```bash
git fetch origin

git switch clase42/contribucion
git merge --ff-only origin/clase42/contribucion

git switch clase42/base
git merge --ff-only origin/clase42/base

git switch main

git log --graph --oneline --decorate -12 --all
git status --short --branch
```

Fetch descargó los commits generados desde GitHub.

Merge --ff-only permitió actualizar las ramas locales sin crear
commits adicionales ni reescribir el historial.

## Verificación del Pull Request

```bash
gh pr view 1 --repo Metreburns666/Hello_Git --json state,mergedAt,mergeCommit,commits,baseRefName,headRefName,url
```

Resultado: MERGED.

Commit definitivo:

16211052421f1e948cb3a51cf744fd8a618c25a0

## Estado final

- main: cdeff1b, intacta.
- clase42/base: 1621105.
- clase42/contribucion: 3b90cf6.
- Tres ramas locales sincronizadas con sus referencias remotas.
- Working tree limpio.
- Ambas ramas de práctica conservadas.
- Rama activa: main.
- PR de práctica #1 fusionado y cerrado.
- PR original #5399: OPEN, MERGEABLE, CLEAN.
- Repositorio original de MoureDev no modificado por la práctica.

El archivo resuelto quedó sin salto de línea final.
No se generó un commit adicional para corregir ese detalle.

## Aplicación profesional

En proyectos backend, dos desarrolladores pueden modificar
simultáneamente una vista, un serializer o una API.

Resolver el conflicto requiere comprender ambas modificaciones,
preservar los requisitos funcionales y verificar el resultado
mediante las pruebas correspondientes.

## Conclusión

La resolución de conflictos es una parte normal del desarrollo
colaborativo. Git identifica incompatibilidades, pero corresponde
al desarrollador determinar el contenido correcto.

Se completó un flujo real de creación, detección, resolución,
fusión y sincronización de un Pull Request con conflictos.

Próxima clase: 43 — Sincronización de un Fork en GitHub.
