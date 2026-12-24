# google/adk-python

_Se revisaron los cambios: 8 commits, 22 archivos._

EN UNA LÍNEA: Google actualizó su herramienta gratuita de Python para crear agentes de inteligencia artificial que se conectan a APIs y servicios.

UTILIDAD: alta

## Qué es
Hechos:
- Es una herramienta de código abierto escrita en Python.
- Sirve para crear, evaluar y desplegar agentes de inteligencia artificial.
- Tiene más de 22 mil estrellas en GitHub.
- Permite conectarse a servidores MCP, registros de APIs de Google Cloud y modelos como NVIDIA NIM.

Suposiciones:
- Que se puede descargar y usar sin pagar por la herramienta misma: sin confirmar.
- Que sirve para usar modelos propios sin depender de Google: sin confirmar.

## Qué cambió
Hechos:
- Se agregó reintento automático al listar herramientas MCP y al iniciar sesiones cuando se agota el tiempo de espera o hay cancelaciones detenidas.
- Se arregló un enlace roto en la documentación de ejemplo de NVIDIA NIM con LiteLLM.
- Se importó un cambio externo (solicitud de extracción número 8848).
- Se mejoró el rendimiento: los registros de depuración de la API de Interactions solo se crean si el modo DEBUG está activado.
- La herramienta de búsqueda Discovery Engine ahora devuelve correctamente el texto de las respuestas extractivas.
- Las herramientas ahora convierten textos de fecha y hora en formato ISO 8601 al tipo que declara la función (por ejemplo, fecha, hora o duración).
- Los argumentos fijados con functools.partial ya no se muestran al modelo ni se pueden cambiar desde la llamada.
- ApiRegistry evita refrescar credenciales de forma que bloquee el programa y no guarda credenciales del usuario al empaquetar el agente para desplegarlo. Además, ApiRegistry está obsoleto y se recomienda usar AgentRegistry.

Suposiciones:
- Que AgentRegistry está listo para usar como reemplazo directo de ApiRegistry: sin confirmar.
- Que estos cambios ya están disponibles en una versión que se puede instalar: sin confirmar.

## Cosas útiles
- Ejemplo de código para conectar agentes a Google Cloud Agent Registry (archivo README en la carpeta de ejemplos de integración).
- Ejemplo de uso de modelos NVIDIA NIM a través de LiteLLM (archivo README en la carpeta de ejemplos de modelos).
- Código nuevo para reintentos de conexiones MCP (archivo _retry_utils.py).
- Código para convertir fechas y horas ISO 8601 (archivo _schema_utils.py).
- Código para inspeccionar firmas de funciones de Python (archivo _callable_utils.py).
- Pruebas automatizadas que se pueden adaptar para validar conectores y agentes (carpeta tests).

Suposiciones:
- Que estos ejemplos funcionan sin cambios en otros proyectos: sin confirmar.

## Avisos
Requisitos:
- Se necesita Python.
- Algunas partes mencionan servicios de Google Cloud, como Agent Registry y API Registry.

Licencia:
- Un archivo nuevo menciona la licencia Apache 2.0, pero el material no muestra la licencia completa del repositorio: sin confirmar si todo el código usa esa licencia.

Costos:
- El material no muestra precios. La herramienta parece ser gratuita por ser de código abierto, pero usar servicios de Google Cloud o modelos externos puede generar cargos: sin confirmar.

Límites:
- ApiRegistry está obsoleto; no se debe usar para proyectos nuevos.
- La conversión de fechas ISO 8601 solo funciona para tipos simples (fecha, hora, duración), no para listas de esos tipos.
- Dejar el modo DEBUG activado puede afectar el rendimiento.

Riesgos:
- Al empaquetar agentes para desplegarlos, antes se podían enviar credenciales del usuario por error; este cambio lo corrige, pero hay que revisar qué información se envía.
- Los reintentos automáticos de MCP podrían ocultar errores de conexión si no se revisan los registros: sin confirmar.

## ¿Sirve para sus proyectos?
Sí. Es útil para proyectos personales con IA gratis, aplicaciones web y automatizaciones porque permite crear conectores a APIs, trabajar con modelos de lenguaje y automatizar tareas. Sin embargo, si se usan servicios de Google Cloud, puede haber costos o requerir una cuenta en la nube, por lo que conviene revisar qué partes son realmente gratuitas antes de empezar.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
