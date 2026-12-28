# <img src="./cabecera-curso.svg" width="100%" alt="Clase 09 — git add y git commit">

<img src="./descripcion-1.svg" width="100%" alt="git add prepara los cambios seleccionados. git commit registra esa selección en el historial.">

## Registro de aprendizaje

- Finalizada el 10/12/2026.
- Conceptos oficiales: repositorio, rama, commit, hash y área de Stage.
- `git add` prepara cambios; `git commit` registra la instantánea preparada en el historial local.
- `git add .` figura en la descripción oficial, pero no se ejecutó.
- No hubo archivos adjuntos ni ejercicios adicionales.

## Práctica verificada

```bash
git status
git add hellogit.py
git status
git commit -m "Este es mi primer commit"
git status
```

Estado inicial: `hellogit.py` sin seguimiento, rama `main`, sin commits. Tras `git add`, el archivo aparece en `Changes to be committed`.

```text
[main (root-commit) e97ca2d] Este es mi primer commit
 1 file changed, 1 insertion(+)
 create mode 100644 hellogit.py
```

`root-commit` identifica el primer commit, sin padre. `100644` identifica un archivo regular no ejecutable.

Estado final:

```text
On branch main
nothing to commit, working tree clean
```

Un commit local, un archivo bajo seguimiento y ningún cambio pendiente. No se publicó Hello_Git en GitHub. `git rm --cached <file>` apareció como sugerencia automática, no como comando ejecutado.
