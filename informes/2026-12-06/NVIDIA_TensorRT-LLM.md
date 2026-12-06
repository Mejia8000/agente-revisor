# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 2 commits, 8 archivos._

EN UNA LÍNEA: Actualización interna de mantenimiento que pone al día librerías secundarias y desactiva dos pruebas automatizadas que estaban fallando.

UTILIDAD: Baja

## Qué es
Es una herramienta oficial de NVIDIA pensada para optimizar y hacer que los modelos de lenguaje grandes (IA tipo chat o generación de texto) funcionen lo más rápido posible cuando se ejecutan en tarjetas gráficas (GPU) de la marca NVIDIA.

## Qué cambió
* **Actualización de dependencias internas:** Se actualizaron varias librerías secundarias en los archivos de control de versiones del proyecto (como `openai` a 3.65.0, `fastapi` a 0.165.2, `pangu` a 7.0.0, `virtualenv` a 21.16.0 y `starlette-compress` a 3.0.1).
* **Omisión de pruebas:** Se configuró el sistema para ignorar dos pruebas internas que estaban dando error (`test_workflow_profiler.py`) mientras resuelven un problema técnico interno de NVIDIA.
* No se agregaron funciones nuevas ni cambios visibles para el usuario final.

## Cosas útiles
* En esta actualización en particular **no hay** nuevos modelos, ni APIs gratuitas, ni ejemplos de código que puedas aprovechar en tus desarrollos.

## Avisos
* **Requisitos:** Requiere obligatoriamente tarjetas gráficas NVIDIA (generalmente potentes y con bastante memoria de video).
* **Costos:** Aunque el software de este repositorio es gratuito y abierto, el equipo físico necesario para correrlo suele ser costoso.
* **Límites/Riesgos:** La actualización solo toca mantenimiento interno de pruebas y dependencias; se han saltado pruebas fallidas relacionadas con el medidor de rendimiento del sistema.

## ¿Sirve para sus proyectos?
**No.**
Para proyectos personales basados en APIs gratuitas, aplicaciones web estándar o flujos de automatización, esta herramienta resulta demasiado compleja y pesada. Además, los cambios de esta revisión corresponden únicamente a tareas de mantenimiento automático del código de pruebas de NVIDIA y no aportan nada a tus aplicaciones.
