# google/adk-python

_Se revisaron los cambios: 23 commits, 63 archivos._

EN UNA LÍNEA: Google ADK para Python es un kit de herramientas de código abierto para crear, evaluar y desplegar agentes de IA con control total, y recibió muchas actualizaciones recientes.

UTILIDAD: alta

## Qué es
Hechos:
- Es un toolkit de código abierto escrito en Python.
- Se llama ADK (Agent Development Kit) de Google.
- Sirve para construir, evaluar y desplegar agentes de IA sofisticados.
- Tiene 22,604 estrellas en GitHub.
- Es "code-first": se controla todo por código.
- Incluye ejemplos de código, como un agente bancario en vivo que cambia instrucciones y herramientas durante la sesión sin desconectar.
- Incluye un clasificador de decisiones que llama a la API de Decisiones de Gemini.
- Incluye herramientas para conectar con APIs de Google, OpenAPI, archivos y almacenamiento en la nube.
- Tiene pruebas unitarias y de integración.

Suposiciones: ninguna confirmada por el material.

## Qué cambió
Hechos (de los 23 commits y los archivos modificados):
- Se agregó una advertencia si se usa el modo ANY con herramientas solo de búsqueda integrada (grounding).
- Se agregó un programador opcional de "successive halving" para optimizar agentes más rápido en GridSearchAgentOptimizer.
- Se corrigió la recarga de certificados mTLS rotados en GoogleApiToolset.
- Se corrigió el estado de simulación de entorno para que sea por sesión.
- Se corrigió la validación de auth_config al construir nodos de flujo de trabajo.
- Se corrigió cómo Gemma cita las respuestas de herramientas en sus solicitudes.
- Se agregó soporte para el dialecto MariaDB en los esquemas de sesión.
- Se corrigieron respuestas de callback en support_cfc.
- El cierre automático de issues ahora solo lo hacen mantenedores o colaboradores, no cualquier persona.
- Se limitó la profundidad y las expansiones de referencias en esquemas JSON.
- Se agregó un ejemplo de actualizaciones de contexto en vivo (live context updates).
- Se redujo el tiempo de CPU de pruebas unitarias entre 33% y 37% en cuatro suites lentas.
- Se corrigió la recarga de certificado mTLS y token de cuenta de servicio al recibir error 401.
- Se endurecieron los trabajos de integración continua (GitHub Actions y mypy).
- Se agregó un constructor Timeout que rechaza timeouts de otros orígenes.
- Se rechazan llamadas a herramientas de Apigee con deltas de argumentos incorrectos.
- Se excluyen turnos rebobinados del encadenamiento de Interactions API.
- FsspecArtifactService ahora tiene get_authenticated_url y get_signed_url.
- Se corrigió la decodificación de referencias XML en archivos DOCX.
- Se agregaron pruebas end-to-end de GCS para FsspecArtifactService.
- Se corrigió que parámetros opcionales sin valor por defecto se marquen como requeridos.
- Se trata adk_request_confirmation como interrupción cuando falta long_running_tool_ids.
- GeminiDecisionsClassifier ahora puede llamar a la Decisions API de Vertex AI.

Cambios en integración continua (CI):
- El análisis estático con mypy ahora solo corre en solicitudes de extracción (pull requests) y solo con Python 3.11.
- El tiempo límite de pruebas subió de 10 a 20 minutos.
- Se verifica que se use la versión 0.3.x de a2a-sdk antes de correr ciertas pruebas.

## Cosas útiles
Hechos:
- Código de ejemplo reutilizable en `contributing/samples/live/context_updates/` (agent.py, main.py, README.md).
- Ejemplo de agente bancario en vivo: cambia idioma, verifica identidad con código, consulta saldo y conecta a un banquero.
- Clase `FsspecArtifactService` para guardar y leer archivos en almacenamiento compatible con fsspec (GCS, S3, Azure, local).
- Métodos `get_authenticated_url` (solo GCS) y `get_signed_url` (GCS, S3, Azure) para compartir archivos con tiempo limitado.
- `GeminiDecisionsClassifier` para clasificar texto con opciones tipo elección, puntuación o sí/no.
- `GridSearchAgentOptimizer` para probar muchas combinaciones de parámetros de un agente y elegir las mejores.
- `LoadArtifactsTool` para leer archivos (incluido DOCX) y convertirlos a texto.
- `GoogleApiToolset` para conectar con APIs de Google (por ejemplo, Calendar) con OAuth2 y mTLS.
- Licencia Apache 2.0 (se lee en los encabezados de los archivos nuevos).
- Requiere instalar `fsspec` y el backend del almacenamiento (por ejemplo, `gcsfs` para GCS).

Suposiciones (sin confirmar):
- Que los ejemplos funcionan sin cambios en otros proyectos.
- Que las APIs de Google tienen un nivel gratuito suficiente para proyectos personales.

## Avisos
Hechos:
- Requiere Python.
- Algunas funciones están en `google.adk.labs` y son experimentales: su interfaz puede cambiar entre versiones (por ejemplo, el clasificador de decisiones y FsspecArtifactService).
- El clasificador de decisiones necesita una API key de Gemini Developer API, o credenciales de Vertex AI (solo para proyectos en lista de permitidos).
- La Decisions API de Vertex AI está en acceso temprano, solo funciona desde la ubicación `global` y con el modelo `gemini-decision-exp`.
- `get_authenticated_url` solo funciona en GCS. `get_signed_url` funciona en GCS, S3 y Azure.
- En S3 y Azure, las URLs firmadas solo permiten el método GET y no aceptan `signing_version`.
- Las URLs firmadas expiran (por defecto, una hora).
- Los tests de integración contra GCS real requieren variables de entorno y credenciales de Google Cloud.
- El modo ANY con solo herramientas de grounding puede causar bucles, respuestas vacías o falta de metadatos de búsqueda (se agregó una advertencia al respecto).
- El clasificador no sigue redirecciones para no enviar la API key a otros hosts.

Suposiciones (sin confirmar):
- Los costos exactos de usar modelos de Gemini o Vertex AI (el material no los detalla).
- Los límites de tasa específicos de la API de Decisiones (el material dice que la API los reporta en errores, pero no los lista).

## ¿Sirve para sus proyectos?
Sí.
Por qué:
- Es un kit de herramientas de Python gratuito y de código abierto para crear agentes de IA.
- Incluye conectores a APIs (GoogleApiToolset, OpenAPI, MCP) y permite usar modelos propios o de Google (Gemma, Gemini).
- Tiene ejemplos para apps web (`adk web`) y automatizaciones (agentes que usan herramientas y flujos de trabajo).
- Soporta sesiones, memoria, archivos y ejecución en vivo.
- Se puede usar en proyectos personales sin pagar por el toolkit en sí, aunque usar modelos de Google puede tener costos separados.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
