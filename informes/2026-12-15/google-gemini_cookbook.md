# google-gemini/cookbook

_Se revisaron los cambios: 4 commits, 5 archivos._

EN UNA LÍNEA: Este repositorio ofrece ejemplos y guías para usar la API de Gemini de Google.
UTILIDAD: alta

## Qué es
Es un conjunto de ejemplos y guías de programación para la API Gemini. Tiene 18,234 estrellas. Los cambios recientes corrigen enlaces, actualizan ejemplos de subida de archivos y cambian nombres de librerías y claves de API.

## Qué cambió
Hechos (lo que muestra el material):
- En el archivo README de inicio rápido de File API, la variable de entorno cambió de GOOGLE_API_KEY a GEMINI_API_KEY.
- En los requisitos de Python del ejemplo de File API, la librería cambió de google-generativeai a google-genai.
- En el ejemplo de Python (sample.py), el programa lee la clave de API de GEMINI_API_KEY o GOOGLE_API_KEY, usa una ruta local (sample_data/gemini_logo.png) en lugar de una ruta fija (/content/image.png), y envía la ruta del archivo directamente.
- En el script de shell (sample.sh), el texto JSON para enviar el nombre del archivo ahora usa comillas dobles.
- Se actualizó el revisor de enlaces (check_all_links.py) para detectar enlaces dentro de imágenes de insignia (badges) en Markdown.
- Se eliminaron enlaces externos muertos de cuadernos de ejemplo, pero ese cambio se deshizo después (revert).

Suposiciones (sin confirmar):
- Que este repositorio es oficial de Google.
- Que GEMINI_API_KEY es el nombre nuevo y correcto de la clave de API.
- Que google-genai reemplaza a google-generativeai.

## Cosas útiles
- Ejemplo de código en Python para subir archivos a la API de Gemini (sample.py).
- Script de shell para subir archivos con curl usando subida por partes (sample.sh).
- Herramienta de Python para revisar enlaces en archivos Markdown y cuadernos (check_all_links.py).
- Ejemplos y guías para usar la API Gemini (según la descripción del repositorio).

## Avisos
- Se necesita una clave de API de Gemini (GEMINI_API_KEY o GOOGLE_API_KEY).
- El ejemplo de Python usa la librería google-genai.
- El script de shell requiere curl y herramientas comunes de Linux/Unix (dd, wc, file, grep, cut).
- Licencia: Apache 2.0 (se lee en los encabezados de los archivos).
- El uso de la API de Gemini puede tener costos o límites (sin confirmar detalles desde este material).
- Algunos cambios se hicieron y se deshicieron, lo que puede indicar que los ejemplos aún se están ajustando (sin confirmar).

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis, conectores a APIs y automatizaciones, porque brinda ejemplos reutilizables de cómo llamar a la API de Gemini y subir archivos, aunque hay que revisar si el uso de la API tiene costo o límites.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
