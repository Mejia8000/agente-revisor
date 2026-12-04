# google/adk-python

_Se revisaron los cambios: 5 commits, 16 archivos._

EN UNA LÍNEA: Actualización 2.16.0 de la librería de Google en Python para crear agentes de IA, con mejoras de seguridad, validación de respuestas y control de reintentos.

UTILIDAD: Media

## Qué es
Es una librería de código abierto en Python creada por Google para construir, probar y ejecutar agentes de Inteligencia Artificial. Permite crear flujos de trabajo automáticos donde la IA toma decisiones y usa herramientas externas.

## Qué cambió
* **Verificación de información (`GroundingPlugin`):** Permite comprobar si las respuestas del agente concuerdan con hechos y datos proporcionados en la sesión para reducir datos inventados.
* **Optimización de agentes (`GridSearchAgentOptimizer`):** Permite probar automáticamente distintas combinaciones de configuraciones y medir cuál funciona mejor.
* **Carga de habilidades desde texto (`load_skill_from_markdown`):** Ahora se pueden definir habilidades o instrucciones para los agentes usando documentos en formato Markdown (`.md`).
* **Soporte para `google-genai` versión 3.x:** Actualizada la compatibilidad con la librería de modelos de Google.
* **Mejoras de seguridad:**
  * Se bloquean accesos a archivos fuera de la carpeta permitida (usando `..`) en entornos remotos aislados.
  * El almacén de tareas en memoria ahora elimina automáticamente las tareas finalizadas después de 1 hora o al llegar a 10.000 registros.
  * No se intenta usar certificados cliente (mTLS) al conectar con servidores MCP si la dirección web no usa conexión segura (`https`).
* **Cambio importante que rompe compatibilidad:** La configuración de reintentos (`retry_config`) en los flujos de trabajo (`Workflow`) ahora queda fija desde el inicio; si se intenta modificar después de crear el objeto, dará un error.
* **Corrección de errores:** Se descartan llamadas a herramientas que lleguen con formato de texto (JSON) roto en transmisiones en vivo, y se evita que los reintentos de un paso repitan resultados erróneos anteriores.

## Cosas útiles
* **Carga sencilla de instrucciones:** La función `load_skill_from_markdown` permite estructurar la lógica de tus agentes usando archivos de texto legibles.
* **Conectividad MCP (Model Context Protocol):** Incluye mejoras para enlazar agentes con herramientas externas mediante el protocolo MCP.
* **Compatibilidad con APIs de Gemini:** Al admitir la versión actual de la librería de Gemini, se puede conectar a los modelos de Google.

## Avisos
* **Requisitos:** Requiere Python (por el tipo de sintaxis usada, se asume al menos Python 3.10 o superior - *sin confirmar*).
* **Costos:** La librería es gratuita, pero varias funciones avanzadas integradas (como Eventarc, BigQuery o Gemini Decisions) requieren servicios de Google Cloud que pueden tener costo si se supera el uso gratuito.
* **Límites de memoria:** En su modo por defecto para tareas en segundo plano, sólo retiene hasta 10.000 tareas o 1 hora de antigüedad.
* **Licencia:** Código abierto bajo licencia Apache 2.0 (permite uso personal y comercial).

## ¿Sirve para sus proyectos?
**Sí.** Es útil para tus automatizaciones y para conectar agentes a APIs de inteligencia artificial (como la capa gratuita de Gemini). Además, el soporte de servidores MCP te ayuda a integrar funciones externas. No obstante, si tu prioridad absoluta es usar únicamente modelos propios ejecutados en local sin depender del ecosistema de Google, gran parte de los añadidos de esta versión no te aportarán mucho valor directo.
