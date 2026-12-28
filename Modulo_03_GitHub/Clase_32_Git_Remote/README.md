# <img src="./cabecera-curso.svg" width="100%" alt="Clase 32 — &quot;git remote&quot;">

<img src="./descripcion-1.svg" width="100%" alt="Gestión de repositorios remotos y consulta de sus nombres y direcciones con git remote.">

- Módulo: 03 — GitHub.
- Fecha: 15/12/2026.
- Estado: Completada.
- Profesor: Brais Moure.
- Plataforma: MoureDev Campus.

## Objetivos de aprendizaje

- Vincular un repositorio local con un repositorio remoto.
- Comprender el significado de origin.
- Configurar un remoto mediante SSH.
- Publicar una rama local existente.
- Establecer una rama de seguimiento mediante upstream.
- Identificar errores de configuración y autenticación.

## 1. Contenido oficial

### Repositorio remoto

Un repositorio remoto es un repositorio Git accesible mediante
una dirección configurada, normalmente alojado en un servidor
como GitHub.

Git permite mantener un historial local y compartirlo con
otros desarrolladores mediante repositorios remotos.

Crear un repositorio en GitHub no vincula automáticamente
un repositorio local existente.

### git remote

El comando git remote permite gestionar las referencias
a repositorios remotos.

Sintaxis oficial:

```bash
git remote add origin git@github.com:<usuario_github>/<nombre_repositorio>.git
```

| Elemento | Función |
|---|---|
| git remote | Gestionar remotos |
| add | Añadir un remoto |
| origin | Nombre asignado al remoto |
| git@github.com | Dirección SSH del servidor |
| usuario_github | Propietario del repositorio |
| nombre_repositorio.git | Repositorio de destino |

### origin

Origin es el nombre convencional de un repositorio remoto.

No es una palabra reservada ni representa una rama.
Un repositorio puede tener varios remotos con nombres distintos.

Añadir origin registra su dirección en la configuración local,
pero no transfiere archivos ni commits.

### git push

Permite enviar commits y actualizar referencias en un
repositorio remoto.

```bash
git push -u origin main
```

| Elemento | Función |
|---|---|
| git push | Publicar commits y referencias |
| -u | Establecer upstream |
| origin | Remoto de destino |
| main | Rama que se desea publicar |

El parámetro -u equivale a --set-upstream.

```bash
git push --set-upstream origin main
```

Ambos comandos son equivalentes.

El contenido oficial introduce git push en esta clase.
Su estudio detallado se realizará posteriormente.

## 2. Explicaciones complementarias

### Remoto y upstream

Son conceptos relacionados, pero diferentes.

| Concepto | Significado |
|---|---|
| origin | Nombre del repositorio remoto |
| main | Rama local |
| origin/main | Referencia local de seguimiento remoto |
| upstream | Rama asociada para operaciones de seguimiento |

Configurar origin no establece automáticamente el upstream.

El parámetro -u permite asociar la rama local main con
origin/main después de un push exitoso.

Normalmente se utiliza al publicar una rama por primera vez,
aunque también puede utilizarse posteriormente.

### Qué se publica

Git push transfiere los objetos necesarios para actualizar
las referencias remotas solicitadas.

Al publicar main se conserva su historial alcanzable,
incluidos los commits de ramas previamente reintegradas.

No se publican automáticamente:

- Cambios locales sin commit.
- Archivos sin seguimiento.
- Todas las ramas locales.
- Todas las etiquetas Git.

### Consultar remotos

```bash
git remote -v
```

Muestra los nombres de los remotos y sus direcciones
para fetch y push.

### Consultar upstream

```bash
git branch -vv
```

Permite visualizar las ramas locales, sus commits
y las ramas de seguimiento configuradas.

### Referencias del historial

- HEAD: referencia a la posición actual.
- main: rama local.
- origin/main: último estado conocido localmente de main
  en el remoto origin.

La referencia origin/main no constituye por sí sola
una consulta en tiempo real al servidor.

## 3. Demostración del video

