# google/skills

_Se revisaron los cambios: 4 commits, 27 archivos._

EN UNA LÍNEA: Actualización del catálogo de habilidades para agentes con soporte para Gemini 4, diagnóstico de logs en VMs y arquitectura de datos de seguridad.

UTILIDAD: Media (la actualización de Gemini Interactions API tiene código reutilizable útil para automatizaciones e IA, mientras que las otras habilidades son muy específicas de Google Cloud de pago).

## Qué es
Es un repositorio de Google (`google/skills`) que contiene definiciones, guías e instrucciones estructuradas ("skills") para que agentes de inteligencia artificial interactúen con servicios y tecnologías de Google Cloud Platform y modelos Gemini.

## Qué cambió
- **Actualización de `gemini-interactions-api`**: Se actualizó para soportar los modelos Gemini 4 (`gemini-4-hydrogen`, `gemini-4-neon`, `gemini-4-carbon`), orquestación entre planificador y ejecutor, streaming, respuestas estructuradas y decodificación larga ("Long Decode"). Requiere el SDK unificado `google-genai >= 3.5.0, < 4`.
- **Nueva habilidad `compute-log-troubleshooting`**: Guía paso a paso y comandos para que un agente diagnostique fallos en máquinas virtuales de Google Compute Engine (falta de memoria RAM/OOM, disco lleno `ENOSPC`, errores de arranque y problemas de permisos IAM/OAuth).
- **Nueva habilidad `secops-siem-data-architecture`**: Instrucciones, plantillas OpenTelemetry y un validador en Python (`scripts/validate_ottl.py`) para diseñar tuberías de datos de seguridad, replicación y cumplimiento normativo en Google SecOps y Cloud Storage.
- **Ajustes en `cloud-operator`**: Instrucciones para manejar casos donde el agente operador tiene la memoria desactivada en la consola de Google Cloud.

## Cosas útiles
- **Ejemplos de código para Gemini**:
  - Código en Python y TypeScript para la API de interacciones con memoria entre turnos (`previous_interaction_id`).
  - Extracción de JSON estructurado usando esquemas de Pydantic (`TextResponseFormat` con `response_format`).
  - Invocación de funciones locales (Function Calling / Tool Use) dentro de la conversación.
  - Tareas en segundo plano con agentes gestionados (`deep-research-preview-04-2026`).
- **Herramienta independiente**:
  - `scripts/validate_ottl.py`: Un script en Python sin dependencias externas para validar la sintaxis y reglas de OTTL (OpenTelemetry Transformation Language).

## Avisos
- **Costos y Facturación**: El material indica explícitamente que se requiere una cuenta de facturación activa de Google Cloud (Cloud Billing) y habilitar APIs de pago (`aiplatform.googleapis.com`, `compute.googleapis.com`, etc.).
- **Riesgos de ejecución**: Las instrucciones advierten que comandos que alteran recursos (como apagar o redimensionar VMs, borrar discos o modificar políticas IAM) requieren confirmación humana explícita.
- **Modelos descontinuados**: Se indica que los modelos anteriores (`gemini-1.5-*`, `gemini-2.0-*`, `gemini-2.5-*`) están obsoletos para la API de interacciones.
- **Licencia**: Apache-2.0 (indicada en la habilidad de SecOps).

## ¿Sirve para sus proyectos?
**Sí, de forma parcial.**
- **Para qué sí sirve**: Los ejemplos de código de la habilidad `gemini-interactions-api` son directamente aplicables a tus proyectos de automatización y aplicaciones web si decides conectar la API oficial de Gemini mediante el SDK `google-genai` (soporta modo Express con API Key). Te permite implementar llamadas a herramientas (function calling) y salidas en formato JSON validado con Pydantic.
- **Para qué no sirve**: Las habilidades añadidas de Compute Engine y SecOps SIEM están dirigidas a infraestructura corporativa de pago y entornos empresariales de Google Cloud, por lo que no aportan valor si trabajas únicamente con modelos propios o servicios gratuitos.
