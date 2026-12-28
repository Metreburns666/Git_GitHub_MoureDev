# <img src="./cabecera-curso.svg" width="100%" alt="Clase 52 — Test de conocimientos: Extra">

<img src="./descripcion-1.svg" width="100%" alt="Evaluación de las herramientas y los flujos de trabajo del módulo de contenidos extra.">

## Información

- Módulo: 04 — Extras para Git y GitHub.
- Fecha: 16/12/2026.
- Tipo: Evaluación oficial de MoureDev Campus.
- Estado: Aprobada.

## Resultado

| Indicador | Resultado |
|---|---:|
| Preguntas totales | 10 |
| Respuestas correctas | 10 |
| Respuestas incorrectas | 0 |
| Puntuación | 100 % |
| Mínimo de aprobación | 80 % |

Resultado acreditado mediante capturas de la plataforma.

## Repaso de conocimientos

Las siguientes explicaciones sintetizan los conceptos
evaluados; no reproducen las opciones originales del test.

### 1. Markdown en GitHub

Lenguaje de marcado ligero utilizado para documentar
proyectos, escribir archivos README, issues y pull requests.

### 2. Interfaces gráficas para Git

Herramientas como GitHub Desktop, Sourcetree y GitKraken
permiten gestionar repositorios mediante interfaces visuales.

### 3. Gitflow

Modelo de trabajo que organiza el desarrollo mediante
ramas main, develop, feature, release y hotfix.

Facilita la gestión de funcionalidades, versiones y
correcciones de producción.

### 4. Git cherry-pick

Aplica los cambios introducidos por commits específicos
sobre la rama actual.

```bash
git cherry-pick HASH
```

Resulta útil para trasladar correcciones selectivas
sin integrar una rama completa.

### 5. Git rebase

Reaplica commits sobre una nueva base, permitiendo
construir un historial más lineal.

```bash
git rebase main
```

Puede modificar los hashes de los commits reaplicados.
Debe utilizarse con precaución en historiales compartidos.

### 6. GitHub Pages

Servicio de alojamiento de sitios web estáticos
a partir de repositorios de GitHub.

Permite publicar documentación, portfolios y páginas
web, pero no ejecutar directamente servidores Django.

### 7. GitHub Actions

Sistema de automatización mediante workflows YAML,
ubicados en .github/workflows/.

Los workflows pueden activarse mediante eventos como
push, pull_request, schedule o workflow_dispatch.

### 8. Rebase interactivo

Permite reorganizar, editar, combinar o eliminar
commits durante un rebase.

```bash
git rebase -i HEAD~3
```

### 9. Ventajas de las interfaces gráficas

Facilitan la visualización de ramas, commits, diferencias
y conflictos mediante una representación gráfica.

Complementan el uso de la línea de comandos.

### 10. Formato Markdown

Permite incorporar encabezados, listas, enlaces,
imágenes, tablas, énfasis y bloques de código
en archivos README.md.

## Aplicación profesional

- Documentación de proyectos Python y Django.
- Organización de flujos de desarrollo colaborativo.
- Integración selectiva de correcciones.
- Gestión responsable del historial de Git.
- Automatización de pruebas y despliegues mediante CI/CD.

## Progreso acumulado

- Clases completadas: 52/64.
- Progreso general: 81,25 %.
- Clases restantes: 12.
- Módulos completados: 4/6.
- Evaluaciones aprobadas: 5/5.
- Respuestas correctas acumuladas: 50/50.

## Cierre

Módulo 04 completado al 100 %.

Próximo módulo: 05 — GitHub Actions.

Los comandos de esta evaluación son referencias
conceptuales y no representan nuevas prácticas ejecutadas.
