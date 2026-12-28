# <img src="./cabecera-curso.svg" width="100%" alt="Clase 50 — git cherry-pick y git rebase">

<img src="./descripcion-1.svg" width="100%" alt="git cherry-pick permite aplicar un commit concreto. git rebase permite reconstruir una serie de commits sobre otra base.">

## Información general

- Módulo: 04 — Extras para Git y GitHub.
- Fecha: 16/12/2026.
- Estado: Completada.
- Modalidad oficial: introducción teórica.
- Práctica complementaria: repositorio local independiente.

## Objetivos

- Comprender la aplicación selectiva de commits.
- Comprender la reaplicación de commits sobre una nueva base.
- Diferenciar merge, cherry-pick y rebase.
- Identificar los riesgos de reescribir historiales compartidos.
- Resolver y cancelar operaciones con conflictos.

## 1. Git cherry-pick

Cherry-pick permite aplicar los cambios introducidos por uno
o varios commits específicos sobre la rama actual.

No fusiona necesariamente toda la rama de origen. Normalmente
crea nuevos commits con identificadores diferentes.

### Sintaxis

```bash
git switch main
git cherry-pick HASH
```

Para registrar el identificador del commit original en el mensaje:

```bash
git cherry-pick -x HASH
```

Para aplicar los cambios sin crear automáticamente un commit:

```bash
git cherry-pick --no-commit HASH
```

Para editar el mensaje del commit:

```bash
git cherry-pick --edit HASH
```

### Casos de uso

- Incorporar una corrección puntual a una versión estable.
- Realizar backports entre versiones.
- Recuperar cambios específicos de otra rama.
- Evitar incorporar funcionalidades todavía incompletas.

En un backend Django REST Framework, una corrección de
autenticación puede trasladarse a una rama estable sin
incorporar nuevas funcionalidades de desarrollo.

Es necesario comprobar que el commit seleccionado no dependa
de otros cambios ausentes en la rama de destino.

### Aclaración sobre la sintaxis

El material escrito de la clase menciona cherry-pick -i.
Esta opción no es válida.

La ayuda de Git 2.53.0 confirma que se dispone de
--no-commit (-n) y --edit (-e), entre otras opciones.

El modo interactivo -i sí pertenece a git rebase.

## 2. Git rebase

Rebase reaplica commits sobre una nueva base. Permite
actualizar una rama de trabajo y mantener un historial lineal
respecto de la rama utilizada como base.

### Sintaxis

```bash
git switch feature/orders
git rebase main
```

Los commits reaplicados pueden obtener nuevos hashes porque
cambia su ascendencia y, potencialmente, otros metadatos.

La rama main no se modifica por ejecutar este comando desde
feature/orders.

### Representación conceptual

Antes:

```text
A---B---C main
     \\
      D---E feature
```

Después:

```text
A---B---C---D'---E' feature
        ^
        main
```

D y E son reaplicados sobre C, generando D' y E'.

### Casos de uso

- Actualizar una rama de funcionalidad.
- Incorporar cambios recientes de la rama base.
- Preparar un Pull Request con historial lineal.
- Organizar commits locales mediante rebase interactivo.

```bash
git rebase -i main
```

El modo interactivo permite reorganizar, combinar, editar
o eliminar commits. Se estudió conceptualmente, pero no
se ejecutó en esta práctica.

### Precauciones

Evitar reescribir commits compartidos sin coordinación.
Un rebase sobre una rama publicada puede requerir una
actualización no fast-forward del remoto.

No utilizar push --force indiscriminadamente.

La frecuencia de uso de rebase depende del flujo de trabajo
del equipo. Cherry-pick suele responder a necesidades
selectivas más concretas.

## 3. Comparación

