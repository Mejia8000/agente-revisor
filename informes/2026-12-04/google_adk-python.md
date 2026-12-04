# google/adk-python

_Se revisaron los cambios: 1 commits, 4 archivos._

EN UNA LÍNEA: Se añadió una función para liberar y borrar recursos vinculados a una sesión o usuario específico en los entornos de agentes de IA.

UTILIDAD: Media

## Qué es
Es el repositorio `adk-python` (Agent Development Kit) de Google, una librería de código abierto en Python pensada para diseñar, probar e implementar agentes de inteligencia artificial mediante código.

## Qué cambió
* Se añadió una nueva función llamada `release(ctx)` en la clase base de entornos (`BaseEnvironment`).
* Permite destruir o limpiar los recursos creados para una sesión o un usuario concreto (por ejemplo, carpetas de trabajo temporales), evitando borrárselos a otros usuarios que compartan la misma aplicación.
* Por defecto, la función no hace nada (no rompe el código existente si no se implementa) y no falla si se llama varias veces.
* Se añadieron guías en la documentación y pruebas de código que muestran cómo usarla al eliminar sesiones o para crear una herramienta que reinicie el espacio de trabajo del usuario.

## Cosas útiles
* **Ejemplo de código reutilizable:** La documentación incluye cómo construir un contexto manual (`Context`, `InvocationContext`) para llamar a `environment.release(ctx)` y después eliminar la sesión con `session_service.delete_session(...)`.
* El kit en sí es de código abierto para quien desarrolle flujos de agentes en Python.

## Avisos
* **Requisitos:** Requiere programar en Python y usar el flujo de trabajo de agentes de ADK.
* **Riesgos:** La documentación advierte que si creas una herramienta para que el modelo de IA pueda llamar a `release()`, el modelo tendrá la capacidad de borrar todos los archivos y el espacio de trabajo de la sesión (o de todas las sesiones de ese usuario).
* **Costos:** La librería es gratuita y de código abierto; los costos dependerán de los modelos o APIs externas (como Gemini de Google) a los que decidas conectarla (sin confirmar si usarás proveedores de pago o gratuitos).

## ¿Sirve para sus proyectos?
**Sí.** Sirve porque está pensado exactamente para crear automatizaciones, aplicaciones web y proyectos con agentes de IA en Python. Puedes usarlo como base para conectar tus propios modelos o APIs gratuitas. No obstante, este cambio puntual solo lo aprovecharás si tus agentes ejecutan herramientas que guardan archivos o crean entornos separados por cada usuario o sesión.
