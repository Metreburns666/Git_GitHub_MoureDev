# <img src="./cabecera-curso.svg" width="100%" alt="Clase 19 — Git branch y Git switch">

- Módulo: 02 — Git.
- Fecha: 11/12/2026.
- Estado: Completada.
- Material descargable: No disponible.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Aprender a crear y gestionar ramas en Git para trabajar en diferentes flujos de desarrollo de manera independiente sin afectar la rama principal.">

<!-- Fuente de la tarjeta
## Objetivo

Aprender a crear y gestionar ramas en Git para trabajar
en diferentes flujos de desarrollo de manera independiente
sin afectar la rama principal.
-->

## Comandos oficiales

| Comando | Función | Ejecutado |
|---|---|---|
| `git branch` | Listar ramas | No |
| `git branch <nombre_rama>` | Crear una rama | Sí |
| `git switch <nombre_rama>` | Cambiar de rama | Sí |
| `git checkout -b <nombre_rama>` | Crear una rama y cambiar a ella | No |
| `git switch -c <nombre_rama>` | Crear una rama y cambiar a ella | No |

## Conceptos estudiados

- Creación y gestión de ramas.
- Desarrollo independiente y colaborativo.
- Desplazamiento entre ramas.
- Diferencias entre switch y checkout.
- Experimentación sin afectar la rama principal.
- Organización de ramas.
- Introducción conceptual a la fusión de ramas.

Git switch está especializado en el desplazamiento entre
ramas, mientras que git checkout tiene múltiples funciones.

Se recomienda utilizar git switch para cambiar entre ramas.

Es recomendable guardar y registrar los cambios antes
de cambiar de rama.

## Práctica realizada

Repositorio: `/home/metre/Development/Hello_Git`.

### 1. Creación de la rama login

```bash
git branch login
git tree
```

Resultado:

```text
* c72d890 (HEAD -> main, login) Este es mi quinto commit
* 74485a7 (tag: cuarto_commit) Se añade el .gitignore
* e714f7c Se actualiza el texto del print
* 61f9c20 Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

Ambas ramas apuntan inicialmente al mismo commit.
HEAD permanece asociado a main.

### 2. Desplazamiento a login

```bash
git switch login
git tree
```

Resultado:

```text
* c72d890 (HEAD -> login, main) Este es mi quinto commit
```

HEAD pasa a estar asociado a login.

### 3. Desarrollo en login

```bash
touch login.py
git status
git add .
git commit -m "Login"
git status
git log
git tree
```

El archivo login.py fue identificado inicialmente como
un archivo no rastreado.

Resultado del commit:

```text
[login 82e7de3] Login
 1 file changed, 1 insertion(+)
 create mode 100644 login.py
```

Estado posterior:

```text
On branch login
nothing to commit, working tree clean
```

La rama login avanza a 82e7de3 mientras main permanece
en c72d890.

### 4. Desarrollo independiente en main

```bash
git switch main
git add .
git commit -m "Git 3 v2"
git tree
```

Resultado:

```text
[main 18d9ff4] Git 3 v2
 1 file changed, 1 insertion(+), 1 deletion(-)
```

La rama main avanza de manera independiente.

### 5. Regreso a login

```bash
git switch login
git tree
```

Historial final:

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

## Estado final

| Referencia | Commit |
|---|---|
| main | 18d9ff4 |
| login | 82e7de3 |
| HEAD | login |
| Ancestro común | c72d890 |
| cuarto_commit | 74485a7 |

- Ramas existentes: 2.
- Commits únicos totales: 7.
- Rama activa: login.
- Ambas ramas contienen un commit independiente.
- Working tree limpio confirmado después del commit Login.
- Working tree final no verificado mediante git status.
- No se realizó ninguna fusión de ramas.

El contenido exacto de los archivos modificados no fue
proporcionado en las evidencias.

## Conclusión

Las ramas permiten desarrollar funcionalidades de manera
independiente. Cada rama puede avanzar mediante sus propios
commits sin modificar el historial de la otra.

Se conserva el estado actual para la próxima clase.

Próxima clase: 20 — Git merge.
