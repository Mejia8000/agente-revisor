# google/adk-python

_Se revisaron los cambios: 4 commits, 21 archivos._

EN UNA LÍNEA: Se optimizó la selección interna de modelos con una caché por turno, se corrigió la memoria al deshacer mensajes y se documentó el desglose de tiempos de respuesta.

UTILIDAD: Media

## Qué es
Es el kit de desarrollo de agentes de Google para Python (ADK). Sirve para programar asistentes y agentes de inteligencia artificial que pueden usar herramientas, recordar conversaciones anteriores y ejecutar flujos de tareas usando modelos (principalmente de la familia Gemini).

## Qué cambió
* **Corrección al deshacer mensajes en la memoria:** Cuando una conversación se "rebobinaba" (se borraban los últimos turnos) y luego se cargaba una copia guardada anterior, a veces los mensajes borrados volvían a aparecer. Ahora se registran los identificadores de lo que fue rebobinado para evitar que reaparezcan por error.
* **Caché y unificación al consultar el modelo:** Antes, el sistema podía consultar varias veces qué modelo de IA debía responder durante un mismo paso. Ahora se unificó la lectura y se guarda en una caché temporal por petición (`_StepModelCache`), evitando llamadas repetidas innecesarias.
* **Compatibilidad con modelos en vivo y asíncronos:** Se ajustaron las comprobaciones para que el sistema reconozca correctamente qué versión de Gemini se está usando (por ejemplo, Gemini 3) al conectar herramientas de búsqueda o transferencia entre agentes en tiempo real.
* **Documentación sobre medición de tiempos:** Se explicó cómo funciona la métrica de duración (`invocation_duration_v1`), la cual ahora separa el tiempo total en tres partes: tiempo esperando al modelo de IA, tiempo ejecutando herramientas y tiempo que tarda el propio sistema interno (ADK).

## Cosas útiles
* **Desglose de tiempos para optimización:** Con el comando de consola `adk eval`, ahora se puede ver exactamente qué ralentiza al agente (si es la respuesta del modelo, tus herramientas externas o el framework).
* **Gestión de memoria en memoria (`InMemoryMemoryService`):** Código de referencia útil si necesitas implementar un historial de conversación que permita deshacer turnos (*rewind*) sin duplicar datos.

## Avisos
* **Costos y APIs:** El framework es de código abierto, pero su uso principal está diseñado para la API de Gemini o Vertex AI de Google. Aunque Gemini suele tener un nivel gratuito (*free tier*), superar esos límites generará cobros en tu cuenta de Google Cloud (costos exactos dependen de tu proveedor, sin confirmar).
* **Medición de tiempos puntual:** La propia documentación advierte que la medición de duración toma solo una muestra por turno y no hace promedios automáticos, por lo que puede haber variaciones normales de red.
* **Compatibilidad de metadatos:** Para que el conteo de tokens funcione bien, el proveedor del modelo debe devolver esa información en la respuesta; de lo contrario, marcará "no disponible" (`n/a`).

## ¿Sirve para sus proyectos?
**Sí, pero con condiciones:**
* **Para automatizaciones y apps web con Gemini:** Sí, es una buena opción oficial si vas a usar la API de Google Gemini (aprovechando su capa gratuita) y necesitas que la IA use herramientas o mantenga conversaciones con memoria.
* **Para modelos propios o 100% locales (sin conexión externa):** No es la opción más directa. Aunque técnicamente se pueden adaptar otros modelos, este kit está fuertemente acoplado a la infraestructura y formato de Google GenAI/Gemini. Si tu prioridad es usar modelos locales gratis en tu propia máquina (con herramientas como Ollama), frameworks más genéricos o scripts directos te resultarán más sencillos.
