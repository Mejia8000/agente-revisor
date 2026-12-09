# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 52 commits, 300 archivos._

EN UNA LÍNEA: El repositorio NVIDIA/TensorRT-LLM recibió muchas actualizaciones de código, documentación y herramientas para ejecutar modelos de lenguaje grandes de forma eficiente en tarjetas NVIDIA GPU.

UTILIDAD: baja

## Qué es
Hechos:
- TensorRT-LLM es una biblioteca de NVIDIA con una API de Python para definir modelos de lenguaje grandes (LLMs).
- Incluye optimizaciones para hacer inferencia eficiente en tarjetas NVIDIA GPU.
- Tiene componentes en Python y C++ para ejecutar la inferencia.
- El repositorio tiene 15,228 estrellas.
- Varios archivos nuevos tienen licencia Apache-2.0.
- Se mencionan modelos como DeepSeek-R1, Qwen3, MiniMax-H3, Kimi K3, FLUX, Wan2.2 y HunyuanVideo en pruebas y documentación.

Suposiciones (sin confirmar):
- El proyecto está muy activo y se actualiza seguido.
- Todos los cambios están listos para usar en producción.

## Qué cambió
Hechos:
- Se agregaron 52 commits desde la última revisión.
- Se agregó documentación nueva sobre KVCacheManagerV2 (gestión de caché de KV).
- Se agregó documentación nueva sobre prompt embeddings (entradas de inserción precomputadas).
- Se actualizó la documentación de DeCo-Attention (atención cuantizada para video).
- Se agregó documentación sobre decodificación guiada con DSpark.
- Se actualizó la documentación de Helix Parallelism con especulación DSpark.
- Se agregó un archivo de kernel nuevo: tensorrt_llm/_torch/kernels/blackwell/argmax_epilogue.py.
- Se actualizaron dependencias en requirements.txt y requirements-dev.txt (se quitaron algunas como lark, optimum, hf-transfer; se agregó pyyaml).
- Se actualizó NCCL Extensions a la versión 0.3.1.
- Se agregaron reglas de código para Modeling V2.
- Se agregaron cambios en scripts de integración continua (Jenkins) y escaneo de seguridad.

Suposiciones (sin confirmar):
- Todos los cambios están probados y funcionan correctamente.
- Las nuevas funciones funcionan en todas las tarjetas NVIDIA (el material menciona arquitecturas específicas como Blackwell, SM100, SM103, SM107 y SM120).

## Cosas útiles
Hechos:
- Código de ejemplo para Modeling V2 (reglas de código, ejemplos de capas, kernels y pruebas).
- Documentación técnica de KVCacheManagerV2.
- Ejemplo de uso de prompt embeddings con Python.
- Ejemplo de configuración YAML para DeCo-Attention en VisualGen.
- Ejemplo de EPLB (balanceo de carga de expertos) para DeepSeek-R1 en el README de wide_ep.
- El repositorio es de código abierto (licencia Apache-2.0 en varios archivos).

Suposiciones (sin confirmar):
- Los ejemplos de código se pueden copiar y reutilizar en otros proyectos sin cambios importantes.

## Avisos
Hechos:
- Requiere tarjetas NVIDIA GPU y CUDA para funcionar (se menciona en la descripción y en cambios de código).
- Algunas funciones solo funcionan en arquitecturas específicas (por ejemplo, Blackwell, SM120).
- La licencia es Apache-2.0 en varios archivos nuevos.
- El repositorio es grande y complejo (muchos archivos en C++ y Python).

Suposiciones (sin confirmar):
- Puede haber costos de hardware si no se tiene una tarjeta NVIDIA.
- Algunos cambios pueden romper compatibilidad con versiones anteriores.

## ¿Sirve para sus proyectos?
No. TensorRT-LLM está diseñado principalmente para optimizar inferencia local en tarjetas NVIDIA GPU, no para conectarse a APIs externas ni para apps web simples sin GPU NVIDIA. Sus proyectos (IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones) no encajan con esta herramienta a menos que tengan una tarjeta NVIDIA y quieran ejecutar modelos propios localmente con CUDA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
