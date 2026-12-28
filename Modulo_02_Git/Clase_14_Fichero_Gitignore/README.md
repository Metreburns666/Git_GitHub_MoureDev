# <img src="./cabecera-curso.svg" width="100%" alt="Clase 14 — Fichero .gitignore">

- Fecha: 11/12/2026.
- Módulo: 02 — Git.
- Estado: Completada.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Aprender a excluir archivos y directorios del seguimiento de Git mediante el fichero .gitignore.">

<!-- Fuente de la tarjeta
## Objetivo

Aprender a excluir archivos y directorios del seguimiento de Git mediante el fichero .gitignore.
-->

## Conceptos estudiados

- Creación del fichero .gitignore.
- Exclusión de archivos y directorios.
- Patrones de exclusión.
- Comprobación mediante git status.
- Incorporación del .gitignore al repositorio.

## Patrones estudiados

| Patrón | Descripción |
|---|---|
| archivo_temporal.txt | Ignorar archivos por nombre. |
| carpeta_temporal/ | Ignorar directorios. |
| *.log | Ignorar archivos con extensión .log. |
| **/temp | Ignorar elementos llamados temp en cualquier nivel. |
| * | Cero o más caracteres. |
| ? | Un carácter. |
| ! | Negación de una regla. |
| [] | Conjunto de caracteres. |

## Práctica realizada

Repositorio: /home/metre/Development/Hello_Git

```bash
ls
touch .gitignore
code .
```

Contenido del fichero .gitignore:

```gitignore
**/.DS_Store
```

Los archivos .DS_Store son generados habitualmente por macOS.
La regla se incorporó como práctica preventiva en Ubuntu WSL.

No se comprobó la exclusión efectiva de un archivo .DS_Store,
ya que no se identificó ninguno en el proyecto.

```bash
git status
git add .gitignore
git commit -m "Se añade el .gitignore"
git log
git status
```

## Resultado

- Fichero .gitignore creado y versionado.
- Commit: 74485a7.
- Mensaje: Se añade el .gitignore.
- Rama: main.
- Total de commits: 4.
- Working tree limpio.

## Historial del repositorio de prácticas

| Commit | Mensaje |
|---|---|
| 74485a7 | Se añade el .gitignore |
| e714f7c | Se actualiza el texto del print |
| 61f9c20 | Este es mi segundo commit |
| e97ca2d | Este es mi primer commit |

## Conclusión

El fichero .gitignore permite definir reglas para excluir
archivos y directorios no rastreados sin eliminarlos del
sistema de archivos.
