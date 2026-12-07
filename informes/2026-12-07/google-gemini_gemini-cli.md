# google-gemini/gemini-cli

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: Se añadió un script interno de mantenimiento para marcar contenedores antiguos en el registro de Google Cloud.

UTILIDAD: Baja

## Qué es
Es un proyecto de código abierto que permite usar la inteligencia artificial de Gemini directamente desde la consola o terminal de comandos de la computadora.

## Qué cambió
Es un cambio puramente interno de infraestructura y automatización de versiones:
* Se agregó un script en JavaScript (`tag_superseded_sandbox_images.js`) que busca imágenes de Docker anteriores en Google Cloud Artifact Registry y les añade una etiqueta de ciclo de vida (como `update-available-...`) para señalar que ya son versiones viejas.
* Se modificó el archivo de flujo de trabajo `.gcp/release-docker.yml` para ejecutar automáticamente este script al publicar contenedores, evitando que un fallo en el etiquetado detenga el despliegue general.
* Se añadieron pruebas unitarias para este nuevo script.

## Cosas útiles
* **Ejemplo de automatización:** El archivo `scripts/tag_superseded_sandbox_images.js` sirve como ejemplo de código en Node.js para interactuar con la consola de Google Cloud (`gcloud`) y gestionar etiquetas de imágenes Docker mediante programación.
* *Nota:* En esta actualización no se agregaron modelos de IA, APIs gratuitas ni funciones nuevas para el usuario final.

## Avisos
* **Requisitos técnicos:** El script depende de Node.js y de tener instalada y autenticada la herramienta `gcloud` con acceso a Google Artifact Registry.
* **Licencia:** El código está bajo licencia Apache-2.0.
* **Riesgo nulo:** Es una tarea de mantenimiento ("chore") que no altera las funciones de Gemini ni rompe la compatibilidad del programa.

## ¿Sirve para sus proyectos?
No. El cambio no aporta conectores a APIs, no incluye modelos de IA ni añade funcionalidades para aplicaciones web o flujos de trabajo personales. Es solo una herramienta interna del equipo de desarrollo para ordenar y etiquetar sus propios contenedores en los servidores de Google.
