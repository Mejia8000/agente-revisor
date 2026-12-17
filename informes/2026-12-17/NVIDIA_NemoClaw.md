# NVIDIA/NemoClaw

_Se revisaron los cambios: 14 commits, 126 archivos._

EN UNA LÍNEA: NVIDIA/NemoClaw permite ejecutar agentes de IA como Hermes, OpenClaw y LangChain Deep Agents dentro de NVIDIA OpenShell con inferencia gestionada, y esta versión agrega controles de lanzamiento, presets de red, búsqueda web como API y diagnóstico de fallos.

UTILIDAD: alta

## Qué es
- Repositorio de NVIDIA llamado NemoClaw con 23.228 estrellas.
- Descripción del material: ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell con inferencia gestionada.
- Proyecto escrito principalmente en Rust, con flujos de automatización en GitHub Actions, imágenes de Docker, documentación y ejemplos de configuración YAML.

## Qué cambió
Hechos (lo que muestra el material):
- Se agregó una habilidad de mantenedor para cortar etiquetas de lanzamiento de NemoClaw v1.
- Se agregó el comando `cargo release-check` para revisar candidatos a lanzamiento y versiones finales sin crear etiquetas.
- Se modificó el flujo de lanzamiento (`release.yml`) para incluir rescan de seguridad de candidatos, verificación de inventario y SBOMs antes de firmar y publicar.
- Se agregó un archivo de excepción de seguridad para v0.1.1 que expira el 18 de diciembre de 2026 a las 11:59 p.m. hora del Pacífico, con CVEs específicos de Debian y Go.
- Se actualizó `nemo-fabric-core` de la versión 0.7.1 a la 0.8.0 en varios componentes y en el catálogo de imágenes.
- Se agregaron presets de red portátiles (github, npm, pypi, huggingface, brave, weather, public-reference) para OpenClaw y Hermes.
- Se eliminó el tipo de integración `webSearch` y se reemplazó por `api` con reglas REST que limitan qué solicitudes pueden usar la clave.
- Se agregó el comando `nemoclaw diagnostics --output FILE` para guardar fallos de configuración en un archivo tar.
- Se agregó Pi (`nvidia.fabric.pi`) como opción de harness en la incorporación, con terminal UI experimental.
- Se agregaron herramientas interactivas (git, curl, gh, ripgrep, fd-find) a la imagen de Fabric.
- Se actualizaron ejemplos y documentación para usar `kind: api` en lugar de `kind: webSearch`.

Suposiciones (sin confirmar):
- Que los presets de red funcionen igual en imágenes que no sean OpenClaw o Hermes.
- Que la excepción de seguridad v0.1.1 se renueve después de diciembre de 2026.
- Que los despliegues existentes con `webSearch` no tengan migración automática.

## Cosas útiles
- Comando `cargo release-check` para revisar lanzamientos (código reutilizable).
- Script `.github/scripts/select-pr-images.sh` para seleccionar imágenes en solicitudes de extracción.
- Presets de red YAML listos para usar en `crates/nemoclaw-authoring/src/network_presets/`.
- Ejemplos de configuración YAML en `examples/features/` y `examples/agents/`.
- Comando CLI `nemoclaw diagnostics --output` para archivar fallos de instalación.
- Documentación sobre APIs, búsqueda web, interfaces de agente y estado de archivos.
- Licencia Apache-2.0.

## Avisos
- Requisitos: Rust, Cargo, Docker Buildx y jq para algunas verificaciones de imágenes.
- Licencia: Apache-2.0.
- Costos: el material no menciona costos directos.
- Límites: la excepción de seguridad v0.1.1 expira el 18 de diciembre de 2026. Seleccionar muchos presets de red puede superar un límite de 8.192 bytes en la entrada de política de OpenShell.
- Riesgos: el flujo de lanzamiento es complejo; un error en el rescan o el inventario puede bloquear la publicación final.
- El tipo `webSearch` ya no se admite; hay que reescribir esas definiciones como `api`.

## ¿Sirve para sus proyectos?
Sí. Porque soporta conectores a APIs mediante integraciones `kind: api`, permite usar modelos propios y agentes como Hermes, OpenClaw y Pi, e incluye herramientas para automatización (CLI, exportación a OpenTofu/HCL y diagnósticos de fallos) útiles en proyectos personales con IA gratis, apps web y automatizaciones.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
