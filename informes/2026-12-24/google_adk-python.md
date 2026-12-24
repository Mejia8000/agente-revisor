# google/adk-python

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: Optimización de rendimiento para que los mensajes de depuración solo se procesen cuando el modo DEBUG esté activado.
UTILIDAD: Media

## Qué es
Es una herramienta de código abierto en Python desarrollada por Google (ADK) diseñada para crear, evaluar y desplegar agentes de inteligencia artificial avanzados mediante código.

## Qué cambió
Se mejoró el rendimiento en la comunicación entre agentes remotos (A2A). Antes, el sistema procesaba y construía internamente los textos de registro (logs) de cada petición y de cada fragmento de respuesta recibida por transmisión (*stream*), sin importar si el usuario los necesitaba ver o no. Con este cambio, el sistema verifica primero si el nivel de registro detallado (`DEBUG`) está activado; si no lo está, se salta ese procesamiento para ahorrar memoria y tiempo de procesador. Se añadieron pruebas unitarias para asegurar que funcione así.

## Cosas útiles
* **Patrón de optimización en Python:** Muestra una buena práctica para automatizaciones y servicios web: usar `if logger.isEnabledFor(logging.DEBUG):` antes de llamar a funciones pesadas que formatean datos solo para depuración.
* Modelos o APIs gratis: Este cambio no incluye modelos ni APIs gratis directamente (el repositorio general sirve para orquestar agentes, pero no se especifican servicios gratuitos en este cambio).

## Avisos
* **Requisitos:** Requiere Python y programación asíncrona (`asyncio`).
* **Licencia:** El repositorio se describe como código abierto (*open-source*), pero el tipo de licencia exacto no se detalla en este cambio (sin confirmar).
* **Costos:** La herramienta es gratuita, pero conectarla a modelos de lenguaje comerciales puede generar costos según la API que utilices (sin confirmar).
* **Riesgos:** Ninguno grave; es un ajuste interno seguro respaldado por pruebas unitarias.

## ¿Sirve para sus proyectos?
Sí. Sirve para tus proyectos porque es una librería pensada para crear agentes y automatizaciones en Python y permite estructurar la conexión con APIs. Sin embargo, este cambio en particular es solo una mejora interna de rendimiento en la creación de registros (*logs*), por lo que no te entrega nuevas funciones ni conectores listos para usar de inmediato.
