# <img src="./cabecera-curso.svg" width="100%" alt="Clase 43 — Sincronización de un Fork en GitHub">

- Módulo: 03 — GitHub.
- Fecha: 16/12/2026.
- Estado: Completada.
- Profesor: Brais Moure.
- Plataforma: MoureDev Campus.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Aprender a mantener actualizado un Fork respecto al repositorio original, tanto desde GitHub como desde la terminal, conservando los cambios propios y las contribuciones existentes.">

<!-- Fuente de la tarjeta
## Objetivo

Aprender a mantener actualizado un Fork respecto al repositorio
original, tanto desde GitHub como desde la terminal, conservando
los cambios propios y las contribuciones existentes.
-->

## 1. Por qué sincronizar un Fork

Un Fork es una copia de un repositorio alojada en otra cuenta
de GitHub. Después de crearlo, el proyecto original y el Fork
pueden evolucionar independientemente.

Si el original recibe nuevos commits, debemos incorporarlos
para trabajar sobre una versión actualizada del proyecto.

Sincronizar no significa necesariamente conseguir historiales
idénticos: un Fork puede contener todos los commits del original
y, al mismo tiempo, conservar commits propios.

## 2. Origin y upstream

Los nombres de los remotos son convenciones configurables.

| Remoto | Función |
|---|---|
| origin | Repositorio remoto de nuestro Fork. |
| upstream | Repositorio original del proyecto. |

Configuración utilizada:

| Remoto | Dirección SSH |
|---|---|
| origin | git@github.com:Metreburns666/hello-git.git |
| upstream | git@github.com:mouredev/hello-git.git |

Tenemos permisos ADMIN sobre nuestro Fork y permisos READ
sobre el repositorio original.

Configurar upstream no concede permisos de escritura sobre
el proyecto original.

## 3. Comandos fundamentales

### git remote add upstream

```bash
git remote add upstream git@github.com:mouredev/hello-git.git
```

Registra el repositorio original como un remoto adicional.
No descarga commits ni modifica los archivos locales.

Se configura una sola vez por repositorio local.

Para consultar los remotos:

```bash
git remote -v
```

### git fetch upstream

```bash
git fetch upstream
```

Descarga los objetos necesarios y actualiza las referencias
de seguimiento remoto del repositorio original.

Por ejemplo, upstream/main representa el último estado
descargado de la rama main del original.

Fetch no integra automáticamente los cambios en la rama activa.

### git merge upstream/main

```bash
git switch main
git merge upstream/main
```

Integra el historial de upstream/main en la rama local activa.

Antes de ejecutar merge debemos comprobar la rama seleccionada,
el estado del directorio de trabajo y las diferencias de historial.

Posibles resultados:

- Already up to date: todos los commits ya están incorporados.
- Fast-forward: la rama local puede avanzar directamente.
- Merge: Git combina historiales que evolucionaron por separado.
- Conflicto: determinados cambios requieren resolución manual.

### git push origin main

```bash
git push origin main
```

Publica los cambios de main local en nuestro Fork remoto.

No publica directamente en el repositorio original.

## 4. Sincronización desde la terminal

Flujo general, una vez comprobado el estado del repositorio:

```bash
git switch main
git fetch origin
git fetch upstream
git merge upstream/main
git push origin main
```

Antes de integrar upstream, también debemos comprobar si
origin/main contiene cambios pendientes de incorporar.

Dirección del flujo:

    Repositorio original
            |
            | git fetch upstream
            v
    Referencia upstream/main
            |
            | git merge upstream/main
            v
    Rama main local
            |
            | git push origin main
            v
    Fork remoto

## 5. Sincronización desde GitHub

GitHub permite sincronizar el Fork desde su interfaz web.

1. Acceder al Fork.
2. Seleccionar la rama correspondiente.
3. Abrir Sync fork.
4. Seleccionar Update branch si existen cambios integrables.
5. Actualizar la rama local desde origin.

```bash
git switch main
git pull origin main
```

Sync fork actualiza el repositorio remoto. No modifica
directamente nuestro repositorio local.

Si existen conflictos, puede ser necesario resolverlos
antes de completar la sincronización.

No debemos descartar commits propios sin revisar sus efectos.

## 6. Comparación de historiales

```bash
git rev-list --left-right --count main...upstream/main
```

El primer número representa los commits exclusivos de main.
El segundo representa los commits exclusivos de upstream/main.

