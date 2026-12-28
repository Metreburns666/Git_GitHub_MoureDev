# <img src="./cabecera-curso.svg" width="100%" alt="Clase 33 — Subida de un proyecto a GitHub">

- Módulo: 03 — GitHub.
- Fecha: 15/12/2026.
- Estado: Completada.
- Profesor: Brais Moure.
- Plataforma: MoureDev Campus.

## Objetivos de aprendizaje

- Comprender la independencia entre repositorios locales y remotos.
- Crear archivos y commits directamente desde GitHub.
- Registrar modificaciones en el repositorio local.
- Consultar el historial de commits desde GitHub.
- Comprender la divergencia entre historiales.
- Identificar un rechazo de git push.
- Diferenciar main, origin/main y la rama real del servidor.

<a name="1-contenido-oficial"></a>
<img src="./descripcion-1.svg" width="100%" alt="1. Contenido oficial · La descripción oficial destaca la importancia de mantener sincronizados los repositorios locales y remotos para reducir conflictos y conservar la coherencia del historial. Los comandos mencionados en la descripción son:">

<!-- Fuente de la tarjeta
## 1. Contenido oficial

La descripción oficial destaca la importancia de mantener
sincronizados los repositorios locales y remotos para
reducir conflictos y conservar la coherencia del historial.

Los comandos mencionados en la descripción son:
-->

| Comando | Función |
|---|---|
| git push | Publicar commits locales |
| git pull origin main | Obtener e integrar cambios remotos en la rama actual |

Git pull origin main aparece en la descripción oficial,
pero no fue ejecutado durante nuestra práctica.

El video finalizó con el rechazo de git push.

### Trabajo desde GitHub

GitHub permite crear y modificar archivos directamente
desde su interfaz web.

Estas modificaciones pueden registrarse mediante commits
sin necesidad de utilizar un repositorio local.

Un commit creado desde GitHub modifica el historial
del repositorio remoto, pero no actualiza automáticamente
los repositorios locales vinculados.

### Trabajo desde el repositorio local

Git permite modificar archivos, preparar cambios y crear
commits sin necesidad de publicarlos inmediatamente.

El flujo habitual es:

```bash
git status
git add hellogit.py
git commit -m "Hello GitHub"
git push
```

| Comando | Función |
|---|---|
| git status | Consultar el estado local del repositorio |
| git add | Preparar cambios para el próximo commit |
| git commit | Registrar los cambios preparados |
| git push | Publicar commits y actualizar referencias remotas |

Crear un commit local no implica publicarlo en GitHub.

### Historial de commits desde GitHub

La interfaz web permite consultar:

- Mensajes de los commits.
- Autores.
- Fechas.
- Identificadores de commits.
- Cambios introducidos en cada commit.
- Historial de archivos.

Cumple una función similar a git log, aunque mediante
una interfaz gráfica centrada en el historial remoto.

Git tree es nuestro alias local para visualizar
gráficamente el historial y sus referencias.

### Rechazo de git push

Cuando la rama remota contiene commits que no están
integrados en la rama local, un push normal puede
ser rechazado.

Git evita que una actualización non-fast-forward
deje fuera accidentalmente commits del historial remoto.

Este comportamiento protege el trabajo registrado
por otros desarrolladores y los cambios realizados
desde la propia interfaz de GitHub.

No significa necesariamente que exista un conflicto
entre los contenidos de los archivos.

Puede existir divergencia de historiales incluso cuando
los commits modifican archivos completamente diferentes.

## 2. Demostración del video

El profesor creó un README desde la interfaz de GitHub
y registró el cambio mediante un commit.

Posteriormente trabajó desde su repositorio local
Hello Git utilizando Visual Studio Code.

Modificó hellogit.py.

Contenido anterior:

```python
print("New Hello Git!")
```

Contenido nuevo:

```python
print("New Hello GitHub!")
```

Registró la modificación local mediante un commit.

Posteriormente consultó GitHub y comprobó que el
archivo remoto todavía conservaba su contenido anterior.

También revisó el historial de commits desde la
interfaz web.

Finalmente ejecutó:

```bash
git push
```

Git rechazó la actualización mediante un error
non-fast-forward.

La clase finalizó con este rechazo, sin integrar
todavía los historiales.

## 3. Práctica realizada

### Entorno y repositorio

- Windows 11.
- Ubuntu WSL.
- Warp.
- GNU Bash 5.3.9.
- Visual Studio Code.
- Git 2.53.0.
- GitHub CLI 2.46.0.
- Repositorio: Hello_Git.
- Ruta: /home/metre/Development/Hello_Git.
- Remoto: Metreburns666/Hello_Git.
- Visibilidad: privada.
- Protocolo: SSH.
- Rama: main.
- Upstream: origin/main.

### Creación de un commit remoto

