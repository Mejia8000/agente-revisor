# google-gemini/cookbook

_Se revisaron los cambios: 2 commits, 127 archivos._

EN UNA LÍNEA: El repositorio de ejemplos de Google Gemini actualizó sus códigos para dejar de usar modelos antiguos y pasar a usar el modelo gemini-3.8-flash y otros modelos actuales.

UTILIDAD: alta

## Qué es
Es una colección de ejemplos y guías para usar la API de Gemini de Google. Incluye cuadernos de Colab, scripts y código listos para copiar y adaptar en proyectos propios con inteligencia artificial.

## Qué cambió
Hechos (lo que muestra el material):
- Se eliminaron referencias al modelo gemini-3.7-flash y a gemini-3.5-flash porque están dejados de usar o desactivados.
- Se reemplazaron por gemini-3.8-flash en decenas de ejemplos: análisis de video, agentes, extracción de datos, bots, búsqueda y más.
- Se actualizó el agente autónomo de la versión antigravity-preview-05-2026 a antigravity-preview-09-2026.
- Se cambiaron nombres de modelos de imagen; por ejemplo, gemini-3-pro-image-preview pasó a llamarse gemini-3-pro-image.
- Se actualizó la guía de estilo y las reglas para contribuir, para que los ejemplos seleccionen modelos con un menú desplegable en Colab y no escriban datos fijos del modelo en el texto.
- Se removieron modelos antiguos de la lista de pruebas automáticas (herramienta nb_tester).
- En ejemplos de conexión en tiempo real (Live API) se cambió el modelo a gemini-3.1-flash-live-preview o gemini-3.8-live y se ajustó el código de manejo de audio y herramientas.
- Se eliminaron salidas de ejemplo que mostraban errores de cuota (429) y errores de sintaxis, quedando las celdas de código vacías para que el usuario las ejecute.

Suposiciones (sin confirmar):
- Que gemini-3.8-flash está disponible y funciona en todos esos casos.
- Que los cambios rompen código antiguo que usaba gemini-3.7-flash.

## Cosas útiles
- Cuadernos de Colab listos para usar con ejemplos de texto, imagen, audio, video y búsqueda.
- Ejemplos de código para conectores a la API de Gemini (Python, JavaScript/Google Apps Script, Arduino/ESP32, REST con curl).
- Ejemplos con LangChain, LlamaIndex, Haystack y Weaviate.
- Ejemplos de agentes autónomos, función calling (llamar a funciones), búsqueda en Google y ejecución de código.
- Selector de modelos en Colab para cambiar fácilmente entre modelos como gemini-4-hydrogen, gemini-3.8-flash, gemini-3.6-flash y gemini-3.5-flash-lite.
- Código de ejemplo para generación de imágenes (Nano Banana), resumen de documentos, extracción de entidades y análisis de sentimientos.

## Avisos
- Se necesita una clave de API de Google Gemini (GEMINI_API_KEY) para ejecutar los ejemplos.
- Algunos modelos o funciones pueden tener costos o límites de uso (cuota); el material muestra precios de ejemplo para ciertos modelos, pero no confirma los precios oficiales actuales (sin confirmar).
- Varios modelos mencionados son versiones de prueba (preview) y podrían cambiar o dejar de estar disponibles.
- Los ejemplos están en inglés y usan librerías como google-genai, LangChain, etc.; se requiere instalar dependencias.
- No se menciona la licencia en el material revisado (sin confirmar).

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis o de bajo costo, apps web y automatizaciones, porque ofrece ejemplos reutilizables de conexión a la API de Gemini, uso de modelos propios o de Google, y automatizaciones con agentes y herramientas. Se debe verificar que los modelos usados tengan nivel gratuito o se ajusten al presupuesto.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
