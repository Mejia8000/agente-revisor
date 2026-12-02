# google-gemini/gemini-cli

_Se revisaron los cambios: 3 commits, 33 archivos._

EN UNA LÍNEA: Gemini CLI mejora el control de cancelaciones y tiempos de espera en búsquedas web, permite cerrar sesiones en su protocolo de agentes y amplía la compatibilidad con nombres de variables de Google Cloud.

UTILIDAD: Media

## Qué es
Es una herramienta de código abierto desarrollada en TypeScript/Node.js que permite usar los modelos de inteligencia artificial de Google (Gemini) directamente desde la terminal del sistema. Funciona como un asistente o agente para ejecutar comandos, consultar información y conectarse a herramientas externas.

## Qué cambió
- **Soporte alternativo de variable de entorno:** Ahora, si no existe la variable `GOOGLE_CLOUD_PROJECT`, el sistema busca automáticamente `GOOGLE_CLOUD_PROJECT_ID`. Esto se aplicó en la autenticación, configuración en entornos seguros (sandbox), servicios del servidor y configuración de Cloud Shell.
- **Cierre de sesiones en ACP (Agent Client Protocol):** Se añadió la función para cerrar sesiones activas (`session/close`). Si se cierra una sesión mientras el modelo está respondiendo, la solicitud se cancela limpiamente y se liberan los recursos de memoria.
- **Límite de tiempo en búsquedas web:** La herramienta de búsqueda web ahora tiene un límite máximo de 60 segundos (`WEB_SEARCH_TIMEOUT_MS`). Si la búsqueda se congela o tarda más de un minuto, se detiene y avisa del error en vez de quedarse bloqueada indefinidamente.
- **Detención inmediata de reintentos:** Cuando una petición a la API falla y está esperando para reintentar, si el usuario cancela la acción, el sistema aborta de inmediato sin esperar a los siguientes intentos.

## Cosas útiles
- **Función reutilizable para cancelar promesas (`abortable.ts`):** Un archivo pequeño en TypeScript que permite envolver cualquier operación asíncrona (`Promise`) para cancelarla de inmediato usando un `AbortSignal`, ideal para evitar peticiones colgadas en apps web o automatizaciones.
- **Conectores y APIs:** Ejemplos de integración oficial con las APIs de Gemini y Vertex AI usando el SDK `@google/genai`. Gemini ofrece niveles de uso gratuito mediante llaves de API (Google AI Studio) *(sin confirmar: si tu país o cuenta específica tiene límites de cuota restringidos en este momento)*.

## Avisos
- **Requisitos:** Requiere un entorno de ejecución Node.js reciente para ejecutar código TypeScript/JavaScript.
- **Licencia:** Apache-2.0 (permite uso personal y comercial con atribución).
- **Costos:** Si se utiliza autenticación por Google Cloud (Vertex AI) se requiere una cuenta de facturación y puede generar cobros si se superan los niveles gratuitos. Para uso sin costo, se suele recomendar usar directamente una clave gratuita de Gemini API (`GEMINI_API_KEY`).
- **Límites:** Las búsquedas web ahora se cortan forzosamente tras 60 segundos de inactividad o lentitud.

## ¿Sirve para sus proyectos?
**Sí.** 
- **Para automatizaciones:** Puedes invocar la herramienta directamente desde la terminal o scripts para procesar tareas con IA.
- **Para conectores y modelos propios:** La nueva función utilitaria `abortable` y la lógica de reintentos con `AbortSignal` te sirven como código base listo para copiar y pegar en tus propias aplicaciones web, evitando que llamadas a APIs externas queden colgadas si el usuario cancela o se pierde la conexión.
- **Para IA gratis:** Permite interactuar con Gemini usando claves de API gratuitas sin necesidad obligatoria de configurar un proyecto de pago en Google Cloud.
