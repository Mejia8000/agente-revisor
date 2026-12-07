# NVIDIA/NemoClaw

_Repositorio muy grande: se leyó solo el README._

EN UNA LÍNEA: Herramienta de NVIDIA para configurar y ejecutar agentes de inteligencia artificial de forma segura y aislada mediante archivos YAML.

UTILIDAD: Media

## Qué es
Es un programa creado por NVIDIA que permite desplegar agentes de inteligencia artificial (como OpenClaw o Hermes) dentro de entornos protegidos y aislados (llamados *sandboxes* en OpenShell). Toda la configuración (modelos, permisos de red y herramientas) se define en un único archivo de texto (YAML) y se administra desde la terminal o mediante código en Rust.

## Qué hay nuevo
* **Flujo de trabajo basado en archivos YAML:** Sustituye los comandos anteriores; ahora se describe cómo se quiere el sistema, se previsualizan los cambios con `nemoclaw plan` y se aplican con `nemoclaw apply`.
* **Modificaciones en vivo:** Permite corregir ciertos ajustes (como puertos de red) y actualizar el contenedor activo sin tener que recrearlo todo desde cero.
* **Reinicio de agentes:** Posibilidad de volver a iniciar un agente detenido en su mismo entorno sin borrar sus archivos.
* **Múltiples agentes a la vez:** Capacidad de definir varios agentes distintos en un mismo archivo YAML, cada uno en su propio espacio aislado.
* **Soporte para Kubernetes y OpenShift:** Permite desplegar los contenedores de los agentes como *pods* en clústeres empresariales.

## Cosas útiles
* **Conexión con modelos gratuitos y locales:** Es compatible con herramientas locales como Ollama, llama.cpp y vLLM, además de puntos de acceso remotos.
* **Ampliación con herramientas:** Permite conectar servidores de herramientas estándar (MCP) y carpetas de habilidades (*skills*).
* **Ejemplos listos para usar:** Cuenta con recetas comunitarias de ejemplo, como un asistente técnico de NVIDIA (*NV Tech Assistant*) y un agente de investigación profunda (*Deep Research Worker*).
* **Herramientas de desarrollo:** Ofrece una herramienta de terminal (CLI) y una librería de código (SDK) en lenguaje Rust.

## Avisos
* **Licencia:** Utiliza la licencia de código abierto Apache-2.0.
* **Requisitos y plataformas:** En ordenadores Mac con chips Apple Silicon o equipos Windows con procesador ARM64, no hay instalador directo y es necesario compilar el programa manualmente desde el código fuente (en Windows requiere usar WSL2).
* **Riesgo de pérdida de datos:** Si un despliegue falla y se reintenta, el sistema puede borrar los archivos del entorno anterior al crear uno nuevo. Además, guardar archivos no recupera automáticamente una conversación anterior.
* **Costos:** El programa es gratuito y permite usar modelos locales sin costo, pero si se conecta a modelos o servicios en la nube de pago, habrá costos asociados *(el costo del uso de infraestructura OpenShell fuera del entorno local queda sin confirmar)*.

## ¿Sirve para sus proyectos?
**Sí.** Sirve porque permite conectar agentes a modelos locales gratuitos mediante Ollama o llama.cpp y enlazar APIs externas de manera ordenada. Sin embargo, para proyectos personales pequeños o apps web sencillas puede ser demasiado complejo, ya que está pensado para gestionar entornos aislados y contenedores avanzados en lugar de ser un simple conector de scripts.
