# NVIDIA/NemoClaw

_Se revisaron los cambios: 5 commits, 53 archivos._

EN UNA LÍNEA: Plataforma de NVIDIA para ejecutar y aislar agentes de IA (como OpenClaw y Hermes) en contenedores y entornos Kubernetes con inferencia gestionada.

UTILIDAD: Baja

## Qué es
Es una plataforma orientada a empresas y entornos de infraestructura avanzada (desarrollada en Rust) que sirve para desplegar agentes de inteligencia artificial (Hermes, OpenClaw, Pi, LangChain Deep Agents) dentro de entornos aislados ("sandboxes") mediante NVIDIA OpenShell, gestionando la infraestructura con contenedores Docker o clústeres de Kubernetes.

## Qué cambió
En los últimos 5 cambios:
- **Ejemplo de multi-inquilino en Kubernetes:** Se añadió una guía y scripts (`tenants.bash`, `deployment.yaml`) para desplegar múltiples agentes independientes (por equipos) sobre un mismo clúster de Kubernetes usando OpenShell.
- **Reorganización interna de código (Rust):** Se extrajo la lógica de detección de servicios, contenedores y credenciales fuera de la librería principal (`nemoclaw-sdk`) hacia el paquete `nemoclaw-discovery`, limpiando dependencias directas como `reqwest`.
- **Validación de variables de entorno:** Se añadieron filtros estrictos para evitar que nombres de variables usadas para credenciales colisionen con variables reservadas de Kubernetes (como `NEMOCLAW_KUBERNETES_STATE`, `HELM_*`, `KUBE_*`).
- **Actualización de contenedores:** Se actualizó la imagen base de Python para los agentes a la versión 3.14.11 y se eliminaron parches temporales complejos relacionados con `npm` y `tar`.
- **Integración continua:** Se añadió una tarjeta de resultados automáticos para reportar pruebas de integración hacia canales de Slack.

## Cosas útiles
- **Scripts de automatización en Bash:** El archivo `examples/platforms/kubernetes/multi-tenancy/tenants.bash` contiene funciones de ejemplo para manipular configuraciones, validar UUIDs y ejecutar comandos contra APIs mediante `jq` y `yq`, aunque están muy acoplados a su propia herramienta.

## Avisos
- **Requisitos de hardware altos:** Muchos componentes están pensados para servidores con GPUs NVIDIA profesionales (arquitecturas Blackwell / GB10, DGX) con controladores driver versión 580 o superior.
- **Complejidad operativa:** Requiere conocimientos avanzados de Kubernetes, Docker a bajo nivel, OpenTofu (Terraform), certificados TLS y gRPC.
- **Riesgo de costes:** El uso de puntos de conexión como NVIDIA Endpoints o modelos gestionados en nube externa requiere claves de pago que pueden generar costes por uso.
- **Licencia:** Apache-2.0 (código abierto permisivo).

## ¿Sirve para sus proyectos?
No.
- Para proyectos personales con IA gratis, conectores a APIs estándar o modelos propios, esta herramienta introduce una sobrecarga técnica enorme y desproporcionada (Kubernetes, compilación en Rust, drivers propietarios avanzados).
- Para aplicaciones web sencillas o automatizaciones habituales, es preferible conectar directamente mediante SDKs ligeros (como el cliente oficial de OpenAI, Ollama o LangChain en Python/TypeScript) sin montar toda la arquitectura de aislamiento de NemoClaw.
