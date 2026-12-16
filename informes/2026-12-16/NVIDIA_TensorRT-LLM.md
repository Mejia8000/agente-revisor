# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 24 commits, 300 archivos._

EN UNA LÍNEA: TensorRT-LLM es una herramienta de NVIDIA para ejecutar modelos de lenguaje grandes de forma eficiente en tarjetas gráficas NVIDIA.

UTILIDAD: media

## Qué es
Hecho: Es un repositorio de código abierto de NVIDIA con 15,281 estrellas.
Hecho: Proporciona una API de Python para definir modelos de lenguaje grandes (LLMs).
Hecho: Soporta optimizaciones avanzadas para hacer inferencia eficiente en GPUs NVIDIA.
Hecho: Incluye componentes de Python y C++ para crear runtimes que coordinan la ejecución de inferencia.
Suposición (sin confirmar): Es gratuito de usar, porque varios archivos muestran licencia Apache-2.0, pero el material no muestra la licencia completa del repositorio.

## Qué cambió
Hecho: Se registraron 24 commits desde la última revisión, con cambios de infraestructura, nuevas funciones, refactorización, mejoras de rendimiento y correcciones de errores.
Hecho: Se agregaron optimizaciones para GPUs NVIDIA Blackwell (arquitecturas SM100, SM103 y SM107) y nuevos kernels CUDA.
Hecho: Se actualizó la documentación de modelos soportados, incluyendo Nemotron Shortcut, MiniMax-H3, Qwen, GLM5-Next y Kimi K3.
Hecho: Se modificó el conector Mooncake para un modo "chain" que mueve datos de GPU a nivel de host y luego a un grupo de almacenamiento.
Hecho: Se eliminó un módulo de Python llamado `_worktile_scope` y su funcionalidad se movió a parches de proveedor.
Suposición (sin confirmar): Todos estos cambios benefician a cualquier usuario, porque algunos son específicos de centros de datos o de GPUs muy nuevas.

## Cosas útiles
Hecho: API de Python para definir LLMs.
Hecho: Runtimes de Python y C++ para orquestar la inferencia.
Hecho: Código de ejemplo y pruebas unitarias en C++ y Python dentro del repositorio.
Hecho: Documentación sobre modelos como Nemotron Shortcut, MiniMax-H3, Qwen3.5, GLM5-Next y Kimi K3.
Suposición (sin confirmar): Existen modelos o APIs web gratuitas listos para usar, porque el material solo muestra código y documentación, no modelos descargables ni servicios gratuitos.

## Avisos
Hecho: Está optimizado para GPUs NVIDIA; se mencionan arquitecturas SM100, SM103, SM107 y CUDA.
Hecho: Varios archivos incluyen avisos de derechos de autor de NVIDIA y licencia Apache-2.0.
Hecho: El código es técnico (C++, CUDA, Python avanzado) y no está dirigido a principiantes.
Suposición (sin confirmar): Requiere una tarjeta gráfica NVIDIA potente y conocimientos avanzados de programación, porque el material menciona kernels CUDA y arquitecturas específicas de GPU.
Suposición (sin confirmar): No hay costo de licencia por el software, pero sí hay costo de hardware NVIDIA.

## ¿Sirve para sus proyectos?
No. Requiere una GPU NVIDIA y conocimientos avanzados de programación (Python, C++, CUDA). No es un conector a APIs externas ni una herramienta sencilla para apps web o automatizaciones sin infraestructura propia.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
