# NVIDIA/NemoClaw

_Se revisaron los cambios: 10 commits, 57 archivos._

EN UNA LÍNEA: NemoClaw v0.1.3 es una herramienta de NVIDIA para ejecutar agentes de IA de forma más segura dentro de OpenShell con inferencia gestionada, con mejoras en instalación, migración y soporte para Terraform.

UTILIDAD: media

## Qué es
Hechos:
- Repositorio NVIDIA/NemoClaw con 23 286 estrellas según el material.
- Descripción del material: permite ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell con inferencia gestionada.
- El changelog agregado describe la versión v0.1.3.
- Varios archivos nuevos tienen encabezado de licencia Apache-2.0.

Suposiciones (sin confirmar):
- Que el proyecto esté activo y se mantenga con regularidad.

## Qué cambió
Hechos:
- El instalador de un comando salta el onboarding si la carpeta ya contiene deployment.yaml.
- El onboarding muestra nombres y resúmenes de imágenes de servicio y se detiene antes de lanzar si no puede mostrar el plan.
- La guía de migración explica cómo llevar archivos de workspace de NemoClaw Classic a una nueva implementación.
- `nemoclaw plan` detecta campos con resumen de imagen vacío (placeholder) y `nemoclaw apply` se detiene antes de cambiar recursos.
- Rechaza snapshots de modelo cuando el inventario dice que un archivo está vacío pero Git LFS reporta un tamaño distinto.
- Después de `nemoclaw destroy`, `nemoclaw osh` se niega a funcionar hasta aplicar la configuración otra vez.
- Se documentó soporte para HCL escrito a mano con Terraform 1.12 y versiones 1.x posteriores (el bundle no incluye Terraform).
- Se agregó la herramienta `cargo-metrics` para analizar código Rust (complejidad, acoplamiento, hotspots, clones, etc.).
- Se corrigieron errores en CLI, runtime, onboarding, interfaz de texto, documentación y seguridad (grype-ignore para vulnerabilidades en domutils y transformers).

Suposiciones (sin confirmar):
- Que todos estos cambios estén ya disponibles en la versión publicada v0.1.3.

## Cosas útiles
Hechos:
- Herramienta gratuita incluida: `cargo-metrics` (código abierto, licencia Apache-2.0) para analizar proyectos Rust.
- Ejemplos de código reutilizables: proyectos HCL/OpenTofu en `examples/features` (por ejemplo, travel y travel-team).
- Documentación paso a paso de migración y onboarding.
- CLI de NemoClaw para planificar, aplicar, destruir y abrir OpenShell contra una implementación.

Suposiciones (sin confirmar):
- Que `cargo-metrics` se pueda instalar y usar fácilmente fuera de este repositorio.

## Avisos
Hechos:
- Requisitos: se necesita Docker para construir imágenes de agente; el onboarding requiere terminal en stdin y stderr; OpenTofu viene incluido en el bundle, pero Terraform no está incluido y hay que instalarlo por separado.
- Licencia: Apache-2.0 (según los encabezados de los archivos nuevos).
- Costos: `apply` puede generar cargos por inferencia (según el archivo de habilidades de migración).
- Límites: no hay migración de configuración entre versiones en esta etapa alpha; no soporta `tofu import`, adopción ni estado remoto para CLI y SDK; los datos nativos (conversaciones, bases de sesión, credenciales) se quedan en NemoClaw v0 y no se exportan.
- Riesgos: el archivo de seguridad ignora vulnerabilidades conocidas en domutils (versiones 3.2.2 y 4.0.2) y transformers (versión 5.22.2) sin confirmar si ya tienen parche; las imágenes con resumen vacío (placeholder) impiden que `apply` funcione hasta reemplazarlas.

Suposiciones (sin confirmar):
- Que usar Terraform con NemoClaw no tenga costos adicionales de NVIDIA.

## ¿Sirve para sus proyectos?
No. Está diseñado para ejecutar agentes de IA dentro de la infraestructura OpenShell de NVIDIA, requiere Docker y conocimientos de OpenTofu o Terraform, y la inferencia gestionada puede generar costos. No es una herramienta ligera para conectores a APIs, modelos propios personales, apps web o automatizaciones simples, y los datos nativos no se migran automáticamente desde NemoClaw v0.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
