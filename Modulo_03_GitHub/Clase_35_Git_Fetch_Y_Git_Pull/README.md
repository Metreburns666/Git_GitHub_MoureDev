# <img src="./cabecera-curso.svg" width="100%" alt="Clase 35 — &quot;git fetch&quot; y &quot;git pull&quot;">

- Fecha: 15/12/2026.
- Módulo: 03 — GitHub.
- Estado: Completada.
- Profesor: Brais Moure.
- Plataforma: MoureDev Campus.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Aprender a descargar e integrar los cambios realizados en un repositorio remoto, comprendiendo la diferencia entre actualizar las referencias remotas e incorporar los cambios en la rama local.">

<!-- Fuente de la tarjeta
## Objetivo

Aprender a descargar e integrar los cambios realizados
en un repositorio remoto, comprendiendo la diferencia
entre actualizar las referencias remotas e incorporar
los cambios en la rama local.
-->

## Comandos oficiales

| Comando | Función |
|---|---|
| `git fetch` | Descargar objetos y actualizar referencias remotas sin integrar cambios. |
| `git config pull.rebase false` | Configurar pull para utilizar merge en lugar de rebase. |
| `git pull` | Descargar e integrar cambios remotos. |

## Contexto

Cuando varios desarrolladores trabajan sobre un mismo
proyecto, el repositorio remoto puede recibir commits
mientras otros desarrolladores realizan cambios locales.

Git permite descargar esos commits e integrarlos sin
perder el historial de trabajo.

## Git fetch

Git fetch descarga los objetos necesarios del repositorio
remoto y actualiza las referencias de seguimiento remoto.

No modifica la rama activa ni incorpora los cambios
descargados al directorio de trabajo.

    git fetch

También podemos indicar explícitamente el remoto:

    git fetch origin

Esta segunda sintaxis se incluye como explicación
complementaria y no fue ejecutada durante la práctica.

## Referencias locales y remotas

- main: rama local de trabajo.
- origin: nombre convencional del repositorio remoto.
- origin/main: referencia local de seguimiento remoto.
- main en GitHub: rama existente realmente en el servidor.
- HEAD: referencia a la posición actual del repositorio.

Origin/main no representa una consulta en tiempo real
al servidor. Puede estar desactualizada hasta que Git
realice una operación que actualice dicha referencia.

Git status compara referencias locales y no consulta
directamente GitHub.

## Git pull

Git pull descarga los cambios remotos y posteriormente
los integra en la rama activa.

    git pull

Podemos indicar explícitamente el remoto y la rama:

    git pull origin main

Con merge como estrategia, y estando en main,
el proceso equivale conceptualmente a:

    git fetch
    git merge origin/main

Git pull no publica cambios locales en GitHub.

## Diferencias entre fetch y pull

| Característica | Fetch | Pull |
|---|---|---|
| Descargar objetos remotos | Sí | Sí |
| Actualizar referencias de seguimiento | Sí | Sí |
| Integrar cambios en la rama activa | No | Sí |
| Modificar archivos de trabajo | No | Puede hacerlo |
| Generar conflictos de integración | No | Puede hacerlo |
| Publicar commits en GitHub | No | No |

El material oficial explica que fetch descarga el historial
y pull descarga el historial y los cambios.

Técnicamente, fetch también descarga los objetos que
contienen los cambios, pero no los integra en la rama
activa ni los incorpora al directorio de trabajo.

## Divergencia de ramas

Dos ramas divergen cuando ambas contienen commits propios
que no están presentes en el historial de la otra.

La divergencia no implica necesariamente un conflicto
entre archivos.

Git puede integrar automáticamente ambos historiales
si sus modificaciones son compatibles.

## Estrategias de integración

Git presentó tres alternativas durante la práctica:

| Configuración | Estrategia | Funcionamiento |
|---|---|---|
| `git config pull.rebase false` | Merge | Integra ambos historiales mediante una fusión. |
| `git config pull.rebase true` | Rebase | Reaplica commits locales sobre el historial remoto. |
| `git config pull.ff only` | Fast-forward only | Solo permite avanzar sin divergencia. |

El profesor recomienda utilizar merge durante el curso.

    git config pull.rebase false

Sin --global, la configuración se aplica al repositorio
actual, normalmente mediante el archivo .git/config.

Como aclaración complementaria, la estrategia adecuada
en proyectos profesionales depende de las convenciones
del equipo. Merge no es universalmente superior a rebase.

Cuando existe divergencia y no se ha configurado una
estrategia adecuada, Git puede rechazar el pull.

## Práctica realizada

Repositorio de prácticas:

    /home/metre/Development/Hello_Git

Repositorio remoto:

    git@github.com:Metreburns666/Hello_Git.git

El escenario fue preparado durante la Clase 33.

