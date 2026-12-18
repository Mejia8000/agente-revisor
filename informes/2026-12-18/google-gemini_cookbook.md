# google-gemini/cookbook

_Se revisaron los cambios: 2 commits, 4 archivos._

EN UNA LÍNEA: Pequeñas correcciones de texto, enlaces rotos y nombres de variables en ejemplos de código de Gemini.

UTILIDAD: Baja

## Qué es
Es el repositorio oficial de recetas y ejemplos prácticos de Google para aprender a conectar y usar la API de inteligencia artificial Gemini con diferentes herramientas (como LangChain, bases de datos vectoriales y llamadas directas).

## Qué cambió
En esta actualización solo hubo correcciones de mantenimiento menores:
- Se actualizó un enlace roto a la documentación de Activeloop en un cuaderno de análisis de código.
- Se borraron comentarios viejos sobre la configuración de Pinecone que ya no aplicaban.
- Se corrigió un error de escritura (decía "API ket" en vez de "an API key") en el ejemplo de MLflow.
- En el script de terminal para WebSockets (`shell_websockets.sh`), se corrigió el comentario para indicar que la variable de entorno que se debe configurar es `$GEMINI_API_KEY` y no `$GOOGLE_API_KEY`.

## Cosas útiles
- **Ejemplo de WebSockets (`shell_websockets.sh`):** Muestra cómo comunicarse con la API Multimodal en vivo de Gemini desde la terminal usando utilidades como `websocat` y `jq`.
- **Enlace a API gratuita:** Se referencia el enlace directo a Google AI Studio (`https://aistudio.google.com/app/apikey`) para generar claves de acceso.
- **Integraciones:** Sirve como guía de referencia para conectar Gemini con LangChain, Pinecone y Deep Lake.

## Avisos
- **Requisitos de herramientas:** Para ejecutar el ejemplo de WebSockets necesitas instalar paquetes en Linux (`sudo apt install jq` y descargar el binario `websocat`).
- **Nombres de variables:** Asegúrate de nombrar tu variable de entorno como `GEMINI_API_KEY` al usar el script de WebSockets para evitar fallos.
- **Límites y costos:** Google AI Studio ofrece un plan gratuito con límites de peticiones por minuto. Superar esos límites requiere una cuenta de pago (sin confirmar si tus proyectos excederán la cuota gratuita).

## ¿Sirve para sus proyectos?
Sí. Aunque los cambios de esta actualización son solo arreglos mínimos de texto, el repositorio en sí contiene conectores y ejemplos directamente reutilizables para integrar la API gratuita de Gemini en tus aplicaciones web y flujos de automatización.
