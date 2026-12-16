# google/skills

_Se revisaron los cambios: 5 commits, 19 archivos._

EN UNA LÍNEA: El repositorio google/skills se actualizó con mejoras en plugins, habilidades de IA y guías de Google Cloud para desarrolladores.

UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio público llamado google/skills con 26,136 estrellas.
- Contiene habilidades y plugins para productos de Google, especialmente Google Cloud.
- Incluye un servidor MCP (conector a APIs) en la dirección https://developerknowledge.googleapis.com/mcp.
- Incluye guías de buenas prácticas y de toma de decisiones para servicios como BigQuery, Cloud Run, GKE, bases de datos, seguridad y almacenamiento.
Suposiciones:
- Que todo el contenido se puede usar sin pagar: sin confirmar.

## Qué cambió
Hechos:
- Se arregló el archivo assets/logo.svg porque era muy pesado (~1,047 KiB), tenía imágenes embebidas y referencias no válidas, lo que causaba errores de validación en los plugins.
- Se subió la versión del plugin google-cloud-developer de 1.1.22 a 1.1.23 en varios archivos de configuración.
- Se actualizó la habilidad agent-platform-autorater-customization de la versión 1.0.2 a la 1.0.4.
- Ahora el juez de evaluación usa por defecto la región us-central1 en lugar de global, a menos que el usuario pida otra cosa.
- Se agregó la opción --allow_cross_region_model al script run_metrics.py; solo debe usarse si el usuario acepta que sus datos salgan de su región.
- Se actualizó la habilidad google-cloud-recipe-foundation-builder de la versión 1.0.2 a la 1.0.3 con cambios en permisos de facturación y registros (logging).
- Se actualizó la habilidad google-cloud-solution-architecture de la versión 1.0.9 a la 1.0.10.
- Muchos enlaces de documentación cambiaron de terminación .md.txt a .md.
Suposiciones:
- Que los nuevos enlaces funcionan mejor que los anteriores: sin confirmar.

## Cosas útiles
Hechos:
- Código de ejemplo en Python (scripts/run_metrics.py) para ejecutar métricas de evaluación con archivos JSONL.
- Fragmento de código para filtrar eventos de un sub-agente (función is_handoff, detección de transferencias y errores del sistema).
- Comandos gcloud para asignar roles de IAM en una organización y en una cuenta de facturación (por ejemplo, roles/billing.admin, roles/billing.creator).
- Comando gcloud logging sinks create con el parámetro --include-children.
- Servidor MCP de Google Cloud Developer que requiere una API key (variable DEVELOPERKNOWLEDGE_API_KEY).
- Lista de enlaces a guías de Google Cloud organizadas por tema.
Suposiciones:
- Que el código de Python se puede reutilizar en otros proyectos sin cambios grandes: sin confirmar.
- Que el servidor MCP es gratuito: sin confirmar.

## Avisos
Hechos:
- El servidor MCP necesita una API key (DEVELOPERKNOWLEDGE_API_KEY).
- Usar regiones distintas a us-central1 o activar --allow_cross_region_model puede enviar datos fuera de la región del usuario.
- El material no muestra los precios ni si hay un nivel gratuito de los servicios de Google Cloud mencionados.
- El material no muestra la licencia del repositorio.
Suposiciones:
- Que hay un plan gratuito suficiente para proyectos personales: sin confirmar.
- Que la licencia permite usar el código en proyectos personales y apps web: sin confirmar.

## ¿Sirve para sus proyectos?
Sí. Sirve porque incluye ejemplos de código para conectores a APIs (servidor MCP de Google Cloud) y automatización (comandos gcloud), útiles para apps web y automatizaciones. Sin embargo, requiere una API key y depende de Google Cloud, que puede tener costos; no se confirma que todo sea gratis para proyectos personales.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
