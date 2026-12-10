# NVIDIA/SkillSpector

_Se revisaron los cambios: 2 commits, 2 archivos._

EN UNA LÍNEA: Una herramienta para revisar y escanear la seguridad de habilidades y complementos de agentes de IA que acaba de poner al día sus componentes internos.

UTILIDAD: Media

## Qué es
Es un programa desarrollado por NVIDIA para analizar la seguridad de las "habilidades" o herramientas que usan los agentes de Inteligencia Artificial (como las de Claude Code, Codex y servidores MCP). Su objetivo es detectar código malicioso, fugas de datos, ataques de manipulación de texto (*prompt injection*) y fallos de seguridad antes de que el usuario las instale en su sistema.

## Qué cambió
En esta actualización no se agregaron funciones nuevas para el usuario; se realizaron tareas de mantenimiento interno:
- Se actualizó la versión mínima exigida de la biblioteca `mcp` (pasó de 1.29.0 a 1.30.0).
- Se añadieron y renovaron dependencias para desarrollo y pruebas (como `langgraph-api`, `msgpack`, `virtualenv` y librerías de comunicación como `grpcio`).

## Cosas útiles
- **Código reutilizable para seguridad:** Sirve como analizador para auditar scripts de terceros si implementas el protocolo MCP (*Model Context Protocol*).
- **Herramienta gratuita:** El proyecto se puede descargar e inspeccionar directamente desde GitHub sin costo inicial.
- *Nota:* En los archivos revisados no se incluyen modelos gratuitos ni APIs de uso libre para generar texto.

## Avisos
- **Requisitos técnicos:** Necesita Python y varias librerías complejas instaladas (como herramientas de análisis sintáctico *tree-sitter* y reglas de detección *yara-python*).
- **Posibles costos (sin confirmar):** El archivo de configuración incluye conectores hacia OpenAI (`langchain-openai`), por lo que realizar algunos análisis avanzados podría requerir saldo o una clave de pago.
- **Licencia:** No se especifica en este extracto bajo qué licencia exacta se distribuye (sin confirmar).

## ¿Sirve para sus proyectos?
**Sí**, pero solo de forma secundaria: te sirve si en tus automatizaciones o aplicaciones web piensas conectar agentes a herramientas externas (servidores MCP) y quieres comprobar antes que no contengan virus o trampas. 
**No** te servirá si lo que buscas es una IA para generar respuestas, un modelo gratuito para alojar tú mismo o una base para crear la interfaz de tu aplicación web, ya que esto es únicamente un escáner de seguridad previo.
