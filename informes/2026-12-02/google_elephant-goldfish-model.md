# google/elephant-goldfish-model

_Se revisaron los cambios: 2 commits, 3 archivos._

EN UNA LÍNEA: Es un complemento de código abierto para diseñar y revisar software usando agentes de inteligencia artificial.
UTILIDAD: media

## Qué es
Hechos:
- Es un complemento de código abierto (open-source) para diseñar y revisar software con agentes.
- Tiene 24 458 estrellas en su repositorio.
- Incluye comandos como `/egm-brainstorm`, `/egm-draft`, `/egm-review`, `/egm-resolve` y `/egm-drift-report`.
- Divide el trabajo en dos partes: "Elephant" (agente con mucho contexto que escribe borradores de diseño) y "Goldfish" (revisores aislados que evalúan los borradores sin sesgo).
- Guarda diseños y revisiones como archivos en el repositorio, por ejemplo en `docs/designs/`.

Suposición sin confirmar:
- Que es gratuito para uso personal (el material dice que es de código abierto, pero no muestra la licencia ni los costos de los modelos de inteligencia artificial que pueda necesitar).

## Qué cambió
Hechos:
- Se agregaron resultados de prueba de Muse 1.4.15 (probado el 21 de noviembre de 2026 en la versión `8414530`): se validaron siete habilidades y diez definiciones de agente confiables, pero la revisión sin interrupción quedó incompleta y los revisores genéricos fallaron con error HTTP 400.
- Se documentó que en Muse 1.4.15 y 1.4.24 los revisores con nombre son rechazados (`agent_definition_unavailable`) y los revisores genéricos fallan con "Recursive JSON schemas are not currently supported".
- Se actualizó la guía de arquitectura: se simplificó el diagrama de flujo, se quitó la etapa de "descubrimiento de límites semánticos" y se aclaró cómo se asignan las tareas de revisión.
- Se actualizó la documentación para Muse con instrucciones sobre qué hacer cuando un revisor con nombre no está disponible.

## Cosas útiles
- Comandos reutilizables: `/egm-brainstorm`, `/egm-draft`, `/egm-review`, `/egm-resolve`, `/egm-drift-report`.
- Plantillas de archivo: `concepts_brief.md`, `docs/designs/<característica>.md`, `SITEMAP.md`.
- Estándares de revisión mencionados: `zoom-out-standard.md`, `feature-spec-standard.md`, `implementation-readiness-standard.md`.
- Un flujo de cinco fases para pasar de una idea a un diseño revisado.
- Compatibilidad con un archivo de configuración tipo Claude (manifiesto compatible con Claude) en Muse.

## Avisos
- Requiere un programa anfitrión (como Muse, omp o Codex) para ejecutar los agentes; no funciona por sí solo.
- En Muse 1.4.15 los revisores genéricos fallan con error HTTP 400 y el envío con nombre es rechazado.
- El acceso a archivos del proyecto, memoria e instrucciones depende del programa anfitrión y no está garantizado.
- Las fases 1 a 4 solo deben escribir documentos de diseño, pero nada lo impide técnicamente; es una convención que depende de los permisos del programa anfitrión.
- No se probaron las puertas de aprobación interactivas ni la invocación interactiva de habilidades en la prueba más reciente.
- El contexto de conversación fresco no aísla el sistema de archivos, los servicios de memoria ni las instrucciones del proyecto.
- No se menciona la licencia ni los costos en el material revisado (sin confirmar si hay costos ocultos).

## ¿Sirve para sus proyectos?
Sí. Es de código abierto y sus comandos y plantillas pueden ayudar a planificar y revisar apps web y automatizaciones en proyectos personales con inteligencia artificial gratis. Sin embargo, necesita un programa anfitrión compatible y tiene fallos conocidos en versiones recientes de Muse, por lo que conviene probarlo antes de usarlo en algo importante.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
