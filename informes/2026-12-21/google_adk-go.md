# google/adk-go

_Se revisaron los cambios: 93 commits, 300 archivos._

EN UNA LÍNEA: google/adk-go es un kit de herramientas de código abierto en Go para crear, evaluar y desplegar agentes de IA, y su versión más reciente es la 2.11.0.

UTILIDAD: alta

## Qué es
Hechos:
- Es un kit de herramientas (toolkit) de código abierto escrito en Go.
- Sirve para construir, evaluar y desplegar agentes de IA con flexibilidad y control.
- Tiene 9107 estrellas en el repositorio.
- La versión más reciente mostrada es la 2.11.0 (fecha 18 de diciembre de 2026 en el changelog).
- Requiere Go 1.26.12 o posterior (según el archivo README).
- Incluye conectores a APIs y modelos, como MCP, A2A, Gemini, Anthropic, OpenAI, Vertex AI, Agent Engine, Firestore y Cloud Storage.
- Tiene ejemplos de código en la carpeta examples/.

Suposiciones (sin confirmar):
- Es gratuito para proyectos personales, aunque depende de los costos de las APIs de IA y de Google Cloud que se usen.

## Qué cambió
Hechos (de la versión 2.10.0 a la 2.11.0):
- Se agregó una opción en adka2a para rechazar confirmaciones de herramientas de llamantes no autenticados.
- Se agregaron métricas de telemetría para duración y conteo de llamadas de herramientas, agentes y flujos de trabajo.
- Se corrigió un problema de seguridad en gcsartifact: ahora escapa nombres de aplicación, ID de usuario, ID de sesión y nombres de archivo en los nombres de objetos de Cloud Storage (aviso GHSA-v8g9-9ph5-xcxr).
- Se agregó un servicio de sesiones con Firestore.
- Se agregó un paquete de diseño de rutas para artefactos de archivos (fileartifact).
- Se agregó la habilidad adk-go-agent-builder con reglas y ejemplos para crear agentes en Go.
- Se marcaron como obsoletos (deprecated) los paquetes loopagent, parallelagent y sequentialagent; se recomienda usar workflowagent.
- Se agregó la bandera --secret al desplegar en Agent Engine para exponer secretos de Secret Manager como variables de entorno.
- Se corrieron muchos errores en sesiones, memoria, modelos, REST, flujos de trabajo y más.

Suposiciones (sin confirmar):
- Todos los cambios están listos para usar en producción.
- La corrección de seguridad evita por completo que distintos artefactos compartan un objeto.

## Cosas útiles
Hechos:
- Modelos: soporte para Gemini, Anthropic (Claude), OpenAI y modelos propios mediante conectores.
- APIs y herramientas: conectores a MCP, A2A, Vertex AI, Agent Engine, BigQuery, Firestore y Cloud Storage.
- Código gratis y de código abierto.
- Ejemplos reutilizables: agentes, plugins, devoluciones de llamada (callbacks), sesiones y artefactos dentro del módulo (carpeta examples/).

Suposiciones (sin confirmar):
- Todos los ejemplos se pueden copiar y usar sin cambios en otros proyectos.

## Avisos
Hechos:
- Se necesita Go 1.26.12 o posterior.
- Algunas funciones requieren servicios de Google Cloud (Vertex AI, Agent Engine, Firestore, Cloud Storage).
- Los archivos nuevos muestran encabezados de licencia Apache License 2.0.
- Algunos paquetes de flujo de trabajo antiguos están obsoletos (deprecated).
- El modo en vivo (RunLive) de los agentes de flujo de trabajo (workflow) aún no es compatible.
- La versión 2.10.0 tuvo cambios que rompen compatibilidad (breaking changes) en callbacks de modelo y configuración de Gemini Live.

Suposiciones (sin confirmar):
- Toda la licencia del repositorio es Apache 2.0 (solo se vieron encabezados en archivos nuevos).
- Usar APIs de IA y Google Cloud tiene costos, pero no se conocen los montos desde este material.
- La migración de gcsartifact es necesaria solo si los nombres de los campos contienen "/" o "~".

## ¿Sirve para sus proyectos?
Sí. Porque es un kit en Go para crear agentes de IA, conectarse a APIs (MCP, A2A, REST), usar modelos propios o de proveedores como Gemini, y crear apps web y automatizaciones. Tiene ejemplos reutilizables y es de código abierto. Se necesita saber Go y revisar los requisitos de Google Cloud para algunas funciones.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
