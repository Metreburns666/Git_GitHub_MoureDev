# <img src="./cabecera-curso.svg" width="100%" alt="Clase 07 — git init">

<img src="./descripcion-1.svg" width="100%" alt="Inicialización de un repositorio local con git init y reconocimiento del directorio .git.">

## Registro de aprendizaje

- Finalizada el 10/12/2026.
- Inicialización de un repositorio Git.
- Concepto de repositorio.
- Concepto de fotografías o instantáneas (commits).
- Directorio oculto `.git`.
- Historial de cambios y versiones.
- Diferencias entre repositorios locales y remotos.
- Colaboración y respaldo mediante repositorios remotos.
- Creación del archivo `hellogit.py`.
- Edición del archivo mediante Visual Studio Code.
- Inicialización exitosa del repositorio local `Hello_Git`.
- Verificación de la rama inicial `main`.
- Verificación del estado del repositorio.
- No se realizaron commits.
- No se añadieron archivos al staging.
- No se publicó el repositorio en GitHub.
- No hubo archivos adjuntos oficiales ni ejercicios adicionales.

Comandos realmente ejecutados:

```bash
cd Hello_Git/
clear
touch hellogit.py
pwd
clear
git init
ls -la
history
pwd
ls
cat hellogit.py
git status
```

Contenido del archivo `hellogit.py`:

```python
print("Hello Git!")
```

Ubicación verificada:

```text
/home/metre/Development/Hello_Git
```

Resultado real de `git status`:

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        hellogit.py

nothing added to commit but untracked files present (use "git add" to track)
```

La inicialización del repositorio fue exitosa. El archivo `hellogit.py` permanece sin seguimiento.

El comando `git status` fue ejecutado como verificación complementaria, pero todavía no se ha desarrollado su explicación oficial.
