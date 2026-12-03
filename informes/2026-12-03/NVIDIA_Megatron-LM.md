# NVIDIA/Megatron-LM

_Se revisaron los cambios: 33 commits, 300 archivos._

EN UNA LÍNEA: El repositorio NVIDIA/Megatron-LM recibió 33 commits con cambios en entrenamiento distribuido de modelos transformer, flujos de CI/CD, documentación y nuevas herramientas de recopilación de parámetros e inferencia.

UTILIDAD: baja

## Qué es
Hecho: Megatron-LM es un repositorio de NVIDIA para investigación y entrenamiento de modelos transformer a gran escala, con 18613 estrellas en GitHub (según el material).
Suposición: ninguna.

## Qué cambió
Hechos:
- 33 commits desde la última revisión.
- Cambios en flujos de integración continua (CI): copy-pr-bot, autobot, colas de pruebas y comandos como /ci y /review-approve.
- Cambios en documentación: guías de envío de PR, características de entrenamiento de baja precisión, optimizador distribuido, MoE, entre otras.
- Cambios en código de entrenamiento distribuido: optimizador por capas (LayerWise), FSDP v2, GTP, MoE, atención y checkpoints.
- Nuevos archivos: param_gather.py, ep_overlap_integration.md, dsa_flashinfer_metadata.py, dsa_flashinfer_plan.py, qkv_layout.py.
- Requisito actualizado: nvidia-resiliency-ext versión 0.7.1 (antes 0.7.0 en pyproject.toml).
- Cambios en entrenamiento de RL: opciones para saltar el optimizador y los logprobs del entrenador.
- Cambios en inferencia: coordinador de inferencia distribuida y servidor de generación de texto dinámico.

Suposiciones (sin confirmar):
- Que estos cambios mejoran el rendimiento o la estabilidad.
- Que la documentación refleja exactamente el comportamiento actual del código.

## Cosas útiles
Hechos:
- Ejemplos de código en carpeta examples/ (BERT, GPT, exportación a TensorRT-LLM, MIMO, capas personalizadas, bucle de entrenamiento simple).
- Repositorio de código abierto en GitHub.

Suposiciones (sin confirmar):
- Que estos ejemplos se pueden reutilizar fácilmente en otros proyectos.

## Avisos
Hechos:
- El material menciona hardware como H100, GB200 y GB300 en los commits de CI.
- El repositorio requiere infraestructura de GPU distribuida (NCCL, clústeres).
- pyproject.toml requiere nvidia-resiliency-ext==0.7.1.

Suposiciones (sin confirmar):
- Que el entrenamiento a gran escala implica costos de hardware elevados.
- Que los cambios son estables para uso en producción.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. Este repositorio es para entrenamiento distribuido a gran escala de modelos transformer, que requiere múltiples GPUs y clústeres especializados, no para conectores a APIs ni apps web pequeñas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
