# google/ax

_Se revisaron los cambios: 2 commits, 27 archivos._

EN UNA LÍNEA: Corrección en la documentación para usar el comando `ax apply` en la versión v0.4.0 y actualización interna de la librería que procesa archivos YAML.

UTILIDAD: Baja

## Qué es
Es un sistema de Google de código abierto llamado Agent Executor (AX), programado en Go, que sirve como entorno para orquestar y ejecutar agentes de inteligencia artificial dentro de contenedores y clústeres locales (como Kubernetes/kind).

## Qué cambió
- **Cambio de comando:** En la documentación y en los scripts de prueba se aclara que en la versión `v0.4.0` se debe usar `ax apply` en lugar de `ax create`.
- **Actualización interna:** Se cambió la librería de programación que lee y procesa archivos YAML (pasó de `gopkg.in/yaml.v3` a `go.yaml.in/yaml/v4`).
- **Pruebas añadidas:** Se incorporaron pruebas automáticas para verificar que los textos de varias líneas dentro de archivos YAML se procesen correctamente al definir tareas.

## Cosas útiles
- **Scripts y ejemplos:** Incluye scripts para instalación local (`install.sh`) y archivos de ejemplo en YAML para definir tareas.
- **Herramienta visual:** Se menciona una aplicación de escritorio llamada AX Studio para gestionar tareas sin usar la terminal (su funcionamiento exacto queda *sin confirmar* en este cambio).
- *Nota:* En esta actualización no se incluyen modelos de IA gratis ni conectores nuevos para APIs.

## Avisos
- **Requisitos de máquina:** Para usarlo de forma local necesitas Docker o Podman activo, sistema Linux (versión de kernel 6.8 o superior) y un mínimo de 4 GB de RAM (se recomiendan 6 GB).
- **Riesgo de confusión con comandos:** Si usas la versión `v0.4.0`, seguir tutoriales viejos que usen `ax create` fallará o dará error; debes escribir `ax apply`.
- **Costos y licencia:** El código es abierto y gratuito para descargar, pero la licencia exacta de este proyecto queda *sin confirmar* en este texto.

## ¿Sirve para sus proyectos?
**No.**
Para proyectos personales de automatizaciones simples, páginas web o conexiones directas a APIs de IA gratuitas, esta herramienta añade demasiada complicación innecesaria. Exige instalar Docker, configurar clústeres locales y consume bastante memoria RAM (4 a 6 GB). Además, los cambios de esta actualización son solo ajustes técnicos de mantenimiento interno.
