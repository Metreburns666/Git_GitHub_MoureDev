# <img src="./cabecera-curso.svg" width="100%" alt="Clase 49 — Ejemplo Gitflow">

<img src="./descripcion-1.svg" width="100%" alt="Aplicación práctica de Gitflow para organizar el desarrollo y las versiones de un proyecto.">

## Información

- Módulo 04 — Extras para Git y GitHub.
- Fecha: 16/12/2026.
- Profesor: Brais Moure.
- Plataforma: MoureDev Campus.
- Estado: Completada.
- Modalidad: teórica y práctica.

## Objetivos de aprendizaje

- Instalar y configurar la extensión git-flow.
- Comprender el ciclo de vida de las ramas.
- Separar producción, desarrollo y mantenimiento.
- Preparar lanzamientos mediante versionado semántico.
- Integrar funcionalidades y correcciones.
- Verificar el historial y la integridad del repositorio.

## 1. GitFlow y la extensión git-flow

GitFlow es un modelo de organización de ramas.
La extensión git-flow automatiza operaciones de Git
siguiendo las convenciones de este modelo.

GitFlow no es un comando nativo de Git ni un requisito
para trabajar con GitHub.

La extensión utiliza operaciones como creación de ramas,
merge, etiquetado y eliminación de referencias temporales.

## 2. Entorno de trabajo

- Windows 11.
- Ubuntu mediante WSL.
- Warp y GNU Bash 5.3.9.
- Git 2.53.0.
- git-flow 1.12.3 AVH Edition.
- Python 3.14.4.
- Repositorio local independiente:

`/home/metre/Development/Hello_GitFlow`

La instalación se realizó mediante APT.

```bash
sudo apt update
sudo apt install -y git-flow
git flow version
```

Se produjo inicialmente un error temporal de sincronización
del mirror de APT. El segundo intento permitió completar
la instalación correctamente.

## 3. Inicialización

```bash
git init -b main
git flow init -d
git config --local gitflow.prefix.versiontag v
git config --local --get-regexp '^gitflow\.'
```

La opción `-d` acepta los valores predeterminados.

La inicialización de GitFlow configura las ramas principales
y los prefijos utilizados por las ramas auxiliares.

La configuración real fue:

| Parámetro | Valor |
|---|---|
| Rama de producción | main |
| Rama de desarrollo | develop |
| Prefijo de funcionalidades | feature/ |
| Prefijo de correcciones | bugfix/ |
| Prefijo de lanzamientos | release/ |
| Prefijo de correcciones urgentes | hotfix/ |
| Prefijo de mantenimiento | support/ |
| Prefijo de etiquetas | v |

La edición AVH incorpora soporte para ramas bugfix.
Su disponibilidad puede variar entre implementaciones.

## 4. Tipos de ramas

| Rama | Origen habitual | Destino habitual |
|---|---|---|
| main | Inicialización | Producción |
| develop | main inicialmente | Desarrollo |
| feature/ | develop | develop |
| bugfix/ | develop | develop |
| release/ | develop | main y develop |
| hotfix/ | main | main y develop |
| support/ | Versión anterior | Mantenimiento independiente |

Las ramas main y develop son permanentes.

Las ramas feature, bugfix, release y hotfix normalmente
son temporales y se eliminan después de su integración.

Una rama support puede permanecer activa durante todo
el período de mantenimiento de una versión antigua.

## 5. Aplicación Python utilizada

Se desarrolló una aplicación de cálculo de compras
con pruebas unitarias mediante unittest.

Archivos principales:

- app.py: lógica de negocio.
- test_app.py: pruebas unitarias.
- VERSION: versión de la aplicación.
- README.md: documentación.
- CHANGELOG.md: historial de cambios.
- .gitignore: exclusión de archivos generados.

La versión inicial calculaba el importe multiplicando
el precio por la cantidad y rechazaba valores negativos.

Se creó la etiqueta anotada v0.1.0.

## 6. Feature: desarrollo de funcionalidades

Una feature permite desarrollar cambios sin modificar
directamente las ramas principales.

```bash
git flow feature start discounts
git flow feature list

# Desarrollar, probar y confirmar los cambios.

git flow feature finish discounts
```

En la práctica se incorporaron descuentos porcentuales
entre 0 y 100, junto con cinco pruebas adicionales.

Commits:

