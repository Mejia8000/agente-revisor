# NVIDIA/NemoClaw

_Se revisaron los cambios: 2 commits, 4 archivos._

EN UNA LÍNEA: El repositorio NVIDIA/NemoClaw agregó una forma automática de etiquetar versiones de sus pull requests y actualizó sus guías de documentación para humanos y programas de inteligencia artificial.
UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio de NVIDIA llamado NemoClaw con 23 176 estrellas.
- Su descripción dice que sirve para ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell con inferencia administrada.
- El archivo nuevo tiene licencia Apache-2.0.
- La rama principal del repositorio es v1; también existe una rama v0.

Suposiciones:
- Que ejecutar esos agentes es realmente más seguro en NVIDIA OpenShell: sin confirmar.
- Que NVIDIA OpenShell o la inferencia administrada se pueden usar gratis en proyectos personales: sin confirmar.

## Qué cambió
Hechos:
- Se agregó un archivo de flujo de trabajo de GitHub Actions que pone etiquetas a los pull requests fusionados en la rama v0, indicando en qué versión se incluirán (por ejemplo, v0.0.148).
- Ese flujo se ejecuta al fusionar un pull request, cada seis horas por programación o cuando alguien lo lanza manualmente. Solo lee información del repositorio y edita etiquetas; no descarga ni ejecuta código de los pull requests.
- Se modificó la guía de ingeniería de documentación: ahora explica cómo se actualizan los documentos después de fusionar cambios, exige una entrada en las notas de lanzamiento antes de publicar y apunta a la rama v0 en lugar de a un commit específico.
- Se modificaron las guías de construcción y publicación de documentación: explican cómo previsualizar y publicar el sitio, cómo funciona un escritor automático después de cada fusión y qué se debe validar antes de editar.

Suposiciones:
- Que el flujo de trabajo es seguro porque solo lee metadatos de confianza: sin confirmar (es una afirmación del archivo).
- Que los cambios en documentación se aplican de igual modo a v0 y v1: sin confirmar.

## Cosas útiles
- Ejemplo de flujo de trabajo de GitHub Actions para automatizar etiquetas de versión en pull requests fusionados; se puede reutilizar en automatizaciones propias.
- Ejemplo de documentación pensada para personas y para programas de inteligencia artificial: rutas Markdown, archivo llms.txt, enrutamiento para agentes y una regla de un solo responsable por cada hecho documentado.
- Comando para validar documentación localmente: cargo run --locked -p nemoclaw-build -- fern check.
- Ejemplos de código reutilizables: YAML de GitHub Actions, JavaScript con Octokit, Markdown de documentación y el manifiesto de páginas (fern/pages.json).

Suposiciones:
- Que las herramientas mencionadas, como Fern, tienen un nivel gratuito útil: sin confirmar.

## Avisos
Hechos:
- El archivo nuevo tiene licencia Apache-2.0.
- Publicar la documentación pública requiere un token llamado FERN_TOKEN y un entorno de despliegue configurado; solo un administrador del repositorio puede limitar los despliegues a etiquetas que empiezan por v0.
- La documentación pública de v1 solo se publica con una etiqueta final del tipo v0.<minor>.<patch>, donde el número menor es 1 o más, y que esté alcanzable desde la rama v1.
- La construcción del sitio lee el diseño compartido desde un commit fijo en la rama v0, no descarga ramas por su nombre.
- Los trabajos que usan la llave POST_MERGE_DOCS_API_KEY solo ejecutan el escritor en una versión revisada y fijada.

Suposiciones:
- Que no hay costos ocultos al usar NVIDIA OpenShell o los servicios de documentación mencionados: sin confirmar.
- Que el escritor automático después de fusiones nunca publica nada por sí solo: sin confirmar (el documento lo dice, pero no se verificó el comportamiento real).

## ¿Sirve para sus proyectos?
No.
Por qué: Este repositorio está muy enfocado en la infraestructura de documentación y versiones de NVIDIA/NemoClaw (ramas v0 y v1, la herramienta Fern, etiquetas de versión específicas). No entrega modelos de inteligencia artificial, conectores a APIs ni herramientas listas para usar en aplicaciones web o automatizaciones personales. Sí puede servir como ejemplo de cómo automatizar etiquetas de versiones con GitHub Actions y cómo organizar documentación para agentes, pero requeriría mucha adaptación y no está claro que los servicios subyacentes sean gratuitos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
