# <img src="./cabecera-curso.svg" width="100%" alt="Clase 28 — Repositorio personal">

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Comprender cómo personalizar el perfil de GitHub mediante un repositorio especial y un archivo README.md.">

<!-- Fuente de la tarjeta
## Objetivo

Comprender cómo personalizar el perfil de GitHub mediante
un repositorio especial y un archivo README.md.
-->

## Contenido oficial

El profesor realizó un recorrido por su perfil de GitHub,
mostrando sus diferentes secciones y explicando las bases
para personalizar nuestra presentación como desarrolladores.

### Secciones del perfil

| Sección | Finalidad |
|---|---|
| Overview | Información general y actividad |
| Repositories | Repositorios del usuario |
| Projects | Organización y seguimiento de proyectos |
| Packages | Gestión de paquetes de software |
| Stars | Repositorios destacados como favoritos |

### Repositorios

Un repositorio permite almacenar los archivos de un proyecto
y conservar el historial de cambios gestionado mediante Git.

La estructura habitual de su dirección es:

```text
https://github.com/usuario/repositorio
```

### Repositorio personal

GitHub permite mostrar un README personalizado en el perfil
mediante un repositorio especial.

Para ello debe cumplir los siguientes requisitos:

- Tener el mismo nombre que el usuario.
- Ser público.
- Contener un README.md en el directorio raíz.
- Tener contenido en dicho archivo.

En este caso:

- Usuario: `Metreburns666`.
- Repositorio: `Metreburns666/Metreburns666`.

### Archivo README.md

Es un archivo de documentación que permite presentar
información sobre un proyecto o un usuario.

GitHub interpreta su contenido y lo muestra con formato.

### Markdown

Markdown es un lenguaje de marcado ligero que permite
estructurar documentos utilizando caracteres de texto.

```markdown
# Título principal
## Subtítulo
### Encabezado de tercer nivel

**Negrita**

*Cursiva*

- Elemento de una lista

[Enlace](https://github.com)

![Imagen](./assets/perfil.svg)
```

GitHub también admite determinados elementos HTML
dentro de los documentos Markdown.

### Exploración de un repositorio

| Sección | Función |
|---|---|
| Code | Archivos y código fuente |
| Issues | Incidencias y propuestas |
| Pull requests | Propuestas de integración de cambios |
| Actions | Automatización de procesos |
| Projects | Gestión del trabajo |
| Wiki | Documentación complementaria |
| Security | Información y herramientas de seguridad |
| Settings | Configuración del repositorio |

## Práctica complementaria realizada

La cuenta de GitHub ya existía y GitHub CLI se encontraba
autenticado mediante HTTPS.

Se utilizó la terminal Warp sobre Ubuntu WSL para crear
el repositorio personal y clonarlo localmente.

Los siguientes comandos corresponden a la implementación
personal realizada durante la clase.

### Creación y clonación

```bash
cd /home/metre/Development

gh repo create Metreburns666/Metreburns666 \
    --public \
    --description "Lucas Metrebian | Python Backend Developer" \
    --add-readme \
    --clone
```

| Parámetro | Función |
|---|---|
| `--public` | Crear un repositorio público |
| `--description` | Establecer una descripción |
| `--add-readme` | Inicializar el repositorio con un README |
| `--clone` | Clonar el repositorio localmente |

### Comprobaciones iniciales

```bash
cd Metreburns666
git status
git remote -v
git log -1 --oneline
```

Directorio local:

```text
/home/metre/Development/Metreburns666
```

Rama principal: `main`.

Commit inicial: `cbd1b9d`.

### Personalización del perfil

Se ejecutó un script Bash preparado como recurso
complementario para generar y publicar la primera
versión personalizada del perfil.

```bash
bash "/mnt/d/Users/LUCAS/Downloads/publicar-perfil.sh"
```

El script incorporó los siguientes elementos:

- Banner personal en formato SVG.
- Presentación profesional.
- Insignias de tecnologías.
- Descripción de proyectos profesionales.
- Cinco imágenes SVG enlazadas a repositorios de formación.

El proceso automatizó la preparación, confirmación,
publicación y comprobación de los cambios.

### Archivos publicados

```text
Metreburns666/
├── README.md
└── assets/
    ├── perfil.svg
    ├── Python_Nivel_Zero.svg
    ├── Python_Nivel_Intermedio.svg
    ├── Curso_SQL_desde_cero.svg
    ├── Bash_Shell_MoureDev.svg
    └── Git_GitHub_MoureDev.svg
```

### Resultados

| Indicador | Resultado |
|---|---|
| Repositorio personal | Creado |
| Visibilidad | Pública |
| Archivos modificados o agregados | 7 |
| Inserciones | 82 |
| Eliminaciones | 16 |
| Commit inicial | `cbd1b9d` |
| Commit de personalización | `d2cc962` |
| Publicación | Correcta |
| Sincronización | Verificada |

La personalización profesional posterior se gestionará
como un proyecto independiente del curso.

## Recursos

- [Perfil personal](https://github.com/Metreburns666)
- [Repositorio personal](https://github.com/Metreburns666/Metreburns666)
- [Commit de personalización](https://github.com/Metreburns666/Metreburns666/commit/d2cc962)
- [Perfil de MoureDev](https://github.com/mouredev)
- [README de perfil en GitHub](https://docs.github.com/es/account-and-profile/how-tos/profile-customization/managing-your-profile-readme)
- [Sintaxis de Markdown](https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

## Registro

- Módulo: 03 — GitHub.
- Fecha: 14/12/2026.
- Estado: Completada.
- Duración del video: 9 minutos y 8 segundos.
