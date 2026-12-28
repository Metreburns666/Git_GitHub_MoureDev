# <img src="./cabecera-curso.svg" width="100%" alt="Clase 54 — Primeros pasos GitHub Actions">

<img src="./descripcion-1.svg" width="100%" alt="Primer acercamiento a los flujos de trabajo y a la ejecución de tareas con GitHub Actions.">

## Información

- Módulo: 05 — GitHub Actions.
- Fecha: 16/12/2026.
- Tipo: teórica.
- Estado: completada.
- Descripción oficial: Filosofía de uso y coste de GitHub Actions.

## Filosofía de GitHub Actions

GitHub Actions permite automatizar tareas relacionadas con
el ciclo de vida del software directamente desde GitHub.

Su objetivo es reducir tareas manuales y repetitivas,
facilitar la colaboración y mejorar la calidad del software.

Puede utilizarse en proyectos personales, proyectos open
source, equipos de desarrollo y entornos empresariales.

## Principales usos

- Ejecución automática de pruebas.
- Validación de código.
- Integración continua (CI).
- Entrega y despliegue continuo (CD).
- Automatización de tareas programadas.
- Generación y publicación de documentación.

## Modalidades de ejecución

Los workflows pueden ejecutarse mediante runners alojados
por GitHub o mediante runners administrados por el usuario.

### GitHub-hosted runners

GitHub proporciona y administra el entorno de ejecución.

Existen entornos basados en Linux, Windows y macOS.

### Self-hosted runners

El usuario o la organización administra la infraestructura
donde se ejecutan los workflows.

Esta modalidad permite personalizar el entorno y sus recursos,
pero implica responsabilidades de mantenimiento y seguridad.

## Modalidades gratuitas y de pago

| Modalidad | Características |
|---|---|
| Repositorios públicos | Uso gratuito de runners estándar de GitHub. |
| Repositorios privados | Cuotas de uso incluidas según el plan contratado. |
| Consumo adicional | Puede generar costes según el plan y los recursos utilizados. |
| Self-hosted runners | Infraestructura administrada por el usuario, sujeta a sus propios costes y a las condiciones del servicio. |

Los costes pueden depender del tipo de runner, sistema
operativo, duración de las ejecuciones y recursos utilizados.

Las tarifas mostradas durante la clase corresponden al
momento de grabación del vídeo y no se consideran vigentes
sin consultar la documentación oficial.

## Buenas prácticas

- Evitar ejecuciones innecesarias.
- Seleccionar runners adecuados para cada tarea.
- Controlar el consumo de recursos.
- Consultar las cuotas y condiciones del plan.
- Automatizar tareas que aporten valor al proyecto.

## Aplicación profesional: Python Backend

Un workflow de integración continua para Django o Django REST
Framework podría realizar las siguientes tareas:

1. Obtener el código del repositorio.
2. Configurar el entorno de Python.
3. Instalar las dependencias.
4. Ejecutar validaciones de código.
5. Ejecutar pruebas automatizadas.
6. Informar el resultado de las validaciones.

Esto permite detectar errores antes de integrar cambios
en la rama principal.

El flujo anterior es un ejemplo conceptual, no una práctica
ejecutada durante esta clase.

## Recursos

- [GitHub Actions](https://github.com/features/actions)
- [Documentación oficial](https://docs.github.com/es/actions)
- [Planes y precios](https://github.com/pricing)
- [Facturación de GitHub Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions)

## Resultado

Clase teórica completada.

Se comprendieron la filosofía de uso, las aplicaciones,
las modalidades de ejecución y el modelo de costes.

No se crearon ni ejecutaron workflows propios.

Progreso del módulo: 2/7 clases (28,57 %).
Progreso general: 54/64 clases (84,38 %).

Próxima clase: 55.
