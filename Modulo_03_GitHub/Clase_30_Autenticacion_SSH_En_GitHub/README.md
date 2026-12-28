# <img src="./cabecera-curso.svg" width="100%" alt="Clase 30 — Autenticación SSH en GitHub">

- Módulo: 03 — GitHub.
- Fecha: 15/12/2026.
- Profesor: Brais Moure.
- Estado: Completada.
- Modalidad: Teórica y práctica.

## Objetivos

- Comprender la autenticación mediante SSH.
- Diferenciar claves públicas y privadas.
- Generar un par de claves Ed25519.
- Proteger la clave privada mediante passphrase.
- Configurar el agente SSH.
- Registrar la clave pública en GitHub.
- Verificar la identidad del servidor.
- Comprobar la autenticación SSH.
- Conservar la configuración HTTPS existente.

<a name="1-qué-es-ssh"></a>
<img src="./descripcion-1.svg" width="100%" alt="1. ¿Qué es SSH? · SSH significa Secure Shell. Es un protocolo que permite establecer comunicaciones cifradas y autenticadas entre equipos. GitHub permite utilizar SSH para autenticar operaciones de Git realizadas sobre repositorios remotos. SSH no reemplaza a Git ni a GitHub. Constituye un mecanismo alternativo de conexión y autenticación.">

<!-- Fuente de la tarjeta
## 1. ¿Qué es SSH?

SSH significa Secure Shell.

Es un protocolo que permite establecer comunicaciones
cifradas y autenticadas entre equipos.

GitHub permite utilizar SSH para autenticar operaciones
de Git realizadas sobre repositorios remotos.

SSH no reemplaza a Git ni a GitHub. Constituye un
mecanismo alternativo de conexión y autenticación.
-->

## 2. HTTPS y SSH

| Característica | HTTPS | SSH |
|---|---|---|
| Transporte | HTTPS | SSH |
| Autenticación | Token o gestor de credenciales | Claves criptográficas |
| Cifrado | Sí | Sí |
| Configuración inicial | Credenciales | Par de claves |
| Operaciones Git | Clone, fetch, pull y push | Clone, fetch, pull y push |

Ejemplos de direcciones:

```text
https://github.com/USUARIO/REPOSITORIO.git
git@github.com:USUARIO/REPOSITORIO.git
```

Ambos protocolos pueden coexistir.

Registrar una clave SSH no modifica automáticamente
las URLs de los repositorios existentes.

## 3. Criptografía asimétrica

SSH permite autenticarse utilizando un par de claves
criptográficas relacionadas.

### Clave privada

- Permanece en el equipo local.
- Permite realizar operaciones de firma criptográfica.
- Nunca debe compartirse.
- Puede protegerse mediante una passphrase.

### Clave pública

- Puede compartirse con el servidor.
- Permite verificar firmas realizadas con la clave privada.
- Se registra en la cuenta de GitHub.
- No permite reconstruir de forma práctica la clave privada.

La autenticación demuestra la posesión de la clave
privada sin necesidad de transmitirla al servidor.

## 4. Diagnóstico preventivo

Práctica complementaria realizada antes de generar claves.

Se comprobó el entorno Ubuntu WSL:

```bash
whoami
echo "$HOME"
gh auth status
gh config get git_protocol
ssh-add -l
git remote -v
git status --short
git log -1 --oneline
```

También se comprobó la existencia del directorio SSH:

```bash
if [ -d "$HOME/.ssh" ]; then
    find "$HOME/.ssh" -maxdepth 1 -type f \
        -printf '%f\n' | sort
else
    echo "No existe el directorio ~/.ssh"
fi
```

Resultados iniciales:

- GitHub CLI autenticado mediante HTTPS.
- Repositorio documental utilizando HTTPS.
- Directorio SSH inexistente en Ubuntu WSL.
- Agente SSH no accesible inicialmente.
- Repositorio documental limpio.

### Diagnóstico de Windows

Desde PowerShell se comprobó:

```powershell
$HOME

Get-ChildItem "$HOME\.ssh" -Force |
    Select-Object Name, Length, LastWriteTime

Get-Service ssh-agent -ErrorAction SilentlyContinue
```

Se encontraron archivos SSH preexistentes en Windows:

- id_ed25519.
- id_ed25519.pub.
- known_hosts.
- known_hosts.old.

El servicio ssh-agent de Windows estaba detenido.

