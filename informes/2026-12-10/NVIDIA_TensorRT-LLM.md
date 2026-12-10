# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 62 commits, 300 archivos._

EN UNA LÍNEA: TensorRT-LLM de NVIDIA se actualizó a la versión 1.4.0rc7 con nuevos kernels para GPUs GB300 (SM103), cambios internos de módulos y ejemplos para Qwen4-35B-A3B.

UTILIDAD: baja

## Qué es
- TensorRT-LLM es una biblioteca de NVIDIA para definir modelos de lenguaje grandes (LLMs) y ejecutar inferencia de forma eficiente en GPUs NVIDIA. (hecho)
- Incluye una API de Python y componentes en C++ y Python para organizar la ejecución de inferencia. (hecho)
- El repositorio tiene 15,242 estrellas en GitHub. (hecho)
- La versión actual es 1.4.0rc7, una versión candidata no final. (hecho)
- Los distintivos del README indican compatibilidad con Python 3.14, CUDA 13.5.0 y PyTorch 2.15.0. (hecho)

## Qué cambió
- Se agregaron kernels CUDA nuevos para GPUs SM103 (GB300) relacionados con atención dispersa, selección de mejores elementos (top-K), reindexado, metadatos de caché KV y descompresión de datos. (hecho)
- Se agregó una opción de compilación para perfilado de NCCL llamada ENABLE_NCCL_PROFILING. (hecho)
- Se movieron varios módulos internos de `tensorrt_llm/executor/` a `tensorrt_llm/llmapi/engine_client/`; los caminos antiguos siguen funcionando con advertencia de futuro. (hecho)
- Se agregaron configuraciones de ejemplo para el modelo Qwen4-35B-A3B en BF16 y FP8 en una tarjeta RTX PRO 6000. (hecho)
- Se agregó documentación nueva sobre metadatos de perfilado de NCCL. (hecho)
- Se actualizaron dependencias como filelock, protobuf, scikit-learn y openai. (hecho)

## Cosas útiles
- Código de ejemplo para Qwen4-35B-A3B en una GPU RTX PRO 6000. (hecho)
- API de Python para definir LLMs y ejecutar inferencia en GPUs NVIDIA. (hecho)
- Herramientas de perfilado y optimización para inferencia. (hecho)
- Ejemplos de código reutilizables en el repositorio. (hecho)

## Avisos
- Requiere GPUs NVIDIA y CUDA; no está diseñado para CPU ni para GPUs de otros fabricantes. (hecho)
- Los nuevos kernels SM103 solo funcionan en GPUs GB300 y necesitan compilación específica para sm_103a. (hecho)
- Algunos módulos cambiaron de ubicación; los caminos antiguos emiten advertencias y se eliminarán en el futuro. (hecho)
- La mayor parte del código tiene licencia Apache 2.0, con algunas partes bajo MIT y otras licencias. (hecho)
- Es una versión candidata (rc7), no una versión final estable. (hecho)
- Puede requerir conocimientos avanzados de CUDA y optimización de GPU. (sin confirmar)

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. TensorRT-LLM está enfocado en optimizar inferencia de LLMs en GPUs NVIDIA, lo cual requiere hardware específico y probablemente conocimientos avanzados. No es una herramienta simple para conectar APIs gratuitas ni para automatizaciones web básicas. (hecho + sin confirmar)

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
