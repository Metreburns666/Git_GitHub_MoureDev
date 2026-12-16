# Machete acumulativo de comandos

### Clase 04

- `git`
- `git --version`
- `git -v`
- `git --help`
- `git -h`
- `command -v git`
- `gh --version`
- `command -v gh`
- `bash --version`

### Clase 05

- `ls`
- `cd`
- `cd ..`
- `pwd`
- `mkdir`
- `touch`
- `rm`
- `cp`
- `mv`
- `rm -r`
- `code .`

### Clase 06

Comandos oficiales:

- `git config`
- `git config --global user.name "nombre"`
- `git config --global user.email "email"`

Comandos complementarios ejecutados:

- `git config --global user.name`
- `git config --global user.email`
- `git config --global --show-origin --get user.name`
- `git config --global --show-origin --get user.email`
- `cat ~/.gitconfig`

Los comandos de asignación no fueron ejecutados porque la configuración ya era correcta.

### Clase 07

Comando oficial estudiado y ejecutado:

- `git init`: inicializar un repositorio Git local.

Comandos complementarios ejecutados:

- `touch hellogit.py`: crear el archivo Python.
- `ls -la`: listar archivos, incluidos los ocultos.
- `cat hellogit.py`: mostrar el contenido del archivo.
- `git status`: consultar el estado del repositorio.
- `history`: consultar el historial de comandos.
- `clear`: limpiar la terminal.

### Clase 08

Comandos oficiales:

- `git config --global init.defaultBranch main`: establecer el nombre predeterminado de la rama inicial de nuevos repositorios.
- `git branch -m main`: renombrar la rama actual a `main`.

Comando demostrado por el profesor:

- `git branch -m main`.

Comandos ejecutados por nosotros:

- Ninguno, porque la configuración y la rama inicial ya eran correctas.

Conservar siempre la distinción entre comandos estudiados, demostrados y realmente ejecutados.

### Clase 09

| Comando | Función | Ejecutado |
|---|---|---|
| `git status` | Consultar estado | Sí |
| `git add <archivo>` | Preparar un archivo | Sí (`hellogit.py`) |
| `git add .` | Preparar cambios del directorio actual y descendientes | No |
| `git commit -m "<mensaje>"` | Registrar cambios preparados | Sí |

### Clase 10 — git log y git status

| Comando | Función | Ejecutado |
|---|---|---|
| `git log` | Consultar el historial de commits | Sí |
| `git status` | Consultar el estado actual del repositorio | Sí |
| `git add hellogit2.py` | Preparar el segundo archivo Python | Sí |
| `git commit -m "Este es mi segundo commit"` | Registrar el segundo commit | Sí |

Conceptos importantes:

- HEAD: referencia a la posición actual del historial.
- Hash: identificador de un commit.
- Untracked: archivo no rastreado.
- Unstaged: cambio no preparado.
- Staged: cambio preparado para el próximo commit.
- Working tree clean: directorio de trabajo sin cambios pendientes.

Un archivo rastreado y modificado no pasa automáticamente
al área de preparación.

### Clase 11 — git checkout y git reset

| Comando | Función | Ejecutado |
|---|---|---|
| `git checkout <archivo>` | Restaurar desde el índice | Sí |
| `git reset` | Restablecer el índice a HEAD | Sí |
| `git log --graph` | Historial gráfico | Sí |
| `git log --pretty=oneline` | Un commit por línea | En combinación |
| `git log --decorate` | Mostrar referencias | En combinación |
| `git log --graph --pretty=oneline --decorate` | Combinación oficial | No exactamente |
| `git log --graph --decorate --all --oneline` | Historial gráfico compacto | Sí |

Git reset sin argumentos conserva las modificaciones
del directorio de trabajo.

Checkout puede descartar cambios no preparados.

Comando práctico para visualizar el historial:

```bash
git log --graph --decorate --all --oneline
```

### Clase 12 — git alias

| Comando | Función | Ejecutado |
|---|---|---|
| `git config` | Gestionar configuración | Estudiado |
| `git config --global alias.tree "log --graph --decorate --all --oneline"` | Crear alias global | Sí |
| `git tree` | Mostrar historial gráfico | Sí |

Alias configurado:

```bash
git config --global alias.tree "log --graph --decorate --all --oneline"
```

A partir de ahora podemos utilizar:

```bash
git tree
```

El alias está disponible en todos los repositorios
Git del usuario.

## Clase 14 — Fichero .gitignore

| Comando | Descripción |
|---|---|
| `touch .gitignore` | Crear el fichero de exclusiones. |
| `git add .gitignore` | Preparar el fichero para un commit. |
| `git status` | Consultar el estado del repositorio. |

### Patrones de exclusión

```gitignore
**/.DS_Store
archivo_temporal.txt
carpeta_temporal/
*.log
**/temp
```

El fichero .gitignore no elimina archivos del sistema ni
deja de rastrear automáticamente archivos ya versionados.

### Clase 15 — git diff

| Comando | Función | Ejecutado |
|---|---|---|
| `git status` | Identificar archivos modificados | Sí |
| `git diff` | Mostrar cambios no preparados | Sí |
| `git diff <hash_a> <hash_b>` | Comparar dos commits | No |
| `git diff --name-only <hash_a> <hash_b>` | Listar archivos con diferencias entre commits | No |

- `-`: línea eliminada.
- `+`: línea añadida.
- Git diff permite revisar cambios sin modificar el repositorio.

### Clase 16 — Desplazamiento en una rama

| Comando | Función | Ejecutado |
|---|---|---|
| `git checkout <hash>` | Desplazarse a un commit | Sí |
| `git checkout HEAD -- .` | Restaurar archivos rastreados desde HEAD | No |
| `git checkout <archivo>` | Restaurar un archivo desde el índice | Sí |
| `git checkout HEAD` | Posicionarse en el commit actual | Sí |
| `git log` | Consultar historial desde HEAD | Sí |
| `git tree` | Visualizar historial y referencias | Sí |
| `git status` | Consultar estado del repositorio | Sí |

- Detached HEAD: HEAD apunta directamente a un commit.
- Desplazarse mediante hashes no modifica el historial.
- Git protege cambios locales ante posibles sobrescrituras.
- Checkout HEAD -- . puede descartar cambios preparados
  y no preparados.
- Posicionarse en el último commit no implica regresar a main.

### Clase 17 — Git reset --hard y Git reflog

| Comando | Función | Ejecutado |
|---|---|---|
| `git reset --hard` | Restablecer índice y archivos rastreados a HEAD | No de forma independiente |
| `git reset --hard <hash>` | Restablecer el estado a un commit | Sí |
| `git reflog` | Consultar movimientos locales de HEAD | Sí |
| `git checkout <hash>` | Desplazarse a un commit | Sí |
| `git checkout main` | Regresar a main | Sí |
| `git log` | Consultar historial de commits | Sí |
| `git tree` | Visualizar historial y referencias | Sí |

- Reset --hard puede descartar cambios no registrados.
- Reset mueve el puntero de la rama cuando HEAD está asociado.
- Checkout por hash deja HEAD separado de la rama.
- Reflog permite localizar commits anteriores.
- La recuperación depende de que los commits sigan disponibles.

Secuencia practicada:

```bash
git reset --hard 61f9c20
git reflog
git checkout 74485a7
git checkout main
git reset --hard 74485a7
```

### Clase 18 — Git tag

| Comando | Función | Ejecutado |
|---|---|---|
| `git tag` | Listar etiquetas | Sí |
| `git tag <nombre_tag>` | Etiquetar el commit actual | Sí |
| `git tag <nombre_tag> <hash_commit>` | Etiquetar un commit específico | No |
| `git show <nombre_tag>` | Consultar el commit etiquetado | No |
| `git checkout <nombre_tag>` | Desplazarse a una etiqueta | Sí, mediante tags/ |
| `git tag -d <nombre_tag>` | Eliminar una etiqueta local | No |

Secuencia practicada:

```bash
git tag cuarto_commit
git tag
git checkout tags/cuarto_commit
git checkout main
```

- Las etiquetas identifican puntos específicos del historial.
- No avanzan automáticamente con la rama.
- Checkout de una etiqueta deja HEAD separado.
- Eliminar una etiqueta no elimina directamente el commit.
- Los comandos tag y tags no sustituyen a git tag.

### Clase 19 — Git branch y Git switch

| Comando | Función | Ejecutado |
|---|---|---|
| `git branch` | Listar ramas | No |
| `git branch <nombre_rama>` | Crear una rama | Sí |
| `git switch <nombre_rama>` | Cambiar de rama | Sí |
| `git checkout -b <nombre_rama>` | Crear y cambiar de rama | No |
| `git switch -c <nombre_rama>` | Crear y cambiar de rama | No |
| `git tree` | Visualizar ramas e historial | Sí |

