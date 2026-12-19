# google-gemini/cookbook

_Se revisaron los cambios: 1 commits, 118 archivos._

EN UNA LÍNEA: El repositorio de ejemplos de Google Gemini ahora usa el modelo Gemini Helium como predeterminado en lugar de Gemini 4 Hydrogen.
UTILIDAD: alta
## Qué es
Hecho: Es un repositorio público de Google con ejemplos y guías para usar la API de Gemini.
Hecho: Tiene 18,269 estrellas.
Hecho: Contiene notebooks de Colab, quickstarts en Python, JavaScript y REST, y ejemplos de código listos para ejecutar.

## Qué cambió
Hecho: Se agregó soporte para el modelo "gemini-helium".
Hecho: En muchos archivos, el valor predeterminado de MODEL_ID cambió de "gemini-4-hydrogen" a "gemini-helium".
Hecho: Se agregó "gemini-helium" a las listas de selección de modelos en decenas de notebooks y quickstarts.
Hecho: El README presenta a Gemini Helium como el modelo predeterminado para tareas cotidianas, código, subagentes paralelos y flujos multimodales.
Hecho: El material documenta que Gemini Helium tiene cinco niveles de pensamiento (de "minimal" a "xhigh"), procesamiento automático de video por defecto, ventana de contexto de 1 millón de tokens y hasta 1 millón de tokens de salida.
Hecho: Un notebook de ejemplo muestra un precio estimado de entrada $1.50 por millón de tokens y salida $7.50 por millón de tokens para gemini-helium.
Suposición (sin confirmar): Que Gemini Helium es un modelo nuevo o diferente de Gemini 4 Hydrogen más allá de lo que dice el texto del repositorio.
Suposición (sin confirmar): Que el precio de $1.50/$7.50 aplica a todos los usuarios y no es solo un ejemplo del notebook.

## Cosas útiles
(modelos, APIs o herramientas gratis, ejemplos de código que se puedan reutilizar)
Hecho: Notebooks de Colab listos para usar.
Hecho: Ejemplos de código en Python, JavaScript y REST para llamar a la API de Gemini.
Hecho: Selectores de modelo para cambiar fácilmente entre modelos en los notebooks.
Hecho: Guías de inicio rápido, pensamiento, video, archivos, búsqueda con grounding y caché.
Hecho: Ejemplo de código para estimar costos y verificar el estado de la API.
Hecho: El modelo predeterminado "gemini-helium" se menciona como disponible en niveles gratis y pagos.
Suposición (sin confirmar): Que todos los ejemplos funcionan sin cambios solo cambiando el nombre del modelo.

## Avisos
(requisitos, licencia, costos, límites, riesgos)
Hecho: Se requiere una clave de API de Google Gemini (GEMINI_API_KEY) para ejecutar los ejemplos.
Hecho: Algunos modelos y funciones (como Gemini 4 Neon, Carbon, Argon) están solo en nivel de pago según el README.
Hecho: El caché explícito no está soportado en Gemini Helium ni Gemini 4; se usa caché implícita automática con 95% de descuento en prefijos de 4,096 tokens o más.
Hecho: El parámetro thinking_budget no está soportado en Gemini Helium ni Gemini 4; se usa thinking_level.
Hecho: Algunos notebooks piden instalar el paquete google-genai (versión 3.8.0 o superior).
Suposición (sin confirmar): Que el nivel gratuito tiene límites de uso suficientes para proyectos personales pequeños (el material no especifica esos límites).
Suposición (sin confirmar): Que la licencia del repositorio permite uso comercial (el material no incluye el archivo de licencia).

## ¿Sirve para sus proyectos?
(sus proyectos: proyectos personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones). Di sí o no y por qué.
Sí.
Por qué: Hecho: ofrece ejemplos de código reutilizables para conectores a APIs, apps web y automatizaciones con la API de Gemini, en Python, JavaScript y REST. Hecho: menciona un modelo predeterminado disponible en nivel gratuito (gemini-helium) con contexto grande, útil para proyectos personales sin costo. Suposición (sin confirmar): que el nivel gratuito de Gemini Helium tiene suficientes límites para proyectos personales pequeños.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