MoureDev accedió a su repositorio local Hello Git,
consultó el historial y añadió un remoto mediante SSH.

```bash
code .
git tree
git remote add origin git@github.com:braismoure/hello-git.git
git status
git log
git push
git push -u origin main
```

También mostró dos incidencias:

1. Ausencia de upstream en la rama main.
2. Autenticación SSH mediante una cuenta sin permisos
   sobre el repositorio de destino.

La identidad SSH se comprobó mediante:

```bash
ssh -T git@github.com
```

El profesor cargó la identidad correspondiente mediante
ssh-add y una opción específica de macOS.

Después realizó correctamente el push y comprobó
la aparición del proyecto local en GitHub.

## 4. Práctica realizada

### Entorno

- Windows 11.
- Ubuntu WSL.
- Warp.
- GNU Bash 5.3.9.
- Git 2.53.0.
- GitHub CLI 2.46.0.
- Usuario GitHub: Metreburns666.

### Repositorio local

```bash
cd /home/metre/Development/Hello_Git

git status
git remote -v
git branch -vv
git tree
git rev-list --count HEAD
git tag
```

Estado inicial:

- Rama main.
- Commit ec2f25f — Login v2.
- Doce commits.
- Cinco archivos versionados.
- Etiqueta local cuarto_commit.
- Sin remotos configurados.

### Limpieza del repositorio

Se detectó un archivo sin seguimiento llamado main.

Mediante ls, file y stat se comprobó que era un archivo
regular vacío de cero bytes.

Se eliminó exclusivamente ese archivo, conservando
la rama main y todo el historial.

La causa exacta de su creación no fue determinada.

### Autenticación SSH

```bash
ssh-add -l
ssh -T git@github.com
```

Se comprobó que la identidad Ed25519 configurada
durante la Clase 30 estaba cargada.

GitHub confirmó la autenticación de Metreburns666.

No fue necesario generar claves ni modificar la
configuración SSH existente.

### Creación del repositorio remoto

Se intentó crear un repositorio privado vacío desde
la interfaz web de GitHub.

La interfaz devolvió:

    Repository creation failed.

No se pudo determinar la causa exacta.

Se verificó que el repositorio no existía y se utilizó
GitHub CLI como alternativa:

```bash
gh repo create Metreburns666/Hello_Git \
    --private \
    --description "Repositorio de prácticas del curso Git y GitHub desde cero de MoureDev Campus."
```

Se comprobó su creación mediante:

```bash
gh repo view Metreburns666/Hello_Git \
    --json name,visibility,url,isEmpty,sshUrl
```

Resultado:

- Nombre: Hello_Git.
- Visibilidad: PRIVATE.
- Repositorio inicialmente vacío.
- Sin README, licencia ni gitignore iniciales.

Repositorio:

https://github.com/Metreburns666/Hello_Git

### Configuración de origin

```bash
git remote add origin git@github.com:Metreburns666/Hello_Git.git
git remote -v
git status
git branch -vv
git tree
```

Resultado:

```text
origin  git@github.com:Metreburns666/Hello_Git.git (fetch)
origin  git@github.com:Metreburns666/Hello_Git.git (push)
```

El historial permaneció intacto y el working tree limpio.

### Reproducción del error de upstream

```bash
git push
```

Resultado:

```text
fatal: The current branch main has no upstream branch.
```

El remoto existía, pero la rama local todavía no tenía
configurado su seguimiento.

### Primer push mediante SSH

```bash
git push -u origin main
```

Resultado:

```text
* [new branch] main -> main
branch 'main' set up to track 'origin/main'.
```

Se transfirieron 35 objetos Git y se publicó el historial
de doce commits alcanzables desde main.

### Verificación final

```bash
git status
git branch -vv
git tree

gh repo view Metreburns666/Hello_Git \
    --json name,isEmpty,defaultBranchRef,visibility

git rev-parse HEAD
git rev-parse origin/main
git ls-remote origin refs/heads/main
```

Las tres comprobaciones de commits coincidieron:

