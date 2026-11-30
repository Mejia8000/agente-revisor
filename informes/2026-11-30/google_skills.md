# google/skills

_Se revisaron los cambios: 9 commits, 26 archivos._

EN UNA LÍNEA: El repositorio google/skills agregó y actualizó guías para agentes de IA que usan Google Cloud, incluida una nueva habilidad de buenas prácticas de registro de seguridad.

UTILIDAD: media

## Qué es
- Es un repositorio público de Google llamado "skills" con 25,338 estrellas.
- Contiene guías llamadas "skills" para que agentes de IA realicen tareas en productos de Google, especialmente Google Cloud.
- Se añadió una habilidad nueva llamada secops-logging-best-practices (versión 1.0.0, licencia Apache-2.0) para configurar y auditar registros de eventos de seguridad en Google SecOps.

## Qué cambió
Hechos del material:
- Nueva habilidad: secops-logging-best-practices con plantillas para Windows, Linux, Kubernetes, redes y SaaS.
- assuredworkloads-environment-assessor pasó de la versión 1.0.2 a la 1.0.3. Ahora maneja ubicaciones y servicios denegados, trata k8s.io como container.googleapis.com y evita mostrar nombres de archivos internos en los reportes.
- cloud-armor-crs-rule-upgrader pasó de la versión 1.0.1 a la 1.0.2. Corrige errores HTTP 400 al importar reglas y agrega un script para generar comandos de forma segura.
- cloud-operator, cloud-operator-setup y cloud-operator-admin-setup pasaron a la versión 1.7.0 o 1.2.0. Ahora usan el servidor MCP "google-cloud-operator" en lugar de "autocloud".
- google-cloud-networking-observability pasó a la versión 1.0.10. Mejora el diagnóstico de balanceadores de carga y usa una clave SSH temporal de 5 minutos.
- google-cicd-deploy, google-cicd-pipeline-design, google-cicd-release-orchestration y google-cicd-terraform pasaron a la versión 1.0.1. Corrigen enlaces rotos a la documentación de Google Cloud SDK.

Suposiciones:
- Que todos estos cambios ya están disponibles para cualquier usuario (sin confirmar).

## Cosas útiles
- Código de ejemplo en Python para enviar logs a dos lugares a la vez en Debian 12 (clase SyslogDualEmitter).
- Comando de ejemplo para ocultar claves privadas de WireGuard al compartir diagnósticos.
- Plantilla XML para reenviar eventos importantes de Windows (WEF y Sysmon).
- Script de Python (upgrade_policy.py) para actualizar reglas de Cloud Armor y generar comandos gcloud.
- Ejemplos de comandos gcloud para redes, despliegue (CI/CD) y Terraform.
- Licencia Apache-2.0 para la habilidad nueva de registro de seguridad.

## Avisos
- Muchos skills requieren instalar Google Cloud CLI (gcloud) y tener una cuenta de Google Cloud.
- Algunos skills requieren una organización de Google Cloud y permisos de administrador.
- El uso de servicios de Google Cloud puede tener costos; el material recomienda revisar https://cloud.google.com/pricing (sin confirmar qué skills son gratis).
- Para usar cloud-operator hay que iniciar sesión con gcloud auth application-default login y reconectar el servidor MCP si se desconecta.
- La habilidad de registro de seguridad tiene licencia Apache-2.0.

Suposiciones:
- Que se pueden usar todos los skills sin pagar (sin confirmar).

## ¿Sirve para sus proyectos?
Sí, con condiciones. Sirve para apps web y automatizaciones si se usa Google Cloud, por ejemplo con los skills de CI/CD, Terraform y redes. No es adecuado si se busca algo totalmente gratis sin cuenta de Google Cloud, porque varios skills requieren esa cuenta y pueden generar costos según el uso.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
