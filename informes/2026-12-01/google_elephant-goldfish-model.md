# google/elephant-goldfish-model

_Se revisaron los cambios: 2 commits, 10 archivos._

EN UNA LÍNEA: Google actualizó su plugin de código abierto para revisar software con agentes, añadiendo controles de acuerdos de contribuyente y afirmación humana en las solicitudes de extracción.
UTILIDAD: baja

## Qué es
Hechos:
- Es un plugin de código abierto para diseñar y revisar software con agentes.
- Tiene 24 300 estrellas en GitHub según el material.
- Los archivos nuevos tienen aviso de copyright de Google LLC y licencia Apache-2.0.

Suposiciones:
- Que los "agentes" sean de inteligencia artificial (sin confirmar).
- Que sea gratuito de usar en todos los casos (sin confirmar).

## Qué cambió
Hechos:
- Se agregó un reporte automático de solicitudes de extracción con acuerdos de contribuyente (CLA) sin firmar.
- Se agregó una etiqueta llamada "unaffirmed" para solicitudes sin la afirmación humana revisada.
- Ahora se exige marcar la casilla "I am a human contributor" dentro de la sección "Human Accountability Affirmation" del formato de solicitud de extracción.
- Las solicitudes de cuentas automáticas (bots) quedan exentas de esos requisitos.
- Se actualizaron la plantilla de solicitud de extracción, las reglas de contribución y las pruebas automáticas.

## Cosas útiles
Hechos:
- Programa de reporte de CLA sin firmar: .github/scripts/unsigned_cla_report.cjs
- Flujo de GitHub Actions para ejecutar ese reporte: .github/workflows/unsigned-cla-report.yml
- Código para validar la afirmación humana: .github/scripts/review_pr.py y .github/workflows/pr-scope-advisory.yml
- Ejemplos de pruebas automatizadas en la carpeta tests.

Suposiciones:
- Que ese programa se pueda copiar y usar en otros proyectos sin cambios mayores (sin confirmar).

## Avisos
Hechos:
- Licencia: Apache-2.0.
- El reporte de CLA necesita permisos de lectura en contenido, revisiones y solicitudes de extracción de GitHub.
- El reporte se programa para correr cada día a las 15:23 (hora del cron) o se puede ejecutar manualmente.
- El sistema avisa tras 7 días sin respuesta y sugiere cerrar tras 14 días.
- Se puede eximir una solicitud de extracción poniéndole la etiqueta "keep-open".

Suposiciones:
- Que no haya costos al usar GitHub Actions con este código (sin confirmar).
- Que el código funcione igual fuera del repositorio de Google (sin confirmar).

## ¿Sirve para sus proyectos?
No. El material muestra herramientas para gestionar solicitudes de extracción y acuerdos legales de un repositorio de Google. No se mencionan modelos de inteligencia artificial, APIs gratis de IA, conectores ni ejemplos para apps web o automatizaciones personales con IA. Solo podría servir como referencia general de automatización con GitHub Actions.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
