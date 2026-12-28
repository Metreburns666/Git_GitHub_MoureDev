# <img src="./cabecera-curso.svg" width="100%" alt="Clase 21 — Resolución de conflictos en Git">

- Módulo: 02 — Git.
- Fecha: 11/12/2026.
- Estado: Completada.
- Material: descripción oficial de MoureDev Campus.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Comprender cómo se producen los conflictos durante la fusión de ramas, identificarlos y resolverlos correctamente.">

<!-- Fuente de la tarjeta
## Objetivo

Comprender cómo se producen los conflictos durante la
fusión de ramas, identificarlos y resolverlos correctamente.
-->

## Conceptos estudiados

Un conflicto ocurre cuando Git no puede integrar
automáticamente cambios incompatibles entre ramas.

Modificar el mismo archivo en diferentes ramas no implica
necesariamente un conflicto. Este puede producirse cuando
las modificaciones afectan a las mismas líneas.

Git detiene la fusión y solicita una resolución antes
de permitir la confirmación del merge.

## Comandos estudiados

| Comando | Función | Ejecutado |
|---|---|---|
| `git diff` | Consultar diferencias | No |
| `git merge main` | Fusionar main dentro de la rama activa | Sí |
| `git checkout --theirs <archivo>` | Seleccionar la versión entrante | No |
| `git checkout --ours <archivo>` | Seleccionar la versión actual | No |
| `git add .` | Preparar los cambios y marcar la resolución | Sí |
| `git commit -m "<mensaje>"` | Confirmar la resolución | Sí |
| `git switch <rama>` | Cambiar de rama | Sí |
| `git status` | Consultar el estado del repositorio | Sí |
| `git log` | Consultar el historial | Sí |
| `git tree` | Visualizar ramas e historial | Sí |

## Corrección técnica del material oficial

El material escrito presenta los siguientes comandos:

- `git merge --theirs <archivo>`
- `git merge --mine <archivo>`
- `git merge --ours <archivo>`

Esta sintaxis no es válida para seleccionar la versión
de un archivo individual durante un conflicto.

La sintaxis correcta es:

```bash
git checkout --theirs <archivo>
git checkout --ours <archivo>
```

Durante un merge:

- ours: versión de la rama actual.
- theirs: versión de la rama entrante.

Estas alternativas deben utilizarse con precaución,
ya que seleccionan una versión completa del archivo.

No se ejecutaron estos comandos durante la práctica.

## Anatomía de un conflicto

```text
    <<<<<<< HEAD
Código de la rama actual
    =======
Código de la rama entrante
    >>>>>>> nombre_rama
```

Los marcadores permiten identificar las versiones
en conflicto.

La resolución manual consiste en seleccionar o combinar
los cambios necesarios y eliminar los marcadores.

## Proceso de resolución

1. Identificar los archivos en conflicto.
2. Revisar las modificaciones incompatibles.
3. Editar el archivo y seleccionar el contenido correcto.
4. Guardar los cambios.
5. Preparar el archivo mediante git add.
6. Confirmar la resolución mediante git commit.
7. Verificar el estado mediante git status.

## Práctica realizada

Repositorio:

`/home/metre/Development/Hello_Git`

### Estado inicial

- Rama activa: login.
- HEAD: 7b4bda0.
- Rama main: 18d9ff4.
- Ocho commits únicos.
- Working tree limpio.

### Modificación de la rama login

Se modificó hellogit3.py y se registraron los cambios.

```bash
git add .
git commit -m "Git 3 login"
```

Resultado:

```text
[login c7fd92d] Git 3 login
1 file changed, 1 insertion(+), 1 deletion(-)
```

### Modificación de la rama main

```bash
git switch main
git add .
git commit -m "Git 3 v3"
```

Resultado:

```text
[main e77b021] Git 3 v3
1 file changed, 1 insertion(+), 1 deletion(-)
```

### Generación del conflicto

```bash
git switch login
git merge main
```

Resultado:

```text
Auto-merging hellogit3.py
CONFLICT (content): Merge conflict in hellogit3.py
Automatic merge failed; fix conflicts and then commit the result.
```

Git detectó modificaciones incompatibles en hellogit3.py
y detuvo la fusión automática.

### Intento de commit sin preparar la resolución

```bash
git commit -m "Correccion conflicto"
```

Resultado:

```text
U hellogit3.py
error: Committing is not possible because you have unmerged files.
fatal: Exiting because of an unresolved conflict.
```

Git rechazó el commit porque el archivo todavía
figuraba como no fusionado en el índice.

### Confirmación de la resolución

```bash
git add .
git commit -m "Correccion conflicto"
```

Resultado:

```text
[login e459d17] Correccion conflicto
```

La evidencia confirma que el conflicto fue marcado
como resuelto y se creó el commit de fusión.

El contenido final exacto de hellogit3.py no quedó
registrado en la salida de terminal proporcionada.

### Verificación

```bash
git status
git log
```

Resultado de git status:

```text
On branch login
nothing to commit, working tree clean
```

Último commit:

```text
commit e459d174858bee05bbcfd076f0827368c41e9be8 (HEAD -> login)
Merge: c7fd92d e77b021

    Correccion conflicto
```

## Historial resultante

Reconstrucción a partir de los commits registrados:

```text
*   e459d17 (HEAD -> login) Correccion conflicto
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

## Estado final

- Rama activa: login.
- HEAD: e459d17.
- Rama main: e77b021.
- Ramas existentes: 2.
- Commits únicos: 11.
- Commits de fusión: 2.
- Conflicto resuelto: hellogit3.py.
- Padres del último merge: c7fd92d y e77b021.
- Etiqueta cuarto_commit: 74485a7.
- Working tree limpio.

## Buenas prácticas

- Revisar los cambios antes de fusionar ramas.
- Coordinar las modificaciones entre desarrolladores.
- Evitar descartar cambios importantes automáticamente.
- Resolver manualmente los conflictos cuando existan dudas.
- Preparar los archivos resueltos antes de realizar el commit.
- Verificar el estado final del repositorio.

## Conclusión

Se generó y resolvió el primer conflicto real del curso.

Se comprobó que Git impide confirmar una fusión mientras
existan archivos sin marcar como resueltos.

La resolución quedó registrada mediante un commit de
fusión con dos padres y el repositorio terminó limpio.
