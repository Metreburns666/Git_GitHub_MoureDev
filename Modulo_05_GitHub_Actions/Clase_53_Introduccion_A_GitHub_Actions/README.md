# <img src="./cabecera-curso.svg" width="100%" alt="Clase 53 — Introducción a GitHub Actions">

- Módulo: 05 — GitHub Actions.
- Fecha: 16/12/2026.
- Estado: Completada.
- Modalidad: Introducción teórica y análisis de un ejemplo real.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Comprender qué es GitHub Actions, su importancia en el desarrollo de software y cómo permite automatizar tareas dentro de un repositorio.">

<!-- Fuente de la tarjeta
## Objetivo

Comprender qué es GitHub Actions, su importancia en el desarrollo
de software y cómo permite automatizar tareas dentro de un repositorio.
-->

## ¿Qué es GitHub Actions?

GitHub Actions es una plataforma de automatización integrada en
GitHub. Permite definir flujos de trabajo que se ejecutan cuando
ocurren determinados eventos o según una programación establecida.

Los workflows se definen mediante archivos YAML almacenados en:

```text
.github/workflows/
```

## Conceptos fundamentales

| Concepto | Descripción |
|---|---|
| Workflow | Flujo de trabajo automatizado. |
| Event | Evento que desencadena el workflow. |
| Job | Conjunto de pasos ejecutados en un runner. |
| Step | Paso individual dentro de un job. |
| Runner | Entorno donde se ejecuta un job. |
| Action | Componente reutilizable de automatización. |
| YAML | Formato utilizado para definir workflows. |

## Eventos habituales

| Evento | Utilidad |
|---|---|
| push | Ejecutar tareas al subir cambios. |
| pull_request | Validar propuestas de integración. |
| workflow_dispatch | Iniciar un workflow manualmente. |
| schedule | Programar ejecuciones mediante cron. |

## Integración y entrega continua

- CI: integración continua mediante pruebas y validaciones automáticas.
- Continuous Delivery: mantener el software preparado para su publicación.
- Continuous Deployment: automatizar el despliegue de cambios validados.

## Ejemplo real de MoureDev

Durante la clase se presentó el repositorio roadmap-retos-programacion
y su workflow de actualización de estadísticas.

Archivo:

```text
.github/workflows/stats.yml
```

El workflow se llama Stats y utiliza una ejecución programada:

```yaml
name: Stats

on:
  schedule:
    - cron: '0 0 * * *'
```

La expresión cron programa una ejecución diaria a las 00:00 UTC.
La ejecución efectiva puede sufrir retrasos.

### Funcionamiento

1. Comprueba que el repositorio sea el original de MoureDev y que
   la referencia corresponda a la rama main.
2. Utiliza un runner ubuntu-latest.
3. Obtiene el contenido del repositorio con actions/checkout@v4.
4. Configura Python 3.11 mediante actions/setup-python@v5.
5. Ejecuta el script Roadmap/stats.py.
6. Registra y publica los cambios mediante git-auto-commit-action@v5.

El job dispone del permiso contents: write para publicar cambios.

El comando que ejecuta el script es:

```bash
python ./Roadmap/stats.py
```

El mensaje configurado para los commits automáticos es Update stats.

## Relación con Bash y Cron Jobs

La programación mediante cron utiliza el mismo concepto de
ejecución periódica estudiado en Bash/Shell.

En este ejemplo, GitHub proporciona el entorno de ejecución,
por lo que no es necesario mantener encendido el equipo local.

## Aplicaciones en Python Backend

- Ejecutar pruebas automatizadas de Django y Django REST Framework.
- Validar la calidad del código Python.
- Comprobar cambios antes de integrar pull requests.
- Construir imágenes Docker.
- Automatizar procesos de despliegue.

Estas aplicaciones son ejemplos complementarios de utilidad profesional,
no prácticas ejecutadas durante esta clase.

## Recursos

- [GitHub Actions](https://github.com/features/actions)
- [Workflow real de MoureDev](https://github.com/mouredev/roadmap-retos-programacion/blob/main/.github/workflows/stats.yml)
- [Documentación oficial](https://docs.github.com/es/actions)

## Resultado

Clase introductoria completada el 16/12/2026.

Se analizaron los fundamentos de GitHub Actions y el funcionamiento
de un workflow real. No se creó ni ejecutó un workflow propio.

- Progreso del módulo: 1/7 (14,29 %).
- Progreso general: 53/64 (82,81 %).
