# google/ax

_Se revisaron los cambios: 3 commits, 92 archivos._

EN UNA LÍNEA: Google actualizó ax, su runtime de orquestación de agentes, para ejecutar sesiones de AgentService en tareas separadas con contenedores que incluyen agy, Claude Code o Codex.
UTILIDAD: media

## Qué es
- ax es el runtime de código abierto de Google para orquestar agentes de IA (hecho).
- Tiene licencia Apache 2.0 y 15 352 estrellas en GitHub (hecho).
- Permite crear tareas (Tasks) que ejecutan comandos en contenedores aislados (hecho).
- Tiene una API de AgentService para gestionar sesiones de agentes (hecho).

## Qué cambió
- Se eliminó la imagen `ax-runner` del proceso de publicación y se quitó su Dockerfile (hecho).
- Se agregó `Dockerfile.uniharness`, una imagen de contenedor que puede incluir agy, Claude Code y Codex (hecho).
- `ax-server` ahora tiene un modo `uniharness` que expone la API AgentService en el puerto 7777 (hecho).
- Se removió el agente predeterminado interno basado en Gemini (hecho).
- Las sesiones de AgentService se ejecutan como Tareas de AX separadas, una por sesión (hecho).
- El ejemplo de agente cambió de chat interactivo a enviar un solo mensaje y aprobar herramientas automáticamente (hecho).
- Se actualizaron documentación, scripts de instalación, manifiestos de Kubernetes y pruebas (hecho).

## Cosas útiles
- Código fuente abierto bajo licencia Apache 2.0 (hecho).
- Adaptadores para integrar agy, Claude Code y Codex como agentes (hecho).
- Ejemplo de código en `examples/agent/main.go` para crear sesiones, enviar mensajes y leer eventos (hecho).
- Script `hack/uniharness.sh` para probar localmente en un clúster Kind (hecho).
- Imágenes de contenedor publicadas en `ghcr.io/google/ax` (hecho).

## Avisos
- Requiere contenedores (Docker o Podman) y un clúster de Kubernetes (Kind para pruebas locales) (hecho).
- Las imágenes deben referenciarse por resumen (digest), no por etiqueta mutable (hecho).
- La API de AgentService no tiene autenticación, por lo que debe escucharse solo en direcciones de bucle local (loopback) (hecho).
- El modo `bypass` permite que el agente ejecute herramientas sin aprobación y está desactivado por defecto (hecho).
- Se necesita una clave de API en un Secreto de Kubernetes para cada agente (Gemini, Anthropic, OpenAI) (hecho).
- La API de AgentService está marcada como vista previa (preview) (hecho).
- Que sea útil sin un clúster de Kubernetes (sin confirmar).

## ¿Sirve para sus proyectos?
Sí, pero con reservas. Sirve para proyectos personales con IA gratis si ya usan contenedores y Kubernetes, porque permite conectar agentes como Claude Code o Codex a través de APIs (basado en hechos). Para apps web y automatizaciones simples puede ser excesivo, ya que requiere infraestructura de clúster y gestión de imágenes de contenedor (opinión basada en hechos, sin confirmar para su caso específico).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
