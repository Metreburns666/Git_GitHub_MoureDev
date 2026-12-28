# <img src="./cabecera-curso.svg" width="100%" alt="Clase 31 — Repositorio proyecto">

<img src="./descripcion-1.svg" width="100%" alt="Organización de un proyecto en GitHub y conexión con el repositorio local.">

- Módulo: 03 — GitHub.
- Fecha: 15/12/2026.
- Estado: Completada.
- Profesor: Brais Moure.
- Plataforma: MoureDev Campus.

## Objetivos de aprendizaje

- Comprender la finalidad de un repositorio de proyecto.
- Conocer el procedimiento de creación en GitHub.
- Identificar las opciones de inicialización.
- Diferenciar un repositorio vacío de uno inicializado.
- Comprender la relación entre un proyecto local y su alojamiento remoto.

## Contenido oficial

### ¿Qué es un repositorio de proyecto?

Un repositorio es un espacio donde se almacenan los archivos
de un proyecto y su historial de versiones.

Git permite registrar la evolución del proyecto mediante
commits, consultar cambios y facilitar el trabajo colaborativo.

GitHub permite alojar repositorios Git en línea y compartirlos
con otros desarrolladores.

### Creación de un repositorio en GitHub

Procedimiento estudiado:

1. Acceder a GitHub.
2. Entrar en Repositories.
3. Seleccionar New.
4. Asignar un nombre al repositorio.
5. Añadir una descripción.
6. Elegir las opciones de inicialización.
7. Crear el repositorio.
8. Identificar su URL.

Acceso directo:

https://github.com/new

### Opciones de inicialización

| Opción | Finalidad |
|---|---|
| Repositorio vacío | Crear el espacio remoto sin commits iniciales. |
| README.md | Incorporar documentación inicial del proyecto. |
| .gitignore | Definir patrones de archivos que Git debe ignorar. |

Un repositorio vacío permite incorporar posteriormente
los archivos y el historial de un proyecto existente.

Un repositorio inicializado con archivos contiene
un commit inicial generado durante su creación.

### URL del repositorio

Cada repositorio dispone de una dirección que permite
identificarlo y acceder a él según sus permisos.

Ejemplo:

https://github.com/USUARIO/REPOSITORIO

Compartir la URL no concede automáticamente permisos
de escritura ni acceso a repositorios privados.

## Explicaciones complementarias

### Git y GitHub

| Git | GitHub |
|---|---|
| Sistema de control de versiones. | Plataforma de alojamiento de repositorios. |
| Puede utilizarse localmente. | Facilita el acceso remoto y la colaboración. |
| Registra el historial mediante commits. | Aloja y permite consultar ese historial. |

### Repositorio vacío frente a inicializado

Si ya existe un proyecto local con historial Git,
crear un repositorio remoto vacío puede facilitar
su incorporación posterior.

Si el proyecto comienza desde cero, inicializarlo
con un README.md puede resultar conveniente.

Crear un repositorio remoto no sincroniza automáticamente
un proyecto local con él.

### Buenas prácticas

- Utilizar nombres claros y descriptivos.
- Documentar la finalidad del proyecto.
- Elegir correctamente las opciones de inicialización.
- Evitar publicar credenciales y archivos sensibles.
- Mantener separados los repositorios con finalidades distintas.
- Evitar crear repositorios innecesarios o duplicados.

### Errores frecuentes

- Confundir Git con GitHub.
- Creer que crear un repositorio remoto sube el código local.
- Confundir README.md con .gitignore.
- Inicializar un repositorio remoto sin considerar
  el historial de un proyecto local existente.
- Suponer que compartir una URL concede permisos de escritura.

## Aplicación a nuestro entorno

Nuestra estructura de trabajo ya contiene repositorios
con finalidades diferenciadas.

| Repositorio | Finalidad |
|---|---|
| Hello_Git | Prácticas del curso. |
| Git_GitHub_MoureDev | Documentación y seguimiento del aprendizaje. |
| Metreburns666 | Presentación del perfil profesional de GitHub. |

Repositorio documental existente:

https://github.com/Metreburns666/Git_GitHub_MoureDev

Durante clases anteriores ya hemos trabajado con la creación
de repositorios, documentación Markdown y alojamiento remoto.

Por este motivo, se decidió no repetir la creación de un
repositorio adicional durante esta clase.

El repositorio documental no sustituye al repositorio
de prácticas Hello_Git.

Si una práctica posterior requiere un remoto específico
para Hello_Git, se evaluará su creación en ese momento.

## Prácticas realizadas

- Visualización y estudio del contenido oficial.
- Revisión conceptual del procedimiento de creación.
- Comparación con nuestra estructura de repositorios.
- Decisión de conservar la organización existente.

No se creó un nuevo repositorio.
No se ejecutaron comandos de creación de repositorios.
No se modificaron los remotos de Hello_Git.
No se modificó la configuración SSH.

## Preguntas de repaso

### ¿Qué diferencia existe entre Git y GitHub?

Git controla las versiones de un proyecto.
GitHub permite alojar repositorios Git y colaborar en línea.

### ¿Para qué sirve README.md?

Para explicar la finalidad, características y utilización
de un proyecto.

### ¿Para qué sirve .gitignore?

Para definir patrones de archivos no rastreados
que Git debe ignorar.

### ¿Cuándo conviene crear un repositorio remoto vacío?

Cuando ya existe un proyecto local con historial Git
que se pretende incorporar posteriormente.

### ¿Crear un repositorio en GitHub sincroniza el proyecto local?

No. La creación del repositorio y la sincronización
son operaciones diferentes.

### ¿Por qué no creamos otro repositorio en esta clase?

Porque ya habíamos practicado su creación y disponemos
de una estructura organizada para documentar el curso.

## Registro técnico

- Entorno: Windows 11 y Ubuntu WSL.
- Terminal: Warp.
- Shell: GNU Bash 5.3.9.
- Git: 2.53.0.
- GitHub CLI: 2.46.0.
- Rama documental: main.
- Protocolo habitual: HTTPS.
- SSH disponible como alternativa.
- Nuevos repositorios creados: 0.
- Nuevos comandos de práctica: 0.

Los comandos utilizados para documentar la clase no se
consideran prácticas oficiales de su contenido.

## Recursos

- [Curso oficial](https://campus.mouredev.pro/courses/git-github-desde-cero)
- [Crear repositorio](https://github.com/new)
- [Documentación de GitHub](https://docs.github.com/es)

## Próxima clase

Clase 32 — "git remote".
