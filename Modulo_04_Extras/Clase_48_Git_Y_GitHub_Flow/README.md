# <img src="./cabecera-curso.svg" width="100%" alt="Clase 48 — Git y GitHub &quot;flow&quot;">

<img src="./descripcion-1.svg" width="100%" alt="Comparación de Gitflow y GitHub Flow para organizar ramas e integrar cambios.">

- Módulo: 04 — Extras para Git y GitHub.
- Fecha: 16/12/2026.
- Estado: Completada.
- Modalidad: Teórica.

## Objetivos

- Comprender qué es un flujo de trabajo colaborativo.
- Conocer el modelo de desarrollo GitFlow.
- Identificar las responsabilidades de cada tipo de rama.
- Comprender los comandos de la extensión git-flow.
- Relacionar GitFlow con las herramientas colaborativas de GitHub.
- Evaluar diferentes modelos de desarrollo profesional.

## Workflow

Un workflow es un conjunto de convenciones y procedimientos
que establece cómo se organiza el trabajo sobre un proyecto.

En Git, un flujo de trabajo puede definir:

- Cómo se crean y nombran las ramas.
- Dónde se desarrollan nuevas funcionalidades.
- Cómo se revisan e integran los cambios.
- Cómo se preparan nuevas versiones.
- Cómo se corrigen errores de producción.
- Qué requisitos deben cumplirse antes de publicar código.

Git proporciona las herramientas de control de versiones,
mientras que el equipo establece las convenciones de trabajo.

## GitFlow

GitFlow es un modelo de ramificación propuesto por Vincent
Driessen en 2010.

Su objetivo es organizar el desarrollo mediante ramas con
responsabilidades específicas y ciclos de lanzamiento definidos.

No es una funcionalidad obligatoria de Git ni una metodología
que deba utilizarse en todos los proyectos.

## Ramas permanentes

### main

Representa el historial de las versiones estables del proyecto.

En el modelo tradicional, las versiones publicadas se identifican
mediante etiquetas o tags.

La existencia de código en main no implica automáticamente
que haya sido desplegado en producción.

### develop

Es la rama de integración del desarrollo.

Recibe las funcionalidades terminadas y reúne los cambios
destinados a futuras versiones del proyecto.

## Ramas temporales

### Feature

Se utiliza para desarrollar nuevas funcionalidades.

- Origen: develop.
- Destino: develop.
- Ejemplo: feature/jwt-auth.

Permite trabajar de forma aislada sin introducir cambios
incompletos directamente en las ramas permanentes.

### Release

Se utiliza para preparar una nueva versión del proyecto.

- Origen: develop.
- Destinos: main y develop.
- Ejemplo: release/1.1.0.

Durante esta etapa pueden realizarse correcciones, actualizar
la documentación y preparar los datos de versionado.

La versión estable se integra en main y los cambios realizados
durante su preparación se reincorporan al desarrollo.

### Hotfix

Se utiliza para corregir errores urgentes de una versión estable.

- Origen: main.
- Destinos habituales: main y develop.
- Ejemplo: hotfix/auth-error.

Permite solucionar problemas de producción sin esperar
a que finalicen las funcionalidades en desarrollo.

Si existe una release activa, la integración de la corrección
debe adaptarse a las convenciones del equipo.

## Resumen de ramas

