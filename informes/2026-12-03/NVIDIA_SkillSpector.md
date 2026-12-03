# NVIDIA/SkillSpector

_Se revisaron los cambios: 1 commits, 39 archivos._

EN UNA LÍNEA: SkillSpector es un escáner de seguridad de NVIDIA que revisa habilidades de agentes de IA (como MCP, Claude Code y Codex) en busca de riesgos antes de instalarlas, y esta versión actualiza sus modelos de IA predeterminados y refuerza la detección de archivos y rutas peligrosas.

UTILIDAD: alta

## Qué es
- Repositorio público NVIDIA/SkillSpector con 28.639 estrellas.
- Es un escáner de seguridad para habilidades de agentes de IA.
- Detecta vulnerabilidades, patrones maliciosos, inyección de prompts, extracción de datos y riesgos de la cadena de suministro.
- Funciona con habilidades de Claude Code, Codex y MCP.
- Para el análisis con IA requiere una clave de API de un proveedor (OpenAI, Anthropic, Azure, Bedrock, Gemini, Ollama, NVIDIA Build, entre otros); el análisis estático puede funcionar sin proveedor de IA.
- Los cambios mostrados pertenecen al commit "Restore scanner fixes for SkillSpector 2.13.9 (#1270)".

## Qué cambió
Hechos (lo que muestra el material):
- Se actualizaron los modelos de IA predeterminados: OpenAI pasó de gpt-5.4 a gpt-6.1-sol; Anthropic pasó de claude-opus-4-6 y claude-sonnet-4-6 a claude-opus-5-5 y claude-sonnet-5-5.
- El modelo gpt-6.1-sol requiere que la variable SKILLSPECTOR_TEMPERATURE no esté configurada.
- Los modelos Claude 5.5 solo aceptan temperatura 1.0 en el endpoint nativo de Anthropic.
- Se agregó validación para evitar que el archivo de reporte de salida sobrescriba el archivo de entrada, incluso si se usan enlaces simbólicos, enlaces duros o rutas con "..".
- Se agregó detección y análisis de archivos de Microsoft Excel (.xlsx), incluyendo revisión de configuración de impresora y contenido oculto.
- Se mejoró el análisis de configuraciones JSON de servidores MCP para detectar cambios de comandos y claves escritas con códigos unicode.
- Se mejoró el análisis de envenenamiento de herramientas MCP (TP4) con división de código en bloques y límites de bytes y tiempo.
- Se corrigieron expresiones regulares para evitar bloqueos por texto malicioso que cause retroceso exponencial.
- Se cambiaron bloqueos normales (Lock) por bloqueos reentrantes (RLock) en registros de modelos de IA para evitar errores por limpieza de memoria.
- Se agregaron muchas pruebas automatizadas nuevas.

Suposiciones:
- Que los nuevos modelos (gpt-6.1-sol, claude-opus-5-5) estén disponibles y funcionen con SkillSpector: sin confirmar.
- Que los cambios en archivos .xlsx detecten realmente amenazas nuevas sin falsos positivos: sin confirmar.

## Cosas útiles
- Código abierto y gratuito para usar.
- Soporta múltiples proveedores de IA: OpenAI, Anthropic, Azure OpenAI, AWS Bedrock, Google Gemini, Ollama, Minimax, NVIDIA Build y otros compatibles con OpenAI.
- Puede usar Ollama sin clave de API (proveedor local).
- Ejemplos de código reutilizables: validadores de rutas de salida, análisis de archivos ZIP y Office, detección de patrones de cadena de suministro, análisis de configuraciones MCP.
- Variables de entorno configurables: SKILLSPECTOR_PROVIDER, SKILLSPECTOR_MODEL, OPENAI_API_KEY, ANTHROPIC_API_KEY, entre otras.

## Avisos
- Requiere clave de API para el proveedor de IA seleccionado, excepto Ollama y algunos proveedores locales.
- Los modelos predeterminados cambiaron; scripts antiguos pueden apuntar a modelos que ya no son predeterminados.
- Algunos modelos tienen restricciones de temperatura: gpt-6.1-sol no acepta temperatura explícita; Claude 5.5 solo acepta 1.0 en el endpoint nativo de Anthropic.
- El escaneo puede detenerse con código de salida 2 si hay configuración no soportada o si el reporte de salida coincide con un archivo de entrada.
- Hay límites de tamaño de archivo, tiempo de ejecución y cantidad de dependencias analizadas.
- El uso de APIs de IA externas (OpenAI, Anthropic, etc.) puede tener costo según el proveedor: sin confirmar montos.
- La licencia no se especifica en el material proporcionado: sin confirmar.

## ¿Sirve para sus proyectos?
Sí. Es útil para proyectos personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones porque permite escanear habilidades de agentes de IA (como servidores MCP) antes de instalarlas, buscando inyección de prompts, extracción de datos y riesgos de cadena de suministro. Soporta proveedores locales como Ollama sin clave de API, lo que ayuda a mantener costos bajos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