| Característica | Merge | Cherry-pick | Rebase |
|---|---|---|---|
| Propósito | Integrar ramas | Aplicar commits específicos | Cambiar la base |
| Commits originales | Conservados | Conservados | Pueden ser reaplicados |
| Nuevos hashes | Si crea merge commit | Normalmente | Commits reaplicados |
| Conflictos posibles | Sí | Sí | Sí |
| Historial | Puede tener bifurcaciones | Integración selectiva | Puede ser lineal |

## 4. Manejo de conflictos

Un conflicto ocurre cuando Git no puede combinar
automáticamente cambios incompatibles.

Consultar el estado:

```bash
git status
git ls-files -u
```

Editar los archivos afectados, seleccionar el contenido
correcto y marcar los conflictos como resueltos:

```bash
git add config.py
```

Continuar cherry-pick:

```bash
git cherry-pick --continue
```

Cancelar cherry-pick:

```bash
git cherry-pick --abort
```

Continuar rebase:

```bash
git rebase --continue
```

Cancelar rebase:

```bash
git rebase --abort
```

También existe --skip en ambas operaciones. Omite el commit
actual y debe utilizarse únicamente cuando corresponda.

## 5. Práctica complementaria

Repositorio:

`/home/metre/Development/Hello_Git_Advanced`

Se creó una aplicación Python para calcular importes
y generar pedidos, utilizando ramas independientes.

### Cherry-pick

Se incorporó una validación de valores negativos desde
develop hacia main sin trasladar el archivo reports.py.

- Commit base: 8784c31.
- Commit de reportes: d58394a.
- Corrección original: 3b1c0a3.
- Corrección mediante cherry-pick: 46d492a.
- Opción utilizada: -x.
- Cuatro validaciones funcionales aprobadas.

Se comprobó que ambos commits de corrección poseen hashes
diferentes y que main no incorpora los reportes.

### Rebase

Se creó feature/orders y posteriormente se incorporó
una configuración de moneda en main.

- Feature antes del rebase: 3099bd3.
- Nueva base main: 7f84c2b.
- Feature después del rebase: e9d7974.
- Cuatro validaciones funcionales aprobadas.

Se verificó que main es ancestro de feature/orders y que
main y develop permanecieron intactas durante el rebase.

### Conflictos controlados

Se crearon dos ramas temporales con configuraciones
incompatibles de moneda: USD y EUR.

Se provocaron conflictos en config.py y se comprobaron:

- Cancelación mediante cherry-pick --abort.
- Resolución mediante cherry-pick --continue.
- Cancelación mediante rebase --abort.
- Resolución mediante rebase --continue.
- Dos validaciones funcionales adicionales.
- Eliminación de las dos ramas temporales.
- Preservación de las tres ramas permanentes.

### Auditoría final

| Rama | Commit |
|---|---|
| main | 7f84c2b |
| develop | 3b1c0a3 |
| feature/orders | e9d7974 |

- Rama activa: feature/orders.
- Seis commits alcanzables desde las ramas.
- Tres ramas permanentes.
- Diez validaciones funcionales aprobadas.
- Sin ramas temporales.
- Sin remoto configurado.
- Working tree limpio.
- Integridad comprobada mediante git fsck --full.

Git informó un dangling tree. Se trata de un objeto de tipo
árbol no referenciado, no de un error de integridad.

No se modificaron los repositorios de prácticas anteriores.

## 6. Conclusiones

Cherry-pick es apropiado cuando necesitamos trasladar
cambios concretos sin integrar una rama completa.

Rebase es apropiado cuando necesitamos reaplicar commits
sobre una nueva base, especialmente en ramas de trabajo
locales y flujos que prefieren historiales lineales.

Ambos comandos requieren comprender el historial y resolver
conflictos cuando Git no puede integrar cambios automáticamente.

## Recursos

- [Documentación cherry-pick](https://git-scm.com/docs/git-cherry-pick)
- [Documentación rebase](https://git-scm.com/docs/git-rebase)
- [Pro Git](https://git-scm.com/book/es/v2)
- [Curso oficial](https://campus.mouredev.pro/courses/git-github-desde-cero)

Clase completada el 16/12/2026.
