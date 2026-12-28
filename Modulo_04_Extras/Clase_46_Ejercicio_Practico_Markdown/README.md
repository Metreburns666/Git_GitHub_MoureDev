# <img src="./cabecera-curso.svg" width="100%" alt="Clase 46 — Ejercicio práctico Markdown">

- Módulo: 04 — Extras.
- Fecha: 16/12/2026.
- Estado: Completada mediante revisión del material.
- Tipo: Ejercicio práctico.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Consolidar la sintaxis de Markdown mediante ejemplos de formato, organización de contenidos y documentación técnica.">

<!-- Fuente de la tarjeta
## Objetivo

Consolidar la sintaxis de Markdown mediante ejemplos de
formato, organización de contenidos y documentación técnica.
-->

## Material oficial

- `markdown_exercise.md`: 23 consignas prácticas.
- `markdown_correction.md`: propuestas de solución.

## Encabezados

Los encabezados organizan jerárquicamente un documento.
La cantidad de almohadillas determina su nivel.

```markdown
# Título principal
## Sección
#### Subsección de cuarto nivel
```

## Formato de texto

Markdown permite destacar conceptos importantes mediante
negrita, cursiva o ambas simultáneamente.

```markdown
**Negrita**
*Cursiva*
***Negrita y cursiva***
Una **palabra** destacada.
Dos *palabras* alternas *destacadas*.
```

## Etiquetas HTML compatibles

Algunos formatos adicionales pueden representarse
mediante etiquetas HTML compatibles con GitHub.

```html
<ins>Texto subrayado</ins>
H<sub>2</sub>O
2<sup>3</sup>
```

La compatibilidad depende del renderizador utilizado.
GitHub restringe determinadas etiquetas y atributos HTML.

## Enlaces e imágenes

Los enlaces permiten conectar documentación y recursos.
Las imágenes pueden incluir texto alternativo y también
funcionar como enlaces.

```markdown
[Documentación de Git](https://git-scm.com/doc)

![Descripción de la imagen](https://mouredev.pro/preview.jpg)

[![Imagen](https://mouredev.pro/preview.jpg)](https://mouredev.pro)
```

## Citas

Las citas permiten distinguir referencias, observaciones
o fragmentos de texto respecto del contenido principal.

```markdown
> Una observación importante.
```

## Listas

Las listas desordenadas agrupan elementos sin establecer
una secuencia obligatoria. Las ordenadas representan
pasos o elementos numerados.

La indentación permite construir listas anidadas.

```markdown
- Backend
  - Django
  - Django REST Framework

1. Instalar dependencias.
   1. Crear entorno virtual.
   2. Activar entorno virtual.
2. Configurar el proyecto.
```

## Código en línea

Los backticks permiten identificar comandos, variables,
funciones y nombres de archivos dentro de un párrafo.

```markdown
Ejecutar `git status` para consultar el repositorio.
```

## Bloques de código

Los bloques delimitados por tres backticks permiten
documentar código de varias líneas.

Indicar el lenguaje habilita el resaltado de sintaxis
cuando el renderizador lo admite.

```python
def health_check():
    return {"status": "ok"}
```

## Tablas

Las tablas organizan información estructurada y permiten
documentar parámetros, endpoints y resultados.

| Método | Endpoint | Descripción |
|---|---|---|
| GET | /api/products/ | Listar productos |
| POST | /api/products/ | Crear un producto |

## HTML integrado

Markdown admite determinados elementos HTML, como tablas.

```html
<table>
  <thead>
    <tr>
      <th>Método</th>
      <th>Endpoint</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>GET</td>
      <td>/api/products/</td>
    </tr>
  </tbody>
</table>
```

## Aplicación profesional

Markdown resulta especialmente útil para documentar:

- Instalación y configuración de proyectos.
- Entornos virtuales y dependencias.
- APIs REST y sus endpoints.
- Arquitectura de aplicaciones backend.
- Bases de datos y migraciones.
- Comandos de desarrollo y despliegue.
- Pruebas y procedimientos de colaboración.

## Resolución de la actividad

Se revisaron las 23 consignas oficiales y sus soluciones.

Se decidió no repetir individualmente los ejercicios
debido a la experiencia previa documentando repositorios,
cursos, módulos, comandos y proyectos mediante Markdown.

Los ejemplos de esta documentación sirven como material
de consulta y no representan una ejecución individual
de los ejercicios oficiales.

## Recursos

- [Curso oficial](https://campus.mouredev.pro/courses/git-github-desde-cero)
- [Guía Markdown de MoureDev](https://github.com/mouredev/hello-markdown)
- [GitHub Flavored Markdown](https://github.github.com/gfm/)
- [Documentación de GitHub](https://docs.github.com/es)

## Próxima clase

47 — Herramientas gráficas (GUI) para Git y GitHub.
