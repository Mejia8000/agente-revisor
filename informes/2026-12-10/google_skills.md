# google/skills

_Se revisaron los cambios: 5 commits, 26 archivos._

EN UNA LÍNEA: Guías oficiales de Google para asistentes de IA que añaden soporte para nuevos modelos de Gemini (imágenes y traducción en vivo) y corrigen configuraciones de red, BigQuery y Google Ads.

UTILIDAD: Media

## Qué es
Es un repositorio de Google que contiene guías e instrucciones paso a paso ("skills") diseñadas para que asistentes de inteligencia artificial (como Gemini CLI, Claude, Cursor o Antigravity) sepan cómo interactuar y configurar servicios de Google Cloud, APIs de Gemini y herramientas externas.

## Qué cambió
- **Nuevos modelos de Gemini:** Se añade la referencia y ejemplos de uso para `gemini-nano-banana-3` (modelo avanzado de generación y retoque de imágenes) y `gemini-4-live-translate` (traducción de voz a voz en tiempo real por WebSockets). Se actualiza la versión mínima del SDK de Python a `google-genai>=3.8.0`.
- **Configuración de Google Ads (MCP):** Se actualizan las instrucciones para conectar agentes a Google Ads mediante el protocolo MCP. Se eliminan variables obsoletas (los tokens de desarrollador quedan deprecados) y se sustituyen por credenciales predeterminadas de Google (`gcloud auth application-default login`). Se añade una advertencia crítica: no ejecutar `google-ads-mcp --help` porque bloquea el proceso.
- **Redes en Google Cloud:** Se actualizaron varias guías de análisis de problemas de red (Cloud Armor, Cloud NAT, cortafuegos, VPNs, observabilidad) agregando comandos seguros con la opción `--quiet` (para evitar pausas interactivas) y enlaces directos a documentación oficial y precios.
- **Migración a BigQuery y Cloud Operator:** Se redujo el tamaño de la guía de exportación de datos a BigQuery sin cambiar su lógica, y se indicó al operador de nube que pregunte al usuario entre varias opciones de diseño antes de generar archivos de arquitectura.

## Cosas útiles
- **Ejemplos de código en Python para Gemini:**
  - Código listo para traducir audio en vivo en tiempo real usando `client.aio.live.connect` y el modelo `gemini-4-live-translate`.
  - Código para generar imágenes con fondo transparente (PNG), ampliación directa a 8K y guardado directo en Cloud Storage usando `gemini-nano-banana-3`.
- **Configuraciones de integración MCP:** Ejemplos de archivos JSON para conectar herramientas como Claude Desktop o Cursor a un servidor MCP mediante el comando `pipx run`.

## Avisos
- **Requisitos:** El SDK moderno de Gemini en Python exige `google-genai>=3.8.0`. Para la herramienta de Google Ads se requiere Python 3.10+ y `pipx`. Para BigQuery se requiere Python 3.9+ y `pyyaml`.
- **Límites y restricciones de los modelos:** 
  - `gemini-nano-banana-3` funciona exclusivamente en la región global (`location="global"`), requiere autenticación por credenciales empresariales/ADC y no acepta parámetros de muestreo estándar (como `temperature`, que devuelve error 400).
  - `gemini-4-live-translate` solo acepta entrada de audio (PCM a 16 kHz) y opera únicamente en `location="global"`.
- **Costos:** La mayoría de las funciones de red, Cloud Run, BigQuery y el uso de los modelos Gemini requieren una cuenta de Google Cloud con tarjeta de crédito/facturación activa.
- **Riesgos técnicos:**
  - Ejecutar `google-ads-mcp --help` en consola deja la terminal congelada esperando datos por entrada estándar (`stdin`).
  - Desplegar el servidor de Ads en Cloud Run permitiendo tráfico no autenticado (`--allow-unauthenticated`) sin configurar las claves OAuth expone el acceso del proyecto.

## ¿Sirve para sus proyectos?
**Sí, pero solo en parte.**
- **Sí sirve** para tus proyectos que se conecten a las APIs de Gemini: te proporciona la sintaxis moderna y ejemplos funcionales de Python (`google-genai`) para consumir traducción de audio y generación avanzada de imágenes, además de darte la estructura para conectar asistentes a servidores de herramientas (MCP).
- **No sirve** para el desarrollo con modelos propios locales (como Llama u Ollama), ya que todo el contenido está cerrado y optimizado exclusivamente para el ecosistema de Google Cloud y sus servicios de pago (Cloud Run, VPCs, BigQuery, Google Ads).