- f1c4fd1: implementación de descuentos.
- 3a06573: pruebas de descuentos y valores límite.
- 138c812: integración mediante merge en develop.

Resultado: nueve pruebas aprobadas.

La rama feature/discounts fue eliminada después
de su integración. Main permaneció intacta.

## 7. Bugfix: correcciones durante el desarrollo

Un bugfix corrige defectos que todavía pertenecen
a la línea de desarrollo.

```bash
git flow bugfix start discount-validation

# Reproducir el defecto y aplicar la corrección.

git flow bugfix finish discount-validation
```

Se detectaron problemas al recibir descuentos de tipo
booleano, cadena de texto o None.

Se añadieron tres pruebas de regresión y se corrigió
la validación de tipos.

Commit de corrección: 2b219bd.

Resultado: doce pruebas aprobadas.

La integración fue fast-forward. No se generó un
commit de merge adicional.

Main permaneció intacta.

## 8. Release: preparación de una versión estable

Una release permite estabilizar una versión antes
de incorporarla a producción.

Durante esta etapa se pueden actualizar versiones,
documentación y realizar comprobaciones finales.

```bash
git flow release start 1.0.0
git flow release list

# Actualizar VERSION, README y CHANGELOG.

git flow release finish -m "Version estable 1.0.0" 1.0.0
```

Resultados reales:

- 4d8514d: preparación del lanzamiento.
- 483cd14: merge en main.
- ca792e8: back-merge de la etiqueta en develop.
- Etiqueta anotada: v1.0.0.
- Doce pruebas aprobadas en ambas ramas.

La rama release/1.0.0 fue eliminada.

Una release local no equivale a un despliegue real
ni a una publicación de GitHub Releases.

## 9. Hotfix: corrección urgente en producción

Un hotfix parte normalmente de la rama de producción
para corregir un defecto sin esperar al próximo lanzamiento.

```bash
git flow hotfix start 1.0.1
git flow hotfix list

# Reproducir, corregir y validar el defecto.

git flow hotfix finish -m "Correccion 1.0.1" 1.0.1
```

Se reprodujeron cuatro defectos relacionados con
precios y cantidades de tipo float no finitos.

La corrección utilizó math.isfinite() para rechazar
NaN e infinito en estos parámetros.

Resultados reales:

- bc38ce5: commit de corrección.
- 13f6cd7: merge en main.
- 55dca9c: back-merge de la etiqueta en develop.
- Etiqueta anotada: v1.0.1.
- Dieciséis pruebas aprobadas en ambas ramas.

La rama hotfix/1.0.1 fue eliminada.

## 10. Support: mantenimiento de versiones antiguas

Una rama support permite mantener una línea antigua
sin incorporar todas las funcionalidades modernas.

```bash
git flow support start 0.1.x v0.1.0
git flow support list

# Adaptar la corrección a la versión antigua.

git tag -a v0.1.1 -m "Version de mantenimiento 0.1.1"
git switch develop
```

Se realizó un backport manual de la corrección
de valores no finitos a la versión original.

Un backport consiste en adaptar un cambio existente
a una versión anterior del software.

La interfaz original se conservó:

```python
calcular_total(precio, cantidad)
```

La versión de mantenimiento no incorpora descuentos.

Resultados:

- Rama: support/0.1.x.
- Commit: f39f541.
- Etiqueta: v0.1.1.
- Ocho pruebas aprobadas.
- Main y develop permanecieron intactas.

La rama support se conserva para futuras correcciones.
No se utilizó un comando support finish.

## 11. Estrategias de integración

### Merge commit

Integra dos líneas de historial mediante un commit
con múltiples padres.

En nuestra práctica se observó al finalizar feature,
release y hotfix.

### Fast-forward

Avanza la referencia de una rama cuando su historial
permite integrar los cambios sin crear un merge commit.

Se observó al finalizar bugfix.

### Back-merge

Reincorpora a desarrollo los cambios introducidos
durante un lanzamiento o una corrección de producción.

La edición AVH realizó el back-merge de las etiquetas
v1.0.0 y v1.0.1 hacia develop.

El comportamiento puede variar según la configuración
y la implementación de git-flow.

## 12. Versionado semántico

El formato MAJOR.MINOR.PATCH permite comunicar
la naturaleza de los cambios de una versión.