| Resultado | Interpretación |
|---|---|
| 0 0 | Ambas referencias apuntan al mismo historial. |
| 1 0 | La rama local tiene un commit adicional. |
| 0 3 | El original tiene tres commits pendientes. |
| 1 3 | Ambas ramas evolucionaron independientemente. |

Para consultar los commits exclusivos:

```bash
git log --oneline upstream/main..main
git log --oneline main..upstream/main
```

Para comprobar si todos los commits del original ya forman
parte del historial de main:

```bash
git merge-base --is-ancestor upstream/main main
```

El código de salida 0 confirma la relación de ancestro.
El código 1 indica que dicha relación no se cumple.

## 7. Práctica realizada

Repositorio local:

    /home/metre/Development/Hello_Git_Fork

Fork:

https://github.com/Metreburns666/hello-git

Repositorio original:

https://github.com/mouredev/hello-git

Se reutilizó el Fork creado durante las clases anteriores.

### Estado inicial

- Rama activa: contribution/hello.
- Directorio de trabajo limpio.
- Origin configurado mediante SSH.
- Upstream todavía no configurado.
- Main local sincronizada con origin/main.

### Configuración y descarga

Se añadió upstream mediante SSH y se ejecutó git fetch upstream.

Referencias recuperadas:

- upstream/main.
- upstream/nftorres-main.

Estas referencias no son nuevas ramas locales.

Después se seleccionó main y se compararon los historiales.

### Resultado de la comparación

| Referencia | Commit |
|---|---|
| upstream/main | ca0e392f |
| main | 1c8d989a |
| origin/main | 1c8d989a |
| contribution/hello | 73758c15 |
| origin/contribution/hello | 73758c15 |

Comparación entre main y upstream/main:

```text
1 0
```

El Fork conserva el commit propio:

```text
1c8d989a Practica de Fork en GitHub
```

No existían commits pendientes del original.

### Merge y publicación

Se ejecutó:

```bash
git merge upstream/main
git push origin main
```

Resultados reales:

```text
Already up to date.
Everything up-to-date
```

No se generaron commits nuevos ni se modificó el historial.

### Comprobación desde GitHub

Se abrió Sync fork en la rama main.

GitHub mostró:

- This branch is 1 commit ahead of mouredev/hello-git:main.
- This branch is not behind the upstream.
- No new commits to fetch. Enjoy your day!

La interfaz confirmó el resultado obtenido en la terminal.

No fue necesario ejecutar Update branch ni git pull,
porque no existían cambios pendientes de incorporar.

## 8. Conservación de la contribución

Pull Request original:

https://github.com/mouredev/hello-git/pull/5399

Verificación mediante GitHub CLI:

```bash
gh pr view 5399 --repo mouredev/hello-git --json number,state,mergeable,mergeStateStatus,headRefName,headRefOid,url
```

Resultado:

- Estado: OPEN.
- Mergeable: MERGEABLE.
- Merge state: CLEAN.
- Rama: contribution/hello.
- Commit: 73758c15.

La sincronización de main no modificó la rama de contribución.

Una PR sin conflictos no implica que esté aprobada o integrada.

## 9. Buenas prácticas

- Configurar origin y upstream correctamente.
- Utilizar SSH para las operaciones remotas de Git.
- Revisar la rama activa antes de fusionar.
- Mantener limpio el directorio de trabajo.
- Descargar y analizar los cambios antes de integrarlos.
- Conservar los commits propios cuando corresponda.
- Evitar reset o force push innecesarios.
- Verificar las ramas y las PR después de sincronizar.

## 10. Conclusión

Se practicó el flujo de sincronización mediante terminal
y se comprobó el método disponible desde GitHub.

El Fork contiene todos los commits del repositorio original
y conserva su commit adicional de práctica.

No existían actualizaciones pendientes, por lo que no se
realizó una integración efectiva de nuevos commits.

El remoto upstream quedó configurado permanentemente.
La rama main y origin/main permanecen sincronizadas.
La contribución original y su Pull Request siguen intactas.

## Recursos

- [Curso oficial](https://campus.mouredev.pro/courses/git-github-desde-cero)
- [Repositorio original](https://github.com/mouredev/hello-git)
- [Nuestro Fork](https://github.com/Metreburns666/hello-git)
- [Documentación de GitHub](https://docs.github.com/es)
- [Pro Git en español](https://git-scm.com/book/es/v2)
