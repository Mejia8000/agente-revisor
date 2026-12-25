# google/adk-go

_Se revisaron los cambios: 64 commits, 262 archivos._

EN UNA LÍNEA: google/adk-go es un kit de herramientas de código abierto en Go para crear, evaluar y desplegar agentes de IA con conectores a APIs y modelos propios.
UTILIDAD: alta

## Qué es
- Es un repositorio open-source escrito en Go.
- Sirve para construir, evaluar y desplegar agentes de IA sofisticados con flexibilidad y control.
- Tiene 9121 estrellas en el repositorio.
- Incluye conectores a APIs (OpenAPI, MCP, A2A) y soporte para modelos como Gemini, OpenAI y Anthropic.
- Incluye un modelo de respaldo (fallback) que prueba varios modelos en orden y pasa al siguiente si uno falla.
- Incluye ejemplos listos para usar: clima, tienda de mascotas, perros aleatorios, conversión de monedas y facturas.
- Tiene paquetes experimentales nuevos: exp/openapitoolset (herramientas desde especificaciones OpenAPI) y exp/traced (registra llamadas a modelos y herramientas con spans y métricas).
- Los archivos nuevos llevan encabezado de licencia Apache 2.0.

## Qué cambió
- Se corrigió cómo se guardan las columnas y estructuras de agentanalytics.
- Se agregó compatibilidad v1 y contrato de datos en agentanalytics.
- Se marca como no listos los traces de evaluación truncados.
- Se lleva metadatos de video de un URI de archivo sobre A2A.
- Se explican los valores predeterminados de streaming de consola en Responses.
- Se preservan campos EventActions vía raw_event en session/vertexai.
- Se cuentan tokens de uso de herramientas y pensamientos en la línea de uso de consola.
- Se lleva el ID de sesión en vivo en respuestas y eventos en vivo.
- Se mantiene una tarea remota que espera autorización en lugar de cancelarla.
- Se rastrean las llamadas propias de los agentes con exp/calltelemetry.
- Se evita que llamadas Responses del mismo nombre tomen argumentos de otras.
- Se escriben respuestas de función en ejemplos como JSON.
- Se movieron y extrajeron varios componentes internos de transmisión en vivo (AudioCacheManager, toolStreams, liveReconnector, entre otros).
- Se corrigen IDs de llamada repetidos, nombres de artefactos en GCS, argumentos de transmisión vacíos, nombres de proveedores de modelos envueltos, validación de esquemas anyOf y null, cursores repetidos en MCP, resultados de herramientas enviados una sola vez, campos declarados al reanudar flujos, selección de la ejecución más larga tras una cabeza bloqueada, partes de usuario solo del llamador en A2A, metadatos públicos de eventos en adkrest, unión de bombas de conexión en vivo al cerrar, manejo de pánico en plugins, valores literales durante conversión de esquemas, filtro de etiquetas y opciones HTTP para cada modelo, sessionId proporcionado por el cliente en CreateSessionRequest, tipo de error tool_confirmation_rejected en telemetría, eliminación en memory.Service, manejo de Gemini 4 Live como Gemini 3, análisis de especificaciones OpenAPI con kin-openapi, modo de escritura protegido en bigquerytoolset, recuperación de pánico en sub-agente de paralelo, retrasos de reintento dentro de MaxDelay con jitter, restauración de entrada de nodo en espera antes de reanudar directo.
- Se agregó soporte opcional para prefijo de nombre de herramientas en MCP.
- Se agregó validación de OutputSchema en llmagent con pruebas.
- Se agregó manejo de pánico en agentes paralelos sin terminar el proceso.
- Se agregó ejemplo de herramientas OpenAPI (clima, tienda de mascotas, perro aleatorio) y ejemplo de herramientas REST de una sola operación (tasas de cambio, facturas).
- Se agregó paquete exp/traced para rastrear llamadas de modelos y herramientas.
- Se actualizó go.mod para incluir getkin/kin-openapi y go.yaml.in/yaml/v4 como dependencias directas.

## Cosas útiles
- openapitoolset.New: convierte una especificación OpenAPI 3 en herramientas (una por operación).
- openapitoolset.NewRESTAPITool: crea una herramienta a partir de una sola operación OpenAPI sin necesidad de especificación completa.
- Ejemplos reutilizables en examples/openapi y examples/openapi/resttool (código Go, especificaciones YAML/JSON, pruebas con modelo simulado).
- exp/traced.GenerateContent y exp/traced.RunTool: registran llamadas a modelos y herramientas con spans, registros y métricas.
- exp/fallbackmodel: prueba una lista de modelos en orden y pasa al siguiente si uno falla.
- Conectores a APIs: MCP (mcptoolset), A2A (remoteagent), OpenAPI (openapitoolset).
- Soporte para modelos propios a través de model.LLM y llmagent.
- Código gratuito bajo licencia Apache 2.0.

## Avisos
- Requiere Go para compilar y usar el código.
- Los paquetes bajo exp/ son experimentales: su API puede cambiar o eliminarse sin aviso.
- openapitoolset tiene límites de lectura para evitar agotar memoria: anidamiento máximo 64 niveles, alias YAML máximos 100,000 nodos o 1 MiB, esquemas de argumentos máximos 100,000 nodos o 16 MiB.
- Las respuestas de HTTP mayores a 10 MiB no se leen completamente; se devuelve un error.
- Los números JSON que un float64 no puede guardar sin perder un dígito se devuelven como cadena de dígitos.
- Las herramientas OpenAPI no autentican peticiones por sí mismas; hay que agregar credenciales con HeaderProvider o el cliente HTTP.
- No se siguen redirecciones a menos que CheckRedirect del cliente HTTP lo permita; se recomienda devolver http.ErrUseLastResponse para no enviar claves a otro host.
- El uso de modelos como Gemini puede requerir API key (GOOGLE_API_KEY) o credenciales de Vertex AI; puede tener costos según el proveedor (sin confirmar precios exactos).
- Algunos cambios son de comportamiento, por ejemplo el nuevo campo model.LLMResponse.LiveSessionID.

Suposiciones: que todos los ejemplos funcionan sin modificar en cualquier entorno (sin confirmar); que los costos de modelos son gratuitos (sin confirmar).

## ¿Sirve para sus proyectos?
Sí. Porque ofrece conectores a APIs (OpenAPI, MCP, A2A), permite usar modelos propios o de proveedores como Gemini, OpenAI y Anthropic, incluye ejemplos de apps web y automatizaciones, y el código es de código abierto y gratuito. Solo hay que considerar posibles costos de los modelos de IA y revisar que la versión de Go sea compatible.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
