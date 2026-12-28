# <img src="./cabecera-curso.svg" width="100%" alt="Clase 15 — Git diff">

- Módulo: 02 — Git.
- Fecha: 11/12/2026.
- Estado: Completada.
- Material adjunto: No disponible.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Consultar los cambios realizados en el código y comparar el contenido entre diferentes commits.">

<!-- Fuente de la tarjeta
## Objetivo

Consultar los cambios realizados en el código y comparar
el contenido entre diferentes commits.
-->

## Comandos oficiales

| Comando | Función | Ejecutado |
|---|---|---|
| `git diff` | Mostrar cambios no preparados | Sí |
| `git diff <hash_a> <hash_b>` | Comparar dos commits | No |
| `git diff --name-only <hash_a> <hash_b>` | Mostrar los nombres de archivos con diferencias entre commits | No |

## Práctica realizada

Repositorio de prácticas: `Hello_Git`.

Se modificó el archivo `hellogit.py` y se consultó
el estado del repositorio mediante:

```bash
git status
```

Resultado:

```text
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   hellogit.py

no changes added to commit (use "git add" and/or "git commit -a")
```

Posteriormente se ejecutó:

```bash
git diff
```

Resultado:

```diff
diff --git a/hellogit.py b/hellogit.py
index 552c925..c39719b 100644
--- a/hellogit.py
+++ b/hellogit.py
@@ -1 +1 @@
-print("New Hello Git!")
\ No newline at end of file
+print("New Hello Git with changes!")
\ No newline at end of file
```

## Interpretación

- El signo `-` identifica la línea eliminada.
- El signo `+` identifica la línea añadida.
- `git status` identifica los archivos modificados.
- `git diff` muestra las diferencias exactas entre
  el directorio de trabajo y el área de preparación.
- Los hashes permiten comparar commits específicos.
- `--name-only` limita la salida a los nombres de archivos.

## Estado final de las prácticas

- Rama: main.
- Archivo modificado: hellogit.py.
- Cambios sin preparar.
- No se realizó un nuevo commit.

Se conserva este estado para continuar con la siguiente clase.

## Conclusión

Git diff permite revisar los cambios exactos del código
antes de confirmarlos y comparar distintas versiones
del proyecto.
