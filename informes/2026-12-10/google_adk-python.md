# google/adk-python

_Se revisaron los cambios: 13 commits, 75 archivos._

EN UNA LÍNEA: El kit de herramientas ADK para Python se actualizó para crear, evaluar y desplegar agentes de inteligencia artificial con más facilidad.
UTILIDAD: alta
## Qué es
Hechos:
- Es un kit de herramientas de código abierto escrito en Python.
- Sirve para construir, evaluar y desplegar agentes de inteligencia artificial con control y flexibilidad.
- El repositorio se llama google/adk-python y tiene 22,610 estrellas.
- Incluye módulos para flujos de trabajo, sesiones, herramientas, evaluación y telemetría.

Suposiciones (sin confirmar):
- Es desarrollado por Google.

## Qué cambió
Hechos:
- Se cambiaron muchos nombres internos de funciones de privados (con guion bajo al inicio) a públicos. Por ejemplo: _is_abort_event ahora es is_abort_event; _ToolCallCountV1Evaluator ahora es ToolCallCountV1Evaluator; _oauth_state_key ahora es oauth_state_key.
- Ahora se acepta el archivo skill.md (en minúsculas) además de SKILL.md para definir habilidades, en carpetas locales y en Google Cloud Storage.
- El plugin de registro (LoggingPlugin) ahora permite configurar límites de texto: max_content_length y max_args_length.
- Se corrigió un error con Groq: ya no se envía reasoning_content en mensajes del asistente, porque Groq lo rechaza.
- Se agregó el mapeo de razones de finalización de OCI (Oracle Cloud Infrastructure) a los códigos de respuesta del modelo de lenguaje.
- Se corrió un problema para que un servicio de sesiones inactivo no impida eliminar un bucle de eventos cerrado.
- La guía de GeminiDecisionsClassifier ahora tiene un ejemplo completo de cómo enrutar un flujo de trabajo con ClassifierNode y Workflow.
- Se agregaron y actualizaron pruebas automáticas para estos cambios.

Suposiciones (sin confirmar):
- Que estos cambios hacen que el código sea más fácil de mantener.
- Que los nuevos nombres públicos no volverán a cambiar pronto.

## Cosas útiles
Hechos:
- Ejemplo de código en Python para crear un clasificador que dirige tickets de soporte a agentes de facturación o técnicos.
- Clases para evaluar cuántas herramientas se usan, cuántas llamadas al modelo se hacen, cuántos tokens se gastan y cuánto tarda cada ejecución.
- Plugin de registro con truncamiento de texto configurable.
- Validador de URLs que bloquea direcciones internas o peligrosas.
- Soporte para MCP (Model Context Protocol) para conectar herramientas externas.
- Ejemplos de prueba que se pueden copiar y reutilizar en otros proyectos.

Suposiciones (sin confirmar):
- Que todo este código se puede usar sin pagar por el kit en sí.
- Que los ejemplos de documentación funcionan sin cambios en otros proyectos.

## Avisos
Hechos:
- Es software de código abierto.
- Algunas funciones cambiaron de nombre; si un proyecto usa las versiones antiguas con guion bajo, podría dejar de funcionar hasta que se actualice.
- El material menciona Vertex AI y Google Cloud en algunas partes del código y la documentación.
- No se menciona el tipo de licencia en el material revisado.
- No se mencionan costos específicos por usar este kit.

Suposiciones (sin confirmar):
- Que usar Vertex AI o Google Cloud puede requerir cuenta propia y generar costos por uso.
- Que usar modelos de lenguaje externos (como Groq o Anthropic) puede tener costos aparte.
- Que no hay costo por descargar el código base.

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones, porque es un kit de Python para crear agentes de IA, conectar servicios, evaluar resultados y automatizar tareas. Tiene ejemplos de código y es de código abierto. Solo hay que revisar si las funciones de Google Cloud que se quieran usar tienen costo.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
