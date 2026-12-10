# NVIDIA/Megatron-LM

_Se revisaron los cambios: 9 commits, 62 archivos._

EN UNA LÍNEA: El repositorio NVIDIA/Megatron-LM recibió cambios para entrenar modelos transformer a gran escala, incluyendo soporte para modelos híbridos, el modelo Inkling 2 Mini y mejoras en la inferencia y el registro de FLOPs.

UTILIDAD: baja

## Qué es
- Megatron-LM es una biblioteca de NVIDIA para investigar y entrenar modelos transformer a gran escala (hecho: descripción del repositorio).
- Tiene 18 672 estrellas en GitHub (hecho: metadatos del repositorio).
- Incluye "Megatron Bridge" para convertir modelos de Hugging Face a Megatron (hecho: código y README).
- Se añadió soporte para "Inkling 2 Mini", un modelo con bloques repetidos y pesos compartidos entre pasadas (hecho: nuevos archivos de código en megatron/bridge/models/inkling/inkling2/).
- Se cambió cómo se calculan los FLOPs en el entrenamiento para usar los modelos construidos en lugar de fórmulas antiguas basadas en patrones de texto (hecho: diff de megatron/training/training.py).

## Qué cambió
- Se aceptan contribuciones de Megatron Bridge directamente en este repositorio (hecho: README, noticia fechada 2026/12).
- Ahora se puede definir arquitecturas híbridas con una lista de capas en Python (hybrid_layer_config_list) además del patrón de texto (hecho: megatron/training/models/hybrid.py y config/container.py).
- El corredor de recetas (run_recipe.py) ya no elige el paso de forward automáticamente; la receta debe nombrarlo en cfg.forward_step (hecho: run_recipe.py y README de recetas).
- Se agregó Inkling2LoopBridge para convertir Inkling 2 Mini de Hugging Face a Megatron (hecho: archivos de bridge/inkling/inkling2/).
- Se cambió la liberación de pesos en FSDP para separar la carga previa (prefetch) del descompartido inmediato (hecho: megatron/core/distributed/fsdp/src/megatron_fsdp/experimental/module.py).
- En inferencia, la decodificación especulativa ahora requiere ranuras de decodificación estrictas (hecho: batch_dimensions_utils.py y dynamic_context.py).
- NIXL rechaza registros de búfer después de exportar metadatos del agente (hecho: nixl.py).
- Se actualizó la dependencia de transformers a versiones >=5.21.1, !=5.24.0, <5.25 (hecho: pyproject.toml y uv.lock).
- Se agregaron muchas pruebas nuevas para modelos híbridos, Inkling 2 y FLOPs (hecho: carpeta tests/).

## Cosas útiles
- Código de ejemplo para convertir modelos Inkling 2 y Inkling 2 Mini (megatron/bridge/models/inkling/).
- Recetas de entrenamiento para Llama y otros modelos (examples/bridge/recipes/).
- Utilidades para calcular FLOPs de modelos híbridos (megatron/training/training.py).
- Pruebas reutilizables como referencia para entrenamiento híbrido (tests/unit_tests/training/).
- Código adaptado bajo licencia Apache-2.0 (hecho: encabezados de archivos nuevos).

## Avisos
- Requiere GPUs de NVIDIA y conocimientos avanzados de entrenamiento distribuido (inferido del propósito del repositorio; requisitos mínimos exactos sin confirmar).
- No es una biblioteca lista para usar en aplicaciones web simples o automatizaciones ligeras (sin confirmar, basado en el enfoque de entrenamiento a gran escala).
- Algunas noticias del README tienen fechas de 2026; no se puede confirmar si ya están publicadas o son planificadas (sin confirmar).
- El código de Python en recetas y pasos de forward se ejecuta directamente y debe ser de confianza (hecho: run_recipe.py).
- El modelo con bucle (looped) no soporta paralelismo de pipeline ni contexto aún (hecho: inkling2_config.py).

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Megatron-LM está diseñado para entrenamiento a gran escala de transformers en clústeres de GPU, no para conectores simples, apps web o automatizaciones ligeras. Su utilidad para ese caso es baja.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
