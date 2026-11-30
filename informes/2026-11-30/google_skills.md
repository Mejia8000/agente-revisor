# google/skills

_Se revisaron los cambios: 1 commits, 4 archivos._

EN UNA LÍNEA: Google actualizó la documentación de sus habilidades para configurar el agente Cloud Operator en Google Cloud, agregando cómo corregir el error "URL not found" al crear un agente en la consola.

UTILIDAD: baja

## Qué es
Hechos:
- El repositorio google/skills contiene "Agent Skills" para productos y tecnologías de Google.
- Tiene 25,286 estrellas.
- Se modificaron dos habilidades de Google Cloud: cloud-operator-admin-setup (pasó de versión 1.0.0 a 1.1.0) y cloud-operator-setup (pasó de versión 1.5.0 a 1.6.0).
- También se actualizaron archivos de referencia de atribución con los nuevos números de versión.

Suposiciones:
- Ninguna.

## Qué cambió
Hechos:
- Se agregó una explicación sobre el error "URL not found" que muestra la consola al crear un agente: puede ocurrir porque la cuenta no puede leer la organización o porque Cloud Operator no está disponible para esa organización.
- Se agregó que, si la organización no aparece en `gcloud organizations list`, se necesita otorgar el rol Organization Viewer (`roles/resourcemanager.organizationViewer`) además del rol `roles/geminicloudassist.user`.
- Se agregaron comandos de ejemplo para otorgar esos roles con `gcloud organizations add-iam-policy-binding`.
- Se actualizó la tabla de errores con pasos para revisar el ID de organización, la sesión de gcloud y si la organización aparece en la lista.
- Se actualizaron los textos de atribución (User-Agent y variable de entorno) a las nuevas versiones.

Suposiciones:
- Que otorgar el rol Organization Viewer siempre corrige el error "URL not found": sin confirmar (el material también menciona que puede ser que Cloud Operator no esté disponible).

## Cosas útiles
Hechos:
- Ejemplo de comando reutilizable para otorgar el rol Organization Viewer:
  `gcloud organizations add-iam-policy-binding {org_id} --member="{member}" --role="roles/resourcemanager.organizationViewer" --condition=None`
- Ejemplo de comando para otorgar el rol de usuario del agente:
  `gcloud organizations add-iam-policy-binding {org_id} --member="user:{email}" --role="roles/geminicloudassist.user" --condition=None`
- Ejemplo de variable de entorno para atribución de uso:
  `CLOUDSDK_METRICS_REQUEST_ATTRIBUTION="agent-skills/1.0 (skill:cloud-operator-admin-setup; version:1.1.0)"`
- Ejemplo de encabezado User-Agent para llamadas HTTP directas.

Suposiciones:
- Ninguna.

## Avisos
Hechos:
- Este material es para Google Cloud; se necesita una cuenta y una organización de Google Cloud.
- Para otorgar los roles se necesita ser administrador de la organización.
- Cloud Operator no soporta cuentas personales de Google (por ejemplo @gmail.com).
- El material no menciona licencia, costos ni límites de uso.

Suposiciones:
- Que usar estos comandos genere costo en Google Cloud: sin confirmar.
- Que se necesite una cuenta de pago de Google Cloud: sin confirmar.

## ¿Sirve para sus proyectos?
No. Este material es documentación de configuración de administrador para el agente Cloud Operator de Google Cloud. No es un modelo de IA, una API gratuita ni una herramienta directamente reutilizable para proyectos personales con IA gratis, conectores a APIs, modelos propios, apps web o automatizaciones generales. Solo sería útil si administran una organización de Google Cloud y necesitan configurar ese agente específico.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
