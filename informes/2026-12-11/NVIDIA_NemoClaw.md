# NVIDIA/NemoClaw

_Se revisaron los cambios: 3 commits, 36 archivos._

EN UNA LÍNEA: NVIDIA actualizó NemoClaw, su herramienta para ejecutar agentes de IA como Hermes y OpenClaw dentro de OpenShell con inferencia gestionada, eliminando ejemplos repetidos y ajustando pruebas.

UTILIDAD: media

## Qué es
NemoClaw es un repositorio de NVIDIA con 23,191 estrellas. Su descripción indica que permite ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell con inferencia gestionada. Incluye código en Rust, ejemplos de configuración YAML, un Dockerfile y documentación. Está orientado a entornos técnicos (sin confirmar).

## Qué cambió
Se eliminaron los ejemplos `examples/agents/local.yaml` y `examples/features/inference-tuning.yaml` por ser redundantes con otros archivos.
Se actualizaron pruebas y documentación para referenciar `examples/agents/fabric-openclaw.yaml` y `examples/agents/openclaw.yaml`.
Se eliminaron archivos de prueba `docker-openclaw-nvidia.tftest.hcl` y `docker-openclaw-vllm.tftest.hcl`.
Se eliminaron fixtures `inference-tuning.tf.json` y `local.tf.json`.
Se agregó `examples/variant-audit.md`, que indica que se redujeron de 65 a 63 archivos YAML canónicos al eliminar duplicados.
En el Dockerfile de la imagen del agente se agregó soporte para Teams y se ajustaron las dependencias de mensajería de Hermes.
Se simplificó una prueba de interfaces eliminando comprobaciones de escritura en volúmenes de solo lectura y conexión no declarada al gateway.

## Cosas útiles
Ejemplos de configuración YAML para agentes (OpenClaw, Hermes, LangChain Deep Agents) en `examples/agents/`.
Documentación de configuración e inferencia en `docs/`.
Dockerfile para construir la imagen del agente con soporte para Hermes y Teams.
Pruebas de ejemplo en Rust y HCL/Terraform para OpenShell.
SDK de NemoClaw (`crates/nemoclaw-sdk`).
Estos ejemplos podrían reutilizarse en otros proyectos (sin confirmar).

## Avisos
Algunos archivos muestran licencia Apache-2.0.
Los ejemplos contienen placeholders de imagen (`sha256:000...`) que deben reemplazarse con digests reales de imágenes construidas.
Algunos casos de prueba requieren runners con GPU NVIDIA y entornos live (Docker, Kubernetes).
No se menciona costo explícito, pero el uso de endpoints externos o inferencia gestionada puede generar costos (sin confirmar).
Parece requerir NVIDIA OpenShell, Docker, Podman, Kubernetes o OpenShift.

## ¿Sirve para sus proyectos?
No. Está diseñado para ejecutar agentes de forma segura dentro de NVIDIA OpenShell con inferencia gestionada, lo que sugiere infraestructura técnica (Docker, Kubernetes, NVIDIA) en lugar de proyectos personales simples con IA gratis. Aunque tiene ejemplos de conectores a APIs, los ejemplos requieren reemplazar digests de imagen y no se confirma que sea gratuito ni sencillo para apps web y automatizaciones personales.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
