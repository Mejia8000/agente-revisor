# google-gemini/cookbook

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Se actualizó la guía de webhooks de Gemini para enseñar cómo recibir avisos automáticos al generar video usando la API de interacciones con Gemini Omni en vez de Veo.

UTILIDAD: Media

## Qué es
Es el recetario oficial de código (Cookbook) de Google Gemini, que contiene guías prácticas y ejemplos en cuadernos de programación (Jupyter Notebooks) para aprender a usar sus modelos e integraciones.

## Qué cambió
En la guía rápida de Webhooks (`quickstarts/Webhooks.ipynb`):
- Se cambió el ejemplo de generación de video: antes usaba el modelo Veo con el evento `video.generated`, y ahora usa Gemini Omni (`gemini-omni-1.2-flash`) a través de la API de interacciones (`interactions.create`).
- El evento suscrito en el webhook pasó a ser `interaction.completed`.
- Se configuró el cliente para usar la versión preliminar de la API (`http_options={"api_version": "v1beta"}`), ya que este modelo no está en la versión estable estándar.
- Se añadió un paso para consultar el resultado usando el identificador recibido (`interactions.get`), explicando que el webhook solo avisa que terminó (envía el ID) y no entrega el archivo de video directamente.
- Se corrigieron errores tipográficos en el texto de la guía.

## Cosas útiles
- **Código de ejemplo para Webhooks**: Muestra cómo configurar una función en Google Cloud Run con Node.js y la librería `standardwebhooks` para recibir y verificar notificaciones seguras.
- **Generación asíncrona en segundo plano**: Código en Python para pedir tareas pesadas (como generar video) con `background=True` sin que el programa se quede esperando bloqueado.
- **Modelos mencionados**: `gemini-omni-1.2-flash` y `gemini-omni-1.1-flash`.

## Avisos
- **Requisitos de API**: El modelo `gemini-omni-1.2-flash` requiere especificar la versión `v1beta` en el cliente de Gemini.
- **Costos y límites**: La generación de video por IA y el uso de Google Cloud Run para alojar el webhook pueden tener costos o límites según el plan de uso de tu cuenta de Google Cloud (costo exacto de Gemini Omni sin confirmar en este documento).
- **Licencia**: El repositorio usa licencia de código abierto de Google (Apache 2.0, sin confirmar en este commit específico).

## ¿Sirve para sus proyectos?
**Sí**. Es muy útil si desarrollas automatizaciones o aplicaciones web conectadas a la API de Gemini:
1. En **automatizaciones**, te enseña a trabajar de forma asíncrona: en lugar de dejar un proceso esperando minutos a que la IA genere un video o procese datos por lotes, configuras un webhook que te avisa de inmediato cuando el trabajo termina.
2. En **apps web**, el código de Node.js provisto sirve como plantilla lista para recibir eventos y verificar firmas de seguridad de Google.
