# NVIDIA/Megatron-LM

_Se revisaron los cambios: 17 commits, 188 archivos._

EN UNA LÍNEA: NVIDIA Megatron-LM agregó exportación de adaptadores LoRA a Hugging Face, soporte para DeepSeek-V4.1 y nuevas recetas de entrenamiento para varios modelos.

UTILIDAD: baja

## Qué es
Hechos:
- Megatron-LM es un framework de NVIDIA para entrenamiento distribuido de modelos de IA generativa (pre-training y post-training).
- El repositorio tiene 18,816 estrellas.
- El código usa principalmente licencia Apache-2.0; se agregó un archivo LICENSE.deepseek bajo licencia MIT para código de referencia de DeepSeek.
- Se agregó el archivo `megatron/bridge/conversion/peft_bridge.py` para exportar adaptadores LoRA al formato PEFT de Hugging Face.
- Se agregó soporte completo para el modelo DeepSeek-V4.1 (solo texto) en `megatron/bridge/models/deepseek/deepseek_v41/`.
- Se actualizó FlashInfer de la versión 0.7.6 a la 0.7.7 en archivos de configuración y pruebas.
- GTP (Generalized Tensor Parallelism) dejó de marcarse como experimental; la documentación cita un informe técnico en arXiv.
- Se agregaron recetas de entrenamiento nativas para Beam, DeepSeek-V4, DeepSeek-V4.1, EXAONE 4.5, Muse Spark Open y Nemotron-3/3.5.

Suposiciones:
- Que el informe técnico de arXiv existe y se puede consultar en el enlace citado: sin confirmar.
- Que las nuevas recetas de entrenamiento funcionan y convergen como se describe: sin confirmar.

## Qué cambió
Hechos:
- Nuevas funciones para exportar adaptadores LoRA: `export_adapter_weights`, `save_hf_adapter`, `export_adapter_ckpt` y el parámetro `merge_adapter_weights`.
- Validación de claves de checkpoint de adaptadores (`_validate_adapter_checkpoint_keys`).
- Soporte y control de Megatron-FSDP v2: detección (`_megatron_fsdp_version`), rechazo de importación no soportada (`_reject_fsdp_v2_import`) y materialización de pesos (`_materialize_full_weight`).
- Se agregó el parámetro `pp_rank` (rango de pipeline) junto con `vp_stage` en constructores de modelos GPT, Gemma-4 y DeepSeek-V3.
- Nuevo colador para EXAONE 4.5 (`exaone45_collate_fn`) para entrenamiento SFT multimodal (imagen y video).
- Soporte de exportación de adaptadores en Gemma-4, GPT-OSS, Kimi-K3, Muse Spark Open y Nemotron.
- Recetas de pretraining y SFT para múltiples modelos y configuraciones de GPU (GB200, GB300, H100).

Suposiciones:
- Que el soporte de DeepSeek-V4.1 está listo para uso productivo: sin confirmar.
- Que las recetas de SFT funcionan con los conjuntos de datos de Hugging Face mencionados: sin confirmar.

## Cosas útiles
- `peft_bridge.py`: código reutilizable para exportar adaptadores LoRA y generar `adapter_config.json` y `adapter_model.safetensors` cargables con `PeftModel.from_pretrained`.
- `save_hf_adapter`: ejemplo de guardado y carga de adaptadores LoRA.
- Recetas de entrenamiento listas para adaptar en `megatron/bridge/models/*/recipes/`.
- Código de exportación de pesos a Hugging Face en `auto_bridge.py` y `model_bridge.py`.
- Colador de EXAONE 4.5 para datos multimodales.

Suposiciones:
- Que estos ejemplos funcionan en entornos con una sola GPU: sin confirmar (el framework está diseñado para muchos GPUs).

## Avisos
Hechos:
- GTP requiere TransformerEngine >= 2.19.
- El framework está pensado para entrenamiento distribuido con múltiples GPUs (tensor parallelism, pipeline parallelism, expert parallelism).
- Algunas funciones son nuevas o están en desarrollo (por ejemplo, DeepSeek-V4.1 y partes de GTP).
- Licencia principal: Apache-2.0; partes de DeepSeek bajo MIT.
- FlashInfer requiere la versión 0.7.7.
- La exportación de adaptadores es colectiva: todos los ranks deben participar; solo el rank 0 escribe archivos.
- No se mencionan costos de licencia, pero el entrenamiento distribuido requiere infraestructura de hardware costosa.

Suposiciones:
- Que el código es estable para entornos de producción: sin confirmar.
- Que no hay costos ocultos por usar los modelos mencionados: sin confirmar.

## ¿Sirve para sus proyectos?
No. Megatron-LM es un framework de entrenamiento distribuido a gran escala que requiere muchos GPUs y configuración compleja. No es adecuado para proyectos personales con IA gratis, conectores a APIs simples, modelos propios pequeños, apps web o automatizaciones. Aunque hay código de exportación de adaptadores que se podría reutilizar, el entorno general es demasiado pesado para esos casos de uso.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
