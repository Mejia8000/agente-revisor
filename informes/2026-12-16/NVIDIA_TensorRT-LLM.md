# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 49 commits, 300 archivos._

EN UNA LÍNEA: El repositorio NVIDIA/TensorRT-LLM es una herramienta para optimizar la inferencia de modelos de lenguaje grandes en GPUs NVIDIA con API de Python y runtimes en C++.
UTILIDAD: baja

## Qué es
Hechos:
- Es un repositorio de NVIDIA llamado TensorRT-LLM con 15 276 estrellas.
- Proporciona una API de Python para definir Modelos de Lenguaje Grandes (LLMs).
- Soporta optimizaciones para hacer inferencia eficiente en GPUs NVIDIA.
- Contiene componentes para crear runtimes de Python y C++ que orquestan la ejecución de inferencia.
- Hay 49 commits desde la última revisión, con cambios de rendimiento, correcciones, nuevas características, pruebas, documentación, refactorización e infraestructura.
- Se mencionan modelos como Qwen3, Kimi K3, Nemotron, DeepSeek, Llama4 y MiniMax.
- Se añaden pruebas para operadores de Torch (thop-tests).
- Se documenta soporte para embeddings de imagen y video precomputados en Qwen2.5-VL, Qwen3-VL y Qwen3.5.

Suposiciones:
- Ninguna.

## Qué cambió
Hechos:
- Se modificaron archivos de configuración de compilación (CMakeLists.txt y módulos CMake) en C++.
- Se modificaron archivos de código fuente en C++ y Python.
- Se modificaron archivos de documentación (docs).
- Se modificaron archivos de integración continua (Jenkins).
- Se modificaron archivos de escaneo de seguridad (security_scanning).
- Se añadió una política de programación de caché KV: GUARANTEED_NO_EVICT y max_utilization.
- Se añadió soporte para 8 GPUs BF16 Nemotron Shortcut en configuraciones específicas.
- Se añadió soporte para Qwen4-35B-A3B en GB300.

Suposiciones:
- Que los cambios de rendimiento mejoran la velocidad en la práctica: sin confirmar.
- Que todos los cambios son compatibles con versiones anteriores: sin confirmar.

## Cosas útiles
- API de Python para definir LLMs.
- Componentes para runtimes de Python y C++.
- Ejemplos de código reutilizables en pruebas y pruebas de rendimiento (carpetas tests/ y benchmarks/).
- Documentación de características: kvcache, multi-modality, prompt-embeds, sparse-attention.
- Soporte para múltiples modelos de lenguaje y visión.

Suposiciones:
- Que el código de ejemplo se puede reutilizar sin modificaciones importantes: sin confirmar.

## Avisos
- Requiere GPUs NVIDIA y CUDA para la inferencia eficiente (según la descripción del repositorio).
- Licencia Apache-2.0 (visible en los encabezados de los archivos).
- Sistema de compilación complejo en C++ y CUDA.
- Algunos cambios son específicos de hardware (SM100, SM103, SM107, Blackwell).
- No se mencionan costos directos de uso, pero se requiere hardware NVIDIA.
- Riesgo: cambios en la compilación y en CMake pueden romper construcciones existentes: sin confirmar.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. TensorRT-LLM está enfocado en optimizar la inferencia de LLMs en GPUs NVIDIA, requiere hardware específico y tiene un sistema de compilación complejo en C++/CUDA. No es adecuado para conectores simples a APIs o automatizaciones web ligeras.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
