# google/adk-python

_Se revisaron los cambios: 7 commits, 21 archivos._

EN UNA LÍNEA: Google actualizó su kit de herramientas de Python para crear agentes de IA, con mejoras en seguridad, velocidad y compatibilidad con Windows y servicios de Google.

UTILIDAD: alta

## Qué es
Hechos:
- Es un kit de herramientas de código abierto escrito en Python.
- Sirve para crear, evaluar y desplegar agentes de IA con control y flexibilidad.
- El repositorio tiene 22,689 estrellas en GitHub.
- Incluye ejemplos y documentación para conectar con servicios de Google como BigQuery y Gemini.

## Qué cambió
Hechos:
- El clasificador de decisiones ahora usa por defecto el modelo `gemini-decision-2` en lugar de `gemini-decision-1`.
- Se agregaron filas de autenticación, configuración y guardias al documento de BigQuery.
- El historial de BigQuery muestra cambios desde mayo de 2025 hasta noviembre de 2026, incluyendo nuevas herramientas y guardias de seguridad.
- El servicio de archivos ahora rechaza en Windows nombres con caracteres que Windows no permite (como `<`, `>`, `:`, `"`, `|`, `?`, `*` o caracteres de control).
- Se agregó una opción opcional (apagada por defecto) para revisar eventos duplicados más rápido en sesiones largas.
- Al cargar una sesión con pocos eventos recientes, ahora se conservan los eventos que quedaban fuera de ese grupo.
- Se corrigió el cierre de sesiones y conexiones seguras (mTLS) de MCP cuando se cancela el cierre, para evitar bloqueos.
- Se actualizó el límite de la librería `litellm` a la versión 1.109.1 y se bloqueó la versión 1.107.0 porque el código la marca como comprometida.

Suposiciones:
- Que `gemini-decision-2` es más rápido y barato que `gemini-decision-1` en todos los casos: sin confirmar.
- Que todas las versiones de BigQuery listadas ya están disponibles para descargar: sin confirmar.

## Cosas útiles
- Ejemplo de código para pedir confirmación antes de borrar datos con una herramienta SQL (`run_sql` con `DELETE`).
- Ejemplo de nodo clasificador (`ClassifierNode`) para enrutar tickets según respuestas de opción múltiple o sí/no.
- Documentación para usar la API de Decisiones de Gemini con clave de API (`GOOGLE_API_KEY` o `GEMINI_API_KEY`) o con Google Cloud (Vertex AI).
- Herramientas de BigQuery para consultas SQL, pronósticos (`AI.FORECAST`), detección de anomalías y análisis de datos.
- Código de Python para manejar sesiones en memoria y evitar guardar eventos duplicados.
- Ejemplos para cerrar conexiones de MCP de forma segura.

## Avisos
- Requiere instalar Python y posiblemente librerías opcionales.
- Algunas funciones necesitan una clave de API de Google (`GOOGLE_API_KEY` o `GEMINI_API_KEY`) o una cuenta de Google Cloud.
- La API de Decisiones en Vertex AI está en vista previa y solo para proyectos autorizados.
- En Vertex AI, la API de Decisiones solo funciona en las ubicaciones `global`, `us` y `eu`.
- La versión 1.107.0 de `litellm` fue reportada como comprometida; no se debe usar.
- La opción de índice de eventos es experimental y puede cambiar.
- En Windows, ciertos nombres de archivo serán rechazados.
- El material no muestra el tipo de licencia ni los costos exactos de los servicios de Google: sin confirmar.

## ¿Sirve para sus proyectos?
Sí. La herramienta es de código abierto y sirve para crear agentes de IA, conectores a APIs y automatizaciones en Python, lo que encaja con proyectos personales, apps web y automatizaciones. Sin embargo, usar APIs de Google como Gemini o BigQuery puede tener costos o requerir cuenta de Google Cloud, por lo que no todo es gratis.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
