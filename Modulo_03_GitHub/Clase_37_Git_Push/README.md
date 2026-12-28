# <img src="./cabecera-curso.svg" width="100%" alt="Clase 37 — &quot;git push&quot;">

<img src="./descripcion-1.svg" width="100%" alt="Publicación de commits locales en una rama del repositorio remoto mediante git push.">

Fecha: 15/12/2026. Estado: Completada.

## Contenido oficial

- git push: publicar commits en el remoto.
- git push --tags: publicar todas las etiquetas locales.

## Funcionamiento y sintaxis

```bash
git push
git push origin main
git push --tags
```

Push transfiere los objetos necesarios y actualiza referencias remotas.
No publica modificaciones sin commit. Un árbol limpio puede tener commits pendientes.
Fetch descarga; pull descarga e integra; push publica.
La variante con origin main identifica explícitamente remoto y rama.

## Práctica en Hello_Git

Se ejecutó git status antes de publicar: main adelantada dos commits y árbol limpio.
No fue necesario repetir add ni commit. Se comprobó hellogit.py en GitHub.

```bash
git push
```

Resultado real: 37f7afa..cdeff1b main -> main.
Cinco objetos enviados, 525 bytes, dos deltas resueltos, 2,867 segundos.

Antes: `print("New Hello Git!")` (e714f7c).
Después: `print("New Hello GitHub!")` (f860538).
El último commit del archivo no equivale al HEAD de la rama, que es el merge cdeff1b.

## Verificación final

```bash
git status
git rev-parse --short HEAD
git rev-parse --short origin/main
git ls-remote origin refs/heads/main
git rev-list --left-right --count origin/main...HEAD
git tag -n
git ls-remote --tags origin
```

HEAD local, origin/main y main remota: cdeff1b.
Commits exclusivos: 0 y 0. Working tree limpio.
Etiqueta local: cuarto_commit. Etiquetas remotas: ninguna.

## Etiquetas

`git push --tags` publica las etiquetas locales en el remoto seleccionado.
Se estudió su funcionamiento, pero no se ejecutó en esta práctica.

## Conclusión

Los dos commits pendientes fueron publicados correctamente mediante SSH.
La sincronización se verificó en Warp y GitHub.

Próxima clase: 38 — "Fork" en GitHub.
