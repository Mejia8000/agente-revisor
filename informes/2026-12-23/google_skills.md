# google/skills

_Se revisaron los cambios: 2 commits, 25 archivos._

EN UNA LÍNEA: El repositorio google/skills actualizó sus habilidades para agentes de IA de Google Cloud, corrigiendo reglas de alertas y agregando opciones de solución de problemas.

UTILIDAD: baja

## Qué es
Es un repositorio público de Google llamado "skills" con 27.060 estrellas. Contiene habilidades para agentes de IA que trabajan con productos de Google, como Google Cloud, Cloud Run, GKE, BigQuery, Gemini y Cloud Monitoring. Incluye archivos de configuración, scripts de Python y documentación para crear alertas y conectarse a servicios de Google.

## Qué cambió
Hechos:
- Se actualizó la versión del complemento google-cloud-developer de 1.1.29 a 1.1.30 en varios archivos de configuración.
- Se agregó `*-troubleshooting` a las reglas de descubrimiento del catálogo, para que los agentes encuentren habilidades de solución de problemas además de las básicas (`<producto>-basics`).
- Se corrigieron contradicciones en habilidades de Cloud Monitoring y alertas:
  - Para alertas que revisan datos de más de 25 horas, ahora se acepta que la duración esté vacía o sea "0s"; antes se rechazaba cualquier duración distinta de vacía.
  - Se cambió la recomendación de filtro de memoria y disco: ahora se sugiere usar `state = "used"` en lugar de `state != "free"` para evitar alertas falsas por caché de Linux.
  - Se actualizaron ejemplos de código y pruebas en Python que validan estas reglas.

Suposición: Que estos cambios evitan errores en configuraciones de alertas ya existentes (sin confirmar).

## Cosas útiles
- Scripts de Python para validar políticas de alerta y consultas PromQL (archivos `config_utils.py`, `validate_promql.py` y sus pruebas).
- Ejemplos de configuración MCP para conectar a la API de conocimiento de desarrolladores de Google (`developerknowledge.googleapis.com/mcp`).
- Plantillas y referencias de alertas para Cloud Monitoring, SLO y agentes de plataforma.
- Documentación de consultas PromQL para métricas de Google Cloud.

## Avisos
- Requiere cuenta de Google y credenciales (`google_credentials` o `DEVELOPERKNOWLEDGE_API_KEY`).
- Está enfocado en Google Cloud; no es una herramienta genérica para cualquier nube.
- No se muestra la licencia en el material revisado (sin confirmar si se puede usar libremente en proyectos personales).
- No se menciona costo en el material revisado (sin confirmar si usar estas skills o los servicios de Google Cloud tiene cargo).
- Los cambios en la lógica de validación pueden afectar configuraciones de alertas que ya estaban en uso.

## ¿Sirve para sus proyectos?
No. Está diseñado para agentes de IA que operan Google Cloud y requiere credenciales de Google. No se confirma que sea gratuito ni que sirva para modelos propios, apps web genéricas o automatizaciones fuera de Google Cloud. Solo sería útil si sus proyectos personales usan directamente APIs de Google Cloud.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