- MAJOR: cambios incompatibles en la API pública.
- MINOR: funcionalidades compatibles.
- PATCH: correcciones compatibles.

La línea 0.x representa desarrollo inicial.

En esta práctica se eligió v1.0.0 como primera versión
estable y v1.0.1 como corrección posterior.

La etiqueta v0.1.1 identifica una corrección de
mantenimiento independiente de la línea 1.x.

## 13. Pruebas de regresión

Una prueba de regresión permite comprobar que un
defecto corregido no vuelve a introducirse.

Metodología aplicada:

1. Reproducir el defecto mediante una prueba.
2. Comprobar que la prueba falla por la causa esperada.
3. Corregir la implementación.
4. Ejecutar nuevamente todas las pruebas.
5. Confirmar los cambios cuando las pruebas pasan.

```bash
python3 -m py_compile app.py test_app.py
python3 -m unittest -v
```

| Etapa | Pruebas aprobadas |
|---|---:|
| Aplicación inicial | 4/4 |
| Feature | 9/9 |
| Bugfix | 12/12 |
| Release | 12/12 |
| Hotfix | 16/16 |
| Support | 8/8 |

La cantidad de pruebas no representa por sí sola
un porcentaje de cobertura de código.

## 14. Auditoría final

```bash
git branch -vv
git tag -n
git tree
git status
git fsck --full
git diff --exit-code main develop
git merge-base --is-ancestor main develop
git rev-list --all --count
```

El comando git tree es un alias personalizado para
visualizar gráficamente el historial.

Resultados verificados:

| Rama | Versión | Commit | Pruebas |
|---|---|---|---:|
| main | 1.0.1 | 13f6cd7 | 16/16 |
| develop | 1.0.1 | 55dca9c | 16/16 |
| support/0.1.x | 0.1.1 | f39f541 | 8/8 |

| Etiqueta | Commit |
|---|---|
| v0.1.0 | 30185be |
| v0.1.1 | f39f541 |
| v1.0.0 | 483cd14 |
| v1.0.1 | 13f6cd7 |

- Doce commits alcanzables desde las referencias.
- Tres ramas permanentes.
- Cuatro etiquetas anotadas.
- Ninguna rama temporal pendiente.
- Cuarenta ejecuciones de pruebas aprobadas.
- Integridad del repositorio comprobada.
- Contenido idéntico en main y develop.
- Historial de support independiente.
- Working tree limpio.
- Rama activa: develop.
- Sin remoto configurado.

## 15. Aplicación profesional en Python Backend

GitFlow puede utilizarse en proyectos Django,
Django REST Framework y otras aplicaciones backend
con ciclos de lanzamiento planificados.

Ejemplos:

- feature/jwt-auth: incorporar autenticación.
- bugfix/serializer-validation: corregir validaciones.
- release/2.0.0: preparar una versión estable.
- hotfix/2.0.1: corregir un error de producción.
- support/1.x: mantener una API anterior.

En un equipo real deben respetarse las políticas
de protección de ramas, revisión de Pull Requests,
pruebas automatizadas y despliegue.

GitFlow no es obligatorio para todos los proyectos.
GitHub Flow o trunk-based development pueden ser
alternativas más sencillas para entregas frecuentes.

## 16. Alcance de la práctica

La aplicación Python fue una ampliación educativa
del ejemplo de GitFlow de la clase.

Las ramas bugfix y support permitieron profundizar
en las posibilidades de nuestra edición AVH.

No se realizó un despliegue real ni se publicó
el repositorio de prácticas en GitHub.

La aplicación no constituye un sistema monetario
listo para producción.

## Recursos

- [Curso oficial](https://campus.mouredev.pro/courses/git-github-desde-cero)
- [Repositorio oficial](https://github.com/mouredev/hello-git)
- [GitFlow — Atlassian](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
- [Modelo original de GitFlow](https://nvie.com/posts/a-successful-git-branching-model/)
- [Pro Git](https://git-scm.com/book/es/v2)
- [Documentación de GitHub](https://docs.github.com/es)
- [Versionado semántico](https://semver.org/)

## Conclusión

Se completó el ciclo práctico de los siete tipos
de ramas configurados en git-flow AVH, incluyendo
desarrollo, correcciones, lanzamientos y mantenimiento.

Próxima clase: 50 — "git cherry-pick" y "git rebase".
