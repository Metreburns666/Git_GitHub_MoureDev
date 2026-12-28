# <img src="./cabecera-curso.svg" width="100%" alt="Clase 41 — Ejercicio práctico Git y GitHub">

Fecha: 16/12/2026. Estado: Completada.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Proponer una contribución real al repositorio mouredev/hello-git añadiendo el usuario de GitHub al final de hello.md mediante una Pull Request.">

<!-- Fuente de la tarjeta
## Objetivo

Proponer una contribución real al repositorio mouredev/hello-git añadiendo el usuario de GitHub al final de hello.md mediante una Pull Request.
-->

## Flujo colaborativo

1. Fork: crea una copia remota bajo nuestra cuenta, donde podemos publicar cambios.
2. Clone: descarga el repositorio y su historial al entorno local.
3. Branch: aísla una contribución de otras modificaciones.
4. Modificación: realiza únicamente los cambios solicitados.
5. Add y commit: preparan y registran los cambios en el historial local.
6. Push: publica los commits de la rama en el Fork.
7. Pull Request: propone integrar la rama head en la rama base del original.
8. Revisión y merge: los mantenedores evalúan la propuesta y deciden su integración.

El Fork no concede permisos de escritura sobre el original. Un push al Fork tampoco integra cambios en el original. La PR permite proponer esa integración sin modificar directamente la rama base.

## Práctica realizada

El ejercicio se ejecutó entre las clases 38 y 40. No se repitió para evitar una contribución duplicada. Se creó y clonó el Fork por SSH y se aisló la propuesta en contribution/hello, partiendo del main actualizado del original para excluir practica_fork.md.

Se añadió Metreburns666 al final de hello.md, se registró el commit 73758c15 y se publicó la rama. La PR se creó desde GitHub web.

## Verificación de la clase 41

```bash
gh pr view 5399 --repo mouredev/hello-git --json state,reviewDecision,mergeable,baseRefName,headRefName,commits,files,url
gh pr diff 5399 --repo mouredev/hello-git
```

- PR: https://github.com/mouredev/hello-git/pull/5399
- Base: mouredev/hello-git:main.
- Head: Metreburns666/hello-git:contribution/hello.
- Estado observado: OPEN; MERGEABLE; reviewDecision vacío.
- Un commit, un archivo, una inserción y cero eliminaciones.
- Rama local y referencia origin/contribution/hello coincidentes; árbol de trabajo limpio.

La contribución está presentada correctamente. La aprobación y el merge siguen pendientes de los mantenedores. MERGEABLE no significa aprobada ni integrada. No se realizó otro Fork, PR ni merge.

## Buenas prácticas

Crear ramas independientes, revisar el diff antes de publicar, limitar cada PR a su objetivo y conservar la rama mientras la revisión esté pendiente.

## Recursos

- [Repositorio oficial](https://github.com/mouredev/hello-git).
- [Pull Request #5399](https://github.com/mouredev/hello-git/pull/5399).
