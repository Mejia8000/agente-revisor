# NVIDIA/NemoClaw

_Se revisaron los cambios: 1 commits, 6 archivos._

EN UNA LÍNEA: NVIDIA agregó verificaciones de seguridad para archivos de bloqueo de npm de los agentes OpenClaw en su repositorio NemoClaw.

UTILIDAD: baja

## Qué es
Hechos:
- El repositorio es NVIDIA/NemoClaw y tiene 23,136 estrellas.
- Su descripción dice que sirve para ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell con inferencia gestionada.
- El cambio reciente es de seguridad (ci(security)) y se titula "admit reviewed ws replacement lock identities (#14976)". "ws" se refiere a WebSocket.

Suposiciones (sin confirmar):
- Que NVIDIA OpenShell es un producto o entorno de NVIDIA.
- Que "inferencia gestionada" significa que NVIDIA administra los modelos de IA.

## Qué cambió
Hechos:
- Se modificó el archivo ci/reviewed-npm-audit.json para agregar una sección "replacement" a tres paquetes de OpenClaw: openclaw-runtime (versión 2026.10.5), openclaw-migration-2026.9.5-runtime y openclaw-migration-2026.9.7-runtime.
- Cada sección replacement incluye etiqueta, nombre del paquete, código de integridad, URL del paquete y un valor lockSha256.
- Se agregó una prueba automatizada en TypeScript que verifica que esos archivos de bloqueo coincidan con las identidades revisadas y que rechace cualquier cambio de un solo byte.
- Se agregaron archivos de prueba comprimidos (gzip) con los lockfiles de OpenClaw y un archivo README que los explica.
- Los archivos nuevos tienen licencia Apache-2.0.

Suposiciones (sin confirmar):
- Que estos cambios corrigen un problema de seguridad relacionado con WebSocket en OpenClaw.
- Que las versiones con año 2026 son reales y no placeholders.

## Cosas útiles
Hechos:
- Código de prueba en TypeScript/Vitest que se puede usar como ejemplo para verificar la integridad de archivos package-lock.json.
- Fixtures de lockfiles de OpenClaw listos para descargar y probar.
- Licencia Apache-2.0 para los archivos nuevos.

Suposiciones (sin confirmar):
- Que ese código de prueba sirve para otros proyectos que no son de NVIDIA.

## Avisos
Hechos:
- El material se enfoca en paquetes npm de OpenClaw y en el entorno NVIDIA OpenShell.
- Los tests no instalan paquetes ni usan internet (según el README de los fixtures).
- Los fixtures contienen solo metadatos de dependencias y no ejecutan scripts de paquetes.
- Los archivos nuevos están bajo licencia Apache-2.0.

Suposiciones (sin confirmar):
- Que usar NemoClaw o OpenClaw puede requerir cuenta de NVIDIA o tener costos.
- Que hay límites en la inferencia gestionada de NVIDIA.
- Que este repositorio no incluye modelos de IA ni APIs listas para usar en proyectos personales.

## ¿Sirve para sus proyectos?
No. Este cambio es una actualización de seguridad interna de NVIDIA para revisar archivos de bloqueo de npm de agentes OpenClaw. No ofrece modelos de IA gratis, conectores a APIs ni ejemplos para apps web o automatizaciones personales. Solo sería útil si usted usa directamente NemoClaw o OpenClaw.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
