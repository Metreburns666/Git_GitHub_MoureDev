# <img src="./cabecera-curso.svg" width="100%" alt="Clase 51 — GitHub Pages y Actions">

<img src="./descripcion-1.svg" width="100%" alt="GitHub Pages permite publicar sitios estáticos y GitHub Actions permite automatizar tareas del repositorio.">

- Módulo: 04 — Extras para Git y GitHub.
- Fecha: 16/12/2026.
- Estado: Completada.
- Modalidad: Teórica.

## Objetivos

- Comprender GitHub Pages y GitHub Actions.
- Diferenciar alojamiento web y automatización.
- Introducir workflows y CI/CD.

## GitHub Pages

Servicio de alojamiento de sitios web estáticos proporcionado
por GitHub.

Permite publicar archivos HTML, CSS y JavaScript directamente
desde un repositorio, sin administrar un servidor web propio.

### Tipos de sitios

- Sitio de usuario: usuario.github.io.
- Sitio de proyecto: usuario.github.io/repositorio/.

El nombre usuario.github.io es específico de los sitios de
usuario; no es obligatorio para los sitios de proyectos.

También admite dominios personalizados y generadores de
sitios estáticos como Jekyll.

### Publicación

1. Crear o seleccionar un repositorio.
2. Incorporar los archivos estáticos.
3. Acceder a Settings > Pages.
4. Seleccionar el origen de publicación.
5. Configurar la rama y carpeta, o utilizar GitHub Actions.
6. Verificar el despliegue y la URL publicada.

### Limitaciones

GitHub Pages no ejecuta aplicaciones backend dinámicas,
servidores Django, Flask o FastAPI ni bases de datos.

Puede alojar documentación de una API o un frontend estático
que consuma una API desplegada en otro servidor.

## GitHub Actions

Servicio de automatización de flujos de trabajo integrado
en GitHub.

Permite ejecutar tareas como pruebas, validaciones,
compilaciones, despliegues y notificaciones.

Los workflows se definen mediante archivos YAML dentro de:

```text
.github/workflows/
```

### Conceptos fundamentales

| Concepto | Definición |
|---|---|
| Workflow | Flujo de trabajo automatizado. |
| Event | Evento que activa un workflow. |
| Job | Conjunto de pasos ejecutados en un runner. |
| Step | Tarea individual dentro de un job. |
| Runner | Entorno donde se ejecuta un job. |
| Action | Componente reutilizable de automatización. |

### Eventos

- push: publicación de cambios en el repositorio.
- pull_request: actividad asociada a una Pull Request.
- workflow_dispatch: ejecución manual.
- schedule: ejecución programada.

Los pushes de etiquetas también pueden activar workflows
mediante los filtros correspondientes.

### CI/CD

- CI: integración continua. Automatiza pruebas y validaciones
  para detectar problemas al integrar cambios.
- Continuous Delivery: mantiene el software preparado para
  su publicación, que puede requerir aprobación manual.
- Continuous Deployment: despliega automáticamente los cambios
  que superan las validaciones correspondientes.

GitHub Actions permite implementar estos procesos, pero no
los configura automáticamente para todos los proyectos.

## Aplicación profesional

Para un Python Backend Developer:

- Ejecutar pruebas de Django automáticamente.
- Validar código Python mediante herramientas de linting.
- Comprobar cambios asociados a Pull Requests.
- Automatizar despliegues hacia servidores externos.
- Publicar documentación técnica mediante GitHub Pages.

## Diferencias

| GitHub Pages | GitHub Actions |
|---|---|
| Alojamiento estático. | Automatización de tareas. |
| Publicación de sitios web. | Ejecución de workflows. |
| No ejecuta servidores backend. | Puede ejecutar código Python. |
| Portfolio y documentación. | Testing, CI/CD y despliegues. |

Ambas herramientas pueden utilizarse conjuntamente:
GitHub Actions puede automatizar la construcción y publicación
de un sitio en GitHub Pages.

## Resultado

Clase oficial completada.

No se realizaron prácticas adicionales ni se modificaron
sitios profesionales existentes.

Los contenidos avanzados de GitHub Actions se reservan
para el módulo 05.

## Recursos

- [GitHub Pages](https://docs.github.com/es/pages)
- [GitHub Actions](https://docs.github.com/es/actions)
- [Curso oficial](https://campus.mouredev.pro/courses/git-github-desde-cero)