Se decidió conservar estos archivos y mantener
independientes los entornos Windows y Ubuntu WSL.

No se verificó el propósito original de las claves
antiguas ni se modificaron.

## 5. Generación de claves SSH

Comando practicado, con el correo sustituido por un
marcador para preservar información personal:

```bash
ssh-keygen -t ed25519 -C "correo@example.com"
```

| Elemento | Función |
|---|---|
| ssh-keygen | Generar claves SSH |
| -t | Seleccionar el algoritmo |
| ed25519 | Algoritmo criptográfico |
| -C | Agregar un comentario identificativo |

Se utilizó la ubicación predeterminada de Ubuntu:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

El directorio se creó automáticamente.

Se estableció una passphrase para proteger la clave
privada.

La passphrase no es la contraseña de GitHub.

Nunca se deben sobrescribir claves existentes sin
comprobar previamente su propósito.

## 6. Fingerprint y randomart

Fingerprint:

Huella digital que permite identificar una clave
criptográfica mediante una representación compacta.

Randomart:

Representación visual de la huella digital mediante
caracteres ASCII.

Ninguno permite autenticarse utilizando la clave
privada únicamente a partir de esa representación.

Comando de verificación:

```bash
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

La huella obtenida coincidió con la mostrada durante
la generación de la clave.

## 7. Permisos de archivos

Comandos ejecutados:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
```

| Elemento | Permisos | Octal |
|---|---|---|
| Directorio .ssh | drwx------ | 700 |
| Clave privada | -rw------- | 600 |
| Clave pública | -rw-r--r-- | 644 |

La clave privada únicamente puede ser leída y
modificada por su propietario.

No fue necesario modificar permisos mediante chmod.

## 8. Agente SSH

El ssh-agent es un proceso que administra identidades
SSH y permite realizar operaciones criptográficas
sin introducir repetidamente la passphrase.

Inicio del agente:

```bash
eval "$(ssh-agent -s)"
```

- ssh-agent: inicia el agente.
- -s: genera instrucciones compatibles con Bash.
- Sustitución de comandos: captura la salida.
- eval: aplica las instrucciones a la sesión actual.

Agregar la clave privada:

```bash
ssh-add ~/.ssh/id_ed25519
```

Se introdujo la passphrase y la identidad se cargó
correctamente.

Verificar identidades:

```bash
ssh-add -l
```

La huella digital coincidió con la clave generada.

El agente no garantiza disponibilidad automática
en todas las nuevas sesiones de terminal.

No se modificó el archivo .bashrc ni se automatizó
el inicio del agente.

## 9. Diferencias entre macOS y Linux

El profesor utiliza macOS.

Durante el video se mostró la creación del archivo:

```bash
touch ~/.ssh/config
```

Este archivo permite personalizar el cliente SSH.

Directivas estudiadas:

| Directiva | Función |
|---|---|
| Host | Seleccionar servidores |
| AddKeysToAgent | Agregar identidades al agente |
| IdentityFile | Especificar una clave privada |
| UseKeychain | Integración con el llavero de macOS |

Comando mostrado en macOS:

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

Comando ejecutado en Ubuntu:

```bash
ssh-add ~/.ssh/id_ed25519
```

No se utilizaron las opciones específicas de Apple.

Ejemplo complementario de configuración Linux,
no ejecutado:

```ssh-config
Host github.com
    AddKeysToAgent yes
    IdentityFile ~/.ssh/id_ed25519
```

No fue necesario crear el archivo config porque
se utilizó una identidad con nombre predeterminado
y se cargó manualmente en el agente.

## 10. Registrar la clave pública en GitHub

Procedimiento:

1. Acceder a GitHub.
2. Abrir Settings.
3. Seleccionar SSH and GPG keys.
4. Comprobar las claves existentes.
5. Seleccionar New SSH key.
6. Introducir un título descriptivo.
7. Seleccionar Authentication Key.
8. Pegar el contenido completo de la clave pública.
9. Confirmar mediante Add SSH key.

Para consultar la clave pública:

```bash
cat ~/.ssh/id_ed25519.pub
```

Alternativa complementaria para copiarla desde WSL
al portapapeles de Windows:

```bash
clip.exe < ~/.ssh/id_ed25519.pub
```

La clave registrada se identificó mediante el título
Ubuntu WSL - PC Personal.

La incorporación fue exitosa.

No se registró ninguna clave de firma de commits.

## 11. Verificación de la conexión

Comando ejecutado:

