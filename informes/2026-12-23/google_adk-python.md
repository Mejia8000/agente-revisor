# google/adk-python

_Se revisaron los cambios: 9 commits, 43 archivos._

EN UNA LÍNEA: Google ADK para Python es una herramienta gratuita de código abierto para crear, evaluar y desplegar agentes de inteligencia artificial en Python.

UTILIDAD: alta

## Qué es
Hechos:
- Es un kit de herramientas (toolkit) de código abierto escrito en Python.
- Sirve para construir, evaluar y desplegar agentes de inteligencia artificial con control y flexibilidad.
- Tiene 22,797 estrellas en su repositorio público.
- Un archivo nuevo del material muestra que se distribuye bajo la licencia Apache 2.0.
- Incluye soporte para conectores MCP, autenticación HTTP, servidor de API, evaluación automática y optimización de agentes.

Suposiciones (sin confirmar):
- Que el proyecto es mantenido por Google (el material menciona "Google LLC" en los derechos de autor de un archivo nuevo).

## Qué cambió
Hechos:
1. Depuración del servidor de API: se limitó la retención de rastros de depuración para que no crezcan sin límite (máximo 512 eventos, 4096 spans y 512 trazas por sesión). Se agregó bloqueo para acceso seguro desde varios hilos.
2. Importaciones diferidas: se pospone la importación de FunctionNode y _ToolNode hasta que se necesitan, para no cargar módulos de autenticación y FastAPI en cada agente.
3. Compactación de texto: al medir el tamaño de entradas y salidas de herramientas, el texto no ASCII (como chino, cirílico o griego) ya no se infla al convertirlo a secuencias \uXXXX.
4. Agentes remotos A2A en modo tarea: al cerrar, cancelar o fallar, ya no se envían eventos de liberación de control de tarea.
5. Autenticación Basic: se aceptan usuario o contraseña vacíos como credenciales válidas; solo si faltan (None) no se envía el encabezado.
6. Interacciones de modelos: se registran mejor los estados y errores en eventos de transmisión; se eliminan pasos de entrada repetidos al leer interacciones diferidas para evitar llamadas innecesarias al modelo.
7. Esquemas MCP: se preservan argumentos que aceptan valor nulo (nullable) al exportar esquemas JSON, y se convierten correctamente a tipos que aceptan null.
8. Evaluación: se agregó una métrica opcional llamada time_to_first_response_token_v1 que mide los segundos desde el inicio de un turno hasta el primer token de texto visible. Solo se activa con transmisión SSE (enable_sse_streaming=True) y no se puede combinar con el modo en vivo (live). Es informativa: no aprueba ni reprueba la evaluación.
9. Servidor de evaluación: se agregó validación para no combinar transmisión SSE con modo en vivo.

Suposiciones (sin confirmar):
- Que estos cambios ya están disponibles en una versión publicada (el material no indica número de versión ni fecha de lanzamiento).
- Que "adk web" es una interfaz web de depuración del servidor de API.

## Cosas útiles
Hechos:
- Código de ejemplo y pruebas reutilizables en la carpeta tests/ (pruebas para autenticación, compactación, evaluación, MCP, etc.).
- Función _drop_echoed_input_steps para limpiar pasos de entrada repetidos en interacciones de modelos.
- Utilidad _plain_copy para copiar valores JSON de forma segura.
- Clase TimeToFirstResponseTokenV1Evaluator y su proveedor de información de métrica, listos para usar en evaluaciones.
- Soporte para servidores MCP y conversión de esquemas de herramientas a JSON Schema.
- Ejemplos de código para conectores a APIs y agentes remotos A2A.

Suposiciones (sin confirmar):
- Que los ejemplos de pruebas pueden copiarse directamente a otros proyectos sin adaptarlos.

## Avisos
Hechos:
- Requiere Python.
- Algunas funciones de transmisión SSE requieren habilitar la característica PROGRESSIVE_SSE_STREAMING.
- No se puede usar transmisión SSE al mismo tiempo que el modo en vivo (live_model_config o use_live=True).
- La métrica de tiempo al primer token solo se mide si se activa enable_sse_streaming=True; en otros casos no tiene valor.
- Los límites de depuración del servidor de API son: 512 eventos de rastro, 4096 spans y 512 trazas por sesión.
- Licencia: Apache 2.0 (según el encabezado de un archivo nuevo).
- El material no menciona costos de uso, pero el código puede conectarse a servicios de Google Cloud o APIs de modelos que podrían tener costo propio.

Suposiciones (sin confirmar):
- Que cambiar el manejo de contraseña vacía en autenticación Basic no rompe integraciones existentes que dependieran del comportamiento anterior.
- Que diferir importaciones no causa errores en código que asume que FunctionNode ya está importado.

## ¿Sirve para sus proyectos?
Sí.
Por qué: es una herramienta gratuita y de código abierto para crear agentes de IA en Python, conectarse a APIs (incluidos conectores MCP), crear automatizaciones y soportar apps web mediante su servidor de API. Incluye utilidades de evaluación y medición de rendimiento que pueden ayudar en proyectos personales sin costo de licencia.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
