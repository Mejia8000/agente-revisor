# NVIDIA/Megatron-LM

_Se revisaron los cambios: 11 commits, 63 archivos._

EN UNA LÍNEA: NVIDIA actualizó Megatron-LM, su framework para entrenar modelos de lenguaje grandes (transformers) en muchas GPUs, con mejoras de velocidad, ahorro de memoria y nuevas opciones de inferencia y distilación.
UTILIDAD: baja

## Qué es
- Megatron-LM es un repositorio de código abierto de NVIDIA para investigar y entrenar modelos transformer a gran escala.
- Tiene 18,593 estrellas en el repositorio.
- Incluye código para entrenamiento distribuido, inferencia, distilación de modelos y optimizaciones para GPUs NVIDIA (CUDA, NCCL, TransformerEngine).
- Está diseñado para clusters con muchas GPUs, no para una sola computadora personal.

## Qué cambió
Hechos del material:
- Se agregó un kernel Triton llamado `fused_qkv_qknorm_rope` que une varias operaciones de atención (dividir QKV, normalizar Q y K, aplicar RoPE) en un solo paso.
- Se cambió la recolección de basura del motor de inferencia dinámica: ahora se llama `defer_full` en lugar de `freeze_overlap`; pospone la limpieza completa de memoria hasta que el motor esté inactivo, suspendido o apagado.
- Se agregó la opción de crear grupos separados de all-gather de parámetros para Megatron-FSDP (`create_separate_param_all_gather_groups`), para solapar comunicaciones.
- Se agregó distilación offline de logits: se pueden guardar las probabilidades del modelo maestro y usarlas después para entrenar un modelo estudiante.
- Se reorganizó la función de pérdida en un archivo nuevo (`megatron/training/losses.py`) para que scripts como `pretrain_gpt.py`, `pretrain_hybrid.py` y `pretrain_vlm.py` reciban la función de pérdida como argumento.
- Se eliminó el argumento `--create-all-gather-group` y se reemplazó por `--create-separate-param-all-gather-groups`.
- Se agregaron y modificaron pruebas unitarias para los cambios anteriores.
- Una validación inicial de una característica de redes (GTP) usó PyTorch `2.13.0a0+9186a08b2c`, CUDA `13.3` y NCCL `2.31.2`.

Suposiciones (sin confirmar):
- Que estos cambios hacen el entrenamiento más rápido o más estable en la práctica (el material no muestra resultados de desempeño).
- Que el nuevo kernel Triton funciona en todas las GPUs NVIDIA (solo se sabe que requiere tener Triton instalado).

## Cosas útiles
- Código de ejemplo para entrenar modelos GPT, híbridos, T5 y VLM (`pretrain_gpt.py`, `pretrain_hybrid.py`, `pretrain_vlm.py`, `examples/t5/pretrain_t5.py`).
- Función `build_loss_func` para elegir entre pérdida normal de lenguaje, distilación offline con logits guardados o distilación en línea.
- Kernel Triton `fused_qkv_qknorm_rope` reutilizable para operaciones de atención.
- Documentación de API y guías de usuario en la carpeta `docs/`.
- Pruebas unitarias que sirven como referencia de uso.
- Todo es de acceso público en el repositorio (no se menciona costo de licencia en el material).

## Avisos
- Requiere conocimiento avanzado de entrenamiento distribuido y GPUs NVIDIA (CUDA, NCCL).
- Algunas características requieren Triton y TransformerEngine (no se confirma si son obligatorias para todo el framework).
- No se menciona el costo, pero entrenar modelos a gran escala requiere hardware costoso (muchas GPUs).
- No se especifica la licencia en el material proporcionado.
- Cambios en nombres de argumentos de línea de comandos pueden romper scripts antiguos.
- Está enfocado en entrenamiento a escala, no en apps web simples ni automatizaciones ligeras.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. Megatron-LM está diseñado para entrenar modelos grandes desde cero en clusters de muchas GPUs, no para conectar a APIs existentes, crear apps web o hacer automatizaciones sencillas. Su complejidad y requisitos de hardware lo hacen poco útil para esos casos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
