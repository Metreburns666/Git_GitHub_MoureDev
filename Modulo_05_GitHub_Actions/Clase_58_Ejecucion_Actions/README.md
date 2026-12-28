# <img src="./cabecera-curso.svg" width="100%" alt="Clase 58 — Ejecución &quot;actions&quot;">

## Información

- Módulo: 05 — GitHub Actions.
- Fecha: 16/12/2026.
- Estado: Completada.
- Profesor: Brais Moure.
- Plataforma: MoureDev Campus.
- Modalidad: Teórica y demostrativa.

<a name="descripción-oficial"></a>
<img src="./descripcion-1.svg" width="100%" alt="Descripción oficial · Flujo de ejecución básico de una GitHub &quot;action&quot;.">

<!-- Fuente de la tarjeta
## Descripción oficial

Flujo de ejecución básico de una GitHub "action".
-->

## Objetivos

- Comprender el ciclo de ejecución de un workflow.
- Identificar los estados de una ejecución.
- Interpretar los resultados de jobs y steps.
- Consultar logs y tiempos de ejecución.
- Verificar los cambios generados automáticamente.

## 1. Ejecución de GitHub Actions

GitHub Actions permite ejecutar tareas automatizadas
cuando se produce un evento configurado en un workflow.

Un workflow se define mediante un archivo YAML ubicado
en el directorio `.github/workflows/` del repositorio.

Cuando ocurre el evento correspondiente, GitHub crea
una ejecución del workflow y asigna sus jobs a runners.

Los steps de cada job se ejecutan secuencialmente,
salvo que sus condiciones indiquen que deben omitirse.

Un runner alojado por GitHub permite ejecutar estas
tareas sin depender de nuestra computadora local.

## 2. Ejemplo analizado

Repositorio: `mouredev/roadmap-retos-programacion`.

El workflow Stats utiliza un script Python para calcular
estadísticas de los retos de programación y actualizar
un archivo JSON dentro del repositorio.

| Componente | Valor |
|---|---|
| Workflow | Stats |
| Archivo | stats.yml |
| Evento | push |
| Rama | main |
| Job | build |
| Script | Roadmap/stats.py |
| Archivo generado | Roadmap/stats.json |

## 3. Flujo de ejecución

```text
Push a main
    |
    v
GitHub detecta el evento
    |
    v
Workflow en cola
    |
    v
Runner ejecuta el job build
    |
    v
Preparación del entorno
    |
    v
Obtención del repositorio
    |
    v
Configuración de Python
    |
    v
Ejecución del script
    |
    v
Commit y push de los cambios
    |
    v
Finalización del workflow
```

## 4. Steps observados

| Step | Función |
|---|---|
| Set up job | Preparar el entorno de ejecución. |
| Checkout repo | Obtener el código del repositorio. |
| Setup Python | Configurar el intérprete de Python. |
| Run script | Ejecutar el programa de estadísticas. |
| Commit and Push changes | Versionar y publicar los cambios. |
| Post Setup Python | Ejecutar tareas posteriores de la action. |
| Post Checkout repo | Realizar tareas posteriores de limpieza. |
| Complete job | Finalizar el job. |

Algunos pasos de preparación y limpieza son gestionados
automáticamente por GitHub Actions o por las actions
utilizadas en el workflow.

## 5. Configuración de Python

En la demostración se utiliza `actions/setup-python@v5`
con Python 3.11.

Los logs muestran que se configuró CPython 3.11.7.

Fragmento representativo:

```yaml
- name: Setup Python
  uses: actions/setup-python@v5
  with:
    python-version: '3.11'
```

La versión utilizada corresponde al ejemplo de la clase,
no necesariamente a la versión recomendada actualmente.

## 6. Ejecución del script

Comando observado:

```bash
python ./Roadmap/stats.py
```

El programa calcula estadísticas relacionadas con los
ejercicios, lenguajes de programación y participantes.

La salida estándar del programa puede consultarse
desde los logs del step Run script.

El resultado queda almacenado en `Roadmap/stats.json`.

## 7. Estados de ejecución

| Estado | Significado |
|---|---|
| Queued | En espera de ejecución. |
| In progress | Ejecución en curso. |
| Success | Ejecución finalizada correctamente. |
| Failure | Ejecución finalizada con errores. |
| Cancelled | Ejecución cancelada. |
| Skipped | Ejecución omitida. |

Queued e In progress representan estados de ejecución.
Success, Failure, Cancelled y Skipped representan
posibles conclusiones.

## 8. Supervisión desde GitHub

La pestaña Actions permite consultar el historial
de ejecuciones de los workflows del repositorio.

Desde una ejecución individual podemos acceder a:

- Summary: resumen, evento, rama, commit y resultado.
- Jobs: trabajos y pasos ejecutados.
- Logs: salida detallada de los comandos.
- Usage: tiempos de ejecución y tiempo facturable.
- Workflow file: configuración del workflow.
- Re-run all jobs: volver a ejecutar los trabajos.

Los logs permiten identificar el paso que produjo
un error y analizar sus causas antes de corregirlo.

## 9. Resultados observados

Resultados correspondientes a la demostración de MoureDev:

| Indicador | Resultado |
|---|---|
| Ejecución | Create stats.yml #1 |
| Estado | Success |
| Commit desencadenante | 976522f |
| Duración total | 18 segundos |
| Duración del job | 8 segundos |
| Tiempo facturable | 0 segundos |
| Python configurado | 3.11.7 |
| Commit generado | 34c6129 |
| Mensaje del commit | Update stats |
| Archivo actualizado | Roadmap/stats.json |

El tiempo facturable observado no implica que todas
las ejecuciones de GitHub Actions sean gratuitas.

## 10. Verificación posterior

Una ejecución exitosa puede producir cambios
persistentes en el repositorio si el workflow
incluye los pasos y permisos necesarios.

En el ejemplo, el commit Update stats permite
comprobar que el archivo JSON actualizado fue
publicado correctamente.

Los archivos generados dentro de un runner no se
conservan automáticamente en el repositorio.

Para conservarlos pueden utilizarse mecanismos
como commits, artifacts o almacenamiento externo,
según las necesidades del proyecto.

## 11. Aplicación profesional en backend Python

Un workflow de integración continua puede utilizarse
para validar automáticamente proyectos Python y Django.

Posibles tareas:

- Configurar Python.
- Instalar dependencias.
- Ejecutar herramientas de análisis de código.
- Ejecutar tests de Django y Django REST Framework.
- Validar el funcionamiento de las APIs REST.
- Verificar la construcción de imágenes Docker.
- Detectar errores antes de integrar cambios.

La automatización facilita la detección temprana de
problemas y la colaboración entre desarrolladores.

Este apartado representa una aplicación profesional
complementaria, no una práctica ejecutada en esta clase.

## 12. Resultado del aprendizaje

Se completó el análisis del flujo de ejecución de
GitHub Actions, desde el evento desencadenante hasta
la verificación de los resultados y cambios generados.

No se creó ni ejecutó un workflow propio durante
esta clase. Se analizó la demostración del profesor.

## Recursos

- [GitHub Actions](https://github.com/features/actions)
- [Documentación oficial](https://docs.github.com/es/actions)
- [Repositorio analizado](https://github.com/mouredev/roadmap-retos-programacion)
- [Historial de Actions](https://github.com/mouredev/roadmap-retos-programacion/actions)
- [Workflow Stats](https://github.com/mouredev/roadmap-retos-programacion/blob/main/.github/workflows/stats.yml)
