# google/adk-python

_Se revisaron los cambios: 2 commits, 4 archivos._

EN UNA LÍNEA: El kit de herramientas de Google para agentes de IA en Python recibió dos correcciones: una ignora grupos de eventos vacíos al crear casos de prueba y otra retrasa el registro de solicitudes al modelo hasta que estén listas.

UTILIDAD: media

## Qué es
- google/adk-python es una herramienta gratuita y de código abierto en Python para crear, evaluar y desplegar agentes de inteligencia artificial con control y flexibilidad.
- El repositorio tiene 22,626 estrellas.
- Se revisaron dos cambios recientes descritos como correcciones de errores.

## Qué cambió
Hechos (lo que muestra el material):
1. En el archivo evaluation_generator.py:
   - Se agregó una función para obtener solo los eventos activos de una sesión.
   - Ahora se ignoran los grupos de eventos que no tienen mensaje del usuario, respuesta final ni eventos registrados (por ejemplo, solo cambios de estado). Antes esos grupos podían crear una invocación vacía que fallaba al reproducirse.
   - Se eliminan primero los eventos borrados por un "rewind" de sesión y su marcador.
   - Se agregaron pruebas para estos casos.
2. En el archivo bigquery_agent_analytics_plugin.py:
   - Se cambió el registro de solicitudes al modelo (LLM_REQUEST): ya no se registra de inmediato en la función before_model_callback; se guarda temporalmente y se emite después, en otro punto (por ejemplo, cuando el modelo responde, hay un error o se cierra el programa).
   - Se agregó un límite de 1,024 solicitudes guardadas temporalmente para evitar usar demasiada memoria.
   - Se mejoró el cierre del complemento para intentar guardar las solicitudes pendientes antes de terminar.
   - Se agregaron campos internos para registrar tiempo, contexto de seguimiento (OpenTelemetry) y relación entre agentes padre e hijo.
   - Se modificaron varias funciones de devolución de llamada (callbacks) para escribir las solicitudes guardadas en los momentos adecuados.

Suposiciones (sin confirmar):
- Que estos cambios evitan pérdida de datos o errores al cerrar el programa.
- Que el complemento se conecta al servicio BigQuery de Google (el nombre del archivo lo sugiere, pero el material no lo explica).

## Cosas útiles
- Código de prueba reutilizable: ejemplos de cómo convertir eventos de sesión en casos de evaluación y cómo saltar eventos solo de estado o rewind.
- El repositorio es gratuito y de código abierto.
- No se muestran modelos, APIs ni ejemplos de código listos para copiar fuera de las pruebas unitarias.

## Avisos
- Requiere instalar y conocer el kit ADK de Google para Python.
- Si se usa el complemento de BigQuery, podría generar costos en el servicio de BigQuery de Google (sin confirmar precios exactos).
- El cambio en before_model_callback modifica cuándo se registra la solicitud al modelo; si algún proyecto depende del registro inmediato, podría notar diferencias (sin confirmar impacto en proyectos externos).
- El material dice que es de código abierto, pero no muestra la licencia exacta (sin confirmar).

## ¿Sirve para sus proyectos?
Sí, si usan el kit ADK de Google en Python para crear agentes, conectores a APIs o automatizaciones, porque corrige errores en la evaluación y en el registro de datos. No, si no usan este kit o no usan BigQuery, porque los cambios solo afectan a esas funciones internas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
