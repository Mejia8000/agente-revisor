# NVIDIA/NemoClaw

_Se revisaron los cambios: 5 commits, 20 archivos._

EN UNA LÍNEA: NVIDIA actualizó NemoClaw, una herramienta para ejecutar agentes de IA de forma más segura dentro de NVIDIA OpenShell con inferencia gestionada, con cambios en telemetría, pruebas y documentación.
UTILIDAD: media
## Qué es
Hechos:
- Es un repositorio de NVIDIA llamado NemoClaw con 23.190 estrellas en GitHub.
- Su descripción dice que permite ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw dentro de NVIDIA OpenShell con inferencia gestionada.
- El código está principalmente en Rust y usa archivos YAML para configurar ejemplos.
- Incluye un sistema de telemetría que envía registros a NVIDIA (esquema 5.1).
- Se ve una licencia Apache-2.0 en el encabezado de un archivo de prueba nuevo (sin confirmar si aplica a todo el repositorio).

Suposiciones:
- Que es una herramienta oficial y mantenida por NVIDIA: sin confirmar (aunque el repositorio es NVIDIA/NemoClaw y los derechos de autor mencionan a NVIDIA CORPORATION).

## Qué cambió
Hechos:
- Se agregaron pruebas para encontrar ejemplos de contratos anidados sin sobrescribir archivos de referencia.
- Se agregaron pruebas para detectar configuraciones faltantes y enlaces rotos en las guías.
- Se actualizó el flujo de CI para verificar la identidad de runners gestionados (gb300, gb10, rtx-spark) y herramientas como cc, make, jq, python3, docker y buildx en Linux ARM64; RTX Spark requiere un núcleo WSL2.
- Se actualizó la telemetría al esquema 5.1: se agregan nuevos nombres de host para inferencia (openrouter, gemini, nous, custom-openai, custom-anthropic) y se cambia la forma de clasificar los endpoints.
- Se agregó una función para obtener el endpoint fijo de un proveedor predeterminado.
- Se agregó una prueba que verifica que cada proveedor predeterminado tenga su propio nombre de host en la telemetría.
- Se actualizó el Dockerfile de vLLM (versión de gnupg).
- Se actualizaron guías de ejemplo para enlazar configuraciones de servidores MCP, plugins y despliegues multi-inquilino.
- Se actualizó documentación interna sobre runners gestionados y el esquema de telemetría 5.1.

## Cosas útiles
Hechos:
- Ejemplos de configuración YAML reutilizables en la carpeta examples/ (agentes, características, plataformas).
- Guías que enlazan configuraciones por capacidad, motor (harness), modelo y entorno de ejecución.
- Código de prueba en Rust que valida enlaces y archivos YAML.
- Soporte para conectores a APIs de OpenAI, Anthropic, OpenRouter, Gemini, Nous y endpoints locales o personalizados.
- Archivo de esquema de telemetría en JSON (registered-schema-5.1.json).

## Avisos
Hechos:
- El repositorio está escrito principalmente en Rust; se necesita Rust y Cargo para compilarlo o modificarlo.
- La telemetría envía datos a https://events.telemetry.data.nvidia.com/v1.1/events/json.
- Algunos runners requieren hardware específico de NVIDIA (GB300, GB10/DGX Spark, RTX Spark) y Linux ARM64 o WSL2.
- El Dockerfile de vLLM requiere Docker y Buildx.
- La documentación interna dice que CI no prepara el host ni gestiona su arriendo; el usuario debe preparar el hardware.

Suposiciones:
- Que el uso es gratuito para proyectos personales: sin confirmar.
- Que "inferencia gestionada" no tiene costo: sin confirmar.
- Que la licencia Apache-2.0 se aplica a todo el repositorio: sin confirmar (solo se vio en un archivo).

## ¿Sirve para sus proyectos?
No. El material muestra una herramienta de infraestructura de NVIDIA orientada a runners específicos y al lenguaje Rust, con telemetría que envía datos a NVIDIA. No se confirma que sea gratuito ni que incluya modelos de IA gratis. Aunque tiene ejemplos de conectores a APIs, no está claro que sean listos para usar en apps web o automatizaciones sin trabajo adicional, y requiere conocimiento de Rust.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
