# google-gemini/cookbook

_Se revisaron los cambios: 10 commits, 121 archivos._

EN UNA LÍNEA: El repositorio oficial de ejemplos de la API de Gemini se actualizó para dejar de usar modelos antiguos, agregar modelos nuevos y ajustar varios notebooks a la versión de prueba v1beta de la API.

UTILIDAD: alta

## Qué es
- Es una colección de ejemplos y guías (notebooks de Google Colab y código Python) para usar la API de Gemini de Google.
- El repositorio tiene más de 18 000 estrellas.
- Incluye ejemplos de texto, imágenes, audio, video, búsqueda en internet, embeddings y agentes con herramientas.

## Qué cambió
Hechos:
- Se quitaron los modelos "gemini-2.5-pro" y "gemini-2.5-flash" de decenas de notebooks y archivos de configuración.
- Se agregaron las opciones "gemini-4-carbon", "gemini-4-argon", "gemini-4-neon" y "gemini-4-hydrogen" a los menús de selección de modelo en los notebooks.
- En muchos notebooks el modelo predeterminado pasó a ser "gemini-4-hydrogen".
- Se corrigió el formato JSON en los selectores de modelo de Colab en 10 notebooks.
- Se eliminó un enlace roto de subida de imágenes en un notebook.
- En varios quickstarts se configuró el cliente para usar la versión "v1beta" de la API (por ejemplo, en caché, webhooks, voces, video y agentes gestionados), porque el programa por defecto usa la versión estable "v1".
- Un notebook de búsqueda en Wikipedia se pasó de la librería antigua "google-generativeai" a la nueva "google-genai".
- En el quickstart de generación de imágenes (Nano Banana) se cambió "response_modalities" por "response_format" y se ajustó cómo se indica el tamaño y la relación de aspecto de la imagen.
- Se corrigieron errores de escritura en el notebook de extracción de datos de PDF.

Suposiciones sin confirmar:
- Que los modelos "gemini-4-*" están disponibles para cualquier usuario.
- Que los precios de ejemplo mostrados en un notebook de estimación de costos son reales o actuales.

## Cosas útiles
- Notebooks de Colab listos para ejecutar con la API de Gemini.
- Código Python de ejemplo para autenticación con una API key.
- Ejemplos de generación de respuestas en formato JSON a partir de archivos PDF.
- Ejemplos de búsqueda con información actualizada de internet.
- Ejemplos de generación de imágenes con control de formato de respuesta.
- Ejemplos de caché de contexto y webhooks para procesos por lotes.
- Ejemplos de agentes que usan herramientas y recuerdan interacciones previas.
Todo el material es gratuito para leer y reutilizar, pero se necesita una API key de Google para ejecutarlo.

## Avisos
- Se necesita una API key de Google (llamada GEMINI_API_KEY en los ejemplos).
- Algunas funciones solo están en la versión "v1beta" de la API y no en la versión estable "v1" por defecto: caché explícito, webhooks, generación de voces, video con el modelo Omni, entorno de agentes gestionados y el modelo Lyria.
- Según un notebook, los modelos Gemini 4 usan caché automático implícito y no permiten crear caché de forma explícita.
- Los precios mostrados en un notebook son solo un ejemplo de 2026; hay que verificarlos en la página oficial de precios de Google.

Riesgos sin confirmar:
- Que el uso gratuito de la API tenga límites o genere costos según el modelo y la cantidad de uso.
- Que los ejemplos dejen de funcionar si Google cambia la API o elimina modelos.

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis, aplicaciones web y automatizaciones porque ofrece código reutilizable en Python y Colab para conectarse a la API de Gemini, generar texto, imágenes, audio y usar búsqueda y agentes. Solo se necesita una API key de Google y revisar los límites y costos de uso.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
