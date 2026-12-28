# <img src="./cabecera-curso.svg" width="100%" alt="Clase 23 — Reintegración de ramas en Git">

- Módulo: 02 — Git.
- Fecha: 11/12/2026.
- Estado: Completada.
- Material oficial: descripción y vídeo de MoureDev Campus.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Aprender a reintegrar los cambios desarrollados en una rama dentro de otra para incorporar funcionalidades, correcciones de errores y mejoras de manera segura y organizada.">

<!-- Fuente de la tarjeta
## Objetivo

Aprender a reintegrar los cambios desarrollados en una rama
dentro de otra para incorporar funcionalidades, correcciones
de errores y mejoras de manera segura y organizada.
-->

## Comandos oficiales

| Comando | Función | Ejecutado |
|---|---|---|
| `git diff <nombre_rama_a_reintegrar>` | Comparar diferencias con la rama indicada | Sí |
| `git merge <nombre_rama_a_reintegrar>` | Reintegrar la rama indicada en la rama activa | Sí |
| `git status` | Comprobar el estado posterior a la fusión | Sí |

## Conceptos estudiados

### Reintegración de ramas

La reintegración permite incorporar el trabajo realizado
en una rama de desarrollo dentro de otra rama del proyecto.

El procedimiento consiste en:

1. Cambiar a la rama de destino.
2. Comparar las diferencias entre ambas ramas.
3. Fusionar la rama de origen dentro de la rama activa.
4. Verificar el estado final del repositorio.

### Fast-forward

Una fusión Fast-forward puede realizarse cuando el commit
de la rama de destino es ancestro del commit de la rama
que se desea integrar.

Git desplaza la referencia de la rama de destino hasta
el commit de la rama de origen sin crear un nuevo commit
de fusión.

## Práctica realizada

Repositorio:

`/home/metre/Development/Hello_Git`

### Estado inicial

| Elemento | Estado |
|---|---|
| Rama activa | login |
| HEAD | ec2f25f |
| Rama main | e77b021 |
| Rama login | ec2f25f |
| Ramas existentes | 2 |
| Working tree | Limpio |

### Desplazamiento entre ramas

```bash
git switch main
git switch login
git status
```

Resultado:

```text
On branch login
nothing to commit, working tree clean
```

Se comprobó que era posible cambiar entre ambas ramas
sin modificaciones pendientes.

### Comparación de ramas

```bash
git switch main
git diff login
```

Resultado:

```diff
diff --git a/hellogit3.py b/hellogit3.py
index 4a7aed0..0c6fa28 100644
--- a/hellogit3.py
+++ b/hellogit3.py
@@ -1 +1 @@
-print("Hello Git 3 v3!")
+print("Hello Git 3 v3!")
\ No newline at end of file
diff --git a/login.py b/login.py
deleted file mode 100644
index 6553aaf..0000000
--- a/login.py
+++ /dev/null
@@ -1 +0,0 @@
-print("Login v2")
\ No newline at end of file
```

Se identificaron diferencias en dos archivos:

- hellogit3.py: diferencia en el salto de línea final.
- login.py: archivo presente en login y ausente en main.

El comando git diff login compara el contenido de login
con el working tree actual.

Por este motivo, login.py aparece como eliminado en la
comparación, aunque posteriormente será incorporado a main
mediante la fusión.

### Reintegración de login en main

```bash
git merge login
```

Resultado:

```text
Updating e77b021..ec2f25f
Fast-forward
 hellogit3.py | 2 +-
 login.py     | 1 +
 2 files changed, 2 insertions(+), 1 deletion(-)
 create mode 100644 login.py
```

La reintegración se realizó mediante Fast-forward porque
main ya era ancestro de login.

No fue necesario crear un nuevo commit de fusión ni
resolver conflictos.

La referencia de main avanzó desde e77b021 hasta ec2f25f.

### Verificación posterior

```bash
git status
git checkout main
git status
git checkout login.py
git status
git tree
```

El comando git checkout main confirmó que main ya era
la rama activa.

El comando git checkout login.py devolvió:

```text
Updated 0 paths from the index
```

No fue necesario restaurar modificaciones en el archivo.

El working tree permaneció limpio.

### Historial final

```text
* ec2f25f (HEAD -> main, login) Login v2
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
| Rama main | ec2f25f |
| Rama login | ec2f25f |
| Tipo de fusión | Fast-forward |
| Ramas existentes | 2 |
| Commits únicos | 12 |
| Commits de fusión existentes | 2 |
| Nuevos commits | 0 |
| Conflictos durante la reintegración | 0 |
| Working tree | Limpio |
| Etiqueta cuarto_commit | 74485a7 |

## Conclusiones

- La rama activa representa el destino de la reintegración.
- Git diff permite revisar diferencias antes de fusionar.
- El sentido de la comparación determina cómo se muestran
  las adiciones y eliminaciones.
- Git merge integra la rama indicada dentro de la rama activa.
- Fast-forward no genera un nuevo commit de fusión.
- Las ramas main y login apuntan ahora al mismo commit.
- Fusionar una rama no implica eliminarla.
- Git status permite verificar el estado posterior.
- La práctica oficial se completó correctamente.

## Próxima clase

Clase 24 — Eliminación de ramas en Git.
