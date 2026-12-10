# NVIDIA/NemoClaw

_Se revisaron los cambios: 6 commits, 52 archivos._

EN UNA LÍNEA: NVIDIA lanzó NemoClaw v0.1.1 con OpenShell 0.1.12, nuevos controles de seguridad y muchas dependencias actualizadas.

UTILIDAD: media

## Qué es
- NemoClaw es un repositorio público de NVIDIA con 23 182 estrellas.
- Su descripción dice que sirve para ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell, con inferencia administrada.
- El material muestra la versión v0.1.1 (changelog agregado).
- Usa código principalmente en Rust, además de TypeScript, YAML y archivos de configuración.

## Qué cambió
- Se actualizó OpenShell de la revisión anterior a la revisión 2b9b535... (versión 0.1.12).
- Se actualizaron las imágenes del gateway, supervisor y entorno de sandbox de OpenShell.
- Se agregó un flujo de seguridad llamado "Candidate Upgrade Admission" que revisa cambios antes de aceptarlos en GitHub Actions.
- Se rediseñó la tarjeta de resultados de Slack para pruebas automáticas (E2E).
- Se actualizaron muchas librerías de Rust en Cargo.lock y Cargo.toml.
- La ruta de datos del gateway administrado ahora es fija: "/data".
- El SDK de OpenShell puede reintentar crear un sandbox si el gateway está ocupado (mutation lock timeout).
- El changelog v0.1.1 menciona OpenTofu 1.13.11, imágenes de Python 3.14.11, uv 0.13.13 y llama.cpp v1.1.1.
- Se actualizaron enlaces de documentación a la nueva revisión de OpenShell.
- En CI, el límite de solicitudes de cambio abiertas pasó a ser 3 por usuario.

## Cosas útiles
- SDK de OpenShell con funciones para crear sandboxes y plantillas (por ejemplo, create_sandbox_with_retry).
- Ejemplos de código en Rust y TypeScript para gestionar gateways y sandboxes.
- Workflows de GitHub Actions para seguridad y puntuación de pruebas.
- Ejemplos de despliegue en Kubernetes (multi-tenancy).
- Documentación de configuración y límites.

(Asumir que el código es gratuito porque está en un repositorio público: sin confirmar.)

## Avisos
- Requiere OpenShell 0.1.12.
- Algunos workflows necesitan Node.js 24.22.1.
- El archivo grype-ignore ignora varias vulnerabilidades de paquetes como tar, cross-spawn y dompurify (sin confirmar si esto representa un riesgo real).
- Es una plataforma de infraestructura para gateways, no una librería simple para conectores a APIs.
- Licencia: Apache-2.0 (visible en los archivos del SDK).
- No hay información de costos en el material (sin confirmar si hay costos ocultos).

## ¿Sirve para sus proyectos?
No. NemoClaw es una plataforma para ejecutar agentes dentro de OpenShell con su propia infraestructura (gateways, Docker o Kubernetes). No es una herramienta ligera para conectores a APIs, modelos propios sencillos, apps web o automatizaciones personales. Para esos proyectos es demasiado complejo y no está enfocado en eso.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
