# <img src="./cabecera-curso.svg" width="100%" alt="Clase 59 — Test de conocimientos: GitHub Actions">

<img src="./descripcion-1.svg" width="100%" alt="Evaluación de los conceptos de automatización estudiados en GitHub Actions.">

## Resultado oficial

- Fecha: 16/12/2026.
- Respuestas correctas: 10/10.
- Calificación: 100 %.
- Mínimo requerido: 80 %.
- Estado: Aprobado.

## Repaso conceptual

| Concepto | Función |
|---|---|
| `on: schedule` | Programar ejecuciones mediante cron. |
| `runs-on: ubuntu-latest` | Seleccionar el runner Ubuntu. |
| `actions/checkout` | Obtener el código del repositorio. |
| `actions/setup-python` | Configurar el entorno Python. |
| `python-version` | Seleccionar la versión de Python. |
| `.github/workflows/` | Almacenar los archivos YAML de workflows. |
| GitHub Marketplace | Encontrar actions reutilizables. |
| `permissions: contents: write` | Autorizar escritura de contenidos. |
| `if` | Condicionar la ejecución. |
| `commit_message` | Configurar el mensaje del commit automático. |

## Workflow estudiado

El workflow Stats de MoureDev utiliza una ejecución programada,
configura Python, ejecuta `Roadmap/stats.py` y publica los cambios
generados mediante una action de commit automático.

## Conclusiones

- Un workflow define el flujo completo de automatización.
- Una action es un componente reutilizable.
- Los permisos deben limitarse a los estrictamente necesarios.
- Los logs permiten supervisar y diagnosticar ejecuciones.
- No se crearon ni ejecutaron workflows propios durante el módulo.

## Cierre del módulo

- Clases completadas: 7/7 (100 %).
- Tests acumulados: 60/60 (100 %).
- Progreso general: 59/64 (92,19 %).

## Recursos

- [GitHub Actions](https://docs.github.com/es/actions)
- [Marketplace](https://github.com/marketplace?type=actions)
- [Repositorio estudiado](https://github.com/mouredev/roadmap-retos-programacion)
