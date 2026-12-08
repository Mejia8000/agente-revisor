# google/adk-python

_Se revisaron los cambios: 16 commits, 60 archivos._

EN UNA LÍNEA: Actualización del kit de herramientas de Google para crear agentes de IA con mejoras de rendimiento multiagente, mayor seguridad en sesiones y ajustes en APIs de Gemini y OpenAI.

UTILIDAD: Media (útil si desarrollas en Python y buscas conectar modelos de IA con herramientas y APIs externas).

## Qué es
Es el kit oficial de desarrollo de Google (en lenguaje Python) para crear, evaluar y poner a funcionar "agentes" de inteligencia artificial. Permite que modelos como Google Gemini u OpenAI ejecuten herramientas externas (como consultar APIs, buscar en bases de datos o ejecutar código) y colaboren entre sí en tareas complejas.

## Qué cambió
En los últimos 16 cambios se corrigieron fallos y se optimizó el sistema:
- **Mayor velocidad en conversaciones multiagente:** Se redujo entre un 9% y un 16% el tiempo de procesamiento en turnos largos al evitar copias de datos y validaciones redundantes de mensajes entre agentes.
- **Fijación de versión en Gemini:** Ahora las llamadas a la API de desarrollo de Gemini fuerzan la versión `v1beta` por petición (aplicado a generación de texto, sesiones de voz/audio, caché de contexto e interacciones).
- **Mejora para OpenAI:** Las instrucciones del sistema se colocan como el primer mensaje de tipo "desarrollador" para aprovechar el guardado en caché de modelos nuevos. Además, se descarta el parámetro no soportado `stop_sequences` con una advertencia en lugar de fallar con error HTTP 400.
- **Validación de herramientas REST (OpenAPI):** Las llamadas a APIs externas ahora rechazan parámetros de ruta vacíos, con solo espacios o nulos (`None`) antes de enviar la petición.
- **Mayor seguridad en ejecución de código:** El identificador del entorno donde se ejecuta código ahora se calcula combinando obligatoriamente la aplicación, el usuario y la sesión, impidiendo que una sesión manipule o acceda al entorno de otra.
- **Control estricto en transferencia entre agentes:** Ya no se permite transferir el control por error a subagentes configurados exclusivamente para tareas delegadas puntuales (`task` o `single_turn`).
- **Protección de herramientas del sistema:** Se ignoran herramientas externas cuyos nombres con prefijo colisionen con herramientas internas del sistema (como `transfer_to_agent`).
- **Avisos de configuración en Vertex AI:** Se advierte al usuario si intenta usar múltiples nombres de aplicaciones apuntando a un mismo motor de sesiones que no las aísla internamente.

## Cosas útiles
- **Conexión lista a Gemini:** Facilita usar la API de Google Gemini (que cuenta con nivel gratuito para desarrolladores) sin lidiar manualmente con la gestión de sesiones o versiones `v1beta`.
- **Integrador de APIs REST (`RestApiTool` / `OpenAPIToolset`):** Permite convertir una especificación de API estándar (OpenAPI) en herramientas que la IA puede llamar de forma automática y validada.
- **Caché de contexto:** Código integrado para reutilizar contexto largo en Gemini sin reenviarlo en cada turno.
- **Gestores de sesiones ligeros:** Incluye servicios de sesión en memoria (`InMemorySessionService`) y SQLite para guardar el historial sin costo de servidores externos.

## Avisos
- **Requisitos:** Requiere programar en Python (requiere versiones modernas de Python 3, sin confirmar versión mínima exacta en este lote de cambios).
- **Licencia:** Código abierto bajo licencia Apache 2.0 (gratuito para uso personal y comercial).
- **Costos:** La librería es gratuita, pero las llamadas a APIs de modelos comerciales (OpenAI o Google Cloud Vertex AI) pueden tener costo si se superan las cuotas de prueba o gratuitas.
- **Límites:** La API "Responses" de OpenAI ignora las secuencias de parada (`stop_sequences`). Los agentes en modo tarea delegada no admiten saltos directos de flujo mediante `transfer_to_agent`.

## ¿Sirve para sus proyectos?
**Sí**, sirve para tus proyectos si trabajas con Python:
- **Conectores a APIs e IA gratis:** Te da una estructura directa para usar Gemini en su capa gratuita conectándolo a tus propias APIs mediante el lector de OpenAPI (`RestApiTool`).
- **Apps web y automatizaciones:** Ofrece el motor para crear asistentes que recuerdan conversaciones (con bases de datos locales tipo SQLite o en memoria) y ejecutan tareas o herramientas paso a paso de forma confiable.
*(Nota: Si tus aplicaciones web están hechas exclusivamente en JavaScript/Node.js o buscas herramientas visuales sin código, esta librería no te servirá directamente).*
