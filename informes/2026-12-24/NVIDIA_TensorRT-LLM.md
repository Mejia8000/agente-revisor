# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 11 commits, 92 archivos._

EN UNA LÍNEA: TensorRT-LLM de NVIDIA añade una función para crear pools de MPI de forma segura y soporte para devolver LSE en la atención DeCo-Attention, junto con actualizaciones de pruebas y dependencias.

UTILIDAD: baja

## Qué es
TensorRT-LLM es una biblioteca de NVIDIA con más de 15 000 estrellas que ayuda a ejecutar modelos de lenguaje grandes (LLMs) de forma rápida en tarjetas gráficas NVIDIA. Tiene una API de Python para definir modelos y componentes para organizar la inferencia de manera eficiente.

## Qué cambió
- Se agregó la función `create_mpi_pool_executor()` en `tensorrt_llm/executor/mpi_session.py` para crear grupos de procesos MPI sin llamar directamente a `MPIPoolExecutor`.
- Se agregó el script `scripts/check_mpi_pool_usage.py` que impide usar `MPIPoolExecutor` directamente en pruebas unitarias.
- Se agregó soporte para calcular y devolver el "log-sum-exp" (LSE) en la atención DeCo-Attention, útil para esquemas de paralelismo Ring y Attention2D.
- Se actualizaron documentos sobre atención quantizada y paralelismo de contexto.
- Se actualizaron muchas dependencias de Python en archivos de bloqueo (`poetry.lock`) y configuración (`pyproject.toml`).
- Se modificaron muchas pruebas para usar la nueva función de MPI en lugar de llamadas directas.
- Si una prueba de rendimiento no termina ninguna solicitud antes del tiempo límite, ahora falla con un mensaje claro.

## Cosas útiles
- Función `create_mpi_pool_executor()` en `tensorrt_llm/executor/mpi_session.py` (reutilizable para manejar workers MPI).
- Script `scripts/check_mpi_pool_usage.py` (ejemplo de política de código con análisis de sintaxis Python).
- Ejemplos de código actualizados en pruebas que muestran cómo usar `create_mpi_pool_executor` con `max_workers`, `env`, `mpi_info` y `path`.
- Soporte para `forward_with_lse` en DeCo-Attention para devolver LSE en FP32.

## Avisos
- Requiere tarjetas gráficas NVIDIA; algunas funciones nuevas solo funcionan en arquitecturas específicas (SM100, SM103, SM107, SM120).
- El código está enfocado en optimización avanzada de inferencia en GPU, no en desarrollo web o automatización sencilla.
- Licencia del nuevo script: Apache-2.0 (se ve en el encabezado del archivo).
- Algunos cambios son solo de infraestructura interna de NVIDIA (mirrors de Artifactory, archivos de Jenkins) y no afectan al usuario externo directamente.
- No se menciona costo, pero usar GPUs NVIDIA implica tener el hardware.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Esta herramienta está diseñada para optimizar inferencia de LLMs en GPUs NVIDIA específicas y requiere conocimiento avanzado de hardware y CUDA, por lo que no es adecuada para apps web simples ni para conectores a APIs gratuitas sin GPU NVIDIA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
