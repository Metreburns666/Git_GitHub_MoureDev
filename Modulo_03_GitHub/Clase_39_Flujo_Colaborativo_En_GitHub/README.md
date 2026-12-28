# <img src="./cabecera-curso.svg" width="100%" alt="Clase 39 — Flujo colaborativo en GitHub">

Fecha de estudio: 15/12/2026.
Verificación práctica y documentación: 16/12/2026.

<a name="conceptos"></a>
<img src="./descripcion-1.svg" width="100%" alt="Conceptos · Un Fork permite trabajar sobre una copia remota de un proyecto sin permisos de escritura en el original. Antes de contribuir conviene incorporar las actualizaciones del proyecto original para reducir posibles conflictos.">

<!-- Fuente de la tarjeta
## Conceptos

Un Fork permite trabajar sobre una copia remota de un proyecto sin permisos de escritura en el original. Antes de contribuir conviene incorporar las actualizaciones del proyecto original para reducir posibles conflictos.
-->

- Ahead: commits exclusivos del Fork.
- Behind: commits del original que el Fork no contiene.
- Sync fork: incorpora cambios del original al Fork.
- Contribute: permite proponer cambios mediante un Pull Request.
- Pull Request: solicitud de integración que puede ser revisada, aceptada o rechazada.
- origin: remoto del clon local, en este caso nuestro Fork.
- upstream: nombre convencional del remoto original; no se configuró en esta práctica.

## Comprobaciones realizadas

```bash
cd /home/metre/Development/Hello_Git_Fork
git status
git remote -v
git fetch origin main
gh api repos/mouredev/hello-git/compare/main...Metreburns666:main --jq '{status, ahead_by, behind_by}'
gh api repos/mouredev/hello-git/contents/hello.md --jq '{name, size, html_url}'
git log -5 --oneline
```

## Resultados reales

- Rama main limpia y sincronizada con origin/main.
- Remoto SSH: git@github.com:Metreburns666/hello-git.git.
- HEAD: 1c8d989a; commit previo compartido: ca0e392f.
- Ahead: 1; Behind: 0; estado: ahead.
- hello.md existe en ambos repositorios; tamaño en el original: 62074 bytes.
- No se encontró Metreburns666 en el listado local.
- No fue necesario sincronizar el Fork. No se modificó hello.md ni se creó un Pull Request.

## Conclusión

La creación del Fork y la publicación de cambios se practicaron en la clase 38. En esta clase se estudió la colaboración y se verificó el estado real del Fork sin repetir operaciones ni modificar el original.
