# google/adk-python

_Se revisaron los cambios: 5 commits, 20 archivos._

EN UNA LÍNEA: Actualización del marco de agentes de Google que añade soporte para llamadas a herramientas con DeepSeek-V3.1, automatiza la autenticación OAuth2 de servidor y optimiza el guardado en bases de datos.

UTILIDAD: Media

## Qué es
Es un conjunto de herramientas de código abierto en Python creado por Google (Agent Development Kit o ADK) para diseñar, evaluar y desplegar agentes de inteligencia artificial mediante código, gestionando sesiones, llamadas a herramientas y flujos de trabajo.

## Qué cambió
- **Autenticación OAuth2 desatendida:** Al conectar con APIs externas mediante OpenAPI que usan el flujo de credenciales de cliente (`client_credentials`), el sistema ya no pide confirmación interactiva al usuario; obtiene y renueva el token directamente en segundo plano. Además, oculta la clave secreta (`client_secret`) al guardarla.
- **Soporte de herramientas para DeepSeek-V3.1:** El conector con LiteLLM ahora puede leer el formato específico de llamadas a herramientas que utiliza DeepSeek-V3.1 y maneja mejor los errores si aparecen caracteres especiales o textos incompletos dentro del JSON.
- **Guardado en base de datos en una sola transacción:** La clase `DatabaseSessionService` ahora procesa listas de eventos por lotes (`append_events`) dentro de una única transacción SQL en lugar de hacer una por cada evento. Si falla la escritura o la sesión cambió en el almacenamiento, se cancela todo el lote para no dejar datos corruptos.
- **Emisión de eventos en funciones de respuesta (callbacks):** Si un callback (`before_agent_callback` o `after_agent_callback`) solo define acciones (como detener el ciclo con `escalate` o pasar el control a otro agente), ahora se emite el evento correspondiente aunque no devuelva texto ni modifique variables.
- **Relleno automático de URLs en OpenAPI:** Al procesar especificaciones de APIs con direcciones que tienen variables (por ejemplo `{region}` o `{basePath}`), el sistema las sustituye automáticamente por los valores por defecto configurados en la especificación.

## Cosas útiles
- **Compatibilidad con modelos abiertos/económicos:** El analizador de LiteLLM ahora interpreta correctamente las llamadas a funciones de DeepSeek-V3 y DeepSeek-V3.1.
- **Conectores a APIs sin costo adicional:** El módulo `OpenApiSpecParser` y `RestApiTool` permiten enlazar cualquier API web externa usando su archivo de especificación OpenAPI.
- **Persistencia local gratis:** Puedes guardar las sesiones y estados de tus agentes en SQLite local mediante `DatabaseSessionService('sqlite+aiosqlite:///...')` sin necesidad de pagar por bases de datos en la nube.

## Avisos
- **Requisitos:** Requiere Python y librerías auxiliares como SQLAlchemy (para persistencia), FastAPI/Pydantic y LiteLLM (para modelos que no sean de Google).
- **Licencia:** Apache 2.0 (código abierto, de uso libre).
- **Costos:** La biblioteca es gratuita, pero conectarse a modelos mediante APIs externas comerciales puede generar costos del proveedor (sin confirmar si planeas usarla únicamente con modelos locales o APIs de nivel gratuito).
- **Límites en llamadas a funciones:** Si DeepSeek genera argumentos con errores de sintaxis JSON o anidaciones excesivas, la llamada a la herramienta se descarta y se ignora para evitar que el programa se cuelgue.
- **Comportamiento de interrupción:** Activar `escalate` en un `before_agent_callback` no cancela la ejecución del agente actual inmediatamente; este se ejecuta una vez a menos que el callback devuelva contenido de forma explícita.

## ¿Sirve para sus proyectos?
Sí.
- **Para conectores a APIs y automatizaciones:** Permite conectar cualquier servicio web mediante OpenAPI de forma automática, resolviendo tokens OAuth2 de servidor a servidor sin requerir que una persona inicie sesión manualmente.
- **Para modelos propios o gratuitos:** Su integración con LiteLLM facilita trabajar con modelos como DeepSeek-V3.1 para ejecutar acciones y herramientas estructuradas.
- **Para aplicaciones web:** El sistema de sesiones optimizado para bases de datos (incluyendo SQLite local) permite guardar el historial de conversaciones y estados de los usuarios de forma segura y eficiente.
