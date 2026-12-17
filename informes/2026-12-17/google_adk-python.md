# google/adk-python

_Se revisaron los cambios: 10 commits, 30 archivos._

EN UNA LÍNEA:
Actualización a la versión 2.17.0 de la librería de Google para crear agentes de inteligencia artificial en Python, con mejoras de seguridad, soporte para servidores MCP y correcciones en herramientas y autenticación.

UTILIDAD: Media

## Qué es
Es el kit oficial de desarrollo de Google en Python (`google/adk-python`) para programar, evaluar y desplegar agentes de inteligencia artificial interactivos, flujos de trabajo multiagente y conexiones con herramientas externas o protocolos como MCP (Model Context Protocol).

## Qué cambió
En esta actualización (versión 2.17.0 y últimos cambios):
- **Exportación a MCP**: Ahora se puede exportar una aplicación entera (`App`) como un servidor del protocolo MCP (`to_mcp_server`).
- **Actualización de contexto en vivo**: Se pueden actualizar las instrucciones del sistema y las herramientas en sesiones en directo de Gemini sin tener que reconectar (`RunConfig.enable_live_context_updates`).
- **Clasificadores y decisiones**: `ClassifierNode` permite agrupar varias preguntas de clasificación en una sola llamada, y el clasificador por defecto pasa a ser `gemini-decision-2`.
- **Correcciones en autenticación OAuth2**: El canje de códigos OAuth2 ahora es asíncrono (evita congelar el bucle principal de la aplicación) y añade un bloqueo para evitar que dos llamadas simultáneas intenten canjear el mismo código de un solo uso a la vez.
- **Manejo de archivos y almacenamiento (Artifacts)**: Se añadieron URLs firmadas y autenticadas en `FsspecArtifactService`. Se bloquean choques de nombres en sistemas de archivos locales/jerárquicos (por ejemplo, guardar un archivo llamado `report` y una carpeta `report/0`).
- **Seguridad en agentes y modelos**:
  - Por defecto se bloquean las rutas de archivos elegidas por llamadas externas en agentes A2A (`FileUriPolicy`).
  - Las llamadas a funciones sin argumentos en LiteLLM ahora envían `{}` en lugar de `null`.
  - Los valores de enumeraciones que no son texto (como números en `IntEnum`) se convierten a texto para cumplir con el esquema que espera la API de Gemini.
  - Corrección en la cancelación de conexiones MCP para no dejar conexiones abiertas colgadas.
  - Optimización en `ask_data_agent` eliminando una petición previa redundante.

## Cosas útiles
- **Exportación directa a servidores MCP**: Código útil si necesitas que tus agentes de IA expongan sus funciones a otros programas compatibles con MCP (como clientes de escritorio o editores).
- **Compatibilidad con LiteLLM y OpenAI SDK 3.x**: Permite conectar no solo modelos de Google, sino también modelos locales u otros proveedores compatibles a través de LiteLLM.
- **Manejo asíncrono y seguro de OAuth2**: Código de referencia probado en `src/google/adk/auth/` para gestionar autenticaciones de usuarios hacia APIs de terceros en entornos asíncronos (`asyncio`).

## Avisos
- **Costos de APIs**: Aunque la API de Gemini para desarrolladores ofrece un nivel gratuito con límites de uso, varias funciones avanzadas del repositorio están orientadas a Google Cloud (Vertex AI, BigQuery, Firestore) y pueden generar costos si se activan.
- **Requisitos de versiones**: Requiere `gcsfs >= 2026.12.0` si se guarda en Google Cloud Storage y actualiza compatibilidad con `k8s-agent-sandbox >= 0.5`.
- **Cambios que pueden romper código previo**: El clasificador ahora usa por defecto `gemini-decision-2` (lo que puede alterar umbrales previamente calibrados) y se marcaron funciones obsoletas como `@a2a_experimental`.
- **Licencia**: Apache 2.0 (código abierto permisivo).

## ¿Sirve para sus proyectos?
**Sí**, con reservas.
- **Por qué sí**: Sirve si vas a desarrollar agentes en Python que automaticen tareas mediante llamadas a herramientas, conectores MCP o flujos con la API gratuita de Gemini (Google AI Studio) o modelos locales usando LiteLLM.
- **Por qué con reservas**: Si tu objetivo es una arquitectura simple o ligera para apps web personales, esta librería añade bastante complejidad y abstracciones muy pensadas para la infraestructura empresarial de Google Cloud (Vertex AI), por lo que para proyectos pequeños puede resultar excesiva frente a alternativas más directas.
