# google/adk-python

_Se revisaron los cambios: 28 commits, 171 archivos._

EN UNA LÍNEA: Actualización menor (v2.17.1) del framework de agentes de Google que corrige el manejo de nombres de modelos Gemini, propagación de sesiones a LiteLLM y limpieza de credenciales en registros.
UTILIDAD: Media

## Qué es
Es el SDK oficial en Python de Google para crear, evaluar y desplegar agentes de inteligencia artificial avanzados, con soporte para múltiples modelos (Gemini, OpenAI, Anthropic, LiteLLM), llamadas a herramientas (tools) y flujos de trabajo (workflows).

## Qué cambió
- **Soporte de nombres Gemini sin versión:** Nombres directos como `gemini-flash-latest` ahora se reconocen automáticamente como modelos modernos y reciben la configuración adecuada de pensamiento/razonamiento (`thinking_level`).
- **Trazabilidad en LiteLLM:** Envía automáticamente el ID de sesión de ADK (`x-litellm-session-id`) a proxies de LiteLLM para poder correlacionar llamadas.
- **Corrección de conteo de tokens:** Evita duplicar el conteo de tokens de razonamiento (`reasoning_tokens`) en las respuestas recibidas a través de LiteLLM.
- **Seguridad en logs y telemetría:** Se ocultan automáticamente contraseñas, claves privadas y credenciales en nombres de variables en formato camelCase (como `apiKey`) en BigQuery y logs de depuración.
- **Herramientas y MCP:**
  - Evita bloqueos en llamadas a servidores MCP si el transporte falla a mitad de una llamada.
  - La herramienta `load_mcp_resource` ahora respeta la confirmación del usuario si está configurada.
  - Se corrigió la integración con LangChain para que las herramientas estándar no soliciten configuraciones no deseadas al modelo.
- **Compatibilidad con esquemas JSON:** Respeta los valores que pueden ser nulos (`nullable`) al interactuar con proveedores externos como OpenAI o Anthropic.
- **Normalización en Windows:** Protege el guardado de archivos frente a nombres reservados de dispositivos (como `NUL`, `CON`) o nombres terminados en punto o espacio.

## Cosas útiles
- **Conectores y modelos:** Conexión estandarizada a modelos de Google (Gemini), Anthropic (Claude), OpenAI y cualquier modelo servido mediante LiteLLM Proxy.
- **Patrón de configuración extensible:** Nueva guía en la documentación interna para definir clases base con argumentos de tipo `config: MethodConfig | None = None` para evitar errores al extender servicios como bases de datos de sesiones o memoria.

## Avisos
- **Requisitos:** Requiere Python 3.11, 3.12, 3.13 o 3.14 (con dependencias fijadas actualizadas).
- **Licencia:** Apache 2.0 (código abierto y permisivo).
- **Costos:** La librería es gratuita, pero conectarse a las APIs de Gemini, OpenAI o Anthropic requiere sus respectivas claves y puede generar cobros según el proveedor.
- **Riesgos:** Ninguno grave; la versión 2.17.1 no introduce cambios incompatibles (*breaking changes*) y se enfoca en corrección de errores.

## ¿Sirve para sus proyectos?
**Sí.**
- **Conectores a APIs y modelos:** Sirve como base si buscas orquestar agentes que alternen entre Gemini y proveedores compatibles con OpenAI o LiteLLM.
- **Automatizaciones y herramientas:** Muy útil si necesitas flujos que llamen funciones externas (herramientas locales o servidores MCP) y requieran guardar el estado de las conversaciones de manera confiable.
