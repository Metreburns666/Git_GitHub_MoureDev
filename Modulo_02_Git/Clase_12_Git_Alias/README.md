# <img src="./cabecera-curso.svg" width="100%" alt="Clase 12 — Git alias">

- Módulo: 02 — Git.
- Fecha: 11/12/2026.
- Estado: Completada.
- Duración del video: 1 minuto y 34 segundos.
- Archivos adjuntos: ninguno.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Aprender a crear alias personalizados para simplificar comandos de Git utilizados frecuentemente.">

<!-- Fuente de la tarjeta
## Objetivo

Aprender a crear alias personalizados para simplificar
comandos de Git utilizados frecuentemente.
-->

## Comandos oficiales

| Comando | Función |
|---|---|
| `git config` | Gestionar la configuración de Git |
| `git config --global alias.tree '<comando>'` | Crear un alias global |
| `git tree` | Ejecutar el comando asociado |

## Práctica realizada

Repositorio de prácticas:

`/home/metre/Development/Hello_Git`

Creación del alias:

```bash
git config --global alias.tree "log --graph --decorate --all --oneline"
```

Ejecución:

```bash
git tree
```

Resultado real:

```text
* e714f7c (HEAD -> main) Se actualiza el texto del print
* 61f9c20 Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

## Conceptos aprendidos

- Los alias permiten simplificar comandos largos.
- La opción `--global` aplica la configuración a todos
  los repositorios del usuario.
- El alias se almacena en la configuración global de Git.
- Crear un alias no modifica el historial de commits.

## Conclusión

El alias `git tree` permite visualizar el historial gráfico
de commits sin escribir el comando completo.

La práctica se realizó correctamente.
No se verificó el estado final mediante git status.
