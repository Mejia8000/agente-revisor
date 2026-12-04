# NVIDIA/Megatron-LM

_Se revisaron los cambios: 18 commits, 219 archivos._

EN UNA LÍNEA: Megatron-LM de NVIDIA es un framework para entrenamiento distribuido de modelos transformer a gran escala con nuevas conversiones de modelos y opciones de cuantificación.
UTILIDAD: baja

## Qué es
Hechos:
- Repositorio NVIDIA/Megatron-LM con 18617 estrellas.
- Descripción: investigación continua para entrenar modelos transformer a gran escala.
- Contiene código de entrenamiento distribuido, conversión de checkpoints (Bridge), cuantificación FP4/MXFP8 y pruebas unitarias distribuidas.

Suposiciones:
- sin confirmar

## Qué cambió
Hechos:
- 18 commits recientes con soporte FP4 denso y MXFP8, correcciones de entrenamiento y nuevas conversiones de modelos.
- Se agregó archivo de ejemplo de cuantificación por módulo: examples/quantization/fp4_experts_mxfp8_other_linears.yaml.
- Se actualizaron flujos de CI para ejecutar pruebas unitarias en fragmentos (shards) y reintentar publicación de cachés.
- Se documentó backend GDN determinista con Transformer Engine (requiere nvidia-cudnn-frontend 1.33.0 o superior).
- Se agregaron puentes de conversión para Beam, GLM-5.3-Flash, Kimi K3, Inkling 2, Muse Glimmer y Muse Spark Open.
- Se agregó exportación de escalas de caché KV desde ModelOpt.
- Se agregó receta de ejemplo para pretraining de Llama 3 8B.
- Se agregó verificación de afinidad de CPU para motor de inferencia dinámica en hosts aarch64.

Suposiciones:
- sin confirmar: que los nuevos puentes funcionan con checkpoints públicos específicos.
- sin confirmar: que la receta de Llama 3 8B reproduce resultados de referencia publicados.

## Cosas útiles
- Ejemplo de configuración de cuantificación mixta FP4/MXFP8 para modelos MoE.
- Puentes de conversión de checkpoints de Hugging Face a Megatron para varios modelos.
- Código de exportación quantizada con ModelOpt.
- Receta de pretraining de Llama 3 8B con configuración nativa.
- Utilidad de afinidad de CPU para inferencia dinámica.

## Avisos
- Requiere GPUs NVIDIA y conocimientos de entrenamiento distribuido.
- Algunas funciones dependen de versiones específicas (nvidia-cudnn-frontend 1.33.0+, Transformers 5.23 para Inkling 2).
- Algunos archivos nuevos muestran encabezados de licencia Apache-2.0.
- El entrenamiento a gran escala implica costos de hardware elevados.
- Los puentes de conversión pueden requerir formatos de checkpoint específicos y dependencias como safetensors.

## ¿Sirve para sus proyectos?
No. Megatron-LM está diseñado para entrenamiento distribuido de modelos transformer grandes, no para conectores a APIs ligeros, modelos propios pequeños, apps web o automatizaciones simples. Para proyectos personales con IA gratis su utilidad es baja.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
