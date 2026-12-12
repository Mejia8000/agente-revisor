# google/adk-python

_Se revisaron los cambios: 22 commits, 84 archivos._

EN UNA LÍNEA: El kit de herramientas de Python para agentes de IA de Google recibió muchas correcciones y nuevas funciones, como autenticación por token y reintentos de flujos.

UTILIDAD: alta

## Qué es
Es un kit de herramientas de código abierto en Python para crear, evaluar y desplegar agentes de IA con flexibilidad y control. El repositorio tiene 22,626 estrellas. Incluye agentes, flujos de trabajo, sesiones, herramientas y conexiones a servicios como BigQuery, Spanner, Pub/Sub, GCS, Bigtable, Data Agent, MCP, OpenAPI y A2A. También trae un servidor de API para exponer los agentes.

## Qué cambió
Hechos:
- Se corrigieron errores en el corredor de agentes (runner) cuando la sesión está vacía o no hay mensaje de entrada.
- Se agregó un límite de 16,384 caracteres para esquemas de salida de MCP y la opción include_output_schema para enviarlos o no al modelo.
- Se agregó autenticación Bearer opcional para el servidor de API usando la variable de entorno ADK_API_TOKEN.
- El ejemplo de reembolso con aprobación humana ahora exige confirmación para montos de $100 o más.
- Las reglas de contribución son más estrictas: pruebas obligatorias, pull requests pequeños y posible cierre temprano de pull requests.
- Las métricas de eficiencia en evaluaciones son informativas y no aprueban ni rechazan automáticamente.
- Los flujos de trabajo ahora pueden pausar herramientas por confirmación o autenticación, y tienen métodos should_retry y get_retry_delay.
- Las sesiones SQLite ahora guardan eventos en lotes dentro de una transacción y aceptan session_id=None como espacio de usuario.
- Las funciones síncronas de herramientas de Google Cloud ahora corren en hilos para no bloquear el programa principal.

Suposiciones (sin confirmar):
- Que todos estos cambios ya están publicados y listos para usar en producción.
- Que la autenticación con ADK_API_TOKEN protege el servidor en cualquier entorno.

## Cosas útiles
- Ejemplo de código reutilizable: flujo de reembolso con aprobación humana y confirmación en contributing/samples/a2a/a2a_human_in_loop.
- Middleware de autenticación Bearer (ADK_API_TOKEN) para proteger endpoints del servidor de API.
- Clase RetryConfig con métodos should_retry y get_retry_delay para flujos de trabajo.
- Conexiones a herramientas de Google Cloud (BigQuery, Spanner, Pub/Sub, GCS, Bigtable, Data Agent) que corren en hilos.
- Opción include_output_schema para herramientas MCP.
- Ejemplos de pruebas unitarias que se pueden copiar para validar agentes y flujos.

## Avisos
- Requisitos: se necesita Python y, para algunas integraciones, cuenta y credenciales de Google Cloud.
- Licencia: los archivos muestran licencia Apache 2.0.
- Costos: el kit es de código abierto, pero usar modelos de IA y servicios de Google Cloud puede generar cargos (sin confirmar si hay un nivel gratuito suficiente para proyectos personales).
- Límites: los esquemas de salida de MCP mayores a 16,384 caracteres se descartan por defecto; los hilos de Python no se pueden detener por tiempo de espera.
- Riesgos: hay muchos cambios recientes y algunas funciones internas pueden cambiar sin aviso.

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones porque incluye conectores a APIs (MCP, OpenAPI, servicios de Google), permite definir agentes con modelos propios, tiene un servidor de API para apps web y flujos de trabajo para automatizaciones. Además hay ejemplos de código y autenticación opcional para exponer APIs de forma sencilla.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
