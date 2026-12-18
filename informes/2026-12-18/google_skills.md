# google/skills

_Se revisaron los cambios: 4 commits, 40 archivos._

EN UNA LÍNEA: Google agregó una skill para solucionar problemas de Artifact Registry y actualizó varias skills y plugins de su repositorio público de habilidades para agentes.

UTILIDAD: media

## Qué es
Hecho: Es el repositorio público google/skills de Google, con 26 210 estrellas, que contiene "Agent Skills" para productos y tecnologías de Google.
Hecho: Incluye skills para Google Cloud, Google Ads, Google Health y Google Home, con archivos de configuración para asistentes de IA como Claude, Codex, MCP y Gemini.
Suposición (sin confirmar): Ninguna necesaria a partir del material.

## Qué cambió
Hecho: Se agregó la skill artifact-registry-troubleshooting para diagnosticar fallos de Google Cloud Artifact Registry (errores de autenticación, permisos, imágenes, paquetes y políticas de limpieza).
Hecho: Se registró el plugin data-analytics-migration-agent en los manifiestos del marketplace, vinculado al repositorio GoogleCloudPlatform/data-analytics-migration-agent versión 0.1.0.
Hecho: Se actualizó la skill google-ads-api-account-diagnostics (versión 1.0.5) para enfocarse en la API pública de Google Ads y el Google Ads MCP Server.
Hecho: Se actualizó la skill finding-google-skills (versión 1.2.0) para guardar archivos descargados en carpetas temporales antes de leerlos y mejorar el manejo de errores.
Hecho: Se subieron versiones de los plugins google-cloud-developer (1.1.25), google-health-developer (1.0.2) y google-home-developer (1.0.2).
Suposición (sin confirmar): Que los cambios de versión en los plugins no traen cambios funcionales importantes más allá de lo mostrado en el material.

## Cosas útiles
Hecho: Skill finding-google-skills con ejemplos de código en bash y PowerShell para buscar en el catálogo de Google usando curl, jq y mktemp.
Hecho: Skill artifact-registry-troubleshooting con comandos gcloud, lectura de registros de auditoría, verificación de IAM y guías para Docker, Helm, pip, npm, Maven, apt y yum.
Hecho: Script lint_cleanup_policy.py para validar archivos JSON de políticas de limpieza de Artifact Registry sin usar internet.
Hecho: Plugins con configuración MCP para conectar a servidores de Google Cloud, Google Health y Google Home.
Hecho: Todo está en un repositorio público de GitHub.

## Avisos
Hecho: La skill de Artifact Registry requiere Google Cloud CLI (gcloud) versión 595.0.0.
Hecho: Requiere autenticación con gcloud y habilitar la API artifactregistry.googleapis.com.
Hecho: Algunos cambios requieren aprobación explícita del usuario antes de aplicarse.
Hecho: Los plugins de Google Cloud Developer, Health y Home usan claves de API en sus cabeceras (por ejemplo DEVELOPERKNOWLEDGE_API_KEY).
Hecho: La skill de Artifact Registry no cubre Artifact Analysis, fallos de Cloud Build, errores de ejecución de pods de GKE ni diseño de CI/CD.
Suposición (sin confirmar): Que el repositorio es gratuito, porque no se muestra una licencia en el material.
Suposición (sin confirmar): Que usar los servicios de Google Cloud puede generar costos, aunque el material no detalla precios.

## ¿Sirve para sus proyectos?
Sí, con condiciones. Sirve si sus proyectos personales, apps web o automatizaciones se conectan a APIs de Google (como Google Ads, Artifact Registry, Cloud o Home) y pueden usar una cuenta de Google Cloud. No es completamente gratis porque depende de servicios de Google Cloud que pueden cobrar por uso, y requiere configurar claves de API y autenticación.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
