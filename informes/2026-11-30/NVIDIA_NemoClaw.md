# NVIDIA/NemoClaw

_Se revisaron los cambios: 2 commits, 19 archivos._

EN UNA LÍNEA: NVIDIA agregó una opción de diagnóstico para la GPU nativa de Hermes en sus pruebas E2E y actualizó paquetes de seguridad de zlib.
UTILIDAD: baja

## Qué es
NemoClaw es un repositorio de NVIDIA con 23 115 estrellas. Su descripción dice que permite ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell con inferencia gestionada. Los cambios recientes se centran en pruebas E2E y en paquetes de seguridad de zlib.

## Qué cambió
- Se agregó un input nuevo llamado `native_hermes_gpu_diagnostic` (booleano, falso por defecto) al flujo de trabajo E2E de GitHub Actions.
- Cuando se activa, el flujo solo ejecuta el escenario nativo de Hermes GPU (`jobs=hermes-gpu-startup` y sin `targets`) y usa un grupo de concurrencia separado de las calificaciones completas.
- Se agregó validación para rechazar el diagnóstico si no se usan solo ese trabajo y sin objetivos.
- Se actualizaron los recibos de despacho (`dispatch.json`) para incluir el campo `nativeHermesGpuDiagnostic`.
- Se cambiaron las direcciones de descarga del paquete zlib a un snapshot de Debian con fecha 2025-08-10, y se agregaron pruebas que verifican el hash SHA256 antes de construir.
- Se actualizaron los resúmenes (digests) y las imágenes de los agentes `pi-sandbox` para Linux amd64 y arm64.
- Se agregaron pruebas nuevas en TypeScript y Vitest para el diagnóstico de Hermes GPU y para la construcción de paquetes de seguridad.

## Cosas útiles
Ejemplos de código o herramientas que se pueden reutilizar según el material:
- Script `scripts/security/build-native-security-packages.sh`: ejemplo de descarga de un paquete `.deb`, verificación de hash SHA256 y construcción de paquete de seguridad.
- Código TypeScript en `tools/e2e/workflow-plan.mts`: ejemplo de cómo construir y validar planes de ejecución de pruebas E2E.
- Archivo `.github/workflows/e2e.yaml`: ejemplo de flujo de trabajo de GitHub Actions con inputs, variables de entorno y grupos de concurrencia.
- Pruebas en `test/e2e/support/`: ejemplos de cómo validar flujos de trabajo y reportes con Vitest.
- El material no menciona modelos de IA, APIs gratuitas ni conectores listos para usar.

## Avisos
Hechos:
- El diagnóstico nativo requiere exactamente `jobs=hermes-gpu-startup` y `targets` vacío; no califica los escenarios fallback ni compatibility-only.
- Los diagnósticos de candidatos en solicitudes de extracción (PR) no publican un comentario en el PR, según una restricción de reporte existente.
- Los ejemplos de despacho usan `inference_mode=mock`.
- Un archivo de prueba nuevo indica licencia Apache-2.0; el material no confirma la licencia de todo el repositorio.
- El material no menciona costos.
Suposiciones (sin confirmar):
- Que este repositorio esté pensado principalmente para uso interno de NVIDIA y no para proyectos externos.
- Que usar el snapshot de Debian de zlib evita problemas de disponibilidad o seguridad.

## ¿Sirve para sus proyectos?
No.
Por qué: el material muestra que se trata de pruebas e infraestructura de CI de NVIDIA (OpenShell, inferencia gestionada, flujos de GitHub Actions con credenciales y GPU). No se menciona que ofrezca modelos o APIs gratuitos para proyectos personales, ni ejemplos de conectores de IA, apps web o automatizaciones personales. Los cambios son sobre diagnóstico de GPU Hermes y paquetes de zlib, no sobre utilidad para proyectos personales con IA gratis.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
