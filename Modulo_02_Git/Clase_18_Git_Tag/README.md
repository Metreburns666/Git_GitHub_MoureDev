# <img src="./cabecera-curso.svg" width="100%" alt="Clase 18 — Git tag">

- Módulo: 02 — Git.
- Fecha: 11/12/2026.
- Estado: Completada.
- Material descargable: No disponible.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Aprender a etiquetar puntos específicos del historial de Git para identificar versiones de una aplicación y otros cambios importantes.">

<!-- Fuente de la tarjeta
## Objetivo

Aprender a etiquetar puntos específicos del historial
de Git para identificar versiones de una aplicación
y otros cambios importantes.
-->

## Comandos oficiales

| Comando | Función | Ejecutado |
|---|---|---|
| `git tag` | Listar etiquetas | Sí |
| `git tag <nombre_tag>` | Etiquetar el commit actual | Sí |
| `git tag <nombre_tag> <hash_commit>` | Etiquetar un commit específico | No |
| `git show <nombre_tag>` | Consultar información del commit etiquetado | No |
| `git checkout <nombre_tag>` | Desplazarse al commit etiquetado | Sí, mediante tags/ |
| `git tag -d <nombre_tag>` | Eliminar una etiqueta local | No |

## Conceptos estudiados

- Los tags son referencias a puntos específicos del historial.
- Permiten identificar versiones y cambios importantes.
- Se recomienda utilizar nombres descriptivos.
- Git tag lista las etiquetas en orden alfabético.
- Checkout permite desplazarse a un commit etiquetado.
- Eliminar una etiqueta no elimina directamente su commit.
- Una etiqueta permanece asociada a su commit aunque
  la rama avance con nuevos commits.

## Práctica realizada

Repositorio: `/home/metre/Development/Hello_Git`.

### Creación de una etiqueta

```bash
git tree
git tag cuarto_commit
git tag
git log
```

Resultado:

```text
cuarto_commit
```

La etiqueta quedó asociada al commit `74485a7`.

### Errores de ejecución

Se ejecutaron incorrectamente:

```bash
tags
tag
```

Ambos comandos produjeron errores de comando no encontrado.

Se corrigieron utilizando:

```bash
git tag
```

Los errores no afectaron al repositorio.

### Creación del quinto commit

```bash
touch hellogit3.py
git status
git add .
git status
git commit -m "Este es mi quinto commit"
git tree
```

Resultado:

```text
[main c72d890] Este es mi quinto commit
 1 file changed, 1 insertion(+)
 create mode 100644 hellogit3.py
```

La rama main avanzó al quinto commit, mientras que
la etiqueta cuarto_commit permaneció en el cuarto.

### Desplazamiento mediante una etiqueta

```bash
git checkout tags/cuarto_commit
git tree
```

Resultado:

```text
HEAD is now at 74485a7 Se añade el .gitignore
```

Git entró en estado detached HEAD.

### Regreso a main

```bash
git checkout main
tree
git tree
```

Resultado:

```text
Switched to branch 'main'
```

## Estado final

```text
* c72d890 (HEAD -> main) Este es mi quinto commit
* 74485a7 (tag: cuarto_commit) Se añade el .gitignore
* e714f7c Se actualiza el texto del print
* 61f9c20 Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

Archivos visibles:

```text
.
├── hellogit.py
├── hellogit2.py
└── hellogit3.py
```

También se conserva el archivo oculto `.gitignore`.

- Rama actual: main.
- HEAD: c72d890.
- Commits existentes: 5.
- Etiqueta: cuarto_commit.
- Commit etiquetado: 74485a7.
- Working tree final: no verificado mediante git status.

## Conclusión

Se comprendió la creación, visualización y utilización
de etiquetas para desplazarse entre commits.

Se comprobó que una etiqueta permanece en su commit
original aunque main avance.

La creación de etiquetas mediante hashes, git show
y la eliminación de etiquetas fueron contenidos
estudiados, pero no ejecutados durante la práctica.
