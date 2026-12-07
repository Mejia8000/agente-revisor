# NVIDIA/NemoClaw

_Se revisaron los cambios: 2 commits, 43 archivos._

EN UNA LÍNEA: NVIDIA/NemoClaw eliminó su infraestructura de pruebas para Jetson y actualizó imágenes y límites de pruebas automáticas.
UTILIDAD: baja

## Qué es
Hechos:
- Repositorio de NVIDIA con 23,163 estrellas.
- Su descripción dice que sirve para ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw dentro de NVIDIA OpenShell con inferencia administrada.
- Contiene flujos de trabajo automáticos (GitHub Actions) para pruebas de extremo a extremo.

## Qué cambió
Hechos:
- Se borró la infraestructura de pruebas para el hardware Jetson (llamada jetson-nvmap-gpu): pruebas, documentación, contratos de despacho, clientes de despacho y jobs del flujo de trabajo principal.
- Se eliminó la opción allow_jetson_dispatch del flujo de trabajo e2e.yaml.
- Se eliminó el job jetson-nvmap-gpu de la lista de trabajos y de la selección automática de pruebas.
- Se renombraron archivos de despacho: de jetson-dispatch-client.mts y jetson-dispatch-contract.mts a dispatch-client.mts y dispatch-contract.mts.
- Se actualizaron los identificadores de versión (digests) de las imágenes pi-sandbox para linux/amd64 y linux/arm64.
- Se redujeron los límites máximos de conteo de pruebas y aserciones en ci/e2e-assertion-budget.json.
- Se eliminaron referencias a JETSON_DISPATCH_URL; se conserva DGX_STATION_DISPATCH_URL.
Suposiciones (sin confirmar):
- Que NVIDIA dejó de ejecutar pruebas automáticas en dispositivos Jetson desde este repositorio.

## Cosas útiles
Hechos:
- El material muestra ejemplos de código TypeScript y Bash para flujos de despacho y pruebas, pero están enfocados en la infraestructura interna de NVIDIA.
- No se muestran modelos, APIs ni herramientas gratis listos para usar en proyectos externos.

## Avisos
Hechos:
- El repositorio parece ser una herramienta interna de NVIDIA para validar sus propios agentes y OpenShell, no una biblioteca pública para desarrolladores externos.
- Algunos archivos eliminados tenían encabezado de licencia Apache-2.0.
- El material no muestra información de costos.
Suposiciones (sin confirmar):
- Que usar este repositorio en proyectos propios puede requerir claves de NVIDIA, cuentas de NVIDIA o hardware específico, pero eso no está confirmado en el material.

## ¿Sirve para sus proyectos?
No. El material muestra que es un sistema de pruebas y validación interno de NVIDIA para sus propios agentes y OpenShell. No incluye modelos, APIs ni conectores listos para integrar en proyectos personales con IA gratis, apps web o automatizaciones. Además, los cambios recientes eliminan soporte para pruebas en hardware Jetson.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
