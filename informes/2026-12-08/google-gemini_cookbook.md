# google-gemini/cookbook

_Se revisaron los cambios: 3 commits, 15 archivos._

EN UNA LÍNEA: El repositorio google-gemini/cookbook ofrece ejemplos y guías para usar la API de Gemini de Google en notebooks listos para probar en Colab.
UTILIDAD: alta

## Qué es
Hechos:
- Es un repositorio público de Google con ejemplos y guías para la API de Gemini.
- Tiene 18 167 estrellas en GitHub.
- Contiene notebooks (.ipynb) que se pueden abrir en Google Colab sin instalar nada.
- Incluye guías de autenticación, generación de imágenes, audio, video, texto y razonamiento.

Suposiciones (sin confirmar):
- Ninguna en esta sección.

## Qué cambió
Hechos:
- Se quitaron los quickstarts de Veo y ahora redirigen a Omni Flash.
- Se actualizó el modelo de imágenes de Nano Banana 2.1 a Nano Banana 3 (`gemini-nano-banana-3`).
- Se agregó el notebook "Promptable visual perception" para segmentación de imágenes, profundidad y normales 3D.
- En el notebook de conteo de tokens, ahora se sube un archivo de audio con la Files API antes de contar sus tokens.
- Se eliminaron menciones a Veo en varios notebooks y se reemplazaron por Omni.
- Se actualizaron los números de ejemplo de los contadores de tokens.
- Se agregaron menciones a los modelos Gemini 4 Hydrogen, Gemini 4 Neon y Genie 4 en la lista de novedades.

Suposiciones (sin confirmar):
- Que los nuevos contadores de tokens reflejan un cambio en el modelo y no solo en los datos de ejemplo.
- Que Nano Banana 3 está disponible para todos los usuarios del repositorio.

## Cosas útiles
- Notebook "Get Started" para conectar a la API de Gemini con una API key.
- Ejemplo de código para subir archivos de audio con la Files API y contar tokens.
- Notebook "Promptable visual perception" para analizar imágenes (segmentación, profundidad, normales 3D).
- Guías de Webhooks, Batch API, Function Calling y Live API para crear automatizaciones y apps web.
- Todos los ejemplos se pueden probar en Google Colab.

## Avisos
- Se necesita una API key de Google para usar la API de Gemini.
- Algunos modelos y niveles de uso son de pago (por ejemplo, se menciona que Gemini 4 Neon está en un nivel de pago; Hydrogen está en niveles gratis y de pago).
- No se muestra la licencia del repositorio en el material revisado (sin confirmar).
- Los costos exactos de la API no están en este material (sin confirmar).
- Los modelos de Google pueden cambiar o dejar de estar disponibles sin aviso (sin confirmar).

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis porque ofrece notebooks listos para conectar a la API de Gemini, ejemplos de código reutilizable en Python y opciones para automatizaciones (webhooks, batch, function calling). También sirve para apps web que quieran integrar generación de imágenes, audio o texto. Hay que revisar qué funciones son gratis y cuáles pagan antes de empezar.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
