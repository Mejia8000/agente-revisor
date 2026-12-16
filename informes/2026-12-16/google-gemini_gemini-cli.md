# google-gemini/gemini-cli

_Se revisaron los cambios: 1 commits, 6 archivos._

EN UNA LÍNEA: Se mejoró el sistema que recorta respuestas viejas de herramientas en el historial de chat para ahorrar memoria sin hacer cambios innecesarios.

UTILIDAD: Baja

## Qué es
`gemini-cli` es una herramienta de código abierto que permite interactuar con el modelo de inteligencia artificial Gemini directamente desde la pantalla de comandos (terminal).

## Qué cambió
En esta actualización se corrigió la forma en que el sistema limpia y recorta el historial de conversación:
- **Evita repeticiones innecesarias:** Si una respuesta vieja de una herramienta (como la salida de un comando) ya fue recortada, el sistema ya no la vuelve a alterar ni agranda el texto por error.
- **Límite mínimo de ahorro:** Ahora solo se reescribe el historial por falta de memoria si se pueden recuperar al menos 128 KB de espacio (`COLLAPSE_MIN_RECLAIMABLE_BYTES`), evitando procesamientos innecesarios para ganancias diminutas.
- **Mejor conteo de datos:** Se calculan con mayor precisión los tamaños en bytes de respuestas que incluyen imágenes o datos binarios anidados.

## Cosas útiles
- **Ejemplo de gestión de contexto:** El archivo `chatCompressionService.ts` muestra una lógica útil en TypeScript/Node.js para calcular el peso en bytes (`Buffer.byteLength`) y recortar textos largos de historial usando `Intl.Segmenter` (para no romper emojis ni caracteres especiales).
- *Nota:* Este cambio no incluye nuevos modelos, APIs gratuitas ni herramientas externas listas para usar.

## Avisos
- **Requisitos:** Requiere un entorno con Node.js y TypeScript si deseas estudiar o reutilizar su código fuente.
- **Riesgos:** La compresión agresiva del historial borra salidas previas de herramientas; si tu aplicación depende de consultar datos antiguos de comandos, el modelo solo verá un mensaje avisando que el texto fue omitido.
- **Costos y límites:** Es un proyecto de código abierto, pero usar Gemini puede requerir claves de API sujetas a cuotas de uso de Google (sin confirmar en este cambio específico).

## ¿Sirve para sus proyectos?
No.
Por qué: Es una corrección interna para la gestión de memoria dentro de la herramienta de consola de Gemini. No agrega conectores nuevos, no ofrece modelos gratuitos para tus proyectos ni aporta funciones directas para tus aplicaciones web o automatizaciones, a menos que estés programando desde cero tu propio motor de chat y quieras copiar la forma en que recortan historiales largos.
