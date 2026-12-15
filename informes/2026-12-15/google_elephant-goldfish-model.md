# google/elephant-goldfish-model

_Se revisaron los cambios: 5 commits, 16 archivos._

EN UNA LÍNEA: El repositorio google/elephant-goldfish-model agregó una herramienta para evaluar agentes de IA en Google Cloud y mejoró el aislamiento de revisión en Windsurf.

UTILIDAD: baja

## Qué es
- Es un plugin de código abierto para diseñar y revisar software con agentes (hecho, según la descripción del repositorio).
- Tiene 27 249 estrellas en el material proporcionado (hecho del material).
- Incluye una nueva harness de evaluación conductual de Managed Agents para Google Cloud (hecho).
- Incluye soporte experimental para Windsurf, un entorno de desarrollo con IA (hecho).
- Incluye tests unitarios nuevos para el cliente y el corredor de evaluaciones (hecho).

## Qué cambió
- Se agregó una harness de evaluación de Managed Agents (commit #685) (hecho).
- Se agregaron reintentos para respuestas de red caídas o truncadas en la revisión de solicitudes de cambios (commit #690) (hecho).
- Se impuso aislamiento de solo lectura para revisores Goldfish en egm-lite de Windsurf (commit #613) (hecho).
- Se quitó una nota de prueba de read-hook de TESTING.md (commit #688) (hecho).
- Se actualizaron dependencias del sitio web en /site (commit #692) (hecho).
- Se modificó review_pr.py para manejar errores de red con http.client y OSError (hecho).
- Se actualizaron reglas y flujos de Windsurf (.windsurf/rules/egm.md y .windsurf/workflows/egm-lite.md) (hecho).
- Se actualizó TESTING.md con requisitos de bash y symlinks en Windows (hecho).
- Se actualizó docs/designs/managed_agents_eval.md con detalles de ZDR, GCS y limpieza de recursos (hecho).
- Se actualizó docs/designs/windsurf_support.md: ahora menciona nueve flujos EGM en lugar de siete (hecho).
- Se actualizaron dependencias de Node.js en site/package.json y site/package-lock.json (astro, puppeteer-core, etc.) (hecho).
- Se agregaron tests: test_managed_agents_eval_client.py y test_managed_agents_eval_runner.py (hecho).
- Se modificó test_pr_triage_review.py para probar reintentos de respuestas caídas y truncadas (hecho).
- Se modificó test_windsurf.py para validar el adaptador de Windsurf (hecho).
- Se agregaron archivos fuente: tools/managed_agents_eval/client.py, runner.py, __init__.py y README.md (hecho).

## Cosas útiles
- Código de cliente en Python (client.py) que usa solo la biblioteca estándar para llamar a APIs de Google Cloud (hecho).
- Ejemplos de reintentos con espera (1 segundo, 2 segundos, 4 segundos) para errores HTTP 429 y 5xx (hecho).
- Ejemplo de lectura de eventos SSE con límite de tiempo y cantidad de eventos (hecho).
- Ejemplo de subida de archivos y habilidades mediante multipart/form-data (hecho).
- Ejemplo de limpieza de recursos remotos en try...finally para no dejar sesiones ni agentes olvidados (hecho).
- Tests unitarios que pueden servir como plantilla para probar clientes de API (hecho).
- Ejemplo de sanitización de mensajes de error para no mostrar tokens secretos (hecho).
- Que este código sirva para APIs distintas a claude.googleapis.com: sin confirmar (el material restringe el origen a ese dominio o localhost para pruebas).

## Avisos
- Requiere Python y PyYAML para ejecutar el corredor de evaluaciones (hecho).
- Requiere un proyecto de Google Cloud con las APIs habilitadas: claude.googleapis.com, anthropic-managed-claude.cloudpartnerservices.goog y storage.googleapis.com (hecho).
- Requiere roles de IAM: roles/claude.user y roles/storage.objectCreator (hecho).
- Requiere autenticación OAuth mediante gcloud, variable de entorno o servidor de metadata de Google Cloud (hecho).
- Para ejecuciones en vivo se exige --zdr-verified o ANTHROPIC_ZDR_VERIFIED=true (atestado de retención cero de datos) (hecho).
- Requiere un workspace_id explícito, a menos que se use --discover-workspace (hecho).
- Límite del paquete comprimido: 32 MiB (hecho).
- Límite de eventos SSE: 10 000 por flujo (hecho).
- Tiempo de espera por flujo: 300 segundos (hecho).
- Los reportes crudos (report.json) pueden subirse directamente a un bucket privado de Google Cloud Storage (hecho).
- El resumen público (summary.md) oculta project_id, model, judge_explanation y final_response (hecho).
- Los archivos nuevos tienen encabezado de licencia Apache 2.0 (hecho).
- El costo de usar Google Cloud Managed Agents y Storage: sin confirmar (el material no muestra precios).
- Riesgo de costo acumulado si se ejecutan muchas evaluaciones repetidamente (mencionado en el diseño, hecho del material).
- Riesgo de que Windsurf ignore las reglas de texto y rompa el aislamiento Goldfish (mencionado en el diseño de Windsurf, hecho del material).
- Que la licencia Apache 2.0 se aplique a todo el repositorio: sin confirmar (solo se vio en los archivos nuevos).

## ¿Sirve para sus proyectos?
No. Por qué: la herramienta principal requiere Google Cloud y no se confirma que sea gratuita, por lo que no encaja en proyectos personales con IA gratis. Está diseñada para evaluar agentes de Claude en Google Cloud, no para crear apps web ni conectores de IA gratuitos. Aunque el código de cliente HTTP y los reintentos se pueden reutilizar en automatizaciones, tendrías que adaptarlos y asumir posibles costos de Google Cloud (sin confirmar).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
