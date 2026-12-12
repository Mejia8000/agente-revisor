# google/ax

_Se revisaron los cambios: 4 commits, 35 archivos._

EN UNA LÍNEA:
Google AX añade un servicio de sesiones en pruebas con un agente integrado basado en Gemini y mejoras en su entorno de ejecución sobre Kubernetes.

UTILIDAD: Baja

## Qué es
Es el motor de Google (de código abierto) para ejecutar y coordinar agentes de inteligencia artificial dentro de entornos cerrados y seguros (sandboxes) usando Kubernetes y tecnologías de aislamiento como gVisor.

## Qué cambió
- **Nuevo servicio de agente en pruebas (`AgentService`):** Se añade una interfaz gRPC para crear sesiones de conversación, enviar mensajes y recibir respuestas o eventos paso a paso.
- **Agente integrado por defecto:** Se incluye un agente básico que se conecta a la API de Gemini, configurado para usar el modelo `gemini-4-hydrogen` (antes usaba `gemini-3.8-flash`).
- **Almacenamiento de sesiones:** Se añadieron tablas en PostgreSQL y memoria para guardar las conversaciones, estados y el historial de eventos por turnos.
- **Ejemplo de cliente de chat:** Se agregó un programa de ejemplo en Go (`examples/agent/main.go`) para hablar con el agente desde la terminal mediante línea de comandos.
- **Aviso del sistema en Linux:** El instalador ahora avisa si el límite del sistema de archivos (`fs.inotify.max_user_instances`) es menor a 512 al crear clústeres locales con Kind.
- **Actualización de componentes:** Se subió la versión de la base interna (*Substrate*) a `v1.1.0-rc.1` y se actualizaron dependencias a Go 1.27.5.

## Cosas útiles
- **Ejemplo de chat en Go (`examples/agent/main.go`):** Muestra de forma práctica cómo manejar conexiones gRPC con transmisión continua (*streaming*) para recibir texto e información de procesamiento en tiempo real.
- **Conector a Gemini:** Código funcional dentro de `internal/defaultagent` que implementa llamadas a la API de Gemini usando la librería oficial `google.golang.org/genai`.

## Avisos
- **Estado de desarrollo:** `AgentService` está marcado explícitamente como preliminar (*preview*); sus funciones pueden cambiar en cualquier momento sin compatibilidad hacia atrás.
- **Requisitos pesados:** Requiere conocimientos y herramientas de infraestructura como Kubernetes, Kind, Docker o Podman y PostgreSQL.
- **Límites y costos:** Necesita una clave de acceso de Gemini (`GEMINI_API_KEY`). El uso de esta API puede generar costos si se sobrepasan los límites del plan gratuito de Google (sin confirmar si el modelo predeterminado `gemini-4-hydrogen` cuenta con cuota gratuita).
- **Licencia:** Apache 2.0 (indicada en las cabeceras de los archivos añadidos).

## ¿Sirve para sus proyectos?
**No.** 
Para proyectos personales basados en automatizaciones, aplicaciones web sencillas o conectores directos a modelos gratuitos, este proyecto es excesivamente complejo y pesado. Está diseñado como infraestructura avanzada para servidores corporativos con clústeres de Kubernetes. Solo le resultaría útil si quisiera inspeccionar el código de ejemplo de Go para ver cómo estructura Google los eventos de un agente.