### Estado inicial

| Referencia | Commit | Mensaje |
|---|---|---|
| main local | f860538 | Hello GitHub |
| origin/main | ec2f25f | Login v2 |
| main en GitHub | 37f7afa | Create README.md |

El directorio de trabajo estaba limpio, pero los
historiales local y remoto eran divergentes.

### Descarga mediante fetch

    git fetch

Resultado real:

    ec2f25f..37f7afa  main -> origin/main

Git actualizó origin/main sin modificar main.

El README.md todavía no fue incorporado al directorio
de trabajo.

### Inspección del historial

    git log
    git tree

Resultado relevante:

    * f860538 (HEAD -> main) Hello GitHub
    | * 37f7afa (origin/main, origin/HEAD) Create README.md
    |/
    * ec2f25f Login v2

Git log muestra por defecto el historial alcanzable
desde HEAD.

Nuestro alias git tree incluye todas las referencias,
permitiendo visualizar ambas líneas de desarrollo.

### Intentos de pull

    git pull
    git pull origin main

Ambos intentos fueron rechazados con el mensaje:

    fatal: Need to specify how to reconcile divergent branches.

El problema no era de autenticación ni de conexión.
Git necesitaba una estrategia para integrar las ramas.

### Configuración de merge

    git config pull.rebase false

### Integración correcta

    git pull origin main

Git abrió GNU Nano para confirmar el mensaje del commit
de fusión mediante el archivo .git/MERGE_MSG.

Mensaje del commit:

    Merge branch 'main' of github.com:Metreburns666/Hello_Git

Resultado real:

    Merge made by the 'ort' strategy.
     README.md | 1 +
     1 file changed, 1 insertion(+)
     create mode 100644 README.md

La estrategia ort permitió integrar los cambios
automáticamente, sin conflictos.

### Verificación de archivos

    code .
    ls
    cat README.md

Contenido del README descargado:

    ### Hello Git

El archivo creado desde GitHub durante la Clase 33
quedó incorporado correctamente al repositorio local.

## Historial final verificado

    *   cdeff1b (HEAD -> main) Merge branch 'main'...
    |\
    | * 37f7afa (origin/main, origin/HEAD) Create README.md
    * | f860538 Hello GitHub
    |/
    * ec2f25f Login v2

El nuevo commit de fusión tiene dos padres:

- f86053830008d4f05ef8e72f64a156176f4aab24
- 37f7afaa8d28ae40f603528444d5f4481d4f3cec

## Comandos complementarios de verificación

| Comando | Función |
|---|---|
| `git status` | Consultar el estado local. |
| `git --no-pager tree` | Mostrar el historial gráfico sin paginador. |
| `git log -1 --format='%h / %s / Padres: %P'` | Consultar hash, mensaje y padres del último commit. |
| `git config --local --get pull.rebase` | Verificar la estrategia configurada localmente. |
| `git rev-parse --short main` | Consultar el hash de main. |
| `git rev-parse --short origin/main` | Consultar el hash de seguimiento remoto. |
| `git rev-list --left-right --count main...origin/main` | Contar commits exclusivos de cada historial. |
| `git ls-remote origin refs/heads/main` | Consultar main directamente en GitHub. |
| `ls -la` | Listar archivos, incluidos los ocultos. |
| `cat README.md` | Mostrar el contenido del README. |

En git log se utilizaron barras verticales como
separadores del formato de salida durante la verificación.

## Resultado final

| Elemento | Resultado |
|---|---|
| Rama activa | main |
| HEAD | cdeff1b |
| origin/main | 37f7afa |
| main en GitHub | 37f7afa |
| pull.rebase | false |
| Commits locales exclusivos | 2 |
| Commits remotos exclusivos | 0 |
| Working tree | Limpio |
| Conflictos | Ninguno |
| README.md | Incorporado correctamente |

La salida de git rev-list fue 2 y 0.

Esto indica que existen dos commits alcanzables desde
main que todavía no están presentes en origin/main,
y ningún commit remoto pendiente de integrar.

Los commits locales pendientes de publicar son:

- f860538 — Hello GitHub.
- cdeff1b — Merge commit.

No se ejecutó git push en el repositorio de prácticas.
Se conserva intencionalmente el estado final de la clase.

## Conclusiones

- Fetch permite inspeccionar cambios antes de integrarlos.
- Pull descarga e integra cambios remotos.
- Origin/main puede estar desactualizada.
- La divergencia no implica necesariamente conflictos.
- Merge conserva ambos historiales.
- Un commit de fusión puede tener dos padres.
- Pull no publica los commits locales.
- Working tree limpio no implica sincronización con GitHub.
- La configuración local no afecta a otros repositorios.

## Próxima clase

Clase 36 — "git clone".
