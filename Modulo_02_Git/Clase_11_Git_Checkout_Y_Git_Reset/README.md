# <img src="./cabecera-curso.svg" width="100%" alt="Clase 11 — git checkout y git reset">

<img src="./descripcion-1.svg" width="100%" alt="Práctica de navegación por el historial y revisión de los efectos de git checkout y git reset.">

- Fecha: 11/12/2026.
- Módulo: 02 — Git.
- Estado: Completada.
- Material descargable: No.

## Comandos estudiados

| Comando | Función |
|---|---|
| `git checkout <archivo>` | Restaurar un archivo desde el índice |
| `git reset` | Restablecer el índice a HEAD |
| `git log --graph` | Visualizar gráficamente el historial |
| `git log --pretty=oneline` | Mostrar un commit por línea |
| `git log --decorate` | Mostrar referencias, ramas y etiquetas |
| `git log --graph --pretty=oneline --decorate` | Combinar formatos |

## Práctica realizada

Repositorio: `/home/metre/Development/Hello_Git`.

Inicialmente existían dos commits y dos archivos
modificados sin preparar.

Comandos ejecutados:

```bash
git status
git log
git checkout hellogit2.py
git reset
git checkout hellogit.py
git log
git add hellogit.py
git commit -m "Se actualiza el texto del print"
git log
git log --graph
git log --graph --pretty=oneline
git log --graph --decorate --all --oneline
```

El primer checkout restauró hellogit2.py.
Git reset mantuvo los cambios pendientes de hellogit.py.
El segundo checkout restauró dicho archivo.

Se produjo un error pathspec al escribir helllogit.py
con una letra adicional, corregido inmediatamente.

Posteriormente se modificó hellogit.py y se creó
el tercer commit.

## Historial final

```text
* e714f7c (HEAD -> main) Se actualiza el texto del print
* 61f9c20 Este es mi segundo commit
* e97ca2d Este es mi primer commit
```

## Evidencias de Visual Studio Code

### hellogit.py

```python
print("New Hello Git!")
```

### hellogit2.py

```python
print("Hello Git 2!")
```

## Conceptos importantes

- Checkout de un archivo descarta sus cambios no preparados.
- Git reset sin argumentos no elimina las modificaciones
  del directorio de trabajo.
- --graph representa gráficamente el historial.
- --decorate muestra las referencias.
- --pretty=oneline conserva el hash completo.
- --oneline utiliza hashes abreviados.
- --all incluye todas las referencias.

No se registró una salida final de git status.

## Próxima clase

Clase 12 — git alias.
