# google-gemini/cookbook

_Se revisaron los cambios: 2 commits, 17 archivos._

EN UNA LÍNEA: El repositorio de ejemplos de Google Gemini se actualizó para usar los modelos Gemini 4 Live, Gemini 4 Live Translate y Gemini Transcribe 1 con la librería de Python versión 3.2 o superior.

UTILIDAD: alta

## Qué es
Hechos:
- Es un repositorio público de ejemplos y guías para usar la interfaz de programación (API) de Gemini de Google.
- Tiene 18,189 estrellas en GitHub.
- Contiene cuadernos de Jupyter y scripts de Python.
- Incluye guías para API en tiempo real, traducción en vivo, transcripción de audio y búsqueda en internet.

Suposiciones:
- Es un producto oficial de Google (sin confirmar).

## Qué cambió
Hechos:
- Se cambiaron los ejemplos del modelo gemini-3.8-live al modelo gemini-4-live.
- Se cambió traducción en vivo del modelo gemini-3.5-live-translate-preview al modelo gemini-4-live-translate.
- Se cambió transcripción del modelo gemini-3.5-transcribe al gemini-transcribe-1, y de gemini-3.5-transcribe-live al gemini-transcribe-live-1.
- Se pide instalar la librería google-genai versión 3.2.0 o superior (3.8.0 o superior en el cuaderno de transcripción).
- Se debe crear el cliente con http_options={"api_version": "v1beta"} para usar la API en tiempo real.
- Se reemplazó el envío de mensajes stream.send(input=..., end_of_turn=True) por stream.send_realtime_input(text=...).
- Se agregó output_audio_transcription para leer el texto de las respuestas de audio.
- Se agregó thinking_level con valores MINIMAL, LOW, MEDIUM y HIGH para razonamiento en segundo plano.
- Se advierte que code_execution no funciona en gemini-4-live; se debe usar gemini-3.1-flash-live-preview para esos ejemplos.
- Se actualizaron enlaces de documentación a aistudio.google.com.

Suposiciones:
- Que los nuevos modelos son mejores que los anteriores (sin confirmar).
- Que la versión v1beta es la versión final de la API en tiempo real (sin confirmar).

## Cosas útiles
- Código de ejemplo en Python listo para reutilizar en cuadernos y scripts.
- Modelo gemini-4-live para voz y video en tiempo real con baja latencia.
- Modelo gemini-4-live-translate para traducción de voz en tiempo real en más de 70 idiomas (según el material).
- Modelos gemini-transcribe-1 y gemini-transcribe-live-1 para transcribir audio grabado y audio en vivo.
- Ejemplo de cliente separado para la API en tiempo real con versión v1beta.
- Ejemplo de uso de herramientas como búsqueda en Google y funciones propias en tiempo real.
- Ejemplo de tokens temporales restringidos para usar desde web o móvil sin exponer la clave de API principal.

## Avisos
- Se necesita una clave de API de Gemini (variable GEMINI_API_KEY).
- Se debe instalar la librería google-genai (versión 3.2.0 o superior; 3.8.0 o superior para transcripción).
- La API en tiempo real requiere la versión v1beta de la API.
- Algunos ejemplos están pensados para Google Colab y piden guardar la clave de API en un secreto de Colab.
- gemini-4-live no soporta code_execution integrado; para eso se debe usar gemini-3.1-flash-live-preview.
- Límites de transcripción: hasta 8 horas por solicitud, hasta 93 idiomas, hasta 8 hablantes en diarización para grabaciones de hasta 15 minutos, hasta 1,000 términos en vocabulario personalizado.
- Transcripción en vivo: hasta 10 minutos de streaming continuo y 88 idiomas.
- El material no menciona costos ni licencia de uso de la API (sin confirmar).

## ¿Sirve para sus proyectos?
Sí. Porque enseña a conectar con la API de Gemini usando Python, usar modelos en tiempo real, transcripción y herramientas, lo cual sirve para proyectos personales con IA, conectores a APIs, apps web y automatizaciones. Los ejemplos son de acceso gratuito, aunque se necesita una clave de API de Google y podría haber costos al usar la API (sin confirmar).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
