# <img src="./cabecera-curso.svg" width="100%" alt="Clase 38 — &quot;Fork&quot; en GitHub">

- Fecha: 15/12/2026.
- Módulo: 03 — GitHub.
- Estado: Completada.
- Práctica: Realizada y verificada.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Comprender cómo trabajar sobre un repositorio ajeno sin disponer de permisos de escritura sobre el proyecto original.">

<!-- Fuente de la tarjeta
## Objetivo

Comprender cómo trabajar sobre un repositorio ajeno sin disponer de
permisos de escritura sobre el proyecto original.
-->

## Conceptos

Un Fork es una copia de un repositorio creada dentro de otra cuenta
de GitHub. Permite modificar el código, crear commits y publicar
cambios sin modificar directamente el repositorio original.

Fork y clone son operaciones diferentes:

- Fork: crea una copia remota en GitHub.
- Clone: descarga un repositorio al entorno local.
- Commit: registra cambios en el repositorio local.
- Push: publica cambios en un repositorio remoto autorizado.

Clonar un repositorio público no concede permisos de escritura.

## Práctica realizada

### 1. Clonación del repositorio original

```bash
git clone git@github.com:mouredev/hello-git.git Hello_Git_Original
```

- Objetos recibidos: 31.616.
- Datos transferidos: 92,99 MiB.
- Commit inicial: ca0e392f.
- Permisos de la cuenta: READ.

### 2. Modificación y commit local

```bash
printf '%s\n' '# Práctica de Fork en GitHub' > practica_fork.md
git add practica_fork.md
git commit -m "Practica de Fork en GitHub"
```

Commit local: `3bf17ba3`.

### 3. Comprobación de permisos

```bash
gh repo view mouredev/hello-git --json nameWithOwner,viewerPermission,isFork,defaultBranchRef
git push --dry-run
```

Resultado:

```text
ERROR: Permission to mouredev/hello-git.git denied to Metreburns666.
fatal: Could not read from remote repository.
```

El commit local fue exitoso, pero GitHub rechazó la publicación
por falta de permisos de escritura.

### 4. Creación del Fork

Se creó el Fork mediante la interfaz gráfica de GitHub.

- Propietario: Metreburns666.
- Repositorio: hello-git.
- Visibilidad: pública.
- Rama: main.
- Permisos: ADMIN.
- Repositorio padre: mouredev/hello-git.

### 5. Clonación del Fork

```bash
git clone git@github.com:Metreburns666/hello-git.git Hello_Git_Fork
```

- Objetos recibidos: 31.616.
- Datos transferidos: 92,96 MiB.
- Commit inicial: ca0e392f.

### 6. Publicación en el Fork

```bash
printf '%s\n' '# Práctica de Fork en GitHub' > practica_fork.md
git add practica_fork.md
git commit -m "Practica de Fork en GitHub"
git push origin main
```

- Nuevo commit: 1c8d989a.
- Objetos enviados: 3.
- Datos transferidos: 324 bytes.
- Deltas: 1.
- Publicación exitosa.
- Working tree limpio.
- Commits pendientes: 0.

## Verificación final

| Repositorio | HEAD | Estado |
|---|---|---|
| Original remoto | ca0e392f | Sin modificaciones |
| Fork remoto | 1c8d989a | Actualizado |
| Hello_Git_Original | 3bf17ba3 | Un commit local pendiente |
| Hello_Git_Fork | 1c8d989a | Sincronizado |
| Hello_Git | cdeff1b | Intacto y sincronizado |

Se conservaron ambos clones para las próximas prácticas.

## Comandos utilizados

- git clone
- git status
- git remote -v
- git branch -vv
- git log --oneline
- git add
- git commit
- git push --dry-run
- git push origin main
- git ls-remote
- git rev-list --left-right --count
- git -C
- gh repo view

## Recursos

- [Repositorio original](https://github.com/mouredev/hello-git)
- [Fork personal](https://github.com/Metreburns666/hello-git)
- [Curso oficial](https://campus.mouredev.pro/courses/git-github-desde-cero)

## Próxima clase

Clase 39 — Flujo colaborativo en GitHub.