| Rama | Responsabilidad | Origen | Destino habitual |
|---|---|---|---|
| main | Versiones estables | Principal | Permanente |
| develop | Integración del desarrollo | main inicialmente | Permanente |
| feature/* | Nuevas funcionalidades | develop | develop |
| release/* | Preparación de versiones | develop | main y develop |
| hotfix/* | Correcciones urgentes | main | main y develop |

## Representación conceptual

```mermaid
flowchart TD
    M["main"]
    D["develop"]
    F["feature/jwt-auth"]
    R["release/1.1.0"]
    H["hotfix/auth-error"]

    M -->|Inicialización| D
    D -->|Nueva funcionalidad| F
    F -->|Integración| D
    D -->|Preparar versión| R
    R -->|Versión estable| M
    R -->|Reintegrar cambios| D
    M -->|Corrección urgente| H
    H -->|Publicar corrección| M
    H -->|Reintegrar corrección| D
```

El diagrama representa las relaciones entre ramas,
no un historial cronológico de commits.

## Extensión git-flow

La extensión git-flow proporciona comandos que automatizan
operaciones habituales del modelo GitFlow.

No forma parte de los comandos nativos de una instalación
estándar de Git y requiere una implementación compatible.

### Inicialización

```bash
git flow init
```

Configura las ramas permanentes y los prefijos utilizados
para las ramas temporales.

### Funcionalidades

```bash
git flow feature start jwt-auth
git flow feature finish jwt-auth
```

El primer comando inicia una rama de funcionalidad.

El segundo finaliza la funcionalidad e integra sus cambios
en develop, según la configuración de la extensión.

### Lanzamientos

```bash
git flow release start 1.1.0
git flow release finish 1.1.0
```

Permiten preparar y finalizar una versión.

La finalización normalmente integra la versión en las ramas
correspondientes y crea una etiqueta de versión.

### Correcciones urgentes

```bash
git flow hotfix start 1.1.1
git flow hotfix finish 1.1.1
```

Permiten iniciar y finalizar una corrección urgente
sobre una versión estable.

El comportamiento exacto de los comandos puede variar
según la implementación y configuración de git-flow.

Finalizar una rama no equivale necesariamente a publicar
los cambios en GitHub ni a desplegar una aplicación.

## GitFlow sin extensiones

GitFlow también puede implementarse utilizando comandos
nativos de Git.

Por ejemplo, para iniciar una funcionalidad:

```bash
git switch develop
git switch -c feature/jwt-auth
```

Después de desarrollar y confirmar los cambios,
una integración local podría realizarse mediante:

```bash
git switch develop
git merge --no-ff feature/jwt-auth
```

Estos comandos son ejemplos conceptuales.

En un repositorio colaborativo con ramas protegidas,
la integración puede realizarse mediante Pull Requests
en lugar de fusiones locales directas.

## Integración con GitHub

GitFlow puede combinarse con las herramientas de GitHub:

- Issues para registrar funcionalidades y errores.
- Pull Requests para proponer y revisar cambios.
- Revisiones de código entre integrantes del equipo.
- Protección de ramas mediante reglas de integración.
- GitHub Actions para ejecutar pruebas automatizadas.
- Tags y Releases para identificar versiones publicadas.

El flujo de trabajo debe definir qué ramas pueden recibir
cambios y qué comprobaciones son necesarias para integrarlos.

## GitHub Flow

Como complemento al contenido oficial, GitHub Flow es
un modelo más sencillo basado en una rama principal
y ramas temporales de trabajo.

Su procedimiento habitual consiste en:

1. Crear una rama desde main.
2. Desarrollar y confirmar los cambios.
3. Publicar la rama.
4. Abrir un Pull Request.
5. Revisar el código y ejecutar comprobaciones.
6. Integrar los cambios en main.
7. Eliminar la rama cuando corresponda.

Es especialmente adecuado para proyectos que realizan
integraciones y despliegues frecuentes.

## Comparación de modelos

| Aspecto | GitFlow | GitHub Flow |
|---|---|---|
| Ramas permanentes | main y develop | main |
| Complejidad | Mayor | Menor |
| Lanzamientos | Planificados | Frecuentes |
| Ramas temporales | Feature, release y hotfix | Ramas de trabajo |
| Integración continua | Compatible | Adecuado |
| Mantenimiento | Más elaborado | Más sencillo |

GitFlow puede resultar útil cuando existen ciclos de
lanzamiento definidos o varias versiones que mantener.

GitHub Flow puede resultar más conveniente cuando el
equipo busca reducir la complejidad de las integraciones.

No existe un modelo universalmente superior.

## Aplicación profesional en Python Backend

Ejemplo hipotético de organización de una API REST
desarrollada con Django y Django REST Framework:

| Rama | Responsabilidad |
|---|---|
| main | Versiones estables de la API |
| develop | Integración del desarrollo |
| feature/jwt-auth | Autenticación JWT |
| feature/products-api | Endpoints de productos |
| feature/postgresql | Integración de PostgreSQL |
| release/1.1.0 | Preparación de una versión |
| hotfix/auth-error | Corrección urgente de autenticación |

Los Pull Requests pueden incorporar comprobaciones como:

- Pruebas unitarias y de integración.
- Validación de endpoints.
- Análisis estático y linting.
- Revisión de migraciones de base de datos.
- Verificación de dependencias y seguridad.

## Buenas prácticas

- Elegir el workflow según las necesidades del proyecto.
- Mantener convenciones de nombres coherentes.
- Evitar cambios directos en ramas protegidas.
- Revisar el código antes de integrarlo.
- Mantener las ramas de trabajo actualizadas.
- Ejecutar pruebas antes de publicar versiones.
- Utilizar tags para identificar versiones estables.
- Evitar ramas permanentes innecesarias.
- Diferenciar integración, publicación y despliegue.
- Documentar las convenciones acordadas por el equipo.

## Resultado de la clase

Se completó la clase oficial y se revisaron los conceptos
de GitFlow, sus tipos de ramas y sus comandos principales.

Se incorporó como complemento una comparación conceptual
con GitHub Flow y un ejemplo aplicado al desarrollo backend.

No se instalaron extensiones ni se ejecutaron comandos
de GitFlow sobre los repositorios de prácticas.

La implementación práctica queda reservada para la clase 49.

## Recursos

- [Curso oficial](https://campus.mouredev.pro/courses/git-github-desde-cero)
- [GitFlow — Atlassian](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
- [Modelo original de Vincent Driessen](https://nvie.com/posts/a-successful-git-branching-model/)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [Pro Git](https://git-scm.com/book/es/v2)

## Próxima clase

Clase 49 — Ejemplo Gitflow.
