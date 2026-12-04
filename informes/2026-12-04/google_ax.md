# google/ax

_Se revisaron los cambios: 18 commits, 102 archivos._

EN UNA LÍNEA: google/ax es un ejecutor de agentes de código abierto de Google que organiza tareas autónomas en Kubernetes con workspaces, gateways y suspensión o reanudación.

UTILIDAD: baja

## Qué es
- Es un runtime de orquestación de agentes, de código abierto, creado por Google.
- Se ejecuta sobre Kubernetes, también de forma local con Kind y Docker o Podman.
- Define recursos como tareas, workspaces, gateways y modelos mediante archivos YAML.
- Permite suspender una tarea y reanudarla después manteniendo su carpeta de trabajo.
- Tiene una línea de comandos llamada `ax`.
- Para compilarlo desde el código fuente se necesita Go 1.27 o superior.
- Los archivos de código llevan encabezado con la licencia Apache 2.0.

Suposiciones sin confirmar:
- Que Google lo mantiene activamente.
- Que está listo para uso en producción.

## Qué cambió
Hechos del material:
- Se eliminó el comando `ax studio` y ya no se instala `ax-studio` con `install.sh`.
- `ax apply` ahora acepta direcciones HTTP y HTTPS además de archivos y la entrada estándar.
- Se eliminó la variable `AX_SESSION_FILE`; ahora se usa `AX_SESSION_ID` en el entorno.
- El servidor se niega a eliminar un Workspace o Gateway mientras una tarea los esté usando.
- Ahora es obligatorio indicar una imagen de runner volume (`AX_RUNNER_VOLUME_IMAGE`) para desplegar el servidor.
- Se añadió revisión automática de vulnerabilidades en Go (`govulncheck`) en la integración continua.
- Se añadió una demostración diaria automática ("hero demo").
- Muchas comprobaciones de la API pasaron a validación declarativa de Kubernetes.
- Se permite inyectar credenciales en reglas de gateway HTTP.
- Se actualizó Go a la versión 1.27.4.
- Se corrigió el ejemplo de introducción del README.
- Se eliminó el recorrido guiado ("tour") de la documentación y del README.
- La imagen de inicio de la demostración se actualizó a `agy-cli v0.0.0-rc.5`.
- Se añadieron reglas de validación personalizadas para rutas absolutas y argumentos de git.
- El runner ahora se monta desde un volumen de imagen en `/opt/ax` en lugar de ir dentro de la imagen de cada tarea.
- Se añadió una función para revertir un actor cuando falla (`RevertActor`).
- `CreateTask` ahora crea el actor directamente; `Suspend` y `Resume` actúan sobre ese actor.
- Si el actor de una tarea ya no existe, no se puede suspender ni reanudar; hay que borrar la tarea y crearla de nuevo.

Suposiciones sin confirmar:
- Que estos cambios están todos en la versión más reciente de la rama principal.
- Que la eliminación de `ax studio` significa que la interfaz web ya no está incluida en este repositorio.

## Cosas útiles
- Ejemplo de código en `examples/simple.yaml` para crear una tarea mínima.
- CLI `ax` para aplicar, listar, suspender, reanudar y eliminar tareas y workspaces.
- Archivos de manifiesto para Kubernetes (`deploy/ax-server.yaml`, `deploy/postgres.yaml`).
- Script de instalación `install.sh` que descarga y verifica la CLI `ax` sin necesidad de `sudo`.
- Código de ejemplo en Go para crear un runner propio (`runner/launcher.go`, `runner/runner.go`).
- Documentación en la carpeta `docs/` sobre conceptos, manifiestos, entorno aislado, redes, observabilidad, arquitectura, desarrollo y publicación de versiones.
- Flujos de GitHub Actions para pruebas, publicación de versiones y demostraciones.
- Imágenes de contenedor publicadas en `ghcr.io/google/ax` (servidor, runner y runner volume).
- Soporte para aplicar manifiestos desde una dirección web con `ax apply -f <url>`.

## Avisos
Hechos:
- Requiere Kubernetes, o bien `ax local` con Docker o Podman y Kind.
- Para compilar desde el código fuente se necesita Go 1.27 o superior.
- Las imágenes de las tareas deben ser públicas si se usa el cluster local, porque no tiene credenciales de registro.
- La imagen del runner volume es obligatoria y debe ir con resumen de contenido (`@sha256:...`).
- `install.sh` nunca necesita `sudo`.
- La licencia es Apache 2.0 (según los encabezados de los archivos).
- `ax-studio` ya no se instala con `install.sh`; es un proyecto separado (`agentexecutor/studio`).
- Los nombres de recursos y atespaces deben seguir reglas de RFC 1123 (solo minúsculas, números y guiones, sin empezar ni terminar con guion).
- Hay límites de tamaño para la configuración de las tareas (16 KiB como máximo) y para el YAML de lanzamiento.

Suposiciones sin confirmar:
- Que los costos de infraestructura (Kubernetes, registros de contenedores, servicios en la nube) corren por cuenta del usuario.
- Que `install.sh` funciona en todos los sistemas operativos.

## ¿Sirve para sus proyectos?
No. Aunque permite usar modelos propios y conectar a APIs externas mediante gateways, requiere Kubernetes, contenedores y conocimientos de infraestructura. No es una herramienta ligera para conectores simples a APIs, modelos propios básicos, apps web o automatizaciones sencillas. Además, se eliminó la interfaz web integrada (`ax studio`), que podría haber sido útil para proyectos personales.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
