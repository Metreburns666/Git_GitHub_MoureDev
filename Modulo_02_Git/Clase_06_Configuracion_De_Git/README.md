# <img src="./cabecera-curso.svg" width="100%" alt="Clase 06 — Configuración de Git">

<img src="./descripcion-1.svg" width="100%" alt="Configuración de Git para identificar al autor de los commits y preparar el entorno de trabajo.">

## Registro de aprendizaje

- Finalizada el 10/12/2026.
- Identificación del autor de los commits.
- Propiedades `user.name` y `user.email`.
- Comando `git config`.
- Argumento `--global`.
- Archivo `.gitconfig`.
- Diferencia entre identificación del autor y autenticación.
- Configuración global existente verificada correctamente.
- Rama inicial predeterminada `main`.
- GitHub CLI configurado como gestor de credenciales.
- No se modificaron configuraciones ni credenciales.
- No hubo archivos adjuntos oficiales ni ejercicios adicionales.

Comandos ejecutados:

```bash
git config --global user.name
git config --global user.email
git config --global --show-origin --get user.name
git config --global --show-origin --get user.email
cat ~/.gitconfig
```

Todos los resultados fueron correctos.