Secuencia practicada:

```bash
git branch login
git switch login
touch login.py
git add .
git commit -m "Login"
git switch main
git add .
git commit -m "Git 3 v2"
git switch login
git tree
```

- Crear una rama no cambia automáticamente HEAD.
- Git switch permite desplazarse entre ramas.
- Git switch -c crea una rama y cambia a ella.
- Cada rama puede avanzar mediante commits independientes.
- Se recomienda switch para cambiar entre ramas.
- Es recomendable registrar los cambios antes de cambiar de rama.

### Clase 20 — Git merge

| Comando | Función | Ejecutado |
|---|---|---|
| `git merge <nombre_rama>` | Fusionar una rama con la rama activa | Sí |
| `git merge main` | Integrar main en la rama activa login | Sí |
| `git log` | Consultar el historial y el commit de fusión | Sí |
| `git tree` | Visualizar la fusión de historiales | Sí |
| `git status` | Verificar el estado del repositorio | Sí |

Secuencia practicada desde login:

```bash
git tree
git merge main
git log
git tree
git status
```

- La rama activa es la rama de destino.
- La rama indicada es la rama de origen.
- En esta práctica main se fusionó dentro de login.
- La estrategia utilizada fue ort.
- Se creó el commit de fusión 7b4bda0.
- El commit de fusión tiene dos padres: 82e7de3 y 18d9ff4.
- La rama main permaneció en 18d9ff4.
- No todas las fusiones generan un nuevo commit.
- No se produjeron conflictos.
- El working tree quedó limpio.

### Clase 21 — Resolución de conflictos en Git

| Comando | Función | Ejecutado |
|---|---|---|
| `git diff` | Consultar diferencias | No |
| `git merge main` | Fusionar main dentro de login | Sí |
| `git checkout --ours <archivo>` | Conservar la versión actual | No |
| `git checkout --theirs <archivo>` | Conservar la versión entrante | No |
| `git add .` | Preparar cambios y marcar la resolución | Sí |
| `git commit -m "<mensaje>"` | Confirmar la resolución | Sí |
| `git status` | Verificar el estado final | Sí |

Marcadores de conflicto:

```text
    <<<<<<< HEAD
Versión actual
    =======
Versión entrante
    >>>>>>> nombre_rama
```

Secuencia practicada:

```bash
git add .
git commit -m "Git 3 login"
git switch main
git add .
git commit -m "Git 3 v3"
git switch login
git merge main
git commit -m "Correccion conflicto"
git add .
git commit -m "Correccion conflicto"
git status
git log
```

- El primer intento de commit fue rechazado.
- El conflicto afectó a hellogit3.py.
- Git add marcó el archivo como resuelto.
- El commit de resolución fue e459d17.
- Los padres del merge fueron c7fd92d y e77b021.
- El working tree terminó limpio.
- Ours representa la rama actual durante un merge.
- Theirs representa la rama entrante.
- La selección de versiones completas puede descartar cambios.
- El material oficial contiene una sintaxis incorrecta:
  para seleccionar versiones individuales se utiliza
  git checkout --ours o git checkout --theirs,
  no git merge --ours, --mine o --theirs.

### Clase 22 — Git stash

| Comando | Función | Ejecutado |
|---|---|---|
| `git stash` | Guardar temporalmente cambios | Sí |
| `git stash pop` | Recuperar cambios y eliminar la entrada | Sí |
| `git stash apply` | Recuperar cambios conservando la entrada | No |
| `git stash list` | Listar entradas almacenadas | Sí |
| `git stash drop <stash>` | Eliminar una entrada específica | Sí, sin argumento |
| `git stash clear` | Eliminar todas las entradas | No |

Secuencia practicada:

```bash
git switch main
git stash
git stash list
git switch main
git switch login
git switch main
git stash list
git switch login
git stash list
git stash pop
git add .
git commit -m "Login v2"
git stash
git stash list
git stash drop
```

- El primer cambio de rama fue rechazado para proteger login.py.
- Git stash permitió cambiar de rama sin realizar un commit.
- La pila pertenece al repositorio y no exclusivamente a una rama.
- Stash@{0} representa la entrada más reciente.
- WIP significa Work In Progress.
- Pop recupera los cambios y elimina la entrada si tiene éxito.
- Apply recupera los cambios conservando la entrada.
- Drop elimina una entrada sin recuperar sus cambios.
- Drop sin argumentos elimina la entrada más reciente.
- Clear elimina todas las entradas.
- La recuperación de entradas eliminadas no está garantizada.
- El nuevo commit de login fue ec2f25f, Login v2.

### Clase 23 — Reintegración de ramas en Git

| Comando | Función | Ejecutado |
|---|---|---|
| `git switch <rama>` | Cambiar a la rama de destino | Sí |
| `git diff <rama>` | Comparar diferencias con la rama indicada | Sí |
| `git merge <rama>` | Reintegrar una rama dentro de la rama activa | Sí |
| `git status` | Verificar el estado del repositorio | Sí |
| `git checkout main` | Cambiar a main | Sí |
| `git checkout login.py` | Restaurar el archivo desde el índice | Sí |
| `git tree` | Visualizar el historial y las referencias | Sí |

Secuencia practicada:

```bash
git switch main
git switch login
git status
git switch main
git diff login
git merge login
git status
git checkout main
git status
git checkout login.py
git status
git tree
```

- La rama activa es el destino de la reintegración.
- Git diff permite comparar antes de fusionar.
- El sentido del diff determina las adiciones y eliminaciones.
- Git merge login reintegró login dentro de main.
- La fusión fue Fast-forward.
- Main avanzó desde e77b021 hasta ec2f25f.
- No se creó un nuevo commit de fusión.
- No se produjeron conflictos.
- Main y login apuntan al mismo commit.
- Fusionar una rama no elimina su referencia.
- El working tree terminó limpio.

### Clase 24 — Eliminación de ramas en Git

| Comando | Función | Ejecutado |
|---|---|---|
| `git branch --delete <nombre_rama>` | Eliminar una rama local | No |
| `git branch -d <nombre_rama>` | Eliminar una rama local | Sí |
| `git branch` | Listar ramas locales | Sí |
| `git reflog` | Consultar movimientos anteriores de HEAD | Sí |
| `git checkout <hash>` | Desplazarse a un commit | Sí |
| `git checkout main` | Regresar a main | Sí |
| `git switch login` | Intentar acceder a login | Sí, rechazado |
| `git tree` | Visualizar historial y referencias | Sí |
| `git log` | Consultar historial de commits | Sí |

Secuencia practicada:

```bash
git branch -d login
git tree
git branch
git reflog
git checkout ec2f25f
git tree
git checkout main
git tree
git log
git switch login
```

- Eliminar una rama elimina su referencia.
- Los commits reintegrados permanecen accesibles.
- Reflog permite localizar commits anteriores.
- Checkout por hash deja HEAD separado de la rama.
- Acceder a un commit no recrea una rama eliminada.
- La recuperación depende de la disponibilidad de los commits.
- Los registros del reflog no son permanentes.
- Login fue eliminada cuando apuntaba a ec2f25f.
- Main conservó los doce commits.
- No se generaron nuevos commits.
- Git switch login devolvió fatal: invalid reference: login.
- La rama login no fue recreada.
- HEAD terminó asociado a main.

### Clase 25 — Test de conocimientos: Git (parte 2)

| Concepto | Función |
|---|---|
| `.gitignore` | Excluir archivos no rastreados mediante patrones |
| `git checkout` | Cambiar de rama o restaurar archivos |
| `git reset --hard` | Restablecer el índice y los archivos rastreados |
| `git reflog` | Consultar movimientos locales de referencias |
| `git tag <nombre>` | Crear una etiqueta |
| `git branch` | Listar ramas locales |
| `git branch -a` | Listar ramas locales y referencias de seguimiento remoto |
| `git switch <rama>` | Cambiar de rama |
| `git merge <rama>` | Integrar una rama en la rama activa |
| `git diff` | Consultar diferencias no preparadas |
| `git stash` | Guardar temporalmente cambios |

- Test oficial aprobado: 10/10 (100 %).
- Puntuación mínima requerida: 80 %.
- Sin respuestas incorrectas.
- No se realizaron prácticas adicionales.

### Cierre del Módulo 02 — Git

- Fecha de finalización: 11/12/2026.
- Clases completadas: 24/24 (100 %).
- Primer test oficial: 10/10 (100 %).
- Segundo test oficial: 10/10 (100 %).
- Resultado acumulado: 20/20 (100 %).
- Siguiente módulo: 03 — GitHub.

