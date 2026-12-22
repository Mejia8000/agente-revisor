# google/skills

_Se revisaron los cambios: 1 commits, 7 archivos._

EN UNA LÍNEA: Google actualizó sus ejemplos de la API de Gemini para usar por defecto el modelo "gemini-helium" en lugar de "gemini-4-hydrogen".
UTILIDAD: media

## Qué es
Es una colección de ejemplos y guías de Google para usar sus productos. Esta parte se llama "gemini-api" y muestra cómo usar la inteligencia artificial de Gemini con código listo para copiar.

## Qué cambió
- La versión de la skill pasó de 1.0.7 a 1.0.8.
- El modelo predeterminado en los ejemplos cambió de "gemini-4-hydrogen" a "gemini-helium".
- Se actualizó la tabla de modelos recomendados para cada tarea.
- Se agregó una nota: los modelos nuevos después de Gemini 4 ya no llevan número en su nombre (por ejemplo, "gemini-helium").
- Se actualizaron ejemplos de código en Python, JavaScript, Go, Java y C#.
- Se aclaró que el caché explícito no funciona con "gemini-helium" ni con varios modelos Gemini 4.

## Cosas útiles
- Modelo recomendado por defecto: "gemini-helium" (contexto de 1 millón de tokens, rápido y equilibrado).
- Otros modelos en la tabla: "gemini-4-neon", "gemini-4-carbon", "gemini-3.5-flash-lite", entre otros.
- Ejemplos de código reutilizables para texto, chat, imágenes, video, voz, música, búsqueda en Google, ejecución de código y conteo de tokens.
- Código en varios lenguajes de programación.

## Avisos
- El código usa `genai.Client()`, que lee variables de entorno; se necesita configurar credenciales de Google.
- El material no muestra precios, licencia ni si hay un plan gratuito (sin confirmar).
- Algunos modelos no admiten caché explícito ni ciertos niveles de razonamiento.
- No se deben usar modelos marcados como obsoletos, como "gemini-1.5-*" o "gemini-pro".

## ¿Sirve para sus proyectos?
Sí, porque incluye ejemplos listos para conectores a APIs, apps web y automatizaciones en varios lenguajes. No se confirma que el uso de la API sea gratuito (sin confirmar).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
