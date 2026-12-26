# google/adk-go

_Se revisaron los cambios: 1 commits, 12 archivos._

EN UNA LÍNEA: Se añade un sistema de envío de métricas de telemetría ajustado al ciclo de vida de peticiones HTTP para agentes ejecutados en Google Cloud (Agent Engine).

UTILIDAD: baja

## Qué es
Es el conjunto de herramientas oficial de Google en lenguaje Go (`google/adk-go`) para programar, evaluar y desplegar agentes de inteligencia artificial con control sobre el código.

## Qué cambió
- **Envío de métricas basado en peticiones:** Se introdujo un lector de métricas de OpenTelemetry adaptado para entornos en la nube donde el procesador (CPU) se detiene de inmediato cuando no hay peticiones activas (como Vertex AI Agent Engine o Cloud Run). En lugar de usar temporizadores en segundo plano (que se congelan al quedar la máquina inactiva), las métricas se vacían y envían justo antes de cerrar la respuesta HTTP al usuario o cuando inician llamadas a modelos de IA.
- **Middleware HTTP integrado:** El servidor web interno del SDK ahora incluye automáticamente este intermediario (`telemetryService.HTTPMiddleware`) si detecta la variable de entorno de Agent Engine.
- **Pruebas avanzadas:** Se añadió la biblioteca `pgregory.net/rapid` para validar mediante pruebas automatizadas que nunca se violen las reglas de tiempo de envío ni se pierdan datos.

## Cosas útiles
- **Código reutilizable en Go:** En el archivo `telemetry/internal/requestdriven/reader.go` hay un ejemplo técnico útil sobre cómo crear un middleware HTTP que entrega la respuesta al usuario sin retrasos (vaciando el búfer con `http.ResponseController`) y realiza tareas de limpieza antes de cerrar la conexión, incluyendo soporte para conexiones especiales como WebSockets (evitando bloqueos por conexiones "hijacked").
- No incluye nuevos modelos de IA ni APIs gratuitas.

## Avisos
- **Requisitos:** Requiere programar en Go y usar las herramientas de telemetría de OpenTelemetry.
- **Costos y plataforma:** Está pensado para operar dentro de Google Cloud (Vertex AI Agent Engine y Cloud Monitoring), servicios que no son gratuitos más allá de las capas de prueba de Google.
- **Riesgo documentado:** El código advierte que puede haber una pequeña pérdida de métricas si el servidor entra en reposo total o se apaga inmediatamente después de una petición muy rápida (por respetar un límite mínimo de 5 segundos entre envíos a Google Cloud).
- **Licencia:** Apache 2.0 (código abierto permisivo).

## ¿Sirve para sus proyectos?
No. Este cambio es una mejora interna de monitoreo e infraestructura pensada específicamente para servidores en la nube de pago de Google Cloud (Vertex AI). No aporta modelos propios, no ofrece APIs gratuitas, ni añade funciones directas para automatizaciones personales o aplicaciones web locales.
