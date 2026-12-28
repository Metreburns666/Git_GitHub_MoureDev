# <img src="./cabecera-curso.svg" width="100%" alt="Clase 36 — &quot;git clone&quot;">

- Módulo: 03 — GitHub.
- Fecha: 15/12/2026.
- Estado: Completada.
- Plataforma: MoureDev Campus.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Aprender a clonar repositorios remotos mediante Git, conservando su historial y configuración remota.">

<!-- Fuente de la tarjeta
## Objetivo

Aprender a clonar repositorios remotos mediante Git,
conservando su historial y configuración remota.
-->

## ¿Qué es git clone?

Es el comando que permite crear una copia local de un
repositorio Git existente.

Una clonación estándar obtiene los archivos, el historial,
las etiquetas y las referencias a las ramas remotas.

Git crea automáticamente el directorio .git, configura
el remoto origin y establece el seguimiento de la rama
predeterminada.

No es necesario ejecutar git init ni git remote add origin.

## Sintaxis

```bash
git clone <URL>
```

### HTTPS

```bash
git clone https://github.com/usuario/repositorio.git
```

### SSH

```bash
git clone git@github.com:usuario/repositorio.git
```

El profesor recomienda utilizar SSH para trabajar habitualmente
con GitHub. Este protocolo utiliza claves criptográficas
para la autenticación.

Como aclaración complementaria, HTTPS sigue siendo un
protocolo válido y seguro.

## Obtener la URL desde GitHub

1. Ingresar al repositorio.
2. Presionar el botón Code.
3. Seleccionar SSH.
4. Copiar la URL.
5. Ejecutar git clone desde la terminal.

## Diferencias entre Clone y ZIP

| Característica | Clone | ZIP |
|---|---|---|
| Archivos | Sí | Sí |
| Historial | Sí | No |
| Directorio .git | Sí | No |
| Conexión remota | Sí | No |
| Referencias remotas | Sí | No |
| Actualización con git pull | Sí | No |

Git clone clona repositorios, no archivos individuales.

## Relación con otros comandos

- git init: inicializa un repositorio local.
- git clone: copia un repositorio existente.
- git fetch: descarga cambios sin integrarlos.
- git pull: descarga e integra cambios remotos.
- git push: publica cambios locales.

## Práctica realizada

Se creó una carpeta temporal para clonar Hello_Git
sin modificar el repositorio original.

```bash
cd /home/metre/Development
mkdir prueba_clone
cd prueba_clone
git clone git@github.com:Metreburns666/Hello_Git.git
ls
cd Hello_Git/
ls
pwd
```

Ruta del clon:

`/home/metre/Development/prueba_clone/Hello_Git`

### Resultado real

```text
Cloning into 'Hello_Git'...
remote: Enumerating objects: 38, done.
remote: Counting objects: 100% (38/38), done.
remote: Compressing objects: 100% (15/15), done.
Receiving objects: 100% (38/38), done.
remote: Total 38 (delta 11), reused 34 (delta 10), pack-reused 0 (from 0)
Resolving deltas: 100% (11/11), done.
```

Clonación mediante SSH exitosa.

## Verificación

```bash
git status
git remote -v
git branch -a
git log -5 --oneline
ls -la
```

Resultados comprobados:

- Rama activa: main.
- HEAD: 37f7afa.
- origin/main: 37f7afa.
- Working tree limpio.
- Remoto origin configurado mediante SSH.
- Directorio .git presente.
- Archivo .gitignore presente.

### Historial obtenido

```text
37f7afa Create README.md
ec2f25f Login v2
e459d17 Correccion conflicto
e77b021 Git 3 v3
c7fd92d Git 3 login
```

### Archivos obtenidos

- .git/
- .gitignore
- README.md
- hellogit.py
- hellogit2.py
- hellogit3.py
- login.py

## Comparación entre original y clon

| Elemento | Original | Clon |
|---|---|---|
| Rama | main | main |
| HEAD | cdeff1b | 37f7afa |
| origin/main | 37f7afa | 37f7afa |
| Commits pendientes de publicar | 2 | 0 |
| Working tree | Limpio | Limpio |

El clon obtiene el estado publicado en GitHub.
Los commits locales sin publicar no forman parte de esa copia.

## Limpieza de la práctica

```bash
cd /home/metre/Development
rm -rf -- /home/metre/Development/prueba_clone
ls
```

El comando rm -rf elimina permanentemente el directorio local.

Eliminar un clon no elimina el repositorio remoto ni
las demás copias locales independientes.

## Verificación del repositorio original

```bash
cd /home/metre/Development/Hello_Git
pwd
git status
git log -1 --oneline
git remote -v
```

Estado final comprobado:

- Rama main.
- HEAD cdeff1b.
- Dos commits locales pendientes de publicar.
- Working tree limpio.
- Autenticación SSH.
- Carpeta temporal eliminada.
- Repositorio original intacto.
- No se ejecutó git push.

## Conclusión

Git clone permite comenzar a trabajar con proyectos existentes
conservando su historial y conexión remota.

Es fundamental para trabajar con repositorios compartidos
y colaborar con otros desarrolladores.

## Próxima clase

Clase 37 — "git push".
