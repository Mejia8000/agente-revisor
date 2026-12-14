# NVIDIA/SkillSpector

_Se revisaron los cambios: 116 commits, 77 archivos._

EN UNA LÍNEA: SkillSpector es un escáner de seguridad de NVIDIA para habilidades de agentes de IA que busca riesgos antes de instalarlos.
UTILIDAD: alta

## Qué es
Hechos:
- Es un escáner de seguridad para habilidades de agentes de IA (skills).
- Detecta vulnerabilidades, patrones maliciosos, inyección de prompts, extracción de datos y riesgos de la cadena de suministro.
- Funciona con habilidades de Claude Code, Codex y MCP.
- Es un repositorio de NVIDIA con 29.663 estrellas.
- Los archivos nuevos llevan licencia Apache-2.0.
- Puede ejecutarse con Docker.
- Tiene un modo sin modelo de lenguaje (`--no-llm`) y un modo con análisis de modelos de lenguaje que requiere claves de API.

Suposiciones:
- Que el escáner en sí no tiene costo (sin confirmar, aunque el código es abierto).
- Que NVIDIA lo mantiene activamente (sin confirmar).

## Qué cambió
Hechos (según los cambios mostrados):
- Se agregó la credencial de MiniMax a la lista de secretos que se ocultan en los reportes.
- El contenedor Docker ahora ejecuta como un usuario no privilegiado por defecto.
- Se agregó comprobación de privilegios peligrosos en Docker (`--privileged`, `--pid=host`) y en manifiestos de Kubernetes (`securityContext: privileged`).
- Si hay un hallazgo CRITICAL activo, la recomendación pasa a "DO NOT INSTALL" incluso si el puntaje de riesgo es bajo.
- Se mejoró el análisis de comandos Docker dentro de scripts de shell y archivos JSON de configuración.
- Se agregaron límites de tiempo y memoria para evitar que el análisis se bloquee en archivos grandes.
- La variable `SKILLSPECTOR_SSL_VERIFY` ahora acepta una ruta a un certificado CA; ya no se recomienda usar `false`.
- Se agregó una regla de supresión de versión 3 para ocultar hallazgos por el mensaje del detector.
- Se agregaron muchas pruebas automáticas para estos cambios.

Suposiciones:
- Que todos estos cambios ya están en una versión publicada (sin confirmar, el material muestra cambios de código pero no un número de versión).
- Que el modo sin LLM detecta todos los riesgos mencionados (sin confirmar).

## Cosas útiles
- Código abierto bajo licencia Apache-2.0.
- Imagen de Docker lista para usar (`skillspector`).
- Modo sin LLM (`--no-llm`) para no depender de APIs externas.
- Salida en formatos JSON, SARIF, Markdown y terminal.
- Ejemplos de comandos Docker en el README para escanear carpetas locales.
- Código para integrar el escáner en pipelines de integración continua y gates de instalación.
- Herramienta de línea de comandos (CLI) y servidor MCP.

## Avisos
Hechos:
- Requiere Docker para ejecutar el contenedor, o Python para instalar desde el código.
- Para el análisis con modelos de lenguaje se necesitan claves de API (Anthropic, Gemini, Bedrock, MiniMax, etc.), que pueden tener costos externos.
- El análisis tiene límites de tiempo y memoria; algunos hallazgos pueden quedar incompletos si se alcanza un límite.
- La variable `SKILLSPECTOR_SSL_VERIFY` ya no acepta `false`; se debe usar `true` o una ruta a un certificado CA.
- Licencia Apache-2.0.

Suposiciones:
- Que se puede usar con APIs de LLM gratuitas sin costo (sin confirmar, depende del proveedor).
- Que no hay límites ocultos de uso en la versión gratuita (sin confirmar).

## ¿Sirve para sus proyectos?
Sí.
Por qué: Sus proyectos incluyen proyectos personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. SkillSpector revisa la seguridad de habilidades de agentes de IA y configuraciones MCP antes de instalarlas, tiene un modo sin LLM que no requiere claves de API, y puede integrarse en procesos de instalación y automatización. Es útil para revisar habilidades de Claude Code, Codex y MCP.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
