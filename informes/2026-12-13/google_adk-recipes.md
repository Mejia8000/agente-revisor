# google/adk-recipes

_Se revisaron los cambios: 4 commits, 49 archivos._

EN UNA LÍNEA: Correcciones internas de mantenimiento, gobernanza y flujos de automatización de GitHub del repositorio.

UTILIDAD: Baja

## Qué es
Es un repositorio de Google que contiene recetas, ejemplos de código y plantillas para crear agentes de inteligencia artificial utilizando el kit de desarrollo ADK (Agent Development Kit).

## Qué cambió
* **Soporte de estructura de plugins:** Se actualizaron los verificadores de código internos para reconocer el formato v1.0.0 de los plugins de agentes (`plugins/<plugin>/skills/<skill>`).
* **Mejoras en flujos automáticos con IA:** Se resolvieron problemas de tiempo de espera en los flujos de GitHub que usan IA para clasificar problemas y revisar cambios; ahora tienen reintentos con pausas y un modelo de respaldo si el principal tarda demasiado.
* **Gobernanza y asignación de revisiones:** Se modificaron los archivos de configuración (`CODEOWNERS`) y scripts de asignación para cambiar los encargados y administradores de las distintas áreas del repositorio.
* **Actualización de dependencias de CI:** Se actualizaron acciones internas de GitHub (como las herramientas de configuración de Python `setup-uv`, Go y Biome).

## Cosas útiles
* **Ejemplo de automatización defensiva:** Los cambios en los archivos `.github/workflows/` ofrecen un ejemplo de cómo implementar reintentos con retroceso aleatorio (*backoff/jitter*) y escaneo de credenciales para evitar que un modelo de IA filtre claves secretas en los registros públicos de GitHub.
* *(Nota: En estos cambios puntuales no se añadieron modelos gratuitos nuevos ni conectores de API reutilizables).*

## Avisos
* **Cambios puramente internos:** Ninguno de los cambios añade recetas nuevas ni utilidades directas para usuarios externos; son exclusivamente para el mantenimiento del repositorio.
* **Herramientas internas:** Los flujos hacen uso de una utilidad de línea de comandos llamada `agy` para consultar modelos Gemini; su disponibilidad como herramienta pública fuera del entorno del proyecto no está clara (sin confirmar).
* **Licencia y requerimientos:** El proyecto trabaja con Python 3.11+, Go y Node/TypeScript para sus pruebas internas.

## ¿Sirve para sus proyectos?
**No.** Esta actualización solo contiene arreglos técnicos de la infraestructura de pruebas de Google, cambios en sus moderadores y mantenimiento de sus flujos de GitHub Actions. No aporta conectores, modelos gratuitos ni código funcional nuevo para tus aplicaciones web, modelos propios o automatizaciones personales.
