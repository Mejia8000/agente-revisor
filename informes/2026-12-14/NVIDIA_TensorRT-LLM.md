# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 23 commits, 300 archivos._

EN UNA LÍNEA: El repositorio NVIDIA/TensorRT-LLM lanzó la versión 1.4.0rc8 con correcciones, mejoras de rendimiento para GPUs NVIDIA y soporte para más modelos de lenguaje grande.

UTILIDAD: baja

## Qué es
Hechos:
- TensorRT-LLM es una biblioteca de NVIDIA con una API de Python para definir modelos de lenguaje grande (LLMs) y ejecutar inferencia eficiente en GPUs NVIDIA. (descripción del repositorio)
- Incluye componentes en Python y C++ para orquestar la ejecución de la inferencia. (descripción del repositorio)
- Tiene 15 262 estrellas en GitHub. (material del repositorio)
- La versión actual es 1.4.0rc8. (README y examples/constraints.txt)
- El código se distribuye bajo licencia Apache-2.0. (archivos de parche y código)

## Qué cambió
Hechos:
- Se registraron 23 commits desde la última revisión, con correcciones de infraestructura, pruebas, documentación y nuevas características. (lista de commits)
- Se agregó la opción de compilación ENABLE_NANOBIND_PROFILING para medir llamadas de Python con el profiler de PyTorch. (cpp/tensorrt_llm/nanobind/)
- Se agregó la variable de entorno TRTLLM_MLA_ROPE_HADAMARD para mezclar las coordenadas RoPE de MLA antes de guardarlas en la caché KV. (cpp/tensorrt_llm/kernels/mlaKernels.cu y documentación)
- Se corrieron errores de apagado (shutdown) del agente de transferencia NIXL. (cpp/tensorrt_llm/executor/cache_transmission/nixl_utils/transferAgent.cpp)
- Se eliminaron archivos de kernels precompilados (.cubin.tar.zst) y se agregó un lanzador de enlaces para LLD menor a 18 en Linux x86_64. (cpp/cmake/ y archivos eliminados)
- Se actualizó la lista de modelos soportados, incluyendo DeepSeek-V4.1, Mistral Large 4, MiniMax-M3.1-Flash y Qwen3.5. (docs/source/models/supported-models.md)
- Se documentaron formatos de caché SWA para DeepSeek-V4.1 (fp8 y fp8_ds_mla). (docs/source/features/sparse-attention.md y docs/source/features/kvcache.md)

Suposiciones (sin confirmar):
- Todos los cambios mejoran el rendimiento en cualquier hardware.
- La mezcla Hadamard de MLA RoPE es beneficiosa para todos los modelos con caché KV en FP8.

## Cosas útiles
Hechos:
- Código fuente bajo licencia Apache-2.0.
- API de Python para definir y ejecutar LLMs.
- Ejemplos de modelos y atención dispersa en el repositorio. (directorios examples y docs)
- Herramientas de profiler y métricas de rendimiento (regiones NVTX y metadatos personalizados). (docs/source/developer-guide/profiler-metadata.md)
- Pruebas de unidad en C++ y Python. (cpp/tests y tests/unittest)

## Avisos
Hechos:
- Requiere GPUs NVIDIA y CUDA (el README menciona CUDA 13.5.0 y torch 2.15.0).
- Requiere compilar código C++ y CUDA para usar la biblioteca desde Python. (estructura del repositorio y scripts de compilación)
- La versión es candidata a lanzamiento (rc8), no necesariamente estable. (1.4.0rc8)
- Algunas funciones son experimentales, como TRTLLM_MLA_ROPE_HADAMARD=1. (docs/source/features/quantization.md)
- Los servidores que intercambian cachés KV deben usar la misma configuración de mezcla RoPE y el mismo formato de caché. (documentación)
- Algunos modelos solo funcionan en ciertas GPUs (por ejemplo SM100, SM103, SM107, SM120). (documentación de modelos)

Suposiciones (sin confirmar):
- El software no tiene costo de licencia por ser Apache-2.0, pero se necesita hardware NVIDIA.
- Se necesitan conocimientos avanzados de C++ y CUDA para usarlo.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. TensorRT-LLM está diseñado para optimizar y servir inferencia de LLMs directamente en GPUs NVIDIA, con compilación C++/CUDA y requisitos de hardware específicos. No es una herramienta para conectar a APIs de IA existentes ni para crear apps web simples o automatizaciones ligeras.

Suposición (sin confirmar):
- No sería útil para conectores a APIs externas porque el material no describe integración directa con servicios de IA de terceros.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
