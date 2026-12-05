# google/adk-python

_Se revisaron los cambios: 5 commits, 15 archivos._

EN UNA LÍNEA:
Correcciones internas en el SDK de agentes de Google para el manejo de sesiones en entornos aislados, flujos de trabajo pausados y compatibilidad con Gemini Live.

UTILIDAD:
Media.

## Qué es
Es el repositorio de **Google ADK para Python** (Agent Development Kit), un conjunto de herramientas y código para construir, evaluar y poner a funcionar agentes de inteligencia artificial y flujos de trabajo (workflows).

## Qué cambió
- **Aislamiento en ejecución de código:** La clase que maneja los entornos de prueba aislados (`AgentEngineSandboxCodeExecutor`) ahora guarda las asociaciones de las sesiones en la memoria del proceso local (con control de concurrencia y un límite de 1024 sesiones en caché), en lugar de leer el nombre del entorno desde el estado de la sesión, evitando filtraciones entre usuarios.
- **Flujos de trabajo pausados (HITL):** Al pausar un flujo (por ejemplo, para pedir confirmación humana) y reanudarlo, ahora se restaura correctamente la entrada inicial del nodo de un solo turno (`single_turn`) sin duplicarla ni romper el historial de respuestas de herramientas.
- **Copia de nodos paralelos:** Al clonar nodos configurados como trabajadores paralelos (`Node.model_copy`), se mantiene intacta la bandera que define si deben volver a ejecutarse al reanudar (`rerun_on_resume`).
- **Compatibilidad con Gemini Live:** Se preparó la lógica interna para soportar modelos "Gemini 4 o superior" en modo en vivo (desactivando opciones de diálogo afectivo y audio proactivo no soportadas).
- **Manejo de llamadas a funciones en streaming:** Se corrigió la lectura del identificador de llamada (`call_id`) cuando llega como parte de un paso en la respuesta por partes.

## Cosas útiles
- **Sin nuevos recursos gratuitos:** No se introducen modelos nuevos de código abierto ni APIs gratuitas en estos cambios.
- **Referencia técnica:** Si necesitas implementar una caché segura en memoria en Python con control de hilos por usuario/sesión y límite de tamaño (tipo LRU usando `OrderedDict`), el archivo `src/google/adk/code_executors/agent_engine_sandbox_code_executor.py` sirve como buen ejemplo de referencia.

## Avisos
- **Requisitos de servicios en la nube:** Gran parte de las funciones avanzadas como la ejecución de código en sandbox dependen directamente de la infraestructura de Google Cloud (Vertex AI / Reasoning Engines), lo cual requiere cuenta en GCP y no es enteramente local.
- **Sin confirmar:** No se detalla en el material si los modelos "Gemini 4 Live" ya están disponibles públicamente o si solo se trata de preparación de código para futuros lanzamientos.

## ¿Sirve para sus proyectos?
**No por ahora**, a menos que decidas usar la arquitectura completa de Google Cloud. Para proyectos personales con APIs gratuitas, modelos locales o automatizaciones ligeras, este kit agrega demasiada complejidad y dependencias atadas al ecosistema empresarial de Google Vertex AI. Te resultará más práctico usar llamadas directas a APIs o librerías más universales.
