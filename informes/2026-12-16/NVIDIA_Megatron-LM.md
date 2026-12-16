# NVIDIA/Megatron-LM

_Se revisaron los cambios: 8 commits, 81 archivos._

EN UNA LÍNEA: NVIDIA Megatron-LM agregó soporte nativo para ajuste fino eficiente con LoRA, mejoras en exportación de modelos cuantificados y optimizaciones de entrenamiento distribuido para IA generativa.

UTILIDAD: baja

## Qué es
Hechos:
- Megatron-LM es un framework de NVIDIA para pre-entrenamiento y post-entrenamiento distribuido de modelos generativos de IA.
- El repositorio tiene 18,788 estrellas.
- Se agregó soporte nativo para PEFT (Parameter-Efficient Fine-Tuning) con LoRA (Low-Rank Adaptation).
- Se agregó documentación de usuario para PEFT en docs/user-guide/peft.md.
- Se mejoró la exportación de modelos cuantificados a formato Hugging Face mediante Megatron-Bridge y ModelOpt.
- Se agregó soporte para exportar escalas de caché KV (clamped y unclamped) y pesos en formatos GGML e IQ.
- Se actualizó la dependencia flashinfer-python de la versión 0.7.6 a 0.7.7.
- Se agregaron pruebas unitarias para PEFT, backends de PEFT, PEFT compartido, PEFT FP8, PEFT GDN in_proj y PEFT expertos.
- Los archivos nuevos llevan licencia Apache-2.0 y copyright de NVIDIA Corporation.

Suposiciones:
- Ninguna confirmada por el material.

## Qué cambió
Hechos:
- Se agregaron archivos nuevos bajo megatron/core/transformer/peft/ (adapters.py, expert_adapters.py, fused_lora.py, lora.py, merge.py, shared_outer.py, utils.py, wrappers.py, config.py, transform.py, checkpoint_utils.py).
- Se agregó megatron/training/peft/ con config.py y transform.py.
- Se modificó megatron/training/config/container.py para validar configuración PEFT.
- Se modificó megatron/training/training.py para preparar modelos con LoRA antes del optimizador.
- Se modificó megatron/training/checkpointing.py y checkpoint_manager.py para guardar y cargar solo adaptadores.
- Se modificó pyproject.toml y uv.lock: flashinfer-python pasó de >=0.7.6,<0.8.0 a >=0.7.7,<0.8.0.
- Se modificó docs/api-guide/core/generalized_tensor_parallel.md: cambió nombre de sección sobre despacho colectivo de CUDA graphs.
- Se modificó megatron/core/tensor_parallel/generalized_tensor_parallelism.py: se eliminó detección condicional de despacho en streams GTP; ahora el despacho directo es siempre en modos eager, captura parcial y captura completa.
- Se modificó megatron/core/inference/moe/flashinfer_mxfp8.py: soporte para límite de activación clamp y enrutamiento precomputado.
- Se modificó megatron/core/transformer/moe/experts.py: construcción de límites de clamp para FlashInfer.
- Se modificó megatron/core/distributed/fsdp/...: canales de barrera por eje de malla y correcciones de gradientes compartidos.

Suposiciones:
- Que los cambios mejoran el rendimiento: sin confirmar.
- Que todas las nuevas funciones están listas para producción: sin confirmar.

## Cosas útiles
Hechos:
- Código de ejemplo para configurar LoRA en docs/user-guide/peft.md (bloque Python con LoRAConfig y comando torch.distributed.run).
- Clase LoRAConfig con parámetros: target_modules, dim, alpha, dropout, lora_A_init_method, lora_B_init_method, etc.
- Ejemplo de comando de lanzamiento: python -m torch.distributed.run --nproc_per_node=2 examples/bridge/recipes/run_recipe.py --recipe my_recipes:lora_recipe
- Pruebas unitarias reutilizables en tests/unit_tests/training/test_peft.py y archivos relacionados.
- Herramienta Megatron-Bridge para exportar modelos a Hugging Face.
- Soporte para formatos GGML e IQ en exportación (según cambios en examples/post_training/modelopt/).

Suposiciones:
- Que el código de ejemplo funciona sin ajustes en entornos propios: sin confirmar.

## Avisos
Hechos:
- La documentación menciona validación inicial con PyTorch 2.13.0a0+9186a08b2c, CUDA 13.3 y NCCL 2.31.2.
- Requiere FlashInfer >= 0.7.7 para ciertas funciones de inferencia MXFP8.
- PEFT nativo no soporta FSDP, meta-device initialization, FP4 compute, GTP weight rematerialization, MIMO, ModelOpt transformations, DoRA ni MultiLoRA.
- PEFT requiere checkpoint.pretrained_checkpoint y ckpt_format "torch_dist".
- No se soporta importación/exportación de adaptadores a Hugging Face ni flujo de fusión de checkpoints.
- Algunos caminos de código están marcados como experimentales (a2a_experimental, MoE con expert tensor parallel > 1 no soportado para adaptadores por experto).

Suposiciones:
- Que se necesitan múltiples GPUs para usar este framework: sin confirmar explícitamente en el material, pero se infiere por ser entrenamiento distribuido.
- Riesgos de usar código nuevo sin pruebas extensivas en producción: sin confirmar.

## ¿Sirve para sus proyectos?
No.
Por qué: Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. Megatron-LM está diseñado para entrenamiento y post-entrenamiento distribuido de modelos generativos grandes, lo que requiere configuración compleja de NCCL/CUDA y recursos de infraestructura significativos. No es una herramienta ligera para conectar APIs o crear automatizaciones web simples.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
