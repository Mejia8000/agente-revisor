# NVIDIA/NemoClaw

_Se revisaron los cambios: 26 commits, 183 archivos._

EN UNA LÍNEA: NemoClaw es una herramienta de NVIDIA para ejecutar agentes de IA como Hermes y OpenClaw dentro de OpenShell con inferencia gestionada.

UTILIDAD: alta

## Qué es
- Repositorio NVIDIA/NemoClaw con 23,166 estrellas (hecho).
- Permite ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw dentro de NVIDIA OpenShell con inferencia gestionada (hecho, según la descripción del repositorio).
- Incluye CLI, SDK, ejemplos de despliegue y documentación (hecho, según los archivos listados).

## Qué cambió
- Se actualizó OpenTofu a la versión 1.13.11 (hecho, en versions.json y cambios de commits).
- Se actualizó la imagen de runtime de llama.cpp a v1.1.1 (hecho, en cambios de commits y Dockerfile).
- Se agregó documentación nueva sobre agentes de codificación, contribuciones comunitarias, ingeniería de documentación y licencia (hecho, archivos nuevos listados).
- Se agregó un ejemplo de viaje en equipo con diseño de un solo archivo y diseño por capas (hecho, archivos nuevos en examples/).
- Se cambió el flujo de publicación con verificación previa antes de firmar y empaquetar (hecho, cambios en .github/workflows/release.yml).
- Se permite enviar una clave de API en la ruta de la solicitud (hecho, cambios en crates/nemoclaw-sdk y documentación).
- Se movió la documentación de referencia de la rama "main" a la rama "v0" (hecho, cambios en fern/ y documentación).
- Se eliminaron scripts de Python de CI y se agregó un script de shell para imágenes de Brev (hecho, cambios en .github/workflows y tools/ci/).

## Cosas útiles
- Modelos mencionados: Hermes, OpenClaw, LangChain Deep Agents (hecho, descripción del repositorio).
- APIs: conectores a APIs de inferencia, incluido soporte para claves en la ruta de la solicitud (hecho, cambios en SDK y documentación).
- Herramientas: CLI de NemoClaw, bundles para Linux, macOS y Windows, OpenTofu (hecho, flujos de liberación y instalación).
- Ejemplos de código reutilizables: ejemplos de viaje en equipo, despliegues en Kubernetes, Docker y configuraciones de agentes (hecho, archivos en examples/ y docs/).
- La utilidad para proyectos personales con IA gratis es sin confirmar (depende de los proveedores de modelos y claves API usados).

## Avisos
- Requisitos: Docker, CLI de GitHub (gh), cuenta de GitHub (hecho, docs/get-started/install.md).
- Licencia: Apache-2.0 para el código original de NemoClaw; componentes como llama.cpp, Ollama y vLLM tienen sus propias licencias (hecho, docs/resources/license.md y NOTICE.md).
- Costos: la inferencia con modelos alojados puede generar cargos según el proveedor (sin confirmar, depende del uso).
- Límites: algunas funciones están sin calificar completa (hecho, docs/resources/limits.md).
- Riesgos: `destroy` borra datos del sandbox sin pedir confirmación; la exportación no respalda archivos nativos ni historial de conversaciones (hecho, cambios en .agents/skills/ y documentación).

## ¿Sirve para sus proyectos?
Sí, según el material revisado, porque incluye ejemplos reutilizables, CLI gratuita, soporte para modelos propios y conectores a APIs. Esta conclusión es sin confirmar para proyectos específicos hasta que se pruebe en su entorno.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
