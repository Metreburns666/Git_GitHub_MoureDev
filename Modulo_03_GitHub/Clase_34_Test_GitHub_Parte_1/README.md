# <img src="./cabecera-curso.svg" width="100%" alt="Clase 34 — Test de conocimientos: GitHub (parte 1)">

## Información general

- Fecha: 15/12/2026.
- Módulo: 03 — GitHub.
- Tipo: Evaluación oficial.
- Estado: Completada.
- Plataforma: MoureDev Campus.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Evaluar los conocimientos adquiridos durante las clases 26 a 33: GitHub, repositorios locales y remotos, autenticación SSH, configuración de remotos y publicación de commits.">

<!-- Fuente de la tarjeta
## Objetivo

Evaluar los conocimientos adquiridos durante las clases 26 a 33:
GitHub, repositorios locales y remotos, autenticación SSH,
configuración de remotos y publicación de commits.
-->

## Resultado oficial

| Indicador | Resultado |
|---|---:|
| Preguntas totales | 10 |
| Respuestas correctas | 10 |
| Respuestas incorrectas | 0 |
| Calificación | 100 % |
| Mínimo requerido | 80 % |
| Estado | Aprobado |

Resultado confirmado mediante capturas de MoureDev Campus.

Las preguntas se transcriben de las capturas oficiales.
Las respuestas y explicaciones son reconstrucciones conceptuales
para estudiar, ya que las opciones originales no aparecen desplegadas.

## Preguntas, respuestas y fundamentos

### 1. ¿Cuál es la principal diferencia entre Git y GitHub?

**Respuesta conceptual:** Git es un sistema de control de versiones
distribuido, mientras que GitHub es una plataforma de alojamiento
de repositorios Git y colaboración.

Git permite registrar cambios, consultar el historial y gestionar
ramas de manera local, incluso sin conexión a Internet.

GitHub permite alojar repositorios remotamente, compartir código
y colaborar con otros desarrolladores.

Git no necesita GitHub para funcionar.

### 2. ¿Qué significa que un repositorio sea local?

**Respuesta conceptual:** Que está almacenado en nuestro propio equipo.

Un repositorio local permite realizar commits, crear ramas,
consultar el historial y trabajar sin conexión a Internet.

Los commits locales no se publican automáticamente.

### 3. ¿Qué significa que un repositorio sea remoto?

**Respuesta conceptual:** Que se encuentra en una ubicación externa
al repositorio local, normalmente en un servidor.

GitHub permite alojar repositorios remotos para compartir código
y sincronizar cambios entre diferentes equipos.

Un remoto también puede apuntar a otra ubicación del sistema
de archivos y no necesariamente a Internet.

### 4. ¿Cuál es el propósito de la autenticación SSH en GitHub?

**Respuesta conceptual:** Autenticar nuestra identidad de manera
segura mediante un par de claves criptográficas.

- La clave privada permanece en nuestro equipo.
- La clave pública se registra en GitHub.
- La clave privada nunca debe compartirse.

SSH permite establecer conexiones cifradas y autenticadas.

La autenticación no implica automáticamente autorización
sobre todos los repositorios.

### 5. ¿Cómo se agrega un repositorio remoto en Git?

    git remote add origin <URL>

El comando configura un remoto identificado mediante un nombre.

Origin es el nombre convencional, pero no obligatorio.

Agregar un remoto no descarga archivos, no publica commits
y no establece automáticamente una rama upstream.

### 6. ¿Qué hace el comando git push?

**Respuesta conceptual:** Envía los objetos necesarios al
repositorio remoto y solicita actualizar sus referencias.

    git push origin main

Los cambios sin commit no se publican mediante git push.

El servidor puede rechazar una actualización incompatible
con el historial remoto, como ocurrió durante la Clase 33.

### 7. ¿Cómo se verifica qué repositorios remotos están configurados en un proyecto?

    git remote -v

Muestra los nombres de los remotos configurados y sus URL
para las operaciones de fetch y push.

El comando consulta la configuración local y no verifica
por sí mismo la conectividad con el servidor.

### 8. ¿Qué pasa si no se configura un repositorio remoto antes de hacer git push?

**Respuesta conceptual:** Un git push sin argumentos adicionales
fallará si Git no dispone de un destino configurado.

Git necesita conocer el repositorio de destino.

También es posible proporcionar explícitamente una URL
al ejecutar git push.

### 9. ¿Qué comando permite eliminar un repositorio remoto configurado?

    git remote remove origin

También puede utilizarse:

    git remote rm origin

El comando elimina la configuración local del remoto
y sus referencias locales de seguimiento remoto.

No elimina el repositorio alojado en GitHub ni los archivos
del proyecto local.

### 10. ¿Qué ventaja tiene usar SSH sobre HTTPS para conectarse a GitHub?

**Respuesta conceptual:** SSH permite autenticarse mediante claves
criptográficas sin introducir un token de acceso personal
en cada operación.

HTTPS también proporciona conexiones cifradas y puede utilizar
gestores de credenciales.

La diferencia principal reside en el mecanismo de autenticación
y la comodidad del flujo de trabajo.

Una clave SSH protegida mediante passphrase puede requerir
desbloqueo, aunque un agente SSH facilita su reutilización.

## Comandos repasados

| Comando | Función |
|---|---|
| git remote add origin URL | Configurar un remoto |
| git remote -v | Consultar remotos y URL |
| git remote remove origin | Eliminar la configuración de un remoto |
| git remote rm origin | Forma abreviada de eliminar un remoto |
| git push origin main | Publicar commits de main |
| git push -u origin main | Publicar y configurar upstream |

Los comandos se incluyen como material de repaso.
No fueron ejecutados durante esta evaluación.

## Historial acumulado de evaluaciones

| Clase | Evaluación | Resultado |
|---|---|---:|
| 13 | Git (parte 1) | 10/10 |
| 25 | Git (parte 2) | 10/10 |
| 34 | GitHub (parte 1) | 10/10 |
| Total | Tres evaluaciones | 30/30 |

Porcentaje acumulado: 100 %.

## Estado del repositorio de prácticas

Se conserva el estado registrado durante la Clase 33.

| Referencia | Commit |
|---|---|
| HEAD / main | f860538 |
| origin/main | ec2f25f |
| main en GitHub | 37f7afa |

- Historiales divergentes.
- Push rechazado durante la Clase 33.
- Working tree limpio al finalizar la Clase 33.
- Sincronización pendiente intencionalmente.
- No se realizaron modificaciones durante el test.

## Progreso actualizado

- Curso: 34/64 clases (53,13 %).
- Clases restantes: 30.
- Módulos completados: 2/6.
- Módulo GitHub: 9/19 clases (47,37 %).
- Evaluaciones acumuladas: 30/30 (100 %).

## Próxima clase

Clase 35 — "git fetch" y "git pull".
