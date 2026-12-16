# google/adk-python

_Se revisaron los cambios: 24 commits, 84 archivos._

EN UNA LÍNEA: Google actualizó su kit gratuito de Python para crear agentes de inteligencia artificial, con mejoras en almacenamiento, autenticación y evaluación.

UTILIDAD: alta

## Qué es
- Es un kit de herramientas de código abierto escrito en Python.
- Sirve para crear, evaluar y desplegar agentes de inteligencia artificial con control sobre el código.
- El repositorio tiene 22,680 estrellas.
- Incluye conexiones con Google Cloud Storage, Amazon S3, BigQuery, Firestore y otros servicios.
- Permite usar modelos de IA, herramientas externas y flujos de trabajo automáticos.

## Qué cambió
Hechos del material:
- Se corrigió el proceso de autenticación OAuth cuando se reanuda un flujo de trabajo.
- Se agregó documentación y código para guardar archivos en Google Cloud Storage y Amazon S3 con una sola clase llamada FsspecArtifactService.
- La evaluación de agentes ahora muestra el razonamiento del juez y metadatos adicionales.
- Se corrigió el envío de operaciones OpenAPI a los servidores que cada operación declara.
- Se corrigió el acceso a la cola de solicitudes en flujos simulados.
- Se corrigió la memoria de MongoDB para guardar cada texto como su propio contenido.
- Se agregó una guía y ejemplos para usar BigQuery con credenciales explícitas de Google.
- Los optimizadores GEPA ahora están detrás de una opción llamada GEPA_OPTIMIZER.
- Se agregó una opción para incluir el esquema de salida de una herramienta dentro de su descripción (desactivada por defecto).
- Se mejoró la confirmación de herramientas para mostrar un aviso personalizado al usuario.
- Se corrigió la serialización de modelos de Pydantic en el estado del agente.
- Se agregaron muchas pruebas automáticas para estas funciones.

Suposiciones:
- Que estos cambios ya estén disponibles para instalar (sin confirmar).
- Que todas las integraciones funcionen igual en cualquier computadora (sin confirmar).

## Cosas útiles
- Código de ejemplo para instalar el kit con Python 3.11.
- Código de ejemplo para usar FsspecArtifactService con Amazon S3 y Google Cloud Storage.
- Código de ejemplo para conectar un agente a BigQuery usando credenciales de Google.
- Ejemplos de código para crear agentes que guardan reportes como archivos.
- El kit es gratuito y de código abierto; algunas integraciones con servicios en la nube pueden tener costo según el uso.

## Avisos
- FsspecArtifactService es experimental y está apagado por defecto; hay activarlo con la variable de entorno ADK_ENABLE_FSSPEC_ARTIFACT_SERVICE=1.
- Hay que instalar por separado librerías como fsspec, s3fs o gcsfs según el servicio de almacenamiento.
- Algunas operaciones de BigQuery requieren credenciales explícitas de Google.
- Los optimizadores GEPA requieren instalar paquetes adicionales ("google-adk[eval]" y "gepa").
- El uso de Google Cloud, Amazon S3 u otros servicios en la nube puede generar costos según el proveedor.
- Algunas funciones están marcadas como experimentales y pueden cambiar en el futuro.
- No se menciona una licencia específica en el material revisado.

Suposiciones:
- Que el usuario tenga cuenta en Google Cloud o Amazon para usar esas integraciones (sin confirmar).

## ¿Sirve para sus proyectos?
Sí.
Por qué: es un kit de Python para crear agentes de inteligencia artificial, conectores a APIs y automatizaciones, lo que encaja con proyectos personales, apps web y flujos automáticos. Tiene ejemplos de código reutilizables y es gratuito. Algunas funciones avanzadas de almacenamiento o análisis de datos pueden requerir cuentas de nube y podrían tener costo.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
