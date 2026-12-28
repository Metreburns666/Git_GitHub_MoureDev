# <img src="./cabecera-curso.svg" width="100%" alt="Clase 47 — Herramientas gráficas (GUI) para Git y GitHub">

<img src="./descripcion-1.svg" width="100%" alt="Exploración de interfaces gráficas para consultar el historial y gestionar cambios en Git.">

- Módulo: 04 — Extras para Git y GitHub.
- Fecha: 16/12/2026.
- Estado: Completada.
- Modalidad: Teórica y demostrativa.

## Objetivos

- Comprender qué es una interfaz gráfica para Git.
- Conocer los principales clientes gráficos.
- Relacionar las operaciones visuales con los comandos Git.
- Identificar ventajas y limitaciones de cada herramienta.

## GUI y CLI

GUI significa Graphical User Interface (interfaz gráfica de usuario).
CLI significa Command Line Interface (interfaz de línea de comandos).

Una GUI permite interactuar con Git mediante botones, menús,
paneles y representaciones visuales.

Las interfaces gráficas no sustituyen Git como sistema de control
de versiones. Facilitan la interacción con sus funcionalidades.

Los conceptos de working directory, staging area, commits, ramas
y repositorios remotos siguen siendo los mismos.

## Herramientas gráficas

### GitHub Desktop

Cliente desarrollado por GitHub, orientado a simplificar el trabajo
con repositorios locales y remotos.

Permite gestionar cambios, commits, ramas y sincronización.

Sitio oficial: https://desktop.github.com/

### GitKraken

Cliente gráfico orientado al trabajo con Git y repositorios
colaborativos.

Destaca por la visualización del historial de commits, las ramas
y las relaciones entre ellas.

Permite realizar operaciones de staging, commit, push y otras
acciones mediante una interfaz gráfica.

Sitio oficial: https://www.gitkraken.com/

### SourceTree

Cliente gráfico desarrollado por Atlassian.

Permite visualizar historiales, gestionar ramas y trabajar
con repositorios mediante una interfaz visual.

Sitio oficial: https://www.sourcetreeapp.com/

### Fork

Cliente gráfico especializado en Git.

Facilita la revisión de cambios, la navegación por el historial,
la gestión de ramas y la resolución de conflictos.

Sitio oficial: https://git-fork.com/

### Editores de código

Visual Studio Code e IntelliJ IDEA incluyen herramientas
integradas para interactuar con Git.

Esto permite gestionar cambios y revisar diferencias sin
abandonar el entorno de desarrollo.

## Equivalencias entre GUI y CLI

| Operación gráfica | Comando Git |
|---|---|
| Changes / Status | `git status` |
| Stage | `git add` |
| Unstage | `git restore --staged` |
| Commit | `git commit` |
| Push | `git push` |
| Pull | `git pull` |
| Fetch | `git fetch` |
| Clone | `git clone` |
| Create branch | `git branch` |
| Switch branch | `git switch` |
| Merge | `git merge` |
| Stash | `git stash` |
| View changes | `git diff` |
| View history | `git log` |

Las denominaciones y el comportamiento exacto de las acciones
pueden variar según el cliente y su configuración.

## Visualización del historial desde la terminal

Git también permite representar gráficamente el historial
mediante caracteres en la terminal:

```bash
git log --graph --decorate --all --oneline
```

En nuestro entorno existe el alias global:

```bash
git tree
```

Este alias ejecuta el comando anterior.

## Integración con Visual Studio Code

El panel Source Control permite revisar archivos modificados,
visualizar diferencias, preparar cambios y crear commits.

Atajo para acceder al panel:

`Ctrl + Shift + G`

Cuando se trabaja mediante WSL, conviene abrir el proyecto
desde Ubuntu para utilizar el entorno Git correspondiente.

```bash
code .
```

## Ventajas y limitaciones

| Aspecto | CLI | GUI |
|---|---|---|
| Automatización | Alta | Depende del cliente |
| Visualización del historial | Textual | Gráfica |
| Control avanzado | Amplio | Depende del cliente |
| Revisión de diferencias | Textual o asistida | Visual |
| Integración con scripts | Directa | Generalmente limitada |
| Trabajo en servidores | Adecuado | Depende del entorno |

## Buenas prácticas

- Comprender los comandos Git antes de depender de una GUI.
- Revisar los cambios antes de realizar un commit.
- Verificar la rama activa antes de modificar el historial.
- Comprender las consecuencias de merge, rebase y reset.
- Evitar publicar credenciales o información sensible.
- Elegir herramientas según las necesidades del proyecto.
- Consultar las condiciones comerciales vigentes de cada cliente.

## Aplicación profesional

La terminal resulta especialmente útil para automatización,
servidores Linux, diagnóstico y procesos reproducibles.

Las interfaces gráficas complementan estas capacidades mediante
la revisión visual de diferencias, ramas e historiales.

Para el desarrollo backend se mantiene Warp, Bash y Git como
herramientas principales, junto con VS Code, GitHub y GitHub CLI.

## Resultado de la clase

Se completó la clase oficial y se observaron las demostraciones
de los diferentes clientes gráficos.

GitKraken fue la herramienta que generó mayor interés personal,
especialmente por su enfoque visual.

No se instalaron clientes adicionales ni se modificaron los
repositorios de prácticas como parte de esta actividad.

## Recursos

- [Curso oficial](https://campus.mouredev.pro/courses/git-github-desde-cero)
- [GitHub Desktop](https://desktop.github.com/)
- [GitKraken](https://www.gitkraken.com/)
- [SourceTree](https://www.sourcetreeapp.com/)
- [Fork](https://git-fork.com/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/)

## Próxima clase

Clase 48 — Git y GitHub "flow".
