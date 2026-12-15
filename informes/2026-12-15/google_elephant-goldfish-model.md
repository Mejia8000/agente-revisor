# google/elephant-goldfish-model

_Se revisaron los cambios: 4 commits, 10 archivos._

EN UNA LÍNEA: Google actualizó su plugin gratuito de código abierto para revisar software con agentes y agregó una forma propuesta de probar esos agentes en Google Cloud de forma privada.

UTILIDAD: media

## Qué es
Hechos:
- Es un plugin de código abierto de Google para diseñar y revisar software usando agentes de inteligencia artificial.
- Tiene más de 27 000 estrellas en GitHub.
- Los archivos nuevos de requisitos de Python tienen licencia Apache-2.0.

Suposición sin confirmar:
- Que todo el plugin sea gratuito y fácil de instalar sin una cuenta de Google.

## Qué cambió
Hechos:
- Se actualizó la versión de Node.js en los flujos de prueba automática (de 7.1.0 a 7.2.0).
- Se agregó documentación de un harness para evaluar automáticamente agentes gestionados de Google Cloud.
- Se agregó un caso de revisión de ejemplo sobre un costo de envío no cotizado.
- Se cambiaron las instalaciones de Python en las pruebas automáticas para usar archivos con códigos de verificación (hashes).
- Se agregaron pruebas que revisan que esas instalaciones usen los códigos de verificación.

Suposición sin confirmar:
- Que el harness de evaluación ya esté terminado y funcione (el documento dice que su estado es "Propuesto").

## Cosas útiles
Hechos:
- Código para empaquetar plugins (scripts/pack_plugin.py).
- Archivos de requisitos de Python con verificación de seguridad para pruebas automáticas.
- Pruebas unitarias de ejemplo para flujos de integración continua.
- Casos de revisión de ejemplo (tests/fixtures/egm-review-plans.md).
- Documentación detallada del harness de evaluación (docs/designs/managed_agents_eval.md).

Herramientas, modelos o APIs gratis:
- El código es de código abierto.
- No se confirma que haya un modelo de inteligencia artificial gratis incluido; el harness apunta a Claude de Anthropic a través de Google Cloud.

## Avisos
Hechos:
- El harness de evaluación requiere un proyecto de Google Cloud con facturación activada.
- Requiere activar varias APIs de Google Cloud y dar permisos específicos.
- Los resultados se guardan en Google Cloud Storage, que debe configurarse con acceso restringido.
- Puede haber costos de uso de APIs de Google Cloud y de Claude.
- El harness está diseñado para Claude y no evalúa salidas de Gemini.
- Se usa Python 3.12 en las pruebas automáticas.

Suposición sin confirmar:
- Que exista un plan gratuito permanente para usar Claude a través de Google Cloud.

## ¿Sirve para sus proyectos?
No. Los cambios nuevos requieren una cuenta de Google Cloud con posible costo y están enfocados en Claude de Anthropic, no en modelos propios ni en inteligencia artificial gratis sin cuenta en la nube. Para proyectos personales, apps web y automatizaciones sencillas, es probable que sea demasiado complejo y no gratuito. El código base podría reutilizarse solo si se tiene cuenta de Google Cloud y se aceptan los posibles costos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
