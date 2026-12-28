# <img src="./cabecera-curso.svg" width="100%" alt="Clase 45 — Markdown en GitHub">

## Información

- Módulo: 04 — Extras para Git y GitHub.
- Fecha: 16/12/2026.
- Estado: Completada.
- Tipo: Teórica.

<a name="qué-es-markdown"></a>
<img src="./descripcion-1.svg" width="100%" alt="¿Qué es Markdown? · Markdown es un lenguaje de marcado ligero creado por John Gruber en 2004. Permite estructurar y dar formato a documentos escritos en texto plano. Su extensión habitual es .md. No es un lenguaje de programación: describe la estructura y presentación de la información.">

<!-- Fuente de la tarjeta
## ¿Qué es Markdown?

Markdown es un lenguaje de marcado ligero creado por
John Gruber en 2004. Permite estructurar y dar formato
a documentos escritos en texto plano.

Su extensión habitual es `.md`.

No es un lenguaje de programación: describe la estructura
y presentación de la información.
-->

## GitHub Flavored Markdown

GitHub utiliza GitHub Flavored Markdown (GFM), una variante
que incorpora extensiones a la sintaxis tradicional.

Markdown se utiliza en README, documentación, issues,
pull requests, comentarios y wikis.

## Encabezados

Los encabezados establecen la jerarquía del documento.

```markdown
# Título principal
## Sección
### Subsección
```

Existen seis niveles de encabezados.

## Énfasis

```markdown
**Negrita**
*Cursiva*
***Negrita y cursiva***
~~Tachado~~
```

El énfasis permite destacar conceptos importantes.

## Listas

```markdown
- Python
- Django
- PostgreSQL

1. Clonar el repositorio.
2. Instalar dependencias.
3. Ejecutar el proyecto.

- [x] Documentación inicial.
- [ ] Ejecutar pruebas.
```

Las listas de tareas son una extensión útil de GFM.

## Enlaces

```markdown
[Documentación GitHub](https://docs.github.com/es)
[Documentación local](docs/README.md)
```

Los enlaces relativos permiten navegar entre archivos
del mismo repositorio sin depender de una URL absoluta.

## Imágenes

```markdown
![Descripción del logo](assets/logo.png)
```

El texto alternativo mejora la accesibilidad.
Las rutas relativas facilitan mantener los recursos
junto con el código fuente.

## Citas

```markdown
> La documentación forma parte del proyecto.
```

## Código

El código en línea se delimita mediante backticks.

Ejemplo: `git status`.

Los bloques de código utilizan tres backticks y pueden
especificar el lenguaje para resaltar la sintaxis.

```python
def saludar(nombre):
    return f"Hola, {nombre}"
```

```bash
git status
git log --oneline
```

## Tablas

```markdown
| Tecnología | Finalidad |
| --- | --- |
| Python | Backend |
| Django | Framework web |
| PostgreSQL | Base de datos |
```

La segunda fila delimita los encabezados.
Las tablas permiten organizar información estructurada.

## Separadores

Tres guiones permiten crear una separación horizontal.

```markdown
---
```

## HTML dentro de Markdown

GitHub admite determinados elementos HTML para ampliar
las posibilidades de presentación.

```html
<h1 align="center">Mi proyecto</h1>

<details>
  <summary>Instalación</summary>
  Instrucciones del proyecto.
</details>
```

GitHub restringe etiquetas y atributos por seguridad.
No admite la ejecución arbitraria de JavaScript.

## Markdown en VS Code

- Ctrl + Shift + V: abrir vista previa.
- Ctrl + K, seguido de V: vista previa lateral.

La vista previa permite comprobar el formato antes
de realizar un commit.

## Documentación profesional

Un README debe explicar qué hace el proyecto,
cómo instalarlo, configurarlo y utilizarlo.

En un proyecto Python Backend resulta útil incluir:

- Descripción y funcionalidades.
- Tecnologías y arquitectura.
- Instalación y dependencias.
- Variables de entorno, sin exponer secretos.
- Endpoints y autenticación.
- Ejecución de pruebas.
- Licencia.

## Aplicación en el curso

Markdown ya se utiliza en los README de las clases,
en MACHETE_GIT.md y en el repositorio del perfil GitHub.

No se realizó una práctica independiente en esta clase.
La práctica específica corresponde a la clase 46.

## Recursos

- [Markdown en GitHub](https://docs.github.com/es/get-started/writing-on-github)
- [Especificación GFM](https://github.github.com/gfm/)
- [Hello Markdown](https://github.com/mouredev/hello-markdown)
- [Markdown en VS Code](https://code.visualstudio.com/docs/languages/markdown)

## Conclusión

Markdown facilita la creación de documentación técnica
legible, mantenible y versionable junto con el código.

Próxima clase: 46 — Ejercicio práctico Markdown.