## Módulo 03 — GitHub

### Clase 26 — Introducción a GitHub

| Recurso | Utilidad |
|---|---|
| [Guía rápida de Git](https://training.github.com/downloads/es_ES/github-git-cheat-sheet/) | Consultar comandos y sintaxis |
| [GitHub](https://github.com/) | Alojar y gestionar repositorios |
| [GitHub Docs](https://docs.github.com/es) | Consultar funcionalidades y procedimientos |

### Clase 28 — Repositorio personal

#### Requisitos del README de perfil

- Repositorio público con el mismo nombre que el usuario.
- README.md con contenido en el directorio raíz.

#### Markdown

| Sintaxis | Resultado |
|---|---|
| `# Texto` | Encabezado principal |
| `## Texto` | Encabezado secundario |
| `### Texto` | Encabezado de tercer nivel |
| `**Texto**` | Negrita |
| `*Texto*` | Cursiva |
| `- Texto` | Lista desordenada |
| `1. Texto` | Lista ordenada |
| `[Texto](URL)` | Enlace |
| `![Texto](ruta)` | Imagen |
| `[![Texto](ruta)](URL)` | Imagen con enlace |
| `---` | Separador horizontal |

#### GitHub CLI — Práctica complementaria

```bash
gh repo create USUARIO/REPOSITORIO --public --add-readme --clone
```

| Comando o parámetro | Función |
|---|---|
| `gh repo create` | Crear un repositorio en GitHub |
| `--public` | Visibilidad pública |
| `--description "Texto"` | Definir descripción |
| `--add-readme` | Crear README inicial |
| `--clone` | Clonar localmente |
| `git remote -v` | Consultar remotos y direcciones |

#### Imagen enlazada mediante HTML

```html
<a href="URL">
    <img src="./assets/imagen.svg" width="600" />
</a>
```

### Clase 30 — Autenticación SSH en GitHub

| Comando | Función |
|---|---|
| `ssh-keygen -t ed25519 -C "correo@example.com"` | Generar claves Ed25519 |
| `eval "$(ssh-agent -s)"` | Iniciar y configurar el agente en Bash |
| `ssh-add ~/.ssh/id_ed25519` | Cargar la identidad privada |
| `ssh-add -l` | Listar identidades cargadas |
| `ssh-keygen -lf ~/.ssh/id_ed25519.pub` | Consultar fingerprint |
| `ls -ld ~/.ssh` | Consultar permisos del directorio |
| `ls -l ~/.ssh` | Listar archivos y permisos |
| `cat ~/.ssh/id_ed25519.pub` | Mostrar clave pública |
| `clip.exe < ~/.ssh/id_ed25519.pub` | Copiar clave pública desde WSL |
| `ssh -T git@github.com` | Probar autenticación SSH |
| `gh auth status` | Consultar autenticación GitHub CLI |
| `gh config get git_protocol` | Consultar protocolo configurado |
| `git remote -v` | Consultar URLs remotas |
| `echo $?` | Consultar código de salida anterior |

#### Archivos SSH

| Archivo | Función |
|---|---|
| `~/.ssh/id_ed25519` | Clave privada |
| `~/.ssh/id_ed25519.pub` | Clave pública |
| `~/.ssh/known_hosts` | Identidades de servidores conocidos |
| `~/.ssh/config` | Configuración opcional del cliente |

#### Permisos habituales

- Directorio .ssh: 700.
- Clave privada: 600.
- Clave pública: 644.

#### Secuencia de configuración

```bash
ssh-keygen -t ed25519 -C "correo@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

Registrar la clave pública en GitHub:

Settings > SSH and GPG keys > New SSH key.

Seleccionar Authentication Key.

Verificar la huella oficial del servidor antes de
aceptar una primera conexión.

```bash
ssh -T git@github.com
```

- La clave privada nunca se comparte.
- La passphrase protege la clave privada.
- HTTPS y SSH pueden coexistir.
- El protocolo depende de la URL remota.
- UseKeychain y --apple-use-keychain son específicos
  de macOS.
- GitHub puede devolver código 1 en su prueba SSH
  aunque la autenticación sea exitosa.
- No eliminar entradas known_hosts sin investigar
  cambios inesperados de identidad.


### Clase 31 — Repositorio proyecto

| Opción | Función |
|---|---|
| Repository name | Identificar el repositorio. |
| Description | Describir su finalidad. |
| README.md | Incorporar documentación inicial. |
| .gitignore | Definir patrones de exclusión. |
| Repositorio vacío | Crear un remoto sin commits iniciales. |

Procedimiento desde GitHub:

Repositories > New > Configuración > Create repository.

Acceso directo: https://github.com/new

- Crear un remoto no sincroniza automáticamente el proyecto local.
- Un repositorio vacío no contiene commits iniciales.
- Compartir una URL no concede permisos de escritura.
- Si existe un historial local, considerar un remoto vacío.
- Mantener separados los repositorios con finalidades distintas.
- No se creó un repositorio adicional durante esta clase.
- No se introdujeron nuevos comandos oficiales.

### Clase 32 — "git remote"

| Comando | Función |
|---|---|
| `git remote` | Listar nombres de remotos |
| `git remote -v` | Consultar remotos y URLs |
| `git remote add origin URL` | Registrar un remoto |
| `git push` | Publicar según la configuración existente |
| `git push -u origin main` | Publicar main y establecer upstream |
| `git push --set-upstream origin main` | Equivalente a la opción -u |
| `git branch -vv` | Consultar ramas y upstream |
| `git rev-parse HEAD` | Consultar el hash actual |
| `git rev-parse origin/main` | Consultar el hash de seguimiento remoto |
| `git ls-remote origin refs/heads/main` | Consultar la rama main del servidor |
| `git rev-list --count HEAD` | Contar commits alcanzables desde HEAD |

#### Secuencia practicada

```bash
git remote add origin git@github.com:Metreburns666/Hello_Git.git
git remote -v
git push
git push -u origin main
git status
git branch -vv
git tree
```

#### Creación alternativa mediante GitHub CLI

```bash
gh repo create Metreburns666/Hello_Git --private
gh repo view Metreburns666/Hello_Git --json name,visibility,isEmpty,sshUrl
```

- Origin es un nombre convencional de remoto.
- Origin/main es una referencia local de seguimiento remoto.
- Añadir un remoto no publica commits.
- Configurar un remoto no establece automáticamente upstream.
- La opción -u establece la rama de seguimiento.
- Git push publica commits y referencias, no cambios sin commit.
- Un push de main no publica automáticamente todas las etiquetas.
- La autenticación SSH no garantiza permisos sobre cualquier repositorio.
- Verificar las referencias local y remota después de publicar.

#### Resultado de la práctica

- Repositorio privado Metreburns666/Hello_Git creado.
- Remoto origin configurado mediante SSH.
- Error de upstream reproducido y resuelto.
- Doce commits publicados.
- Main y origin/main sincronizadas.
- Commit final: ec2f25f.
- Working tree limpio.

### Clase 33 — Subida de un proyecto a GitHub

| Comando | Función | Ejecutado |
|---|---|---|
| `code .` | Abrir el proyecto en VS Code | Sí |
| `git status` | Consultar el estado local | Sí |
| `git add hellogit.py` | Preparar la modificación | Sí |
| `git commit -m "Hello GitHub"` | Registrar el cambio local | Sí |
| `git push` | Publicar commits | Sí, rechazado |
| `git pull origin main` | Obtener e integrar cambios remotos | No |
| `git tree` | Visualizar historial local | Sí |

Git pull origin main figura en la descripción oficial,
pero no fue ejecutado durante la práctica.

#### Comandos complementarios ejecutados

| Comando | Función |
|---|---|
| `git rev-parse --short HEAD` | Consultar el hash abreviado actual |
| `git rev-parse --short origin/main` | Consultar el hash de seguimiento remoto |
| `git ls-remote origin refs/heads/main` | Consultar main directamente en el servidor |

#### Secuencia practicada

```bash
cd ~/Development/Hello_Git
pwd
git status
git remote -v
git tree
ls -la
code .
git status
git add hellogit.py
git commit -m "Hello GitHub"
git push
git status
git rev-parse --short HEAD
git rev-parse --short origin/main
git ls-remote origin refs/heads/main
```

#### Conceptos importantes

- Un commit local no se publica automáticamente.
- GitHub permite crear commits desde su interfaz web.
- Git status no consulta directamente el servidor.
- Origin/main puede contener información desactualizada.
- Git ls-remote consulta referencias del servidor.
- Git ls-remote no actualiza origin/main.
- Working tree clean no garantiza sincronización.
- Git rechaza por defecto actualizaciones non-fast-forward.
- Divergencia de historiales no equivale a conflicto de archivos.
- Un push rechazado no elimina el commit local.
- Dos ramas con igual cantidad de commits pueden divergir.

#### Resultado de la práctica

| Referencia | Commit |
|---|---|
| HEAD / main | f860538 |
| origin/main | ec2f25f |
| main en GitHub | 37f7afa |

- Commit local: Hello GitHub.
- Commit remoto: Create README.md.
- Push rechazado: fetch first.
- Working tree limpio.
- Historiales divergentes.
- Sincronización pendiente intencionalmente.

### Clase 34 — Test de conocimientos: GitHub (parte 1)

#### Resultado oficial

- Fecha: 15/12/2026.
- Respuestas correctas: 10/10.
- Calificación: 100 %.
- Mínimo requerido: 80 %.
- Estado: Aprobado.
- Evaluaciones acumuladas: 30/30 (100 %).

#### Repaso conceptual

| Concepto | Definición |
|---|---|
| Git | Sistema de control de versiones distribuido |
| GitHub | Plataforma de alojamiento y colaboración |
| Repositorio local | Repositorio almacenado en el equipo |
| Repositorio remoto | Repositorio ubicado externamente al local |
| SSH | Protocolo de conexión segura y autenticación mediante claves |
| Origin | Nombre convencional de un remoto |
| Push | Envío de objetos y actualización de referencias remotas |
| Upstream | Rama de seguimiento configurada para una rama local |

#### Comandos repasados

| Comando | Función |
|---|---|
| `git remote add origin URL` | Agregar un remoto |
| `git remote -v` | Consultar remotos configurados |
| `git remote remove origin` | Eliminar un remoto |
| `git remote rm origin` | Forma abreviada de eliminar un remoto |
| `git push origin main` | Publicar commits de main |
| `git push -u origin main` | Publicar y configurar upstream |

#### Conceptos importantes

- Git puede funcionar sin GitHub.
- Un repositorio local permite trabajar sin conexión.
- Un remoto no tiene que estar necesariamente en Internet.
- La clave privada SSH nunca debe compartirse.
- Agregar un remoto no sincroniza automáticamente los repositorios.
- Git push no publica cambios sin commit.
- Git remote -v consulta la configuración local.
- Git push necesita un destino configurado o indicado explícitamente.
- Eliminar un remoto local no elimina el repositorio de GitHub.
- SSH y HTTPS permiten conexiones seguras.
- HTTPS puede utilizar gestores de credenciales.
- SSH permite autenticarse mediante claves criptográficas.

#### Observaciones

Los comandos fueron repasados conceptualmente.
No se ejecutaron durante el test.

El repositorio Hello_Git conserva el estado registrado
en la Clase 33, con sincronización pendiente.

### Clase 35 — "git fetch" y "git pull"

| Comando | Función | Ejecutado |
|---|---|---|
| `git fetch` | Descargar objetos y actualizar referencias remotas | Sí |
| `git config pull.rebase false` | Configurar pull mediante merge | Sí |
| `git pull` | Descargar e integrar cambios | Sí, rechazado inicialmente |
| `git pull origin main` | Descargar e integrar main del remoto origin | Sí |
| `git log` | Consultar historial alcanzable desde HEAD | Sí |
| `git tree` | Visualizar historial y referencias | Sí |
| `git config --local --get pull.rebase` | Consultar estrategia local | Sí |
| `git rev-list --left-right --count main...origin/main` | Contar commits exclusivos | Sí |
| `git ls-remote origin refs/heads/main` | Consultar la referencia real en GitHub | Sí |
| `git config pull.rebase true` | Configurar pull mediante rebase | No |
| `git config pull.ff only` | Permitir únicamente fast-forward | No |
| `git push` | Publicar commits locales | No |

#### Secuencia principal practicada

    git fetch
    git log
    git tree
    git pull
    git pull origin main
    git config pull.rebase false
    git pull origin main

#### Conceptos importantes

- Fetch descarga objetos sin integrar los cambios.
- Pull descarga e integra cambios en la rama activa.
- Origin/main es una referencia local de seguimiento remoto.
- Merge integra ambos historiales.
- Rebase reaplica commits sobre otro historial.
- Fast-forward only rechaza historiales divergentes.
- Divergencia no equivale a conflicto.
- Pull puede requerir una estrategia de integración.
- La configuración sin --global es local al repositorio.
- Pull no publica commits en GitHub.

#### Resultado de la práctica

- Origin/main actualizado de ec2f25f a 37f7afa.
- Pull inicial rechazado por divergencia.
- Configuración pull.rebase establecida en false.
- Fusión realizada mediante la estrategia ort.
- Commit de fusión: cdeff1b.
- Padres: f860538 y 37f7afa.
- README.md incorporado correctamente.
- Working tree limpio.
- Main adelantada dos commits respecto a origin/main.
- Ningún commit remoto pendiente de integrar.
- Sin conflictos.
- No se ejecutó push en Hello_Git.

## Clase 36 — git clone

Clona un repositorio existente y configura automáticamente
el remoto origin y el seguimiento de la rama predeterminada.

### Sintaxis

```bash
git clone <URL>
```

### SSH

```bash
git clone git@github.com:usuario/repositorio.git
```

### HTTPS

```bash
git clone https://github.com/usuario/repositorio.git
```

### Verificación

```bash
git status
git remote -v
git branch -a
git log -5 --oneline
ls -la
```

### Conceptos importantes

- Conserva archivos, historial y estructura interna de Git.
- No requiere ejecutar git init previamente.
- Descargar un ZIP no equivale a clonar.
- No descarga commits locales sin publicar en el remoto.
- Eliminar un clon local no elimina el repositorio remoto.
- SSH es el protocolo elegido para nuestras prácticas.

### Resultado de la práctica

Clonación de Hello_Git mediante SSH.
38 objetos recibidos y 11 deltas resueltos.
HEAD del clon: 37f7afa.
Clon eliminado después de verificarlo.
Repositorio original conservado en cdeff1b,
con dos commits locales pendientes de publicar.

## Clase 37 — git push

Publica commits locales en un repositorio remoto.

```bash
git push
git push origin main
git push --tags
```

- Un working tree limpio no implica sincronización remota.
- Push publica commits; no registra archivos sin commit.
- Las etiquetas se publican explícitamente con --tags.
- Antes de publicar, comprobar el estado e integrar cambios remotos si corresponde.
- Práctica: main remota pasó de 37f7afa a cdeff1b.
- Dos commits publicados; cinco objetos y 525 bytes enviados.
- HEAD, origin/main y main en GitHub coinciden en cdeff1b.
- Sin commits pendientes; working tree limpio.
- Etiqueta local cuarto_commit; ninguna remota.
- git push --tags estudiado, no ejecutado.

## Clase 38 — Fork en GitHub

Un Fork crea una copia remota de un repositorio en otra cuenta
de GitHub. No equivale a git clone.

```bash
# Clonar el repositorio original
git clone git@github.com:mouredev/hello-git.git Hello_Git_Original

# Consultar permisos
gh repo view mouredev/hello-git --json viewerPermission,isFork

# Comprobar un push sin actualizar el remoto
git push --dry-run

# Clonar el Fork personal
git clone git@github.com:Metreburns666/hello-git.git Hello_Git_Fork

# Consultar permisos y repositorio padre
gh repo view Metreburns666/hello-git --json viewerPermission,isFork,parent

# Publicar cambios en el Fork
git push origin main

# Consultar una rama remota
git ls-remote origin refs/heads/main

# Consultar otro repositorio local sin cambiar de directorio
git -C /home/metre/Development/Hello_Git_Fork status -sb
```

Resultado práctico:

- Original: permisos READ; push rechazado.
- Fork: permisos ADMIN; push exitoso.
- Commit publicado: 1c8d989a.
- Repositorio original y Hello_Git intactos.

## Clase 39 — Flujo colaborativo en GitHub

- Ahead: commits exclusivos del Fork.
- Behind: commits pendientes de incorporar desde el original.
- Sync fork: original hacia Fork.
- Contribute / Pull Request: propuesta de integración hacia el original.
- git pull: remoto hacia rama local, con integración.
- git push: commits locales hacia el remoto.

```bash
git status
git remote -v
git fetch origin main
gh api repos/mouredev/hello-git/compare/main...Metreburns666:main --jq '{status, ahead_by, behind_by}'
```

Resultado: ahead 1, behind 0; HEAD 1c8d989a. Fork actualizado. No se ejecutó Sync fork ni se creó un Pull Request.

## Clase 40 — Pull Request (PR) en GitHub

- Issue: registra tareas, errores o propuestas.
- PR: propone integrar cambios de una rama head en una rama base.
- Code Review: revisión, comentarios, aprobación o solicitud de cambios.
- Open, Closed y Merged: estados de una PR.
- Sin conflictos no significa aprobada ni integrada.
- Closes #25: vincula una Issue para cerrarla al integrar en la rama predeterminada.

```bash
# Crear una rama de contribución desde el original actualizado
git fetch git@github.com:mouredev/hello-git.git main
git switch -c contribution/hello FETCH_HEAD

# Revisar y publicar la contribución
git diff --check
git add -- hello.md
git diff --cached --check
git commit -m "Add Metreburns666 to hello.md"
git push -u origin contribution/hello
```

Práctica: PR #5399 creada mediante GitHub web, commit 73758c15, una inserción en hello.md, sin conflictos al abrirla. Integración pendiente. main del Fork conserva su práctica anterior.

## Clase 41 — Ejercicio práctico Git y GitHub

Flujo: Fork → clone → branch → modificación → add → commit → push → PR → revisión y merge por los mantenedores.

- Fork: copia remota propia; clone: copia local con historial.
- Branch: aísla la propuesta; commit: registra cambios; push: los publica.
- PR: propone integrar cambios en el original, no los integra automáticamente.
- Revisar estado y diff antes de duplicar o modificar una contribución.

```bash
gh pr view 5399 --repo mouredev/hello-git --json state,reviewDecision,mergeable,commits,files
gh pr diff 5399 --repo mouredev/hello-git
```

Práctica verificada: PR #5399, commit 73758c15, OPEN, MERGEABLE, una inserción en hello.md y ninguna eliminación. Revisión e integración pendientes. Ejercicio ya realizado entre las clases 38 y 40; no se duplicó.

## Clase 42 — Resolución de conflictos en GitHub

- Conflicto: Git no puede combinar automáticamente cambios incompatibles.
- Modificar el mismo archivo no implica necesariamente un conflicto.
- Los marcadores delimitan las versiones incompatibles.
- Resolver puede significar conservar una versión, ambas o una nueva.
- Resolve conflicts: abre el editor web de GitHub.
- Accept current change: conserva el cambio actual.
- Accept incoming change: conserva el cambio entrante.
- Accept both changes: conserva ambas versiones.
- Mark as resolved: marca el archivo como resuelto.
- Commit merge: registra la resolución en la rama de origen.
- Merge pull request: integra la propuesta en la rama de destino.
- Un PR sin conflictos no está necesariamente aprobado.
- Los conflictos complejos pueden requerir resolución local.

### Marcadores

```text
    <<<<<<< rama-actual
Cambio actual
    =======
Cambio entrante
    >>>>>>> otra-rama
```

### Comandos practicados

```bash
git switch -c clase42/base
git branch clase42/contribucion
git switch clase42/contribucion
git push -u origin clase42/base clase42/contribucion
git fetch origin
git merge --ff-only origin/clase42/contribucion
git merge --ff-only origin/clase42/base
git switch main
git log --graph --oneline --decorate -12 --all
gh pr view 1 --repo Metreburns666/Hello_Git --json state,mergeCommit
```

### Resultado real

- PR privado #1: MERGED.
- Archivo: conflicto_clase42.md.
- Resolución manual: Estado: aprobado tras revision.
- Commit de resolución: 3b90cf6.
- Commit de integración: 1621105.
- Tres ramas sincronizadas mediante fast-forward.
- main intacta en cdeff1b.
- PR original #5399: OPEN, MERGEABLE, CLEAN.

## Clase 43 — Sincronización de un Fork en GitHub

- origin: remoto de nuestro Fork.
- upstream: remoto del repositorio original.
- remote add: registra un remoto sin descargar cambios.
- fetch: descarga objetos y actualiza referencias remotas.
- merge: integra cambios en la rama local activa.
- push: publica commits locales en el remoto seleccionado.
- Sync fork: sincroniza el Fork remoto desde GitHub.
- Después de actualizar el Fork remoto, git pull permite
  incorporar sus cambios al repositorio local.
- Un Fork actualizado puede conservar commits propios.
- Ahead: commits exclusivos de nuestra rama.
- Behind: commits pendientes del original.

### Configuración y sincronización

```bash
git remote -v
git remote add upstream git@github.com:mouredev/hello-git.git
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

### Comparación y verificación

```bash
git rev-list --left-right --count main...upstream/main
git rev-list --left-right --count main...origin/main
git log --oneline upstream/main..main
git log --oneline main..upstream/main
git merge-base --is-ancestor upstream/main main
git branch -vv
git status
```

### Método alternativo desde GitHub

Sync fork, Update branch si corresponde, y posteriormente:

```bash
git switch main
git pull origin main
```

### Resultado real

- Repositorio: Hello_Git_Fork.
- Upstream configurado mediante SSH.
- Referencias descargadas: upstream/main y upstream/nftorres-main.
- Main respecto a upstream/main: 1 0.
- Main respecto a origin/main: 0 0.
- Merge: Already up to date.
- Push: Everything up-to-date.
- Sync fork: No new commits to fetch.
- Main conserva el commit 1c8d989a.
- Contribution/hello conserva el commit 73758c15.
- PR #5399: OPEN, MERGEABLE, CLEAN.
- No se generaron commits nuevos ni se descartaron cambios.
- Directorio de trabajo limpio.

## Clase 44 — Test de conocimientos: GitHub (parte 2)

Resultado oficial: 10/10 (100 %), aprobado el 16/12/2026.

| Comando o concepto | Función |
|---|---|
| `git fetch origin` | Descargar cambios sin integrarlos. |
| `git pull origin main` | Descargar e integrar cambios. |
| `git clone URL` | Crear una copia local del repositorio. |
| `git push origin main` | Publicar commits locales. |
| `git remote add nombre URL` | Configurar un remoto adicional. |
| `git remote -v` | Consultar remotos configurados. |
| Fork | Copia vinculada al repositorio original en GitHub. |
| Pull Request | Propuesta de revisión e integración de cambios. |
| `git merge upstream/main` | Integrar cambios del proyecto original. |
| `git merge --continue` | Finalizar un merge tras resolver conflictos. |
| `git rebase --continue` | Continuar un rebase tras resolver conflictos. |

### Sincronización de un fork

```bash
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

### Resolución de conflictos

1. Identificar los archivos afectados con `git status`.
2. Resolver manualmente las diferencias.
3. Revisar el resultado.
4. Marcar los archivos resueltos con `git add`.
5. Continuar el merge o rebase correspondiente.

### Resultados acumulados

- Clase 13: 10/10.
- Clase 25: 10/10.
- Clase 34: 10/10.
- Clase 44: 10/10.
- Total: 40/40 (100 %).
- Módulo 03 finalizado: 19/19 clases.
- Progreso general: 44/64 (68,75 %).

## Clase 45 — Markdown en GitHub

Markdown es un lenguaje de marcado ligero para documentar
proyectos mediante archivos de texto plano `.md`.

GitHub utiliza GitHub Flavored Markdown (GFM).

### Sintaxis rápida

| Sintaxis | Finalidad |
| --- | --- |
| `# Título` | Encabezado principal |
| `## Sección` | Encabezado secundario |
| `**texto**` | Negrita |
| `*texto*` | Cursiva |
| `~~texto~~` | Tachado |
| `- elemento` | Lista |
| `1. elemento` | Lista ordenada |
| `- [ ] tarea` | Tarea pendiente |
| `- [x] tarea` | Tarea completada |
| `[texto](URL)` | Enlace |
| `![alt](ruta)` | Imagen |
| `> texto` | Cita |
| `---` | Separador horizontal |

### Bloques de código

Se delimitan con tres backticks y pueden indicar
el lenguaje para aplicar resaltado de sintaxis.

```bash
git status
git log --oneline
```

### Tablas

```markdown
| Columna A | Columna B |
| --- | --- |
| Valor A | Valor B |
```

### HTML compatible

```html
<details>
  <summary>Más información</summary>
  Contenido desplegable.
</details>
```

GitHub restringe HTML y JavaScript por seguridad.

### Vista previa en VS Code

- Ctrl + Shift + V: vista previa.
- Ctrl + K, seguido de V: vista previa lateral.

### Buenas prácticas

- Utilizar encabezados jerárquicos.
- Preferir enlaces relativos dentro del repositorio.
- Añadir texto alternativo a las imágenes.
- Identificar el lenguaje de los bloques de código.
- Documentar instalación, configuración y ejecución.
- No publicar credenciales ni secretos.
- Revisar el resultado antes de realizar un commit.

Documentación oficial:
https://docs.github.com/es/get-started/writing-on-github

## Clase 46 — Ejercicio práctico Markdown

Repaso de las 23 consignas oficiales y sus soluciones.

### Referencia rápida

| Elemento | Sintaxis |
|---|---|
| Encabezado | `# Título` |
| Negrita | `**texto**` |
| Cursiva | `*texto*` |
| Negrita y cursiva | `***texto***` |
| Subrayado | `<ins>texto</ins>` |
| Subíndice | `<sub>texto</sub>` |
| Superíndice | `<sup>texto</sup>` |
| Enlace | `[texto](url)` |
| Imagen | `![alt](url)` |
| Imagen enlazada | `[![alt](imagen)](url)` |
| Cita | `> texto` |
| Lista desordenada | `- elemento` |
| Lista ordenada | `1. elemento` |
| Lista anidada | Indentación |
| Código en línea | Backticks |
| Bloque de código | Triple backtick |
| Tabla | Barras verticales y separadores |
| HTML | Etiquetas compatibles con el renderizador |

### Ejemplo de bloque de código

```python
def health_check():
    return {"status": "ok"}
```

### Buenas prácticas

- Utilizar encabezados con una jerarquía coherente.
- Incluir texto alternativo en las imágenes.
- Identificar el lenguaje de los bloques de código.
- Priorizar Markdown frente a HTML cuando sea suficiente.
- Revisar el resultado renderizado antes de publicar.
- Documentar instrucciones reproducibles y ejemplos útiles.

Actividad completada mediante revisión del material
oficial y aprovechamiento de la experiencia práctica
previa. No se repitieron individualmente los ejercicios.

## Clase 47 — Herramientas gráficas (GUI) para Git y GitHub

### Conceptos

- GUI: interfaz gráfica de usuario.
- CLI: interfaz de línea de comandos.
- Ambas permiten interactuar con Git.
- Una GUI no reemplaza los fundamentos del control de versiones.

### Clientes gráficos

| Herramienta | Característica principal |
|---|---|
| GitHub Desktop | Gestión visual de repositorios |
| GitKraken | Visualización de ramas e historial |
| SourceTree | Cliente Git desarrollado por Atlassian |
| Fork | Gestión visual especializada en Git |
| VS Code | Control de versiones integrado |
| IntelliJ IDEA | Integración de Git en el IDE |

### Equivalencias rápidas

| Acción | Comando |
|---|---|
| Estado | `git status` |
| Stage | `git add` |
| Unstage | `git restore --staged` |
| Commit | `git commit` |
| Push | `git push` |
| Pull | `git pull` |
| Fetch | `git fetch` |
| Crear rama | `git branch` |
| Cambiar rama | `git switch` |
| Fusionar | `git merge` |
| Diferencias | `git diff` |
| Historial | `git log` |

### Historial gráfico desde la terminal

```bash
git log --graph --decorate --all --oneline
git tree
```

`git tree` es un alias personalizado, no un comando nativo.

### VS Code

```bash
code .
```

`Ctrl + Shift + G`: abrir el panel Source Control.

### Criterio profesional

- CLI para automatización, servidores y control avanzado.
- GUI para revisión visual de cambios, ramas y conflictos.
- Comprender Git antes de depender de una interfaz gráfica.

Herramienta gráfica de mayor interés personal: GitKraken.

Se mantiene el entorno habitual sin instalaciones adicionales.

## Clase 48 — Git y GitHub "flow"

### Conceptos

- Workflow: convenciones para organizar el trabajo colaborativo.
- GitFlow: modelo de ramificación propuesto en 2010.
- GitHub Flow: modelo basado en main y ramas temporales.
- El workflow debe adaptarse a las necesidades del proyecto.

### Ramas de GitFlow

| Rama | Función | Origen | Destino habitual |
|---|---|---|---|
| main | Versiones estables | Principal | Permanente |
| develop | Integración | main inicialmente | Permanente |
| feature/* | Funcionalidades | develop | develop |
| release/* | Lanzamientos | develop | main y develop |
| hotfix/* | Correcciones urgentes | main | main y develop |

### Comandos de la extensión git-flow

```bash
git flow init

git flow feature start jwt-auth
git flow feature finish jwt-auth

git flow release start 1.1.0
git flow release finish 1.1.0

git flow hotfix start 1.1.1
git flow hotfix finish 1.1.1
```

git-flow es una extensión y no un comando nativo de Git.

### Equivalencia conceptual con Git nativo

```bash
git switch develop
git switch -c feature/jwt-auth

# Después de desarrollar y confirmar los cambios:
git switch develop
git merge --no-ff feature/jwt-auth
```

En equipos con ramas protegidas, utilizar Pull Requests
según las reglas del repositorio.

### GitFlow vs. GitHub Flow

| Aspecto | GitFlow | GitHub Flow |
|---|---|---|
| Ramas permanentes | main y develop | main |
| Complejidad | Mayor | Menor |
| Lanzamientos | Planificados | Frecuentes |

### Integración profesional

- Issues para gestionar tareas y errores.
- Pull Requests para revisar cambios.
- Protección de ramas para controlar integraciones.
- GitHub Actions para ejecutar comprobaciones.
- Tags y Releases para identificar versiones.

Finalizar una rama no implica automáticamente realizar
un push ni desplegar una aplicación.

### Recursos

- https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
- https://nvie.com/posts/a-successful-git-branching-model/
- https://docs.github.com/en/get-started/using-github/github-flow

Clase teórica completada. Los comandos se documentaron
como referencia y no como operaciones ejecutadas.

Práctica reservada para la clase 49.

## Clase 49 — Ejemplo Gitflow

### Instalación e inicialización

```bash
sudo apt update
sudo apt install -y git-flow
git flow version
git flow init -d
git config --local gitflow.prefix.versiontag v
git config --local --get-regexp '^gitflow\.'
```

### Ciclos de trabajo

```bash
# Funcionalidad desde develop.
git flow feature start discounts
git flow feature list
git flow feature finish discounts

# Corrección durante el desarrollo (AVH).
git flow bugfix start discount-validation
git flow bugfix finish discount-validation

# Lanzamiento desde develop.
git flow release start 1.0.0
git flow release list
git flow release finish -m "Version estable 1.0.0" 1.0.0

# Corrección urgente desde main.
git flow hotfix start 1.0.1
git flow hotfix list
git flow hotfix finish -m "Correccion 1.0.1" 1.0.1

# Mantenimiento de una versión anterior.
git flow support start 0.1.x v0.1.0
git flow support list
git tag -a v0.1.1 -m "Version de mantenimiento 0.1.1"
```

Realizar los cambios, pruebas y commits necesarios
entre las operaciones start y finish.

### Origen y destino de ramas

| Rama | Origen | Destino |
|---|---|---|
| feature/ | develop | develop |
| bugfix/ | develop | develop |
| release/ | develop | main y develop |
| hotfix/ | main | main y develop |
| support/ | Versión anterior | Independiente |

### Conceptos importantes

- Merge commit: integración con múltiples padres.
- Fast-forward: avance de una referencia sin merge commit.
- Back-merge: reincorporación de cambios a desarrollo.
- Backport: adaptación de una corrección a una versión antigua.
- MAJOR.MINOR.PATCH: formato de versionado semántico.
- CHANGELOG.md: historial de cambios por versión.
- Una rama support no requiere un ciclo finish.
- Finalizar una rama no implica desplegar ni publicar.

### Verificaciones

```bash
git branch -vv
git tag -n
git tree
git status
git fsck --full
git show main:VERSION
git show develop:VERSION
git diff --exit-code main develop
git merge-base --is-ancestor main develop
git rev-list --all --count
python3 -m unittest -v
```

### Resultados de la práctica

Repositorio local: Hello_GitFlow.

- GitFlow 1.12.3 AVH Edition.
- Doce commits y cuatro etiquetas anotadas.
- Tres ramas permanentes.
- Main y develop: versión 1.0.1, dieciséis pruebas.
- Support/0.1.x: versión 0.1.1, ocho pruebas.
- Cuarenta ejecuciones de pruebas aprobadas en auditoría.
- Feature integrada mediante merge commit.
- Bugfix integrado mediante fast-forward.
- Release y hotfix integrados con back-merge.
- Support independiente mediante backport manual.
- Sin ramas temporales pendientes.
- Sin remoto configurado.
- Working tree limpio.

Clase práctica completada el 16/12/2026.

---

## Clase 50 — git cherry-pick y git rebase

### Cherry-pick

Aplicar cambios de commits específicos sobre la rama actual.

```bash
git cherry-pick HASH
git cherry-pick -x HASH
git cherry-pick --no-commit HASH
git cherry-pick --edit HASH
git cherry-pick --continue
git cherry-pick --abort
git cherry-pick --skip
```

- -x registra el commit original en el mensaje.
- --no-commit aplica cambios sin crear el commit.
- --edit permite editar el mensaje.
- Cherry-pick no dispone de opción -i.
- Normalmente genera un nuevo hash.
- Útil para correcciones selectivas y backports.

### Rebase

Reaplicar commits sobre una nueva base.

```bash
git switch feature/orders
git rebase main
git rebase -i main
git rebase --continue
git rebase --abort
git rebase --skip
```

- Puede generar nuevos hashes.
- No modifica la rama utilizada como base.
- Evitar reescribir historiales compartidos.
- Rebase interactivo: contenido conceptual, no ejecutado.

### Conflictos

```bash
git status
git ls-files -u
git add config.py
```

Resolver el contenido antes de ejecutar git add.
Continuar o cancelar con el comando correspondiente.

### Verificaciones

```bash
git log --graph --decorate --all --oneline
git rev-parse HEAD
git merge-base --is-ancestor main feature/orders
git branch -v
git rev-list --all --count
git fsck --full
git status --short --branch
```

### Resultados reales

Repositorio local: Hello_Git_Advanced.

- Cherry-pick: 3b1c0a3 a 46d492a.
- Rebase: 3099bd3 a e9d7974.
- Main: 7f84c2b.
- Develop: 3b1c0a3.
- Feature/orders: e9d7974.
- Seis commits alcanzables y tres ramas permanentes.
- Diez validaciones funcionales aprobadas.
- Conflictos provocados, cancelados y resueltos.
- Ramas temporales eliminadas.
- Sin remoto y con working tree limpio.

Clase completada el 16/12/2026.

---

## Clase 51 — GitHub Pages y Actions

### GitHub Pages

- Alojamiento de sitios web estáticos.
- Compatible con HTML, CSS, JavaScript y Jekyll.
- Sitio de usuario: usuario.github.io.
- Sitio de proyecto: usuario.github.io/repositorio/.
- Configuración: Settings > Pages.
- Admite dominios personalizados.
- Publicación desde una rama o mediante GitHub Actions.
- No ejecuta servidores Django, Flask o FastAPI.

### GitHub Actions

Automatización de tareas mediante workflows YAML.

Ubicación: .github/workflows/

- Workflow: flujo de trabajo.
- Event: evento desencadenante.
- Job: conjunto de pasos.
- Step: tarea individual.
- Runner: entorno de ejecución.
- Action: componente reutilizable.

Eventos habituales:

- push.
- pull_request.
- workflow_dispatch.
- schedule.

### CI/CD

- CI: integración continua y validaciones automatizadas.
- Continuous Delivery: preparación continua para publicar.
- Continuous Deployment: despliegue continuo automatizado.

### Aplicaciones profesionales

- Pruebas automatizadas de Python y Django.
- Validaciones de código.
- Automatización de despliegues.
- Publicación de documentación y portfolios.

Clase teórica completada el 16/12/2026.
Sin prácticas adicionales.

---

## Clase 52 — Test de conocimientos: Extra

### Repaso del módulo 04

| Concepto | Utilidad |
|---|---|
| Markdown | Documentación de proyectos |
| GUI | Gestión visual de repositorios |
| Gitflow | Organización de ramas y versiones |
| Cherry-pick | Aplicación selectiva de commits |
| Rebase | Reaplicación de commits sobre otra base |
| Rebase interactivo | Edición y reorganización del historial |
| GitHub Pages | Publicación de sitios estáticos |
| GitHub Actions | Automatización mediante workflows |

### Comandos de referencia

```bash
git cherry-pick HASH
git rebase main
git rebase -i HEAD~3
```

Evitar reescribir historiales compartidos sin coordinación.

### Resultado oficial

- Fecha: 16/12/2026.
- Respuestas correctas: 10/10.
- Puntuación: 100 %.
- Mínimo de aprobación: 80 %.
- Estado: Aprobado.
- Evaluaciones acumuladas: 5/5.
- Respuestas correctas acumuladas: 50/50.

Módulo 04 finalizado: 8/8 clases (100 %).
Progreso general: 52/64 clases (81,25 %).

Próximo módulo: 05 — GitHub Actions.

---

## Clase 53 — Introducción a GitHub Actions

### Conceptos esenciales

- Workflow: flujo de trabajo automatizado.
- Event: evento desencadenante.
- Job: conjunto de pasos.
- Step: paso individual.
- Runner: entorno de ejecución.
- Action: componente reutilizable.
- YAML: formato de configuración.

Ubicación de los workflows:

```text
.github/workflows/
```

### Eventos

- push: subida de cambios.
- pull_request: propuesta de integración.
- workflow_dispatch: ejecución manual.
- schedule: ejecución programada.

### Programación mediante cron

```yaml
on:
  schedule:
    - cron: '0 0 * * *'
```

Programa una ejecución diaria a las 00:00 UTC.

### Ejemplo real: Stats de MoureDev

- Runner: ubuntu-latest.
- Checkout: actions/checkout@v4.
- Python: actions/setup-python@v5.
- Versión de Python: 3.11.
- Script: python ./Roadmap/stats.py.
- Commit automático: git-auto-commit-action@v5.
- Permiso de escritura: contents: write.

El job está condicionado al repositorio original y la rama main.

### Aplicaciones profesionales

- Pruebas automatizadas.
- Validaciones de código.
- Integración continua.
- Construcción de imágenes Docker.
- Automatización de despliegues.

Clase introductoria completada el 16/12/2026.
Sin ejecución de workflows propios.

Progreso general: 53/64 clases (82,81 %).

---

## Clase 54 — Primeros pasos GitHub Actions

### Filosofía de uso

- Automatización de tareas del ciclo de vida del software.
- Aplicable a proyectos personales, open source y empresas.
- Reducción de tareas manuales y repetitivas.
- Validaciones automáticas e integración continua.

### Tipos de runners

| Runner | Administración |
|---|---|
| GitHub-hosted | Infraestructura administrada por GitHub. |
| Self-hosted | Infraestructura administrada por el usuario. |

Sistemas operativos habituales: Linux, Windows y macOS.

### Costes

- Repositorios públicos: runners estándar gratuitos.
- Repositorios privados: cuotas según el plan.
- Consumo adicional: posibles costes.
- Consultar las tarifas y condiciones oficiales vigentes.
- Evitar ejecuciones innecesarias.

### Aplicación profesional

Flujo conceptual de CI para Python Backend:

```text
Push / Pull Request
        |
        v
Configurar Python
        |
        v
Instalar dependencias
        |
        v
Validar codigo
        |
        v
Ejecutar tests
        |
        v
Resultado
```

Clase teórica completada el 16/12/2026.
Sin ejecución de workflows propios.

Progreso general: 54/64 clases (84,38 %).

---

## Clase 55 — Documentación GitHub Actions

### Implementación básica

Los workflows se almacenan en `.github/workflows/`
mediante archivos `.yml` o `.yaml`.

```yaml
name: GitHub Actions Demo

on: [push]

jobs:
  ejemplo:
    runs-on: ubuntu-latest
    steps:
      - name: Mostrar mensaje
        run: echo "Hola GitHub Actions"
```

Ejemplo conceptual no ejecutado durante la clase.

### Sintaxis de referencia

| Elemento | Función |
|---|---|
| name | Nombre del workflow. |
| on | Evento desencadenante. |
| jobs | Trabajos del workflow. |
| runs-on | Entorno de ejecución del job. |
| steps | Pasos del job. |
| run | Ejecuta comandos. |
| uses | Utiliza una action reutilizable. |

### Proceso de implementación

1. Crear el archivo YAML en `.github/workflows/`.
2. Configurar eventos, jobs, runners y steps.
3. Publicar los cambios en GitHub.
4. Consultar las ejecuciones desde Actions.
5. Revisar resultados y registros de ejecución.

### Documentación de referencia

- [Documentación oficial](https://docs.github.com/es/actions)
- [Inicio rápido](https://docs.github.com/es/actions/writing-workflows/quickstart)
- [Workflow de estadísticas de MoureDev](https://github.com/mouredev/roadmap-retos-programacion/blob/main/.github/workflows/stats.yml)

Clase teórica y demostrativa completada el 16/12/2026.
Sin ejecución de workflows propios.

Progreso del módulo: 3/7 clases (42,86 %).
Progreso general: 55/64 clases (85,94 %).

---

## Clase 56 — Creación de "actions"

### Flujo de creación

1. Crear un archivo YAML en `.github/workflows/`.
2. Definir eventos, jobs, runners y steps.
3. Guardar los cambios mediante un commit.
4. Consultar las ejecuciones desde Actions.

### Sintaxis complementaria

| Elemento | Función |
|---|---|
| if | Condición de ejecución. |
| uses | Action reutilizable. |
| with | Parámetros de una action. |
| run | Ejecución de comandos. |
| permissions | Permisos del token. |
| contents: write | Permiso de escritura de contenidos. |

### Workflow Stats de MoureDev

- Evento: schedule.
- Cron: `0 0 * * *` (00:00 UTC diariamente).
- Condición: repositorio original y rama main.
- Runner: ubuntu-latest.
- Checkout: actions/checkout@v4.
- Python: actions/setup-python@v5.
- Versión: Python 3.11.
- Comando: `python ./Roadmap/stats.py`.
- Commit y push: stefanzweifel/git-auto-commit-action@v5.

Workflow: flujo completo de automatización.
Action: componente reutilizable dentro de un step.

Clase teórica y demostrativa completada el 16/12/2026.
Sin creación ni ejecución de workflows propios.

Progreso del módulo: 4/7 clases (57,14 %).
Progreso general: 56/64 clases (87,50 %).

---

## Clase 57 — Uso de "actions"

### Actions reutilizables

| Action | Función |
|---|---|
| actions/checkout | Obtener el código del repositorio. |
| actions/setup-python | Configurar el entorno Python. |
| stefanzweifel/git-auto-commit-action | Commit y push automáticos. |

### Sintaxis de referencia

```yaml
steps:
  - uses: actions/checkout@v7

  - uses: actions/setup-python@v7
    with:
      python-version: '3.14'

  - run: python stats.py

  - uses: stefanzweifel/git-auto-commit-action@v7
    with:
      commit_message: "Actualizar estadísticas"
```

Ejemplo conceptual que requiere un script stats.py
y permisos de escritura para el commit automático.

### Permisos

```yaml
permissions:
  contents: write
```

Conceder únicamente los permisos necesarios.

### Flujo de utilización

Evento → Runner → Checkout → Setup Python →
Ejecución del script → Commit automático.

### Buenas prácticas

- Consultar la documentación de cada action.
- Revisar autor, mantenimiento y permisos.
- Utilizar referencias de versiones confiables.
- Fijar SHA completo para mayor reproducibilidad.
- Revisar los logs del workflow.

### Recursos

- [Actions de GitHub](https://github.com/actions)
- [Marketplace](https://github.com/marketplace?type=actions)
- [Checkout](https://github.com/actions/checkout)
- [Setup Python](https://github.com/actions/setup-python)
- [Auto Commit](https://github.com/stefanzweifel/git-auto-commit-action)

Clase teórica y demostrativa completada el 16/12/2026.
Sin ejecución de workflows propios.

Progreso del módulo: 5/7 clases (71,43 %).
Progreso general: 57/64 clases (89,06 %).

## Clase 58 — Ejecución de GitHub Actions

### Ciclo de ejecución

```text
Evento -> Workflow -> Runner -> Jobs -> Steps -> Resultado
```

- Queued: esperando ejecución.
- In progress: ejecución en curso.
- Success: ejecución exitosa.
- Failure: ejecución con errores.
- Cancelled: ejecución cancelada.
- Skipped: ejecución omitida.

### Supervisión

Desde la pestaña Actions:

- Summary: resumen de la ejecución.
- Jobs: trabajos y pasos.
- Logs: salida de comandos y diagnóstico.
- Usage: tiempo de ejecución y tiempo facturable.
- Workflow file: configuración YAML.
- Re-run all jobs: repetir los trabajos.

### Ejemplo Stats de MoureDev

```bash
python ./Roadmap/stats.py
```

El workflow configura Python, ejecuta el script,
actualiza `Roadmap/stats.json` y publica los cambios
mediante un commit automático.

### Conceptos importantes

- Los steps de un job se ejecutan secuencialmente.
- Los logs permiten localizar errores.
- Los runners alojados por GitHub no dependen
  de nuestra computadora local.
- Los archivos generados no se conservan
  automáticamente en el repositorio.
- Los cambios persistentes requieren un mecanismo
  de almacenamiento o publicación.
- Un workflow exitoso no garantiza por sí solo
  que toda la aplicación funcione correctamente.
- GitHub Actions permite automatizar tests,
  validaciones y tareas de CI/CD.

Demostración analizada; no se ejecutó un workflow propio.


---

## Clase 59 — Test de conocimientos: GitHub Actions

| Concepto | Función |
|---|---|
| schedule | Ejecución programada. |
| runs-on | Selección del runner. |
| actions/checkout | Obtener el código. |
| actions/setup-python | Configurar Python. |
| python-version | Seleccionar versión de Python. |
| .github/workflows/ | Ubicación de workflows. |
| Marketplace | Actions reutilizables. |
| contents: write | Permiso de escritura. |
| if | Condición de ejecución. |
| commit_message | Mensaje de commit automático. |

Resultado: 10/10 (100 %).

Módulo 05 finalizado: 7/7 clases.
Tests acumulados: 60/60.

---

## Clase 60 — Otros comandos

| Comando | Función |
|---|---|
| `git blame archivo.py` | Investigar el origen de cada línea. |
| `git revert HASH` | Revertir cambios mediante un nuevo commit. |
| `git archive --format=zip --output=proyecto.zip HEAD` | Exportar archivos versionados. |
| `git clean -nd` | Previsualizar eliminaciones. |
| `git clean -fd` | Eliminar archivos y directorios no rastreados. |
| `git diff --staged` | Revisar cambios preparados. |
| `git diff --cached` | Equivalente a --staged. |
| `git log --follow -- archivo.py` | Historial de un archivo. |
| `git show HEAD~1:archivo.py` | Consultar una versión anterior. |
| `git log --grep="texto"` | Buscar mensajes de commits. |
| `git shortlog -sn HEAD` | Resumir commits por autor. |
| `git bisect` | Localizar el commit que introdujo un error. |
| `git restore` | Restaurar archivos o el índice. |
| `git submodule` | Gestionar repositorios vinculados. |
| `git commit --amend` | Modificar el último commit. |

### Git bisect

```bash
git bisect start
git bisect bad
git bisect good HASH
git bisect good
git bisect bad
git bisect reset
```

Marcar cada revisión según el resultado de las pruebas.

### Precauciones

- Simular git clean antes de eliminar archivos.
- Preferir revert para deshacer cambios compartidos.
- Evitar reescribir historiales publicados sin coordinación.
- No confundir archivos ignorados con archivos no rastreados.

Comandos estudiados como referencia, no ejecutados en esta clase.

---

## Clase 61 — Buenas prácticas

- Repositorios organizados y documentados.
- Ramas para funcionalidades y correcciones.
- Commits atómicos y mensajes descriptivos.
- Historial comprensible.
- Tags para versiones.
- Revisión de código y resolución cuidadosa de conflictos.
- Push regular y copias de seguridad.
- README y licencias apropiadas.
- Pull Requests, Issues, labels y milestones.
- Colaboración y aprendizaje continuo.
- Protección de credenciales.
- Pruebas automatizadas y CI/CD.

### Revisión previa al commit

```bash
git status
git diff
git diff --cached
git diff --cached --check
```

---

## Clase 62 — Despedida

Cierre formativo y continuidad del aprendizaje.
Sin comandos nuevos.

---

## Clase 63 — Examen final

- Resultado oficial: 93 %.
- Respuestas correctas: 28/30.
- Respuestas incorrectas: 2.
- Estado: Aprobado.

### Refuerzo

```bash
git config --global init.defaultBranch main
git init -b main
git branch -m main
ssh -T git@github.com
```

Diferenciar la configuración de la rama inicial, la
inicialización de un repositorio y el renombramiento de ramas.

SSH autentica mediante claves criptográficas y permite
establecer conexiones seguras con GitHub.

---

## Clase 64 — Encuesta

Actividad de cierre sin comandos técnicos nuevos.

---

## Cierre definitivo del curso

- Inicio: 10/12/2026.
- Finalización: 16/12/2026.
- Clases: 64/64 (100 %).
- Módulos: 6/6 (100 %).
- Tests por módulo: 60/60 (100 %).
- Examen final: 28/30 (93 % oficial).
- Evaluaciones aprobadas: 7/7.
- Respuestas correctas acumuladas: 88/90.
- Rendimiento acumulado: 97,78 %.
- Certificación oficial obtenida.

[Certificado oficial](Certificado/Certificado_Git_GitHub_MoureDev.pdf)
