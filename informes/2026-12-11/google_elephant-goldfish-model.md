# google/elephant-goldfish-model

_Se revisaron los cambios: 6 commits, 19 archivos._

EN UNA LÍNEA: El repositorio google/elephant-goldfish-model es un complemento de código abierto para diseñar y revisar software con agentes de IA, y sus cambios recientes mejoran cómo se marcan revisiones automáticas, cómo se publican versiones y cómo se reportan diferencias entre diseño y código.

UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio de Google con 26,616 estrellas.
- Su descripción dice que es un plugin de código abierto para diseñar y revisar software con agentes.
- Incluye habilidades llamadas "skills", como egm-brainstorm, egm-draft, egm-review, egm-drift-report y egm-in-chat.
- Tiene flujos de automatización en GitHub Actions para revisar pull requests y publicar versiones.

Suposiciones (sin confirmar):
- Que el plugin funciona en proyectos personales sin configuración compleja.
- Que está pensado para conectores a APIs o modelos propios (el material no lo dice).

## Qué cambió
Hechos:
- Solo las cuentas de bot pueden marcar una revisión como ya hecha con un marcador SHA; los marcadores escritos por humanos se ignoran. Esto está en los archivos review_pr.py y pr-triage-review.yml.
- El flujo de publicación de versiones ahora verifica checksums, se autentica con Google Cloud (OSS Exit Gate), sube archivos a un área de staging y crea la versión como borrador.
- Se agregó una regla de estado "borrador" (draft) para pull requests: muestra quién debe actuar siguiente y la revisión automática no corre mientras el pull request está en borrador.
- El reporte de diferencias (drift) ahora clasifica cada hallazgo, le asigna prioridad (alta, media o baja), cita evidencia y propone una acción, pero un humano debe aprobar los cambios.
- Se agregó un documento propuesto para mostrar un enlace de instalación (https://egm.dev/install) solo en entornos no compatibles, sin que el agente lo descargue y sin parámetros de rastreo.
- Se simplificaron reglas para agentes: hacer una sola pregunta a la vez, no pedir disculpas y no enviar resúmenes finales.
- Se agregaron pruebas para los cambios anteriores.

Suposiciones (sin confirmar):
- Que estos cambios hacen el sistema más seguro o más fácil de usar.
- Que OSS Exit Gate es gratuito (el material muestra código que lo usa, pero no dice el costo).

## Cosas útiles
Hechos:
- Código de ejemplo para validar que solo bots marquen revisiones (review_pr.py y pr-triage-review.yml).
- Ejemplo de flujo de GitHub Actions para publicar versiones con verificación de checksums y Google Cloud.
- Plantilla de reporte de diferencias con formato markdown, prioridades y acciones propuestas.
- Reglas de interacción para agentes (una pregunta a la vez, no editar código automáticamente).
- Pruebas unitarias y de integración que se pueden usar como referencia.

Suposiciones (sin confirmar):
- Que estos ejemplos funcionan fuera del repositorio original sin cambios.

## Avisos
Hechos:
- El material menciona la licencia Apache-2.0 en un documento, pero no se incluye el archivo LICENSE, por lo que no se puede confirmar la licencia completa desde aquí.
- El flujo de publicación usa Google Cloud y proyectos como oss-exit-gate-prod, lo que puede requerir cuenta de Google Cloud y generar costos.
- El plugin depende de subagentes; en hosts sin esa capacidad, las habilidades se detienen y solo se muestra un enlace.
- El reporte de diferencias no modifica código ni documentos por sí solo; requiere aprobación humana.
- No se mencionan costos de uso del plugin en sí.

Suposiciones (sin confirmar):
- Que el enlace https://egm.dev/install existe y está disponible.
- Que el plugin es gratuito para uso personal.

## ¿Sirve para sus proyectos?
No. El material muestra un plugin orientado a equipos con subagentes, flujos de CI/CD complejos y publicación en Google Cloud. Para proyectos personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones, no es una herramienta lista para usar. Solo algunas ideas, como el reporte de diferencias o las reglas de interacción, podrían reutilizarse por separado.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