```bash
ssh -T git@github.com
```

- ssh: cliente SSH.
- -T: deshabilita la asignación de una pseudoterminal.
- git: usuario SSH utilizado por GitHub.
- github.com: servidor remoto.

En el primer intento, realizado durante el diagnóstico,
se canceló la conexión mediante Ctrl+C.

Después de registrar la clave pública, se realizó
nuevamente la conexión.

SSH presentó la huella digital del servidor.

La identidad se comparó con la referencia oficial
de GitHub y posteriormente se aceptó mediante yes.

Resultado de autenticación, con usuario anonimizado:

```text
Hi USUARIO! You've successfully authenticated,
but GitHub does not provide shell access.
```

GitHub reconoció correctamente la identidad.

El mensaje sobre shell access indica que GitHub
no ofrece una terminal interactiva mediante esta
conexión.

No constituye un error de autenticación.

## 12. Archivo known_hosts

En la primera conexión aceptada se registró
la identidad del servidor en:

```text
~/.ssh/known_hosts
```

Este archivo almacena claves públicas de servidores
conocidos.

No contiene nuestra clave privada.

Se realizó una segunda conexión y GitHub respondió
directamente con el mensaje de autenticación exitosa.

No volvió a solicitar confirmación del servidor.

## 13. Verificación de identidad y seguridad

Existen dos verificaciones diferentes:

- El cliente verifica la identidad del servidor.
- El servidor verifica la identidad del cliente.

El mensaje inicial de autenticidad desconocida indica
que el cliente todavía no conoce la identidad del host.

Antes de aceptar un servidor nuevo se debe comprobar
su huella mediante una fuente confiable.

Esto ayuda a prevenir ataques de intermediario (MITM).

Si la identidad de un servidor conocido cambia,
debe investigarse antes de aceptar la nueva clave.

## 14. Códigos de salida y Warp

Contenido complementario.

Bash permite consultar el código de salida del
último comando mediante:

```bash
echo $?
```

GitHub documenta que su prueba de autenticación SSH
puede finalizar con código 1 aun cuando la
autenticación sea exitosa.

Warp puede resaltar comandos con códigos de salida
distintos de cero.

También existen mensajes de diagnóstico enviados
a stderr que no necesariamente representan errores.

No se confirmó cuál de estos mecanismos produjo
el resaltado observado en Warp.

La consulta del código de salida fue explicada,
pero no se recibió evidencia de su ejecución.

## 15. ¿Cuándo se utiliza SSH?

SSH puede utilizarse para operaciones remotas de Git:

- git clone.
- git fetch.
- git pull.
- git push.

El protocolo depende de la dirección remota utilizada.

Operaciones locales como git add, git commit y
git status no requieren autenticación remota.

No es obligatorio utilizar SSH si HTTPS ya funciona.

SSH constituye una alternativa útil para desarrollo,
administración de servidores y entornos DevOps.

La autorización en GitHub no concede automáticamente
acceso a otros servidores.

## 16. Resultado de la práctica

- Claves SSH Ed25519 generadas en Ubuntu WSL.
- Passphrase configurada.
- Permisos de archivos verificados.
- Identidad cargada en ssh-agent.
- Clave pública registrada en GitHub.
- Identidad del servidor reconocida.
- Autenticación SSH exitosa.
- Segunda conexión exitosa.
- Claves existentes de Windows conservadas.
- Configuración HTTPS mantenida.
- Remotos existentes sin cambios.

No se realizaron operaciones clone, pull o push
mediante SSH durante esta clase.

## 17. Decisiones técnicas

- Mantener HTTPS como método habitual.
- Conservar SSH como alternativa disponible.
- Separar las identidades de Windows y Ubuntu.
- No crear configuraciones SSH innecesarias.
- No automatizar el agente durante esta clase.
- No publicar credenciales ni huellas personales.

## Recursos oficiales

- [Acerca de SSH](https://docs.github.com/es/authentication/connecting-to-github-with-ssh/about-ssh)
- [Generar una clave SSH en Linux](https://docs.github.com/es/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux)
- [Agregar una clave SSH a GitHub](https://docs.github.com/es/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
- [Probar la conexión SSH](https://docs.github.com/es/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)
- [Huellas digitales oficiales de GitHub](https://docs.github.com/es/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)

## Cierre

Clase completada el 15/12/2026.

La configuración SSH se realizó correctamente sin
reemplazar la autenticación HTTPS existente.
