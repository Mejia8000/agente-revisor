# google/adk-python

_Se revisaron los cambios: 1 commits, 51 archivos._

EN UNA LÍNEA: Google agregó a su herramienta ADK para Python el registro del identificador de ejecución en los seguimientos de flujos y nodos de agentes.

UTILIDAD: media

## Qué es
ADK (Agent Development Kit) es una herramienta gratuita y de código abierto de Google, escrita en Python, para crear, evaluar y desplegar agentes de inteligencia artificial con control sobre el código.

## Qué cambió
Hechos (lo que muestra el material):
- Se agregó el dato `gcp.vertex.agent.invocation_id` a los registros de seguimiento (spans) de flujos (`invoke_workflow`) y nodos (`invoke_node`).
- Se creó la función `set_invocation_id` en `src/google/adk/telemetry/_instrumentation.py` para escribir ese identificador en el registro correspondiente.
- Se modificaron `runners.py` y `_node_runner_utils.py` para llamar a esa función al iniciar o retomar una ejecución.
- Se actualizaron muchos archivos de prueba para verificar que el identificador aparece en los registros.
- El cambio se describe como una corrección de telemetría.

Suposiciones (sin confirmar):
- Que esto facilita encontrar errores al seguir una conversación completa de principio a fin.
- Que el identificador es diferente para cada ejecución.

## Cosas útiles
- Ejemplos de código en los archivos de prueba que muestran cómo se registra el identificador en flujos y nodos; se pueden revisar para entender la telemetría.
- La función `set_invocation_id` ya está escrita y lista para usarse dentro del kit.
- El repositorio es de código abierto y gratuito según su descripción.

Suposiciones (sin confirmar):
- Que esos ejemplos de prueba se pueden copiar y adaptar en otros proyectos.

## Avisos
- Se necesita instalar el paquete de Python de ADK de Google.
- El nombre del dato incluye `gcp.vertex`, lo que sugiere relación con Google Cloud Vertex AI, pero el material no explica si es obligatorio usar esa plataforma (sin confirmar).
- Este cambio solo afecta al seguimiento y registro de ejecución; no agrega nuevas capacidades de inteligencia artificial por sí mismo.
- El material no menciona licencia, costos ni límites de uso.

## ¿Sirve para sus proyectos?
Sí, si desarrollan agentes con Python y necesitan rastrear cada ejecución para depurar conectores a APIs, modelos propios o automatizaciones web. No, si solo buscan un modelo de lenguaje listo para usar sin flujos de trabajo complejos ni seguimiento detallado.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
