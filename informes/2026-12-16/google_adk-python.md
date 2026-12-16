# google/adk-python

_Se revisaron los cambios: 7 commits, 24 archivos._

EN UNA LÍNEA: Correcciones internas y mejoras de seguridad en el kit de Google para crear agentes con Gemini en Python.

UTILIDAD: Baja

## Qué es
Es el código del kit de herramientas de Google (ADK) para programar agentes de inteligencia artificial en Python. Permite crear asistentes capaces de ejecutar tareas, usar herramientas (como búsquedas o código) y comunicarse entre sí, diseñados principalmente para funcionar con los modelos Gemini de Google.

## Qué cambió
- **Filtro de seguridad entre agentes (A2A):** Ahora, cuando un agente recibe un mensaje externo, se limpian los datos para que el usuario no pueda enviar llamadas directas a funciones del sistema, se borran los "pensamientos" internos del modelo y el código a ejecutar se convierte en texto plano citado.
- **Herramientas combinadas en Gemini 3:** Se activa automáticamente la opción que permite mezclar herramientas propias (tus funciones de código) con herramientas internas de Google (como el buscador web o Google Maps) si se usa Gemini 3 o superior.
- **Validación más estricta al cargar herramientas:** Al crear herramientas desde archivos de configuración (como YAML), ahora se usa la librería Pydantic para revisar que los parámetros y rutas existan y tengan el tipo de dato correcto.
- **Corrección en flujos de trabajo (workflows):** Se arregló un error que impedía reanudar un proceso interactivo si la respuesta contenía un campo llamado exactamente `result`.
- **Validación en bases de datos Spanner:** Se agregaron filtros para rechazar nombres extraños o mal formados al pedir modelos de texto integrado (embeddings) en Vertex AI y Spanner.
- **Avisos de depuración más claros:** En la pantalla de pruebas ahora se muestra correctamente el nombre del lenguaje de programación que se está ejecutando (por ejemplo, Python).
- **Correcciones menores en el código:** Se corrigieron anotaciones de tipos de Python para evitar fallos al inspeccionar funciones.

## Cosas útiles
- **Ejemplo de limpieza de mensajes:** El archivo `src/google/adk/a2a/converters/_user_parts.py` contiene lógica reutilizable para desinfectar entradas de texto antes de mandarlas a un modelo de lenguaje.
- **Validación de rutas con Pydantic:** En `src/google/adk/tools/base_tool.py` hay un método útil para convertir automáticamente nombres de carpetas y archivos en objetos reales (`pathlib.Path`) al leer configuraciones.
- *(Nota: Esta actualización no incluye modelos nuevos ni APIs gratuitas añadidas).*

## Avisos
- **Requisitos:** Requiere Python moderno y librerías auxiliares como Pydantic y el SDK oficial `google-genai`.
- **Licencia:** Apache 2.0 (código abierto, gratuita para uso personal y comercial).
- **Costos:** La librería es gratis, pero conectarla a los modelos de Gemini mediante Vertex AI o Google Cloud puede costar dinero si superas el uso de prueba. La API de Google AI Studio ofrece una capa gratuita *(sin confirmar si la mantendrán sin cambios para Gemini 3)*.
- **Riesgos:** Si ya usabas este kit y creabas herramientas mediante archivos de configuración con campos sobrantes o mal escritos, la nueva validación estricta hará que el programa falle de inmediato en lugar de ignorar el error.

## ¿Sirve para sus proyectos?
No para esta actualización específica, a menos que ya uses este kit en particular. 

Por qué: Estos cambios son solo ajustes técnicos internos. Si tus proyectos personales usan modelos propios locales (en tu propia máquina) o APIs gratuitas de otros proveedores, este kit no te aporta mucho porque está muy enfocado en los servicios de Google (Gemini y Vertex AI). Solo te servirá si decides montar tus automatizaciones o aplicaciones web usando específicamente la API de Gemini y necesitas una estructura avanzada de agentes.