Se creó README.md directamente desde GitHub.

Procedimiento:

1. Acceder al repositorio Hello_Git.
2. Seleccionar Add a README.
3. Escribir el contenido mediante Markdown.
4. Seleccionar Commit changes.
5. Introducir el mensaje Create README.md.
6. Confirmar el commit directamente sobre main.

Contenido del archivo:

```markdown
### Hello Git
```

El nuevo commit remoto fue:

```text
37f7afa — Create README.md
```

GitHub pasó a mostrar trece commits y seis archivos.

El repositorio local todavía conservaba el estado
anterior de la Clase 32.

### Comprobación del repositorio local

```bash
cd ~/Development/Hello_Git
pwd
git status
git remote -v
git tree
ls -la
```

Estado inicial observado:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Las referencias locales main y origin/main
apuntaban al commit:

```text
ec2f25f — Login v2
```

El remoto configurado era:

```text
git@github.com:Metreburns666/Hello_Git.git
```

README.md todavía no estaba presente localmente.

### Modificación local

Se abrió el proyecto mediante:

```bash
code .
```

Se modificó hellogit.py:

```python
print("New Hello GitHub!")
```

Git identificó el archivo como modificado:

```bash
git status
```

Resultado:

```text
Changes not staged for commit:
    modified: hellogit.py
```

### Registro del cambio

```bash
git add hellogit.py
git commit -m "Hello GitHub"
```

Resultado:

```text
[main f860538] Hello GitHub
1 file changed, 1 insertion(+), 1 deletion(-)
```

El commit se creó correctamente en el repositorio local.

### Comprobación desde GitHub

El archivo remoto hellogit.py conservaba:

```python
print("New Hello Git!")
```

El commit local f860538 todavía no aparecía
en el historial remoto.

GitHub mostraba trece commits, incluido el nuevo
commit Create README.md.

### Intento de publicación

```bash
git push
```

Resultado:

```text
! [rejected] main -> main (fetch first)
error: failed to push some refs
```

Git indicó que el remoto contenía trabajo que
no estaba disponible localmente.

El rechazo fue reproducido correctamente.

El commit local no se perdió y el historial
remoto permaneció intacto.

## 4. Explicaciones complementarias

### Por qué git status no detectó inicialmente el cambio remoto

Git status compara la rama local con la referencia
de seguimiento remoto disponible localmente.

No consulta automáticamente el servidor GitHub.

Por eso podía indicar:

```text
Your branch is up to date with 'origin/main'.
```

Aunque GitHub ya contenía un commit adicional.

### Estado después del push rechazado

Se ejecutó nuevamente:

```bash
git status
```

Resultado:

```text
On branch main
Your branch is ahead of 'origin/main' by 1 commit.

nothing to commit, working tree clean
```

Este mensaje indica que main contiene un commit
adicional respecto de la referencia local origin/main.

No demuestra que la rama esté adelantada respecto
del estado real del servidor.

### Diferencia entre las referencias

| Referencia | Significado |
|---|---|
| HEAD | Posición actual dentro del repositorio local |
| main | Rama local |
| origin | Nombre convencional del remoto |
| origin/main | Último estado remoto conocido localmente |
| main en GitHub | Estado real de la rama en el servidor |

### Verificación mediante hashes

Comandos complementarios ejecutados:

```bash
git rev-parse --short HEAD
git rev-parse --short origin/main
git ls-remote origin refs/heads/main
```

Resultados:

```text
f860538
ec2f25f
37f7afaa8d28ae40f603528444d5f4481d4f3cec    refs/heads/main
```

| Referencia | Commit | Mensaje |
|---|---|---|
| HEAD / main | f860538 | Hello GitHub |
| origin/main | ec2f25f | Login v2 |
| main en GitHub | 37f7afa | Create README.md |

Git rev-parse permite resolver referencias e identificar
los commits a los que apuntan.

La opción --short devuelve un hash abreviado.

Git ls-remote consulta referencias directamente
en el servidor sin actualizar origin/main.

### Divergencia de historiales

```text
f860538                 37f7afa
main local              main en GitHub
Hello GitHub            Create README.md
     |                       |
     +-----------+-----------+
                 |
              ec2f25f
              Login v2
              origin/main
```

Ambos historiales parten de un commit común,
pero avanzaron independientemente.

- El repositorio local modificó hellogit.py.
- El repositorio remoto incorporó README.md.
- Ninguno contiene todavía el nuevo commit del otro.

Ambos repositorios tienen trece commits alcanzables
desde sus respectivas ramas main, pero no contienen
exactamente el mismo historial.

### Fast-forward y non-fast-forward

Una actualización fast-forward permite avanzar
una referencia conservando su historial anterior.

Una actualización non-fast-forward no cumple
esa condición.

En esta práctica, actualizar directamente main
en GitHub al commit local dejaría fuera de su
historial el commit remoto Create README.md.

