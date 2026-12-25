# google-gemini/demolab

_Se leyeron 1,392 de 1,392 líneas de código._

EN UNA LÍNEA: Es una colección de herramientas y ejemplos de Google para crear demos y sitios web con los modelos de IA Gemini.

UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio público de Google llamado Gemini DemoLab.
- Contiene "skills", que son guías y scripts para ayudar a programar con modelos Gemini.
- Incluye cuatro skills: investigación profunda, diseño de sitios web, sitios con imágenes en capas y gráficos visuales.
- Los scripts están escritos en Node.js y Python y se conectan a la API de Gemini.
- Se puede instalar en asistentes de programación como Claude Code, Cursor y OpenAI Codex.
- Tiene licencia Apache 2.0, que permite usarlo y modificarlo gratis.
- Google advierte que no es un producto oficialmente soportado.

Suposiciones (sin confirmar):
- Que los modelos llamados Gemini 4 y Nano Banana 3 estén disponibles para cualquier persona.
- Que los porcentajes de preferencia de los usuarios sean reales y no solo pruebas internas de Google.

## Qué hay nuevo
Hechos:
- Scripts para crear imágenes con transparencia nativa usando el modelo Gemini Nano Banana 3.
- Un pipeline de imágenes en resolución 4K que revisa el contraste de colores según la norma WCAG.
- Un programa automático de pruebas (QA) que toma capturas de pantalla en varios tamaños de pantalla.
- Un script de Python para llamar a la API de Gemini desde la terminal.

Suposiciones (sin confirmar):
- Que estas funciones no existían antes en otros repositorios de Google.

## Cosas útiles
Hechos:
- Código reutilizable para generar imágenes, limpiar capas de imagen, revisar transparencia y auditar contraste de texto.
- Código reutilizable para capturar pantallas automáticamente y revisar si el texto se lee bien sobre el fondo.
- Ejemplos de cómo conectar con la API de Gemini desde Node.js y Python.
- Instrucciones para instalar las skills en diferentes editores y asistentes de IA.

Suposiciones (sin confirmar):
- Que el código funcione igual en proyectos personales sin necesidad de cambios importantes.

## Avisos
Hechos:
- Se necesita una clave de API de Gemini (variable GEMINI_API_KEY o GOOGLE_API_KEY).
- Se necesita instalar Node.js y Python, además de librerías como sharp, playwright y @google/genai.
- Algunos scripts usan la versión v1beta de la API, que puede cambiar sin aviso.
- Google dice que no es un producto oficialmente soportado y no participa en su programa de recompensas por fallos de seguridad.
- No se mencionan precios ni límites de uso de la API en este material.

Suposiciones (sin confirmar):
- Que exista un plan gratuito permanente para la API de Gemini.
- Que usar la API no genere costos para proyectos personales.

## ¿Sirve para sus proyectos?
Sí. El código es gratuito y de código abierto, y puede ayudar a crear conectores a la API de Gemini, apps web y automatizaciones. Sin embargo, se necesita una clave de API de Gemini y no se confirma si su uso es totalmente gratis ni si los modelos mencionados están disponibles para todos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