```text
ec2f25f456e540810c7d6ecc4594882eb1f3af80
```

Estado final:

```text
* main ec2f25f [origin/main] Login v2
```

El working tree quedó limpio y main sincronizada
con origin/main.

## 5. Comprobación visual en GitHub

La interfaz de GitHub confirmó:

- Repositorio privado.
- Doce commits.
- Una rama: main.
- Cero etiquetas remotas.
- Cinco archivos versionados.

```text
Hello_Git/
├── .gitignore
├── hellogit.py
├── hellogit2.py
├── hellogit3.py
└── login.py
```

La etiqueta cuarto_commit permaneció local.

La rama login no reapareció, pero sus commits
reintegrados se conservaron en el historial.

No se añadió un README ni se generaron nuevos commits
en el repositorio de prácticas.

## 6. Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| No upstream branch | Rama sin seguimiento | git push -u origin main |
| Permission denied | Identidad sin permisos suficientes | Comprobar autenticación y permisos |
| Remote origin already exists | El nombre del remoto ya está registrado | Consultar git remote -v antes de modificar |
| Repository creation failed | Fallo de creación en la interfaz; causa no determinada | Verificar existencia y utilizar GitHub CLI |

El error de permisos SSH fue demostrado en el video,
pero no ocurrió durante nuestra práctica.

El error de remoto duplicado es una explicación
complementaria, no una incidencia experimentada.

## 7. Buenas prácticas

- Verificar el repositorio antes de configurar remotos.
- Comprobar la URL y el propietario del destino.
- Utilizar un remoto vacío cuando corresponda conservar
  un historial local existente.
- No publicar archivos accidentales ni credenciales.
- Comprobar la identidad SSH antes de operar.
- Diferenciar origin de origin/main.
- Verificar el upstream y los hashes después del push.
- Mantener separados los repositorios de prácticas,
  documentación y perfil personal.

## 8. Preguntas de repaso

### ¿Qué hace git remote add origin?

Registra una referencia remota llamada origin
asociada a una dirección.

### ¿Añadir origin publica automáticamente el código?

No. Es necesario realizar una operación de publicación.

### ¿Qué significa -u?

Es la abreviatura de --set-upstream y configura
la rama de seguimiento.

### ¿Por qué falló nuestro primer git push?

Porque main no tenía un upstream configurado.

### ¿Qué diferencia existe entre origin y origin/main?

Origin identifica el remoto. Origin/main es una
referencia local de seguimiento de su rama main.

### ¿Se conservó el historial original?

Sí. GitHub recibió los doce commits alcanzables
desde main.

### ¿Por qué GitHub muestra cero etiquetas?

Porque nuestro push publicó main, pero no publicó
la etiqueta local cuarto_commit.

### ¿Por qué no generamos nuevas claves SSH?

Porque la identidad configurada en la Clase 30
seguía disponible y funcionaba correctamente.

## 9. Registro técnico

- Repositorio: Metreburns666/Hello_Git.
- Visibilidad: privada.
- Protocolo: SSH.
- Remoto: origin.
- Rama local: main.
- Upstream: origin/main.
- Commits: 12.
- Archivos versionados: 5.
- Objetos transferidos: 35.
- Etiquetas locales: 1.
- Etiquetas remotas: 0.
- Working tree: limpio.
- Sincronización: verificada.
- Commit final: ec2f25f — Login v2.
- No se modificaron los remotos de otros repositorios.

## 10. Progreso

- Clase 32: completada.
- Módulo 03: 7/19 (36,84 %).
- Curso: 32/64 (50 %).
- Clases restantes del curso: 32.

Próxima clase: 33 — Subida de un proyecto a GitHub.

## Recursos

- [Curso oficial](https://campus.mouredev.pro/courses/git-github-desde-cero)
- [Repositorio oficial](https://github.com/mouredev/hello-git)
- [Git remote](https://git-scm.com/docs/git-remote)
- [Git push](https://git-scm.com/docs/git-push)
- [Repositorio de prácticas](https://github.com/Metreburns666/Hello_Git)
