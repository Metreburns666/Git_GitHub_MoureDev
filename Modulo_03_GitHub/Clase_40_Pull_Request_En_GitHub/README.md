# <img src="./cabecera-curso.svg" width="100%" alt="Clase 40 — Pull Request (PR) en GitHub">

Fecha: 16/12/2026. Estado: Completada.

<a name="conceptos"></a>
<img src="./descripcion-1.svg" width="100%" alt="Conceptos · Una Pull Request (PR) propone integrar cambios de una rama en otra. Permite revisar commits, diferencias, comentarios y comprobaciones antes del merge. La rama base es el destino; la rama head contiene la propuesta. Un push publica commits, pero no crea por sí mismo una PR ni modifica el repositorio original. Una Issue registra errores, tareas o propuestas. Una PR presenta cambios concretos. Una descripción con Closes #25 puede cerrar la Issue correspondiente cuando la PR se integra en la rama predeterminada.">

<!-- Fuente de la tarjeta
## Conceptos

Una Pull Request (PR) propone integrar cambios de una rama en otra. Permite revisar commits, diferencias, comentarios y comprobaciones antes del merge. La rama base es el destino; la rama head contiene la propuesta. Un push publica commits, pero no crea por sí mismo una PR ni modifica el repositorio original.

Una Issue registra errores, tareas o propuestas. Una PR presenta cambios concretos. Una descripción con `Closes #25` puede cerrar la Issue correspondiente cuando la PR se integra en la rama predeterminada.
-->

La revisión de código (Code Review) permite comentar cambios, aprobarlos o solicitar modificaciones. Una PR puede estar abierta, cerrada sin integración o integrada (merged). No tener conflictos no equivale a tener aprobación ni permisos de merge. Los mantenedores deciden la integración según los permisos y reglas del proyecto.

## Práctica real

Se utilizó el Fork Metreburns666/hello-git. Su main contenía un commit de práctica con practica_fork.md que no debía incluirse en la contribución. Por eso se creó una rama desde el main del original obtenido mediante fetch, sin modificar main del Fork.

Comandos ejecutados (extracto histórico):

```bash
git fetch git@github.com:mouredev/hello-git.git main
git switch -c contribution/hello FETCH_HEAD
git diff --check
git diff -- hello.md
git add -- hello.md
git diff --cached --check
git commit -m "Add Metreburns666 to hello.md"
git push -u origin contribution/hello
```

Se añadió únicamente el usuario Metreburns666 al final de hello.md. Se verificó la sincronización local y remota y la comparación con el original mediante gh api. Resultado: ahead 1, behind 0, un archivo, una inserción y cero eliminaciones.

La PR se creó desde la interfaz web de GitHub, seleccionando como base mouredev/hello-git:main y como head Metreburns666/hello-git:contribution/hello.

- [PR #5399](https://github.com/mouredev/hello-git/pull/5399).
- Commit: 73758c15.
- Estado observado: Open, sin conflictos con la rama base.
- Integración pendiente; no se realizó merge ni se creó una Issue.
- Se permitió la edición por mantenedores.

Los contadores de Issues y PR corresponden al repositorio visitado, no a notificaciones personales. El autor puede recibir notificaciones sobre su propia PR.

## Buenas prácticas

Aislar cada contribución en una rama, revisar el diff, evitar archivos ajenos, utilizar títulos y descripciones claros y conservar la rama mientras la propuesta esté pendiente.

## Recursos

- [Documentación de Pull Requests](https://docs.github.com/es/pull-requests).
- [Repositorio original](https://github.com/mouredev/hello-git).
