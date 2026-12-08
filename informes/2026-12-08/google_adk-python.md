# google/adk-python

_Se revisaron los cambios: 14 commits, 46 archivos._

EN UNA LÍNEA: Kit de herramientas de Google en Python para crear agentes de inteligencia artificial que ahora actualiza instrucciones en tiempo real y soporta el nuevo SDK de OpenAI.

UTILIDAD: Media

## Qué es
Es el kit oficial de desarrollo de agentes de Google para Python (ADK). Sirve para programar asistentes y agentes inteligentes que pueden usar herramientas, ejecutar código, conectarse a modelos de lenguaje y automatizar tareas complejas.

## Qué cambió
* **Actualización en vivo de instrucciones y herramientas:** En conexiones continuas (modo "Live"), ahora el sistema puede cambiar las reglas del agente o la lista de herramientas disponibles según cambie el estado de la conversación (pensado principalmente para Gemini 3 o superior).
* **Compatibilidad ampliada con OpenAI:** Se actualizó la configuración para permitir el uso de la versión 3.x de la librería oficial de OpenAI (`openai>=2.20,<4`).
* **Mejor traducción de datos a texto (JSON):** Se corrigió la función que prepara el texto para el usuario (`to_user_content`); ahora acepta fechas, números decimales, identificadores UUID y diccionarios complejos sin romperse, transformándolos a formato JSON limpio.
* **Respuestas de funciones más limpias:** En los ejemplos que se le pasan al modelo ("few-shot"), las respuestas de las funciones ahora se envían en formato JSON sin campos vacíos innecesarios.
* **Manejo de errores y cancelaciones:** Si una petición de streaming falla o el usuario cancela la tarea, el sistema ahora preserva el error original de la API en lugar de ocultarlo con un fallo de lectura.
* **Mejoras en ejecución de código:** El ejecutor de código dentro de contenedores (Docker) ahora maneja correctamente archivos vinculados ("hard links") sin superar los límites de tamaño.

## Cosas útiles
* **Compatibilidad con modelos:** Se puede conectar tanto con la API de Gemini como con la API de OpenAI (incluyendo servidores locales o proveedores gratuitos compatibles con el formato de OpenAI).
* **Código de referencia para herramientas dinámicas:** En la documentación nueva (`live/context_updates`) se muestra cómo cambiar las herramientas de un agente a mitad de conversación (por ejemplo, ocultar una función hasta que el usuario se identifique).
* **Conversión de datos:** La función `to_user_content` sirve como referencia de código para convertir estructuras de datos avanzadas de Python en mensajes válidos para LLMs.

## Avisos
* **Licencia:** Apache 2.0 (código abierto, permite uso personal y comercial).
* **Límites de funciones en vivo:** La actualización de contexto en conexiones abiertas solo está soportada en modelos específicos de Gemini ("Gemini 3 o superior"); en otros modelos esta función se desactiva.
* **Costos y servicios de nube:** Aunque la librería es gratuita, contiene conectores para servicios de pago de Google Cloud (BigQuery, Google Cloud Storage, Vertex AI). Si se usan modelos locales o claves con cuota gratuita (como Google AI Studio), no genera costos, pero se debe evitar configurar servicios de nube de pago.
* **Requisitos:** Requiere Python con librerías modernas como Pydantic y asyncio.

## ¿Sirve para sus proyectos?
**Sí.** 
Te sirve para tus aplicaciones web y automatizaciones porque permite crear agentes con lógica estructurada y conectarlos a modelos de IA. Es especialmente útil ahora que admite el SDK moderno de OpenAI y que facilita enviar datos comunes de aplicaciones web (como fechas y UUIDs) directamente al modelo sin que falle la conversión a texto. Solo debes tener la precaución de usarlo con proveedores de API gratuitos o modelos locales, evitando los módulos que dependen de la infraestructura empresarial de Google Cloud.
