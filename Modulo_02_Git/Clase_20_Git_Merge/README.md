# <img src="./cabecera-curso.svg" width="100%" alt="Clase 20 — Git merge">

- Módulo: 02 — Git.
- Fecha: 11/12/2026.
- Estado: Completada.
- Material: Descripción oficial y videoclase de MoureDev Campus.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Aprender a fusionar ramas mediante git merge para integrar los cambios realizados de forma independiente y combinar sus historiales.">

<!-- Fuente de la tarjeta
## Objetivo

Aprender a fusionar ramas mediante git merge para integrar
los cambios realizados de forma independiente y combinar
sus historiales.
-->

## Comando oficial

| Comando | Función | Ejecutado |
|---|---|---|
| `git merge <nombre_rama>` | Fusionar una rama con la rama activa | Sí |

## Conceptos estudiados

- Integración de cambios entre ramas.
- Rama de origen y rama de destino.
- Fusión de historiales.
- Creación de un commit de fusión.
- Introducción a los conflictos.
- Verificación mediante git status y git log.

## Repositorio de prácticas

`/home/metre/Development/Hello_Git`

## Estado inicial

La rama activa era login. Las ramas main y login
contenían commits independientes y compartían un
ancestro común.

```text
* 18d9ff4 (main) Git 3 v2
| * 82e7de3 (HEAD -> login) Login
|/
* c72d890 Este es mi quinto commit
* 74485a7 (tag: cuarto_commit) Se añade el .gitignore
* e714f7c Se actualiza el texto del print
* 61f9c20 Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

- Rama activa: login.
- Rama main: 18d9ff4.
- Rama login: 82e7de3.
- Ancestro común: c72d890.
- Commits únicos: 7.
- Fusiones realizadas anteriormente: ninguna.

## Práctica realizada

### 1. Consultar el historial

```bash
git tree
```

Se comprobó que main y login habían avanzado
de manera independiente.

### 2. Fusionar main dentro de login

Desde la rama login se ejecutó:

```bash
git merge main
```

Resultado real:

```text
Merge made by the 'ort' strategy.
 hellogit3.py | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

Git integró los cambios de main en login
sin producir conflictos.

### 3. Consultar el commit de fusión

```bash
git log
```

Resultado relevante:

```text
commit 7b4bda0ffcd257ca9404aaeaf9d33c4398a4e76c (HEAD -> login)
Merge: 82e7de3 18d9ff4

    Merge branch 'main' into login
```

El commit de fusión contiene dos padres:

- 82e7de3: último commit previo de login.
- 18d9ff4: último commit de main.

### 4. Visualizar el historial resultante

```bash
git tree
```

Resultado real:

```text
*   7b4bda0 (HEAD -> login) Merge branch 'main' into login
|\
| * 18d9ff4 (main) Git 3 v2
* | 82e7de3 Login
|/
* c72d890 Este es mi quinto commit
* 74485a7 (tag: cuarto_commit) Se añade el .gitignore
* e714f7c Se actualiza el texto del print
* 61f9c20 Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

La rama login avanzó hasta el nuevo commit de fusión.
La rama main permaneció en 18d9ff4.

### 5. Verificar el estado del repositorio

```bash
git status
```

Resultado real:

```text
On branch login
nothing to commit, working tree clean
```

## Comandos ejecutados

| Comando | Función |
|---|---|
| `git tree` | Visualizar ramas e historial |
| `git merge main` | Integrar main dentro de login |
| `git log` | Consultar el historial y el commit de fusión |
| `git status` | Verificar el estado del repositorio |

## Resultado de la práctica

| Concepto | Resultado |
|---|---|
| Rama de origen | main |
| Rama de destino | login |
| Estrategia de fusión | ort |
| Commit de fusión | 7b4bda0 |
| Archivo modificado | hellogit3.py |
| Inserciones | 1 |
| Eliminaciones | 1 |
| Conflictos | Ninguno |
| Working tree | Limpio |

## Puntos importantes

- Git merge integra los cambios de otra rama en la rama activa.
- La rama activa es la rama de destino.
- La rama indicada en el comando es la rama de origen.
- La rama de origen no avanza como consecuencia de esta fusión.
- En esta práctica se creó un commit de fusión con dos padres.
- No todas las fusiones requieren un nuevo commit.
- Git status y git log permiten comprobar el resultado.
- Los conflictos se estudiarán en la siguiente clase.

## Estado final del repositorio de prácticas

- Rama activa: login.
- HEAD asociado a login en 7b4bda0.
- Rama main en 18d9ff4.
- Dos ramas existentes.
- Ocho commits únicos.
- Etiqueta cuarto_commit asociada a 74485a7.
- Archivo login.py conservado en login.
- Cambios de hellogit3.py provenientes de main integrados en login.
- Primera fusión realizada correctamente.
- Working tree limpio.

## Conclusión personal

La clase fue comprendida correctamente. Se aprendió
a incorporar los cambios de la rama principal main
dentro de la rama login, conservando el historial
de ambas ramas y verificando el resultado.

Próxima clase: 21 — Resolución de conflictos en Git.
