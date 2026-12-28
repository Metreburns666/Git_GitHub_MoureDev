# <img src="./cabecera-curso.svg" width="100%" alt="Clase 57 — Uso de &quot;actions&quot;">

## Información

- Curso: Git y GitHub desde cero.
- Plataforma: MoureDev Campus.
- Módulo: 05 — GitHub Actions.
- Fecha: 16/12/2026.
- Estado: Completada.
- Modalidad: Teórica y demostrativa.

<a name="objetivo"></a>
<img src="./descripcion-1.svg" width="100%" alt="Objetivo · Comprender el flujo básico de utilización de una GitHub Action dentro de un workflow.">

<!-- Fuente de la tarjeta
## Objetivo

Comprender el flujo básico de utilización de una GitHub
Action dentro de un workflow.
-->

## Qué es una action

Una action es un componente reutilizable que encapsula
una tarea específica dentro de un workflow.

Permite aprovechar funcionalidades existentes sin
implementar manualmente toda su lógica.

Las actions pueden ser mantenidas por GitHub,
organizaciones o desarrolladores independientes.

## GitHub Actions Marketplace

El Marketplace permite descubrir actions reutilizables,
consultar su documentación, versiones, parámetros y
ejemplos de implementación.

Antes de utilizar una action externa conviene revisar:

- Autor y mantenimiento.
- Documentación.
- Versiones disponibles.
- Permisos requeridos.
- Seguridad y código fuente.

## Actions estudiadas

### actions/checkout

Obtiene el contenido del repositorio dentro del runner,
permitiendo acceder al código fuente durante el workflow.

### actions/setup-python

Configura una versión de Python en el entorno de
ejecución y permite utilizarla en los pasos posteriores.

También admite opciones de caché de dependencias.

### stefanzweifel/git-auto-commit-action

Detecta modificaciones realizadas durante el workflow
y permite generar un commit y publicar los cambios.

Para publicar mediante GITHUB_TOKEN necesita permisos
de escritura adecuados.

## Sintaxis

| Elemento | Función |
|---|---|
| `uses` | Utiliza una action reutilizable. |
| `with` | Configura los parámetros de una action. |
| `run` | Ejecuta comandos o scripts. |
| `@version` | Selecciona una referencia de la action. |
| `permissions` | Define los permisos del token. |
| `contents: write` | Permite escribir contenidos del repositorio. |

## Flujo básico

1. Un evento desencadena el workflow.
2. GitHub prepara el runner.
3. Checkout obtiene el código fuente.
4. Setup Python configura el intérprete.
5. Se ejecuta un script mediante run.
6. Auto Commit publica los cambios, si existen.

## Ejemplo didáctico

Las versiones utilizadas corresponden a las mostradas
en los README consultados de las actions.

```yaml
name: Stats

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    permissions:
      contents: write

    steps:
      - name: Obtener repositorio
        uses: actions/checkout@v7

      - name: Configurar Python
        uses: actions/setup-python@v7
        with:
          python-version: '3.14'

      - name: Ejecutar script
        run: python stats.py

      - name: Guardar cambios
        uses: stefanzweifel/git-auto-commit-action@v7
        with:
          commit_message: "Actualizar estadísticas"
```

Este ejemplo requiere un archivo stats.py existente
y permisos suficientes para publicar los cambios.

Es un ejemplo conceptual, no un workflow ejecutado.

## Buenas prácticas

- Utilizar actions mantenidas y confiables.
- Revisar sus parámetros y permisos.
- Aplicar el principio de mínimo privilegio.
- Fijar referencias mediante SHA completo cuando
  se requiera mayor seguridad y reproducibilidad.
- Revisar los logs de ejecución.
- Evitar commits automáticos innecesarios.

## Aplicación profesional

En proyectos Python Backend, GitHub Actions permite:

- Configurar entornos Python.
- Instalar dependencias de Django y DRF.
- Ejecutar pruebas automatizadas.
- Validar la calidad del código.
- Construir imágenes Docker.
- Automatizar procesos de CI/CD.

## Recursos

- [Actions de GitHub](https://github.com/actions)
- [Marketplace](https://github.com/marketplace?type=actions)
- [Checkout](https://github.com/actions/checkout)
- [Setup Python](https://github.com/actions/setup-python)
- [Git Auto Commit](https://github.com/stefanzweifel/git-auto-commit-action)
- [Documentación oficial](https://docs.github.com/es/actions)

## Resultado

Clase completada el 16/12/2026.

Se comprendió el flujo de utilización de actions
reutilizables dentro de un workflow.

Sin creación ni ejecución de workflows propios.

- Progreso del módulo: 5/7 clases (71,43 %).
- Progreso general: 57/64 clases (89,06 %).
