# <img src="./cabecera-curso.svg" width="100%" alt="Clase 24 — Eliminación de ramas en Git">

- Módulo: 02 — Git.
- Fecha: 11/12/2026.
- Estado: Completada.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Aprender a eliminar ramas que ya han sido reintegradas y comprender cómo recuperar sus commits y recrear una rama si fuera necesario.">

<!-- Fuente de la tarjeta
## Objetivo

Aprender a eliminar ramas que ya han sido reintegradas
y comprender cómo recuperar sus commits y recrear
una rama si fuera necesario.
-->

## Comandos oficiales

| Comando | Función | Ejecutado |
|---|---|---|
| `git branch --delete <nombre_rama>` | Eliminar una rama local | No |
| `git branch -d <nombre_rama>` | Forma abreviada del comando anterior | Sí |

## Comandos complementarios ejecutados

| Comando | Función |
|---|---|
| `git tree` | Visualizar historial y referencias |
| `git branch` | Listar ramas locales |
| `git reflog` | Consultar movimientos anteriores de HEAD |
| `git checkout ec2f25f` | Desplazarse a un commit |
| `git checkout main` | Regresar a main |
| `git log` | Consultar el historial de commits |
| `git switch login` | Intentar acceder a la rama eliminada |

## Conceptos estudiados

### Eliminación de ramas

Una vez completado el trabajo en una rama y reintegrados
sus cambios, podemos eliminarla si ya no es necesaria.

Eliminar una rama elimina su referencia, pero no implica
eliminar directamente los commits asociados.

Los commits integrados en otra rama permanecen accesibles
desde el historial de dicha rama.

### Recuperación

Git reflog permite consultar movimientos anteriores de HEAD
y localizar identificadores de commits.

Mediante git checkout podemos desplazarnos a un commit
específico utilizando su hash.

Esto no recupera automáticamente la rama eliminada.
Para recuperarla como rama es necesario crear nuevamente
una referencia que apunte al commit correspondiente.

La recuperación depende de que los commits sigan disponibles.

El reflog es local y sus registros no se conservan
necesariamente de forma indefinida.

### Buenas prácticas

- Verificar que los cambios estén listos para reintegrarse.
- Fusionar los cambios necesarios antes de eliminar una rama.
- Eliminar ramas que ya no sean útiles.
- Diferenciar entre eliminar referencias y eliminar commits.
- Diferenciar entre acceder a un commit y recrear una rama.

## Práctica realizada

Repositorio:

`/home/metre/Development/Hello_Git`

### Estado inicial

- Rama activa: main.
- Ramas existentes: main y login.
- Ambas ramas apuntaban a ec2f25f.
- Login estaba completamente reintegrada en main.
- Doce commits únicos.
- Dos commits de fusión.
- Working tree limpio al finalizar la clase anterior.

### 1. Eliminación de login

```bash
git branch -d login
```

Resultado:

```text
Deleted branch login (was ec2f25f).
```

La eliminación fue exitosa porque login ya estaba
completamente integrada en main.

### 2. Verificación del historial

```bash
git tree
git branch
```

Resultado de git branch:

```text
* main
```

La referencia login desapareció, pero los doce commits
continuaron disponibles desde main.

### 3. Consulta del reflog

```bash
git reflog
```

Extracto relevante:

```text
ec2f25f (HEAD -> main) HEAD@{0}: checkout: moving from main to main
ec2f25f (HEAD -> main) HEAD@{1}: merge login: Fast-forward
e77b021 HEAD@{2}: checkout: moving from login to main
ec2f25f (HEAD -> main) HEAD@{3}: checkout: moving from main to login
e77b021 HEAD@{4}: checkout: moving from login to main
ec2f25f (HEAD -> main) HEAD@{5}: reset: moving to HEAD
ec2f25f (HEAD -> main) HEAD@{6}: commit: Login v2
```

El reflog permitió identificar operaciones anteriores
relacionadas con la rama eliminada.

### 4. Acceso al commit de la rama eliminada

```bash
git checkout ec2f25f
```

Resultado relevante:

```text
Note: switching to 'ec2f25f'.

You are in 'detached HEAD' state.

HEAD is now at ec2f25f Login v2
```

Verificación:

```bash
git tree
```

El historial mostró:

```text
* ec2f25f (HEAD, main) Login v2
```

HEAD apuntaba directamente al commit, sin estar asociado
a una rama.

La rama login no fue recreada.

### 5. Regreso a main

```bash
git checkout main
git tree
git log
```

Resultado:

```text
Switched to branch 'main'
```

HEAD volvió a estar asociado a main.

### 6. Intento de acceder a login

```bash
git switch login
```

Resultado:

```text
fatal: invalid reference: login
```

El error era esperado porque la referencia login
había sido eliminada.

Acceder a un commit anteriormente asociado a una rama
no restaura automáticamente dicha rama.

## Historial final

```text
* ec2f25f (HEAD -> main) Login v2
*   e459d17 Correccion conflicto
|\
| * e77b021 Git 3 v3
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

## Estado final

| Elemento | Resultado |
|---|---|
| Rama activa | main |
| HEAD | ec2f25f |
| Ramas existentes | 1 |
| Rama login | Eliminada |
| Commits únicos | 12 |
| Commits de fusión | 2 |
| Commits nuevos | 0 |
| Commits perdidos | 0 |
| Etiqueta cuarto_commit | Conservada |
| Detached HEAD | No |
| Recreación de login | No realizada |
| Working tree | Sin verificación explícita en esta clase |

## Conclusión

La rama login fue eliminada correctamente después de
haber sido reintegrada en main.

Todos sus commits permanecieron accesibles.

Se comprobó que es posible acceder a un commit mediante
su hash, pero que esto no recrea la rama eliminada.

No se realizaron ejercicios adicionales ni se generaron
nuevos commits en el repositorio de prácticas.

Próxima clase: 25 — Test de conocimientos: Git (parte 2).