Git rechaza esa actualización de manera predeterminada.

### Diferencia entre los errores observados

El profesor recibió un rechazo non-fast-forward.

Nosotros recibimos un rechazo fetch first.

Ambos indican que la actualización solicitada
no puede realizarse normalmente sin incorporar
el trabajo remoto correspondiente.

En nuestro caso, además, origin/main permanecía
desactualizada respecto del servidor.

## 5. Errores frecuentes

| Situación | Interpretación |
|---|---|
| Push rejected: fetch first | El remoto contiene trabajo no disponible localmente |
| Non-fast-forward | La actualización no conserva el historial anterior de la rama remota |
| Working tree clean | No existen cambios locales pendientes de registrar |
| Ahead by 1 commit | Existe un commit adicional respecto del upstream conocido localmente |
| Archivo remoto sin cambios | El commit local todavía no fue publicado |

Un working tree limpio no implica que el repositorio
esté sincronizado con GitHub.

Un rechazo de push tampoco implica necesariamente
un problema de autenticación SSH.

## 6. Buenas prácticas

- Diferenciar commits locales y remotos.
- Consultar el estado del repositorio antes de publicar.
- Revisar el historial y los cambios registrados.
- No interpretar origin/main como una consulta en tiempo real.
- No forzar un push para evitar un rechazo sin investigar su causa.
- Conservar el trabajo local y remoto.
- Diferenciar divergencia de historial y conflicto de archivos.
- Mantener separados los repositorios de prácticas y documentación.

## 7. Preguntas de repaso

### ¿Un commit local aparece automáticamente en GitHub?

No. Debe publicarse mediante una operación de push exitosa.

### ¿Crear un archivo desde GitHub modifica el repositorio local?

No automáticamente. El cambio queda registrado
en el repositorio remoto.

### ¿Por qué falló nuestro git push?

Porque la rama remota contenía un commit que
no estaba integrado en la rama local.

### ¿Se perdió el commit local?

No. El commit f860538 permaneció registrado en main.

### ¿Qué representa origin/main?

El último estado conocido localmente de la rama
main del remoto origin.

### ¿Git status consulta directamente GitHub?

No. Utiliza las referencias y la información
disponibles en el repositorio local.

### ¿Qué permite consultar git ls-remote?

Las referencias disponibles directamente en un
repositorio remoto.

### ¿Git ls-remote actualiza origin/main?

No. Consulta las referencias del servidor sin
actualizar las referencias locales de seguimiento.

### ¿Existe necesariamente un conflicto de archivos?

No. Los historiales pueden divergir aunque los
commits modifiquen archivos diferentes.

### ¿Qué significa working tree clean?

Que Git no detecta cambios pendientes de registrar
en el directorio de trabajo ni en el área de preparación.

No garantiza sincronización con el servidor.

### ¿Dos ramas con la misma cantidad de commits son iguales?

No. Pueden contener commits diferentes y haber
avanzado independientemente desde un antepasado común.

## 8. Registro técnico final

- Commit común: ec2f25f — Login v2.
- Commit local: f860538 — Hello GitHub.
- Commit remoto: 37f7afa — Create README.md.
- Hash remoto completo: 37f7afaa8d28ae40f603528444d5f4481d4f3cec.
- Referencia origin/main: ec2f25f.
- Commits alcanzables desde main local: 13.
- Commits alcanzables desde main remoto: 13.
- Archivos locales versionados: 5.
- Archivos remotos versionados: 6.
- Archivo modificado localmente: hellogit.py.
- Archivo creado remotamente: README.md.
- Push: rechazado.
- Working tree: limpio.
- Historiales: divergentes.
- Sincronización: pendiente.

Se conserva intencionalmente este escenario para
continuar con las siguientes clases del curso.

No se ejecutaron git fetch ni git pull en Hello_Git
durante la práctica final de esta clase.

Tampoco se forzó la publicación ni se modificaron
las claves SSH existentes.

## 9. Progreso

- Clase 33: completada.
- Módulo 03: 8/19 (42,11 %).
- Curso: 33/64 (51,56 %).
- Clases restantes del módulo: 11.
- Clases restantes del curso: 31.
- Tests oficiales acumulados: 20/20 (100 %).

Próxima clase: 34.

## Recursos

- [Curso oficial](https://campus.mouredev.pro/courses/git-github-desde-cero)
- [Repositorio oficial](https://github.com/mouredev/hello-git)
- [Git push](https://git-scm.com/docs/git-push)
- [Git status](https://git-scm.com/docs/git-status)
- [Git rev-parse](https://git-scm.com/docs/git-rev-parse)
- [Git ls-remote](https://git-scm.com/docs/git-ls-remote)
- [Repositorio de prácticas](https://github.com/Metreburns666/Hello_Git)
