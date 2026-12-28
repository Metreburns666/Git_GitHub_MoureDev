# <img src="./cabecera-curso.svg" width="100%" alt="Clase 17 — Git reset --hard y Git reflog">

- Módulo: 02 — Git.
- Fecha: 11/12/2026.
- Estado: Completada.
- Material adjunto: No disponible.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Aprender a retroceder en el historial de commits de una rama y recuperar commits anteriores mediante git reflog.">

<!-- Fuente de la tarjeta
## Objetivo

Aprender a retroceder en el historial de commits de una
rama y recuperar commits anteriores mediante git reflog.
-->

## Comandos oficiales

| Comando | Función | Ejecutado |
|---|---|---|
| `git reset --hard` | Restablecer índice y archivos rastreados a HEAD | No de forma independiente |
| `git reset --hard <hash>` | Restablecer el estado a un commit específico | Sí |
| `git reflog` | Consultar el historial local de movimientos de HEAD | Sí |

## Conceptos estudiados

### Git reset --hard

Permite restablecer HEAD, el staging area y los archivos
rastreados del directorio de trabajo a un commit.

Cuando HEAD está asociado a una rama, también modifica
el puntero de dicha rama.

Es una operación peligrosa porque puede descartar
modificaciones que todavía no fueron registradas.

### Git reflog

Registra los movimientos locales de las referencias
de Git, incluidos los desplazamientos de HEAD.

Permite localizar commits que dejaron de aparecer
en el historial de una rama después de un reset.

Los commits pueden recuperarse mientras sus objetos
continúen disponibles en el repositorio.

No garantiza recuperar modificaciones nunca registradas.

## Práctica realizada

Repositorio: `/home/metre/Development/Hello_Git`.

### Estado inicial observado

```text
* 74485a7 (HEAD -> main) Se añade el .gitignore
* e714f7c Se actualiza el texto del print
* 61f9c20 Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

HEAD ya estaba asociado a main al comenzar
la evidencia compartida de esta clase.

### Retroceso al segundo commit

```bash
git reset --hard 61f9c20
git log
```

Resultado:

```text
HEAD is now at 61f9c20 Este es mi segundo commit
```

La rama main pasó a apuntar al segundo commit.
Los dos commits posteriores dejaron de aparecer
en el historial consultado mediante git log.

### Consulta del reflog

```bash
git reflog
```

Fragmento relevante del resultado:

```text
61f9c20 (HEAD -> main) HEAD@{0}: reset: moving to 61f9c20
74485a7 HEAD@{1}: reset: moving to 74485a7
```

Se identificó el hash 74485a7 para recuperar
el estado anterior del repositorio.

### Desplazamiento al commit anterior

```bash
git checkout 74485a7
git tree
```

Resultado:

```text
* 74485a7 (HEAD) Se añade el .gitignore
* e714f7c Se actualiza el texto del print
* 61f9c20 (main) Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

HEAD quedó separado de main.

El contenido del commit fue recuperado temporalmente,
pero la rama main continuaba en 61f9c20.

### Regreso a main

```bash
git checkout main
git tree
```

Git advirtió que se estaban dejando dos commits
sin conexión con ninguna rama.

Resultado:

```text
* 61f9c20 (HEAD -> main) Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

### Restauración definitiva de main

```bash
git reset --hard 74485a7
git log
git tree
```

Resultado final:

```text
* 74485a7 (HEAD -> main) Se añade el .gitignore
* e714f7c Se actualiza el texto del print
* 61f9c20 Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

Se restauró correctamente el historial original
de cuatro commits.

## Diferencias importantes

- Checkout permite desplazarse a un commit sin mover
  necesariamente el puntero de una rama.
- Reset permite mover el puntero de la rama actual.
- Reset --hard también restablece el índice y los
  archivos rastreados.
- Reflog permite localizar commits anteriores que
  dejaron de aparecer en el historial visible.

## Resultado

- Retroceso del historial: Correcto.
- Consulta del reflog: Correcta.
- Recuperación del historial original: Correcta.
- HEAD asociado a main en 74485a7.
- Nuevos commits de prácticas: Ninguno.
- Working tree final: No verificado mediante git status.

## Experiencia personal

La clase requirió aproximadamente cuatro visualizaciones
para comprender la diferencia entre desplazarse por el
historial y modificar el puntero de una rama.

Finalmente se completó correctamente la práctica
de retroceso y recuperación de commits.
