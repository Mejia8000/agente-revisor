# google/skills

_Se revisaron los cambios: 13 commits, 73 archivos._

EN UNA LÍNEA: Actualización del catálogo de habilidades de Google Cloud que añade herramientas para búsqueda semántica en BigQuery, solución de problemas en grupos de Compute Engine y remediación de políticas.

UTILIDAD: Baja

## Qué es
Es el repositorio oficial de habilidades (guías estructuradas, instrucciones en Markdown, esquemas y scripts en Python) diseñado para que asistentes de inteligencia artificial (agentes de código) interactúen con la consola, las APIs y los servicios de Google Cloud Platform (GCP).

## Qué cambió
En los últimos 13 cambios se añadieron y actualizaron varias habilidades:
* **Nueva habilidad `bigquery-search`**: Instrucciones para crear índices de IA (`CREATE AI INDEX`) y hacer búsquedas semánticas directas sobre columnas de texto usando la función `AI.SEARCH` en BigQuery.
* **Nueva habilidad `compute-mig-healthcheck-troubleshooting`**: Diagnóstico de fallos en chequeos de salud y ciclos repetitivos de recreación de máquinas virtuales en grupos de instancias administradas (MIG) de Compute Engine.
* **Nueva habilidad `assuredworkloads-violation-remediation`**: Herramientas y flujos de trabajo paso a paso para diagnosticar, mitigar y verificar violaciones de cumplimiento y políticas de organización en Google Cloud.
* **Actualizaciones de validadores de OpenAPI / API Gateway**: Se unificaron y mejoraron los scripts en Python (`validate_apigw_openapi.py`) para validar esquemas OpenAPI 2.0 y 3.x antes de desplegarlos en API Gateway.
* **Mantenimiento y correcciones**: Se acortaron guías de esquemas para Spanner Graph, se actualizaron consultas de métricas en GKE (migrando de MQL a PromQL) y se corrigieron enlaces a la documentación oficial.

## Cosas útiles
* **Scripts de validación de OpenAPI** (`validate_apigw_openapi.py`): Código en Python puro (requiere `PyYAML`) que se puede extraer para validar especificaciones OpenAPI locales sin necesidad de conectarse a Google Cloud.
* **Ejemplos de sintaxis SQL para BigQuery**: Plantillas de consultas SQL para buscar por significado con `AI.SEARCH` sin tener que calcular ni guardar vectores manualmente.

## Avisos
* **Costes**: La mayoría de estas habilidades asumen cuentas de Google Cloud con facturación activa. Usar BigQuery, Compute Engine, API Gateway o Spanner puede generar cobros si se exceden los límites gratuitos.
* **Requisitos**: Se depende fuertemente de la herramienta de línea de comandos `gcloud`, permisos IAM específicos y Python 3.10 o superior para ejecutar los scripts auxiliares.
* **Límites de BigQuery Search**: Los índices de IA aplican únicamente a tablas estándar con hasta 1.000.000 de filas en proyectos bajo demanda (o hasta 100.000.000 si se cuenta con reservas de computación de fondo).

## ¿Sirve para sus proyectos?
**No.** 
El repositorio está orientado exclusivamente a la gestión, despliegue y solución de problemas dentro de la infraestructura empresarial de Google Cloud (GCP). Para proyectos personales con IA gratis, modelos locales o propios, y aplicaciones web estándar, el contenido de estas habilidades resulta innecesariamente complejo y ajeno a ese flujo de trabajo.
