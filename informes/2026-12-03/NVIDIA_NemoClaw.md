# NVIDIA/NemoClaw

_Se revisaron los cambios: 4 commits, 45 archivos._

EN UNA LÍNEA: NVIDIA actualizó NemoClaw para usar la librería ws 8.23.0, agregar verificaciones de copias de seguridad y aceptar riesgos temporales del paquete tar.
UTILIDAD: media

## Qué es
Hechos:
- NemoClaw es un repositorio de NVIDIA con 23,142 estrellas.
- Su descripción dice que permite ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell con inferencia gestionada.
- Incluye archivos Dockerfile, configuración de dependencias de Node.js y pruebas de seguridad.

Suposiciones (sin confirmar):
- Que es gratuito para uso personal.
- Que se puede usar sin hardware de NVIDIA.

## Qué cambió
Hechos:
- Se actualizó la librería `ws` de las versiones 8.21.3 y 8.22.0 a la 8.23.0 en varios archivos de dependencias y Dockerfile.
- Se agregaron scripts nuevos en `scripts/lib/openclaw-backup/` para validar copias de seguridad antes de restaurar archivos.
- Se agregó WhatsApp a la lista de complementos revisados de OpenClaw, junto con Discord, Google Chat y Slack.
- Se aceptaron temporalmente riesgos de seguridad del paquete `tar` (varias alertas GHSA de gravedad alta) hasta el 4 de diciembre de 2026, con controles compensatorios.
- Se actualizaron los resúmenes de imágenes de contenedor para el agente Pi en linux/amd64 y linux/arm64.
- Se agregaron pruebas automáticas para el reemplazo de WebSocket y la remediación de dependencias.

Suposiciones (sin confirmar):
- Que la versión 8.23.0 de `ws` corrige un problema de seguridad específico.
- Que los cambios no rompen proyectos existentes.

## Cosas útiles
Hechos:
- Código para validar y restaurar copias de seguridad en `scripts/lib/openclaw-backup/`.
- Pruebas reutilizables en la carpeta `test/`.
- Archivos de configuración con versiones fijadas de dependencias (package.json y package-lock.json).
- Encabezados de licencia Apache-2.0 en los archivos nuevos.

Suposiciones (sin confirmar):
- Que todo el repositorio está bajo licencia Apache-2.0.
- Que las APIs de NVIDIA OpenShell son gratuitas.

## Avisos
Hechos:
- Se aceptan riesgos temporales de seguridad para el paquete `tar` hasta el 4 de diciembre de 2026.
- Algunos componentes requieren Node.js versión 24.16.0 a 25 (excluida) o 26.1.0 en adelante.
- El repositorio está enfocado en NVIDIA OpenShell, no es una librería general independiente.
- Hay muchos cambios en archivos de configuración de seguridad y auditoría.

Suposiciones (sin confirmar):
- Que los riesgos del paquete `tar` no afectan a proyectos personales que no usen NemoClaw directamente.
- Que no hay costos ocultos en NVIDIA OpenShell.

## ¿Sirve para sus proyectos?
No.
Por qué: Está diseñado para NVIDIA OpenShell y la ejecución segura de agentes con inferencia gestionada, no es una herramienta sencilla para conectores a APIs, modelos propios o automatizaciones web genéricas. Además, acepta riesgos de seguridad temporales del paquete `tar` y requiere versiones específicas de Node.js. Si sus proyectos no usan NVIDIA OpenShell ni OpenClaw, su utilidad es limitada.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
