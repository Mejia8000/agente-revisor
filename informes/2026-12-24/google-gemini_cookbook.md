# google-gemini/cookbook

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Se mejoró el script de ejemplo de traducción en vivo para que avise correctamente si falla la herramienta de audio FFmpeg.

UTILIDAD: Baja

## Qué es
Es el repositorio oficial de ejemplos y guías de código de Google ("Cookbook") para aprender a conectar programas y aplicaciones con la inteligencia artificial de Gemini.

## Qué cambió
Se modificó un archivo de ejemplo (`Get_started_LiveTranslate.py`) que traduce transmisiones de audio en tiempo real:
- Ahora el código comprueba si la herramienta externa FFmpeg falló al leer el audio de una dirección web (URL).
- Se asegura de cerrar el proceso de FFmpeg de forma más limpia si la tarea se cancela.
- El script ahora termina devolviendo un código de error reconocible por el sistema operativo si algo sale mal durante la traducción o la lectura del audio.

## Cosas útiles
- **Ejemplo de código:** Muestra cómo enviar bloques de audio por internet a la API de Gemini en tiempo real usando Python (`asyncio`).
- **Manejo de procesos:** Código práctico que sirve para controlar FFmpeg desde Python sin que el programa se quede congelado si la transmisión falla.
- *Sin confirmar:* No queda claro en el código si el modelo `"gemini-4-live-translate"` que menciona está abierto para cualquier usuario o si es solo de prueba interna.

## Avisos
- **Requisitos:** Necesitas tener instalado en tu computadora el programa FFmpeg (un software gratuito para manipular audio y video) además de Python.
- **Límites y costos:** El uso de la API en vivo bidireccional suele requerir una clave de API (*API key*); *sin confirmar* si este tipo de conexión en tiempo real tiene acceso dentro de la capa gratuita sin restricciones de cuota o límites de uso.

## ¿Sirve para sus proyectos?
**Sí**, pero únicamente si tienes en mente crear una aplicación web o automatización que escuche transmisiones de audio o radio por internet y las traduzca al instante. Si tus proyectos con IA gratis son para responder texto, resumir documentos o usar modelos propios en local, este cambio específico no te aportará nada nuevo.
