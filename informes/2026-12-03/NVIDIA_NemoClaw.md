# NVIDIA/NemoClaw

_Se revisaron los cambios: 4 commits, 76 archivos._

EN UNA LÍNEA: NVIDIA actualizó NemoClaw para validar archivos tar antes de abrirlos y agregó documentación para configurar enrutamiento Switchyard en Hermes.
UTILIDAD: baja

## Qué es
Hechos:
- NemoClaw es un repositorio con 23 145 estrellas.
- Su descripción dice que sirve para ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell, con inferencia administrada.
- Contiene scripts, archivos Docker, flujos de integración continua y documentación.

Suposiciones (sin confirmar):
- Que es un producto oficial de NVIDIA.
- Que los agentes mencionados son gratuitos.

## Qué cambió
Hechos:
- Se agregaron scripts para revisar archivos tar y otros archivos comprimidos antes de que programas como node-tar los lean (por ejemplo: `managed-archive.mts`, `validate-managed-archive.py`, `managed-worker-archive.mts`, `patch-npm-archive-ingress.mts`).
- Se agregó un script para verificar imágenes Docker administradas (`verify-managed-archive-image.mts`).
- Se modificaron varios Dockerfiles para incluir esas revisiones de seguridad.
- Se agregó documentación paso a paso para configurar "Switchyard" en Hermes (`docs/inference/set-up-switchyard.mdx`).
- Se agregó un archivo Python para Hermes que conserva configuraciones HTTP revisadas durante instalaciones de mensajería (`agents/hermes/messaging-constraints.py`).
- Se actualizaron flujos de GitHub Actions para ejecutar las nuevas validaciones.
- El código de validación establece límites como: hasta 64 GiB de entrada, 100 000 entradas, rutas de hasta 4 KiB, 64 componentes de ruta, 40 saltos de enlaces, 120 segundos de CPU y 512 MiB de memoria en Linux.

Suposiciones (sin confirmar):
- Que estos cambios corrigen vulnerabilidades de seguridad específicas.
- Que la documentación de Switchyard está lista para uso general.

## Cosas útiles
- Código de ejemplo para validar archivos tar antes de extraerlos (`validate-managed-archive.py`, `managed-archive.mts`).
- Ejemplos de cómo agregar validaciones en Dockerfiles y en flujos de CI.
- Guía escrita para configurar Switchyard en Hermes.
- Pruebas automatizadas para archivos de respaldo y archivos de worker.
- Los archivos nuevos tienen encabezado de licencia Apache-2.0.

Suposiciones (sin confirmar):
- Que ese código se puede copiar y usar libremente en otros proyectos.

## Avisos
Hechos:
- El material menciona requisitos como Docker, Node.js, Python 3 y sistemas Linux (amd64 o arm64).
- La documentación de Switchyard advierte que la ruta adaptativa completa está pendiente de calificación en un issue de GitHub (#13866).
- La documentación menciona que configurar Switchyard puede generar solicitudes facturables a proveedores de IA.
- Los límites de validación pueden rechazar archivos si superan los tamaños o cantidades permitidos.
- El repositorio está enfocado en NVIDIA OpenShell y agentes específicos, no es una herramienta de propósito general.

Suposiciones (sin confirmar):
- Que usar ciertos proveedores de IA a través de Switchyard tiene costo real para el usuario.
- Que la licencia Apache-2.0 aplica a todo el repositorio.

## ¿Sirve para sus proyectos?
No. Los proyectos personales con IA gratis, conectores a APIs, apps web y automatizaciones no parecen ser el objetivo de este repositorio. Está diseñado para NVIDIA OpenShell y agentes como Hermes, LangChain Deep Agents y OpenClaw. El código de validación de archivos puede servir como referencia, pero no es una herramienta lista para usar en apps web o automatizaciones genéricas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
