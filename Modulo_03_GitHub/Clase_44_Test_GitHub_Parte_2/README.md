# <img src="./cabecera-curso.svg" width="100%" alt="Clase 44 — Test de conocimientos: GitHub (parte 2)">

<img src="./descripcion-1.svg" width="100%" alt="Segunda evaluación sobre GitHub y el trabajo colaborativo con repositorios remotos.">

## Resultado oficial

- Fecha: 16/12/2026.
- Estado: Aprobado.
- Puntuación: 100 %.
- Respuestas correctas: 10/10.
- Respuestas incorrectas: 0.
- Mínimo requerido: 80 %.
- Evidencia: resultado oficial de MoureDev Campus.

## Objetivo

Consolidar los conocimientos sobre repositorios remotos,
sincronización, forks, Pull Requests y colaboración con GitHub.

## Preguntas evaluadas y fundamentos

Las preguntas corresponden al examen oficial.
Las explicaciones son apuntes técnicos personales.

### 1. ¿Qué hace el comando git fetch?

Descarga objetos y actualiza las referencias de seguimiento
remoto sin integrar los cambios en la rama actual.

```bash
git fetch origin
git log HEAD..origin/main --oneline
```

Permite inspeccionar los cambios antes de integrarlos.

### 2. ¿Qué diferencia hay entre git pull y git fetch?

`git fetch` descarga cambios y actualiza referencias remotas.

`git pull` realiza una descarga seguida de una integración
mediante merge o rebase, según la configuración utilizada.

```bash
git fetch origin
git pull --no-rebase origin main
```

### 3. ¿Qué hace el comando git clone?

Crea una copia local de un repositorio remoto, incluyendo
su historial y las referencias correspondientes.

```bash
git clone git@github.com:mouredev/hello-git.git
```

Por defecto configura el remoto `origin`.

### 4. ¿Cuál es la función principal de git push?

Publicar commits locales actualizando referencias remotas,
siempre que los permisos y las reglas del repositorio lo permitan.

```bash
git push origin main
```

Los cambios sin commit no se publican mediante push.

### 5. ¿Qué es un Fork en GitHub?

Es una copia de un repositorio alojada en otra cuenta
de GitHub y vinculada al repositorio original.

Permite desarrollar cambios de forma independiente y
proponer contribuciones al proyecto original.

Un fork no equivale a un clone: el primero existe en
GitHub y el segundo crea una copia local.

### 6. ¿Qué es una Pull Request en GitHub?

Es una propuesta de integración de cambios que permite
revisar código, discutir modificaciones y ejecutar
comprobaciones antes de aceptar una contribución.

Crear una Pull Request no implica fusionarla automáticamente.

### 7. ¿Cómo se sincroniza un repositorio local con cambios
del remoto después de un Fork?

Se configura el repositorio original como `upstream`,
se descargan sus cambios y se integran en la rama local.

```bash
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

En este flujo:

- `origin` representa nuestro fork.
- `upstream` representa el repositorio original.

La integración debe realizarse sobre una rama adecuada
y con el directorio de trabajo limpio.

### 8. ¿Cómo se configura un repositorio remoto adicional
en un proyecto clonado?

Mediante `git remote add`.

```bash
git remote add upstream git@github.com:mouredev/hello-git.git
git remote -v
```

El comando agrega una referencia a otro repositorio remoto.
No descarga ni integra cambios por sí mismo.

Solo debe ejecutarse si el remoto todavía no existe.

### 9. ¿Qué comando actualiza el repositorio local con los
últimos cambios de una rama remota?

```bash
git pull origin main
```

Descarga e integra los cambios de la rama remota indicada
en la rama local actualmente activa.

Debe comprobarse primero que estamos en la rama correcta.

### 10. ¿Cómo se resuelven conflictos al hacer un pull
después de cambios en el remoto?

Se inspeccionan los archivos afectados, se resuelven
manualmente las diferencias y se marcan como resueltos.

```bash
git status
git diff --name-only --diff-filter=U
git add archivo_resuelto
git merge --continue
```

Si la integración utiliza rebase, corresponde ejecutar
`git rebase --continue` en lugar de finalizar un merge.

Antes de continuar deben revisarse los cambios y comprobar
que el código funciona correctamente.

## Conclusiones

- Fetch permite inspeccionar cambios antes de integrarlos.
- Pull descarga e integra cambios.
- Push publica commits locales.
- Fork y clone cumplen funciones diferentes.
- Origin y upstream permiten trabajar con distintos remotos.
- Las Pull Requests facilitan la revisión colaborativa.
- Los conflictos requieren revisar y resolver diferencias.

## Cierre del módulo 03 — GitHub

- Clases completadas: 19/19.
- Progreso del módulo: 100 %.
- Evaluaciones del módulo: 20/20.
- Evaluaciones acumuladas del curso: 40/40.
- Progreso general: 44/64 (68,75 %).

No se realizaron nuevas prácticas ni modificaciones
en los repositorios de ejercicios durante esta evaluación.

## Recursos

- [Documentación de GitHub](https://docs.github.com/es)
- [Documentación de Git](https://git-scm.com/docs)
- [Pro Git en español](https://git-scm.com/book/es/v2)
