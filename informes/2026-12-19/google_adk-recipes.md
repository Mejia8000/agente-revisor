# google/adk-recipes

_Se revisaron los cambios: 3 commits, 300 archivos._

EN UNA LÍNEA: El repositorio google/adk-recipes publica recetas y plugins para crear agentes con el Kit de Desarrollo de Agentes (ADK) de Google, incluyendo una nueva versión del agente AQuA para observar la calidad de agentes en producción.

UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio público con 10 807 estrellas.
- Contiene recetas de agentes, patrones de referencia y plugins verticales hechos con Agent Development Kit (ADK).
- Incluye una receta de optimización de búsqueda de marca (brand-search-optimization) que usa BigQuery.
- Incluye el agente Ambient Quality Agent (AQuA) en versión 0.6.0, que observa agentes de ADK en producción, lee conversaciones de BigQuery o archivos ATIF, y agrupa defectos repetidos en ideas (insights).
- Incluye un plugin nuevo llamado adk-otel-aqua que convierte datos de telemetría (spans y logs de OpenTelemetry) de agentes ADK al formato ATIF v1.8.

Suposiciones:
- Que el repositorio pertenece oficialmente a Google (sin confirmar).
- Que AQuA v0.6.0 es estable para producción (sin confirmar).

## Qué cambió
Hechos:
- Tres commits recientes: actualizó un diagrama de arquitectura, fijó el modo predeterminado de una herramienta llamada agy en flujos de trabajo de CI, y lanzó AQuA v0.6.0.
- En los flujos de trabajo de CI se agregó la opción `--settings '{"agentMode": "", "permissions": {"allow": []}}'` a las llamadas de agy, y se agregó una prueba que verifica esa configuración.
- La receta de búsqueda de marca cambió rutas de scripts de BigQuery y actualizó ejemplos de nombres de conjunto de datos y tabla.
- AQuA v0.6.0 reescribió su documentación, agregó imágenes de demostración y arquitectura, nuevas variables de entorno (correlación, almacenamiento en BigQuery o Cloud SQL, verificación de IAP), soporte para pruebas con PostgreSQL en Docker, y nuevos hooks para Agents CLI 2.0 y Agent Command Center.
- Se agregó el plugin adk-otel-aqua con un grabador de telemetría, escenarios de prueba y archivos de requisitos para varias versiones de ADK y el instrumento de Google GenAI.

Suposiciones:
- Que los cambios de CI corrigen un problema de seguridad cuando agy pasa al modo Auto (sin confirmar, aunque los comentarios lo sugieren).
- Que el plugin adk-otel-aqua funciona con todas las versiones listadas en sus archivos de requisitos (sin confirmar).

## Cosas útiles
- Ejemplos de código para flujos de trabajo multi-agente con ADK.
- Ejemplo de uso de BigQuery para almacenar y consultar datos de productos (brand-search-optimization).
- Código de AQuA para conectar agentes, ejecutar investigaciones y listar ideas (insights) mediante la CLI `agents-cli aqua`.
- Archivos de configuración y ejemplos de variables de entorno para desplegar AQuA en Google Cloud.
- Plugin adk-otel-aqua y sus pruebas para convertir telemetría de ADK a ATIF.
- Todos los cambios están en el repositorio y se pueden revisar o reutilizar.

## Avisos
- AQuA y varias recetas requieren Google Cloud (proyecto en una organización, BigQuery, Cloud Run, Agent Runtime, Terraform, gcloud 586.0.0 o superior).
- El panel de AQuA está protegido por Identity-Aware Proxy (IAP) y necesita una organización de Google Cloud o configuración especial para usarlo sin organización.
- Se necesita Python 3.11 a 3.13, uv, npm, agents-cli 1.10 o superior y Terraform.
- Algunos archivos son binarios (imágenes) y no se revisaron como texto.
- No se mencionan costos explícitos, pero usar BigQuery, Cloud Run y Agent Runtime en Google Cloud puede generar cargos.
- El plugin adk-otel-aqua y el grabador de telemetría dependen de versiones específicas de ADK y de paquetes de OpenTelemetry.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales, con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Este material depende principalmente de Google Cloud y de herramientas como Terraform y gcloud, no está enfocado en IA gratuita ni en modelos propios fuera de Google. Puede servir solo como referencia para aprender patrones de agentes, pero no como herramienta directa para sus proyectos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
