# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 8 commits, 46 archivos._

EN UNA LÍNEA: NVIDIA actualizó TensorRT-LLM con un nuevo kernel de cuantización FP8, pruebas de rendimiento en YAML y seguimiento del flujo de trabajo en PyTorch.

UTILIDAD: media

## Qué es
- TensorRT-LLM es una herramienta de NVIDIA para ejecutar grandes modelos de lenguaje (LLMs) de forma rápida en tarjetas gráficas NVIDIA (GPU).
- Tiene una interfaz de programación (API) de Python y partes en C++ para organizar la inferencia.
- El repositorio tiene 15,199 estrellas según el material.
- Incluye archivos para configurar y ejecutar pruebas de rendimiento en grupos de tarjetas gráficas.

## Qué cambió
Hechos del material:
- Se eliminó el archivo `llm_perf_multinode.txt` y se agregó `llm_perf_multinode.yml` con la misma información en formato YAML.
- Se agregó un nuevo kernel CUDA llamado `warp_fp8_per_token_quant_kernel.cuh` para cuantización FP8 por token.
- Se agregó la función `warp_per_token_fp8_quant` en Python y C++.
- Se agregó documentación y pruebas para el profileador de flujo de trabajo de PyTorch (`workflow-profiler-regions.md`, `test_workflow_profiler.py`).
- Se actualizaron configuraciones de pruebas para tarjetas GB200, GB300, B200, B300, H100 y otras.
- Se cambió el autotuner de cuantización FP8 para incluir una nueva opción llamada WARP_PDL.
- Se modificaron pruebas unitarias de MoE (mezcla de expertos) y se actualizó el archivo de exenciones `waives.txt`.

Suposiciones (sin confirmar):
- Que existe un agente automatizado que usa el archivo `.claude/agents/perf-test-sync.md` para sincronizar pruebas.
- Que el nuevo kernel FP8 es más rápido que el anterior en todos los casos.

## Cosas útiles
- Interfaz de programación (API) de Python de TensorRT-LLM para definir y ejecutar LLMs (código abierto, licencia Apache 2.0 según los encabezados de los archivos).
- Ejemplos de código en C++ y Python para cuantización FP8 por token.
- Código para usar el profileador de flujo de trabajo en PyTorch (`record_workflow_scope`, `tensor_metadata`).
- Archivos YAML de ejemplo para organizar pruebas de rendimiento.
- Pruebas unitarias para gráficos CUDA y para el profileador.

## Avisos
- Requiere tarjetas gráficas NVIDIA (GPU) para usar las optimizaciones principales.
- Muchos cambios son específicos de grupos de tarjetas NVIDIA (GB200, GB300, etc.) y pueden no servir en hardware común.
- Licencia: Apache 2.0 (visible en los encabezados de los archivos).
- Se eliminó un archivo de texto de pruebas (`.txt`) y se reemplazó por YAML; esto puede romper scripts que lean el formato antiguo.
- El material solo muestra cambios de código, no instrucciones de instalación ni costos.

Suposiciones (sin confirmar):
- Que el código es estable para usar en proyectos reales.
- Que no hay costos adicionales aparte del hardware NVIDIA.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, apps web y automatizaciones. TensorRT-LLM está hecho para optimizar inferencia en tarjetas NVIDIA, no para conectarse a APIs gratuitas ni para crear apps web sencillas. Solo les serviría si tienen una tarjeta NVIDIA y quieren ejecutar sus propios modelos de lenguaje localmente con mejor rendimiento.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
