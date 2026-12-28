# <img src="./cabecera-curso.svg" width="100%" alt="Clase 08 — Ramas en Git">

<img src="./descripcion-1.svg" width="100%" alt="Las ramas permiten desarrollar cambios de forma independiente antes de integrarlos.">

## Registro de aprendizaje

- Finalizada el 10/12/2026.
- Clase principalmente teórica.
- Introducción a la rama principal.
- Denominación histórica `master`.
- Explicación de los motivos del cambio de denominación de `master` a `main`.
- Adopción de `main` como convención moderna.
- Renombrado de la rama principal.
- No se realizaron prácticas de creación, cambio, eliminación ni fusión de ramas.
- No hubo archivos adjuntos oficiales.
- No se realizaron ejercicios adicionales.
- No se ejecutaron comandos ni se modificó el repositorio.

**Contenido de la descripción oficial:**

- Ramas como líneas de desarrollo independientes.
- Desarrollo de funcionalidades.
- Corrección de errores.
- Experimentación sin afectar al código principal.
- Integración de cambios entre ramas.
- Flexibilidad y control del desarrollo.

Estos conceptos figuraban en la descripción oficial, pero no se desarrollaron mediante prácticas durante el video.

**Comandos incluidos en el temario oficial:**

```bash
git config --global init.defaultBranch main
git branch -m main
```

**Comando demostrado por el profesor:**

```bash
git branch -m main
```

El profesor utilizó este comando para renombrar la rama principal de `master` a `main`.

En nuestro caso no fue necesario ejecutarlo porque el repositorio ya utiliza `main` desde su inicialización.

La configuración global `init.defaultBranch` también tiene correctamente establecido el valor `main`, según verificamos durante la Clase 06.

No se realizaron modificaciones adicionales.
