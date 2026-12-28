# <img src="./cabecera-curso.svg" width="100%" alt="Clase 56 — Creación de &quot;actions&quot;">

## Información

- Módulo: 05 — GitHub Actions.
- Fecha: 16/12/2026.
- Estado: Completada.
- Modalidad: Teórica y demostrativa.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Comprender el flujo básico de creación de un workflow mediante GitHub Actions y analizar una automatización real.">

<!-- Fuente de la tarjeta
## Objetivo

Comprender el flujo básico de creación de un workflow
mediante GitHub Actions y analizar una automatización real.
-->

## Creación de un workflow

1. Acceder a la pestaña Actions del repositorio.
2. Crear un workflow desde cero o mediante una plantilla.
3. Definir un archivo YAML en `.github/workflows/`.
4. Configurar eventos, jobs, runners y steps.
5. Guardar los cambios mediante un commit.
6. Consultar las ejecuciones y sus registros.

Un workflow representa el flujo completo de automatización.
Una action es un componente reutilizable dentro de sus pasos.

## Ejemplo oficial: Stats

El repositorio de retos de programación de MoureDev
utiliza un workflow para actualizar sus estadísticas
automáticamente mediante Python.

### Configuración del evento

```yaml
name: Stats

on:
  schedule:
    - cron: '0 0 * * *'
```

La expresión cron programa una ejecución diaria
a las 00:00 UTC.

### Configuración del job

```yaml
jobs:
  build:
    if: github.repository == 'mouredev/roadmap-retos-programacion' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest

    permissions:
      contents: write
```

La condición restringe la ejecución del job al
repositorio original y a la rama main.

El runner utiliza Ubuntu y el permiso `contents: write`
permite escribir cambios en el repositorio.

### Pasos principales

```yaml
steps:
  - name: Checkout repo
    uses: actions/checkout@v4

  - name: Setup Python
    uses: actions/setup-python@v5
    with:
      python-version: '3.11'

  - name: Run script
    run: python ./Roadmap/stats.py

  - name: Commit and Push changes
    uses: stefanzweifel/git-auto-commit-action@v5
    with:
      commit_message: Update stats
```

Fragmento didáctico del workflow oficial.
Se omiten los parámetros de identidad del autor del commit.

## Explicación de los pasos

| Paso | Función |
|---|---|
| Checkout | Obtiene el código del repositorio. |
| Setup Python | Configura Python 3.11. |
| Run script | Ejecuta el script de estadísticas. |
| Commit and Push | Registra y publica los cambios generados. |

## Sintaxis importante

- `if`: condición de ejecución.
- `uses`: referencia a una action reutilizable.
- `with`: parámetros de configuración de una action.
- `run`: ejecución de comandos.
- `permissions`: permisos del token del workflow.

## Buenas prácticas

- Conceder únicamente los permisos necesarios.
- Revisar las actions de terceros antes de utilizarlas.
- Evitar almacenar credenciales directamente en YAML.
- Consultar los registros para diagnosticar errores.
- Evitar automatizaciones y ejecuciones innecesarias.

## Aplicación profesional

GitHub Actions permite automatizar tareas de proyectos
Python Backend, como:

- Instalación de dependencias.
- Ejecución de pruebas de Django y Django REST Framework.
- Validación de código.
- Generación de informes.
- Construcción de imágenes Docker.

Estas aplicaciones son referencias conceptuales y no
prácticas ejecutadas durante esta clase.

## Resultado

Clase teórica y demostrativa finalizada.

Se analizó el flujo de creación de workflows y el archivo
oficial de estadísticas de MoureDev.

No se crearon ni ejecutaron workflows propios.

## Recursos

- [Clase oficial](https://campus.mouredev.pro/courses/take/git-github-desde-cero/lessons/61312943-creacion-actions)
- [Workflow Stats](https://github.com/mouredev/roadmap-retos-programacion/blob/main/.github/workflows/stats.yml)
- [Repositorio de retos](https://github.com/mouredev/roadmap-retos-programacion)
- [Documentación GitHub Actions](https://docs.github.com/es/actions)
