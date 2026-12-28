# <img src="./cabecera-curso.svg" width="100%" alt="Clase 29 — Local y Remoto">

- Módulo: 03 — GitHub.
- Fecha: 14/12/2026.
- Estado: Completada.
- Tipo: Teórica e introductoria.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Comprender las diferencias entre trabajar con Git localmente y utilizar GitHub como plataforma remota para compartir, sincronizar y desarrollar proyectos de forma colaborativa.">

<!-- Fuente de la tarjeta
## Objetivo

Comprender las diferencias entre trabajar con Git localmente
y utilizar GitHub como plataforma remota para compartir,
sincronizar y desarrollar proyectos de forma colaborativa.
-->

## Contenido oficial

### Git y GitHub

Git es un sistema de control de versiones distribuido que
permite registrar cambios, gestionar el historial de un
proyecto y trabajar con diferentes ramas.

GitHub es una plataforma que permite alojar repositorios
Git y proporciona herramientas para facilitar el desarrollo
colaborativo.

Ambas herramientas pueden utilizarse conjuntamente.

| Característica | Git | GitHub |
|---|---|---|
| Tipo | Sistema de control de versiones | Plataforma de desarrollo |
| Función principal | Gestionar versiones | Alojar y compartir repositorios |
| Trabajo sin conexión | Permite operaciones locales | El servicio web requiere conexión |
| Historial | Gestiona el historial del proyecto | Permite consultar el historial publicado |

### Entorno local

El entorno local corresponde al espacio de trabajo
que tenemos en nuestra computadora.

Desde este entorno podemos continuar utilizando las
operaciones aprendidas anteriormente:

- Crear y modificar archivos.
- Preparar cambios.
- Crear commits.
- Consultar el historial.
- Crear y gestionar ramas.
- Fusionar ramas.
- Resolver conflictos.

Estas operaciones locales pueden realizarse sin necesidad
de mantener una conexión permanente con GitHub.

### Entorno remoto

Un repositorio remoto es otro repositorio Git con el
que podemos intercambiar cambios.

En el contexto del curso, GitHub proporciona el servicio
donde se aloja el repositorio compartido.

Esto permite:

- Compartir el código del proyecto.
- Acceder al historial publicado desde otros equipos.
- Centralizar la colaboración entre desarrolladores.
- Consultar los cambios publicados por otros integrantes.
- Mantener una referencia común del proyecto.

### Interacción entre desarrolladores

Cuando varias personas trabajan sobre un mismo proyecto,
cada desarrollador puede disponer de su propio repositorio
local.

GitHub funciona como punto de encuentro para compartir
los cambios realizados por los integrantes del equipo.

El flujo conceptual consiste en:

1. Trabajar sobre el proyecto localmente.
2. Registrar los cambios mediante Git.
3. Publicar los cambios en el repositorio remoto.
4. Consultar los cambios publicados por otros desarrolladores.
5. Incorporar esos cambios al entorno local.
6. Continuar desarrollando el proyecto.

La sincronización requiere intercambiar cambios entre
los repositorios.

Un commit local no se publica automáticamente en GitHub.

## Ejemplo complementario

Dos desarrolladores trabajan sobre una aplicación web.

| Desarrollador | Responsabilidad |
|---|---|
| Desarrollador A | Sistema de autenticación |
| Desarrollador B | Gestión de productos |

Cada desarrollador trabaja en su propia computadora y
registra sus modificaciones mediante Git.

Posteriormente, ambos comparten sus cambios utilizando
un repositorio alojado en GitHub.

De esta manera pueden consultar e incorporar el trabajo
realizado por el otro y continuar desarrollando el proyecto.

Si existen modificaciones incompatibles, puede ser
necesario resolver conflictos.

Este ejemplo es ilustrativo y no constituye una práctica
ejecutada durante la clase.

## Trabajo individual y colaborativo

GitHub también resulta útil cuando trabajamos individualmente.

Permite mantener una copia remota del historial publicado,
acceder al proyecto desde diferentes equipos y compartir
nuestro trabajo cuando sea necesario.

El flujo de trabajo local con Git conserva los fundamentos
aprendidos durante el módulo anterior.

## Práctica realizada

Clase exclusivamente conceptual.

- No se ejecutaron comandos nuevos.
- No se realizaron ejercicios prácticos.
- No se modificó el repositorio Hello_Git.
- No se realizaron configuraciones adicionales.

## Conclusiones

- Git y GitHub son herramientas diferentes y complementarias.
- Git permite gestionar versiones localmente.
- GitHub permite alojar y compartir repositorios.
- Cada desarrollador puede trabajar en su propio entorno local.
- La sincronización permite intercambiar cambios.
- Crear un commit local y publicar cambios son acciones diferentes.
- GitHub facilita tanto el trabajo individual como el colaborativo.

## Continuidad

Próxima clase: 30 — Autenticación SSH en GitHub.
