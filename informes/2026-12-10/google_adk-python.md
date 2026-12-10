# google/adk-python

_Se revisaron los cambios: 13 commits, 50 archivos._

EN UNA LÍNEA:
Actualización del kit de agentes de Google que añade clasificación con múltiples preguntas en una sola llamada, reintentos por tiempo de espera en evaluaciones y mayor seguridad en streaming y registros.

UTILIDAD:
Media

## Qué es
Es el conjunto de herramientas oficial de Google en Python para construir, evaluar y desplegar agentes de inteligencia artificial y flujos de trabajo (workflows) complejos, integrando llamadas a modelos (como Gemini), memoria y herramientas externas.

## Qué cambió
- **Múltiples preguntas en un clasificador (`ClassifierNode`):** Ahora se pueden hacer varias preguntas a la vez en una única llamada al modelo (`questions`), decidiendo la ruta mediante una pregunta fija (`route_question`) o mediante una función personalizada (`route_fn`).
- **Seguridad en respuestas en tiempo real (SSE):** Con el filtro `ModelArmorPlugin` activo, los fragmentos parciales de texto no se muestran mientras se reciben; se retienen hasta validar y desinfectar la respuesta completa al final.
- **Protección de datos en registros (`logs`):** `ManagedAgent` ahora solo registra el identificador o tipo de entorno, evitando que credenciales o claves secretas se impriman en los registros.
- **Reintentos automáticos en evaluación:** Las evaluaciones de tipo "modelo como juez" (`llm_as_judge`) ahora reintentan automáticamente las llamadas cuando ocurren fallos por tiempo de espera (`TimeoutError`).
- **Mejor identificación de errores entre agentes (A2A):** Se diferencia si el fallo fue del cliente local (`A2A_CLIENT_ERROR`) o de la tarea en el agente remoto (`A2A_TASK_FAILED`).
- **Valores por defecto al reanudar:** Al continuar un flujo pausado, los campos opcionales que no se envíen conservan sus valores por defecto según el esquema.
- **Refactorización de eventos:** Se unificó el método para consultar eventos activos tras rebobinar acciones (`get_active_events`).

## Cosas útiles
- **Ejemplo de clasificación en un solo paso:** Permite tomar decisiones de enrutamiento y medir variables (como urgencia o categoría) ahorrando llamadas a la API:
  ```python
  from google.adk.labs.classifiers import Binary, Choice, ClassifierNode

  nodo_clasificador = ClassifierNode(
      name="clasificacion",
      classifier=mi_clasificador,
      questions={
          "departamento": Choice(
              instructions="¿Qué equipo atiende la solicitud?",
              criteria={"pagos": "Cobros y facturación", "tecnico": "Fallas y caídas"},
          ),
          "es_urgente": Binary(instructions="¿Es una urgencia crítica?"),
      },
      route_question="departamento",
      answer_key="respuestas_guardadas",
  )
  ```
- **Conexión con Gemini:** Funciona de forma directa con los modelos de Gemini mediante el SDK de Google.

## Avisos
- **Costos:** La librería es gratuita y de código abierto (Apache-2.0), pero las llamadas a la API de Google (Gemini en Vertex AI o AI Studio) o a Google Cloud Model Armor pueden tener costo si se superan los niveles gratuitos.
- **Estado experimental:** Las funciones dentro de `google.adk.labs.classifiers` son experimentales y su funcionamiento puede variar o romperse en versiones futuras.
- **Dependencias:** Requiere Python con librerías como `pydantic`, `tenacity` y las bibliotecas cliente de Google.

## ¿Sirve para sus proyectos?
Sí. Si desarrollas automatizaciones o aplicaciones web que requieren que la IA tome decisiones estructuradas (como derivar mensajes a distintas áreas según el caso), la novedad de agrupar preguntas en una sola petición permite ahorrar cuota de API gratuita y reducir la lentitud de respuesta. Sin embargo, si tus proyectos son scripts sencillos de conexión directa a modelos locales o llamadas básicas sin agentes, este framework puede resultar demasiado avanzado o pesado (sin confirmar, depende de la complejidad de tu código).
