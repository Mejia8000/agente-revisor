# google/adk-python

_Se revisaron los cambios: 12 commits, 215 archivos._

EN UNA LÍNEA: Google ADK es una herramienta gratuita de código abierto en Python para crear, evaluar y desplegar agentes de inteligencia artificial con conectores a APIs.
UTILIDAD: alta

## Qué es
Hecho: Es un kit de herramientas de código abierto escrito en Python.
Hecho: Sirve para construir, evaluar y desplegar agentes de IA sofisticados.
Hecho: Tiene más de 22.000 estrellas en GitHub.
Hecho: Permite conectar herramientas y APIs a los agentes.
Suposición: Es fácil de usar para alguien que no sabe programar. sin confirmar

## Qué cambió
Hecho: Se corrigieron errores de tipo (mypy) en autenticación y herramientas OpenAPI.
Hecho: Cada imagen de una respuesta de ejecución de código se guarda como su propio archivo.
Hecho: EventarcToolset y EventarcToolConfig pasaron de experimental a estable.
Hecho: Se cambió el nombre de _NodePathBuilder a NodePathBuilder.
Hecho: Se añadió validación para rechazar rutas de archivo que escapen del área de trabajo remota.
Hecho: Muchas anotaciones de tipo usan ahora X | None en lugar de Optional[X].
Suposición: La biblioteca es más rápida después de estos cambios. sin confirmar
Suposición: El cambio de nombre rompe todo el código existente que usaba _NodePathBuilder. sin confirmar

## Cosas útiles
Hecho: Es de código abierto y gratuito para descargar y usar.
Hecho: Incluye conectores para BigQuery, Google Search, MCP, OpenAPI y otros servicios.
Hecho: Hay ejemplos de código reutilizables en las pruebas y documentación.
Hecho: Soporta entornos de sandbox remotos como Daytona, E2B y VMaaS.
Suposición: Todos los conectores funcionan sin costo alguno. sin confirmar

## Avisos
Hecho: Algunos servicios integrados (BigQuery, Vertex AI, Google Cloud) pueden tener costos.
Hecho: Requiere saber programar en Python.
Hecho: Algunas funciones siguen marcadas como experimentales y pueden cambiar.
Hecho: Los nombres internos con guion bajo (_) son privados y pueden cambiar sin aviso.
Suposición: Es completamente gratis para uso comercial. sin confirmar

## ¿Sirve para sus proyectos?
Sí. Hecho: Está diseñado para crear agentes de IA que se conectan a APIs y hacer automatizaciones, lo que coincide con sus proyectos personales y apps web. Aviso: Algunas funciones avanzadas requieren servicios de Google que pueden cobrarse.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
