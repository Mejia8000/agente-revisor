# google/adk-python

_Se revisaron los cambios: 1 commits, 7 archivos._

EN UNA LÍNEA: El repositorio google/adk-python actualizó la organización interna de sus clases de Python para agentes de IA sin cambiar su función principal.
UTILIDAD: media

## Qué es
Es una herramienta gratuita y de código abierto escrita en Python para crear, evaluar y desplegar agentes de inteligencia artificial. Permite manejar conversaciones, sesiones y eventos entre usuarios y agentes.

## Qué cambió
Hechos:
- El último cambio tiene el mensaje "chore: Update dataclasses to be more consistent" y afecta a 7 archivos.
- Se agregaron marcas que indican qué partes del código son generadas automáticamente (### BEGIN_GENERATED_CODE y ### END_GENERATED_CODE) con el aviso "No editar, la generación de código lo sobrescribe".
- Se movieron campos y configuraciones dentro de clases como Event, EventActions, Session, LlmResponse, CacheMetadata, UiWidget y ToolConfirmation.
- Se agregaron nuevos campos a EventActions: rewind_before_invocation_id, route, render_ui_widgets y set_model_response.
- En el campo timestamp de Event se agregó la nota: se asigna automáticamente con la hora actual al crear el evento.
- Se cambió la forma de escribir un campo opcional en ToolConfirmation de Optional[Any] a Any | None.

Suposiciones:
- Que estos cambios solo reorganizan el código y no alteran cómo funciona la librería (sin confirmar).
- Que existe una herramienta externa que genera partes del código automáticamente (sin confirmar).
- Que los nuevos campos sirven para funciones como retroceder en una conversación, mostrar elementos en pantalla o enrutar eventos (sin confirmar).

## Cosas útiles
- Librería gratuita y de código abierto para construir agentes de IA con Python.
- Clases reutilizables para manejar sesiones, eventos, respuestas de modelos y confirmaciones de herramientas.
- Código que puede servir como base para conectores a APIs y automatizaciones personales.

## Avisos
- El código y los comentarios están en inglés.
- Requiere saber programar en Python y entender librerías como Pydantic.
- Este material no menciona la licencia, costos exactos ni límites de uso.
- Algunas partes del código llevan advertencias de no editarlas porque se sobrescriben al generar código.

## ¿Sirve para sus proyectos?
Sí. Es una librería gratuita de Python para crear agentes de IA, conectores a APIs y automatizaciones, lo que encaja con proyectos personales de IA, apps web y automatizaciones. Como está en inglés y es técnica, puede requerir esfuerzo adicional para aprenderla si no se sabe inglés.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
