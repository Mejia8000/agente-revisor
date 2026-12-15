# google/adk-python

_Se revisaron los cambios: 28 commits, 111 archivos._

EN UNA LÍNEA: google/adk-python es una herramienta de código abierto en Python para crear, evaluar y desplegar agentes de IA con control y flexibilidad.
UTILIDAD: alta

## Qué es
Hechos:
- Es un kit de herramientas (toolkit) de código abierto escrito en Python.
- Su propósito es construir, evaluar y desplegar agentes de IA sofisticados.
- Tiene 22.665 estrellas en el repositorio.
- Los archivos nuevos incluyen la licencia Apache 2.0 y copyright de Google LLC.
- Está orientado a código primero (code-first), lo que da flexibilidad y control al desarrollador.

Suposiciones:
- Es mantenido por Google (sin confirmar, aunque los archivos apuntan a cla.developers.google.com y tienen copyright de Google LLC).

## Qué cambió
Hechos (según los commits y el material mostrado):
- Se corrigieron errores al pasar plugins obsoletos al evaluador.
- Se mejoró el manejo de archivos DOCX para no separar párrafos en etiquetas XML con prefijo.
- Los estados de aplicación y usuario que no son nativos ahora se guardan como valores seguros para JSON.
- `to_mcp_server` ahora acepta un agente o una `App`.
- Se mantienen eventos de memoria RAG separados aunque compartan marca de tiempo.
- Los contenedores de código reportan códigos de salida distintos de cero como errores.
- El evaluador cuenta las generaciones del modelo una sola vez aunque lleguen en fragmentos (chunks).
- Se codifican IDs de aplicación y usuario en claves de sesión sin sesión.
- Se añade el código de estado HTTP 529 como error transitorio en reintentos y fallback de modelos (Gemini, Vertex, Apigee, TTS, STT).
- Se mejora el manejo de abortos: se preservan resultados reales de herramientas paralelas que terminaron antes del aborto y se sellan las llamadas pendientes.
- El servicio de memoria de Firestore ahora hace una sola consulta con hasta 30 palabras clave en lugar de una consulta por palabra.
- Los valores que Firestore no puede guardar (fecha, UUID, Decimal, Enum, modelos Pydantic) se convierten a forma segura para JSON.
- Se añade validación de ID de proyecto y ubicación para herramientas de datos de Google (BigQuery Data Insights y Data Agent).
- Se ajusta cómo se cuenta el tamaño de caché de contexto para incluir cargas de herramientas, código y medios.
- Se elimina el valor predeterminado `transparent=True` para reanudación de sesión en Vertex AI; ahora se respeta lo que configure el usuario.
- Se actualizan documentos de guía, plantillas de contribución y pruebas.

Suposiciones:
- Todos estos cambios ya están integrados en la versión principal y son estables (sin confirmar).
- Que no hay cambios rotundos sin aviso previo (sin confirmar, aunque el material menciona ciclos de deprecación).

## Cosas útiles
Hechos:
- Código abierto y gratuito bajo licencia Apache 2.0.
- Ejemplos de código en Python para agentes, flujos de trabajo (workflows), herramientas MCP, llamadas a modelos y manejo de sesiones.
- Conectores a APIs: soporte para MCP (Model Context Protocol), Firestore, BigQuery, Vertex AI, Gemini, LiteLLM y OpenAPI.
- Herramientas incluidas: `to_mcp_server` para exponer agentes como servidores MCP, `FallbackModel` para cambiar de modelo si falla, `RunConfig` para configurar ejecución en vivo (live), servicios de memoria y sesiones en memoria o en Firestore.
- Ejemplos de código reutilizable en la carpeta de pruebas y en los documentos de guía (`docs/guides`).

Suposiciones:
- Que todos los ejemplos funcionan sin cambios en proyectos externos (sin confirmar).
- Que hay modelos de IA gratuitos disponibles para usar con este kit (sin confirmar; depende del proveedor).

## Avisos
Hechos:
- Requiere Python y dependencias de Google (el material menciona Pydantic 2.14 y Python 3.12 para algunas funciones).
- El código es gratis, pero usar modelos de IA como Gemini o Vertex AI puede tener costos según el proveedor (no se detallan precios en el material).
- Algunos cambios afectan el comportamiento interno de abortos, sesiones y memoria; se recomienda probar antes de actualizar en producción.
- En Firestore, los valores no nativos se leen de nuevo en forma JSON-safe, por lo que se pueden perder tipos originales.
- El material indica que nuevos archivos internos deben empezar con guion bajo (`_`) y no exponerse como API pública sin cuidado.
- Licencia: Apache 2.0 (permite uso comercial y modificación, pero requiere incluir avisos de licencia).

Suposiciones:
- Que es adecuado para producción inmediata (sin confirmar).
- Que no hay costos ocultos del propio paquete (sin confirmar, parece ser solo código abierto).

## ¿Sirve para sus proyectos?
Sí.
Por qué:
- Es gratuito y de código abierto, adecuado para proyectos personales.
- Permite conectarse a APIs (MCP, OpenAPI, BigQuery, etc.) y usar modelos propios o de proveedores como Gemini.
- Sirve para crear apps web y automatizaciones con agentes de IA, flujos de trabajo y sesiones.
- Incluye herramientas para evaluar agentes y manejar memoria, útil en automatizaciones.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
