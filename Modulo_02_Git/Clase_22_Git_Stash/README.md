# <img src="./cabecera-curso.svg" width="100%" alt="Clase 22 — Git stash">

- Módulo: 02 — Git.
- Fecha: 11/12/2026.
- Duración: 4:42.
- Estado: Completada.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Guardar temporalmente modificaciones sin necesidad de realizar un commit, permitiendo cambiar de rama y recuperar posteriormente el trabajo pendiente.">

<!-- Fuente de la tarjeta
## Objetivo

Guardar temporalmente modificaciones sin necesidad de realizar
un commit, permitiendo cambiar de rama y recuperar posteriormente
el trabajo pendiente.
-->

## Comandos oficiales

| Comando | Función | Ejecutado |
|---|---|---|
| `git stash` | Guardar temporalmente cambios | Sí |
| `git stash pop` | Recuperar cambios y eliminar la entrada | Sí |
| `git stash apply` | Recuperar cambios conservando la entrada | No |
| `git stash list` | Listar entradas almacenadas | Sí |
| `git stash drop <stash>` | Eliminar una entrada específica | Sí, sin argumento |
| `git stash clear` | Eliminar todas las entradas | No |

## Conceptos estudiados

Git stash permite almacenar temporalmente los cambios realizados
en archivos rastreados sin crear un commit en la rama actual.

Los cambios se almacenan en una pila y pueden recuperarse
posteriormente en la misma rama o en otra diferente.

Por defecto, se trabaja con la entrada más reciente de la pila.

Las entradas pueden identificarse mediante referencias como:

- `stash@{0}`: entrada más reciente.
- `stash@{1}`: entrada anterior.
- `stash@{2}`: siguiente entrada anterior.

También es posible seleccionar una entrada específica.

### Diferencia entre pop y apply

- `git stash pop`: aplica los cambios y elimina la entrada
  cuando la aplicación se realiza correctamente.
- `git stash apply`: aplica los cambios sin eliminar la entrada.

### Gestión de la pila

- `git stash list`: consulta las entradas disponibles.
- `git stash drop <stash>`: elimina una entrada determinada.
- `git stash drop`: elimina la entrada más reciente.
- `git stash clear`: elimina todas las entradas.

La eliminación de entradas puede provocar la pérdida de cambios.
Su recuperación posterior no está garantizada.

## Práctica realizada

Repositorio:

`/home/metre/Development/Hello_Git`

Estado inicial:

- Rama activa: login.
- HEAD: e459d17.
- Rama main: e77b021.
- Dos ramas existentes.
- Once commits únicos en las ramas.
- Dos commits de fusión.

### 1. Intento de cambiar de rama

Después de modificar login.py, se intentó cambiar a main:

```bash
git switch main
```

Resultado:

```text
error: Your local changes to the following files would be overwritten by checkout:
    login.py
Please commit your changes or stash them before you switch branches.
Aborting
```

Git impidió el cambio de rama para proteger las modificaciones
locales que podrían sobrescribirse.

### 2. Almacenamiento temporal

```bash
git stash
```

Resultado:

```text
Saved working directory and index state WIP on login: e459d17 Correccion conflicto
```

Se consultó la pila:

```bash
git stash list
```

Resultado:

```text
stash@{0}: WIP on login: e459d17 Correccion conflicto
```

WIP significa Work In Progress.

### 3. Desplazamiento entre ramas

```bash
git switch main
git switch login
git switch main
git stash list
git switch login
git stash list
```

Los cambios de rama se realizaron correctamente.

La entrada de stash permaneció disponible tanto desde main
como desde login:

```text
stash@{0}: WIP on login: e459d17 Correccion conflicto
```

Esto permitió comprobar que la pila de stash pertenece
al repositorio y no exclusivamente a la rama activa.

### 4. Recuperación de los cambios

Desde login:

```bash
git stash pop
```

Resultado:

```text
On branch login
Changes not staged for commit:
    modified:   login.py

no changes added to commit
Dropped refs/stash@{0} (2dcd76c3944cc657312317af3d58e13293b38ad3)
```

Los cambios de login.py fueron recuperados como modificaciones
no preparadas para commit.

La entrada fue eliminada de la pila después de recuperarse
correctamente.

### 5. Registro de los cambios recuperados

```bash
git add .
git commit -m "Login v2"
```

Resultado:

```text
[login ec2f25f] Login v2
1 file changed, 1 insertion(+), 1 deletion(-)
```

Se creó un nuevo commit en la rama login.

### 6. Almacenamiento de nuevas modificaciones

```bash
git stash
git stash list
```

Resultado:

```text
Saved working directory and index state WIP on login: ec2f25f Login v2
stash@{0}: WIP on login: ec2f25f Login v2
```

### 7. Eliminación de una entrada

```bash
git stash drop
```

Resultado:

```text
Dropped refs/stash@{0} (29489e1082bb15fb47e630d47b24756e725d35a5)
```

Se eliminó la entrada más reciente sin recuperar sus cambios.

## Historial reconstruido

```text
* ec2f25f (HEAD -> login) Login v2
*   e459d17 Correccion conflicto
|\
| * e77b021 (main) Git 3 v3
* | c7fd92d Git 3 login
* | 7b4bda0 Merge branch 'main' into login
|\|
| * 18d9ff4 Git 3 v2
* | 82e7de3 Login
|/
* c72d890 Este es mi quinto commit
* 74485a7 (tag: cuarto_commit) Se añade el .gitignore
* e714f7c Se actualiza el texto del print
* 61f9c20 Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

## Estado final reconstruido

| Elemento | Estado |
|---|---|
| Rama activa | login |
| HEAD | ec2f25f |
| Rama main | e77b021 |
| Ramas existentes | 2 |
| Commits únicos en las ramas | 12 |
| Commits de fusión | 2 |
| Etiqueta | cuarto_commit |
| Commit etiquetado | 74485a7 |
| Entradas de stash esperadas | 0 |
| Working tree esperado | Limpio |

El estado del working tree y de la pila se infiere
de las operaciones realizadas.

## Conclusiones

- Git stash permite interrumpir temporalmente una tarea
  sin crear un commit en la rama.
- Git protege los cambios locales frente a sobrescrituras.
- La pila de stash está disponible desde diferentes ramas.
- Git stash pop recupera los cambios y elimina la entrada
  cuando se aplica correctamente.
- Git stash apply conserva la entrada.
- Git stash drop elimina una entrada sin aplicar sus cambios.
- Git stash clear elimina todas las entradas.
- Los cambios recuperados pueden registrarse mediante
  git add y git commit.

## Próxima clase

Clase 23 — Reintegración de ramas en Git.
