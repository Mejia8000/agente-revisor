# NVIDIA/Megatron-LM

_Se revisaron los cambios: 14 commits, 113 archivos._

EN UNA LÍNEA: El repositorio NVIDIA/Megatron-LM agregó puentes para convertir modelos de Hugging Face, mejoras de entrenamiento determinista y exportación de modelos cuantificados.
UTILIDAD: baja

## Qué es
Hechos:
- Repositorio de NVIDIA para investigación de entrenamiento de modelos transformer a gran escala.
- Tiene 18,619 estrellas en GitHub.
- Megatron Bridge se fusionará en este repositorio (noticia fechada 2026/11 en el README).
- Permite exportar modelos a formato Hugging Face para usarlos con vLLM, TensorRT-LLM y SGLang.

Suposiciones (sin confirmar):
- Que la fusión de Megatron Bridge ocurrirá exactamente en noviembre de 2026.
- Que todas las nuevas conversiones de modelos funcionan correctamente.

## Qué cambió
Hechos:
- 14 commits desde la última revisión.
- Nuevos puentes de conversión: Ling 2.0 (Bailing MoE V2), Gemma 4 (texto y visión-lenguaje, denso y MoE), GLM-5 (MoE con atención dispersa), MiniCPM-o 4.5, Qwen3, Sarvam (MoE y MLA).
- Exportación actualizada: Megatron-Bridge exporta en cualquier TP, EP y PP; el exportador antiguo de ModelOpt solo se usa para casos que Bridge no soporta.
- Modo determinista para kernels de Triton y cuDNN (cuTile) para que todos los procesos calculen lo mismo.
- Optimización en la construcción de punteros de datasets indexados y lectura del tokenizer.
- torch.jit.script solo se usa en PyTorch menor a 2.2; en versiones nuevas se usa torch.compile.
- Valores esperados de pruebas actualizados.

Suposiciones (sin confirmar):
- Que los cambios mejoran la velocidad real de entrenamiento.
- Que el modo determinista no reduce mucho el rendimiento.

## Cosas útiles
- Puentes de conversión para Gemma 4, Qwen3, Ling 2.0, GLM-5, MiniCPM-o 4.5 y Sarvam.
- Scripts export.py y export.sh para convertir checkpoints a Hugging Face.
- Código de ejemplo en export.py que elige automáticamente el exportador correcto.
- Documentación: manual de entrenamiento MoE de Hugging Face y guía de entrenamiento determinista.
- Código abierto (muchos archivos nuevos bajo licencia Apache-2.0).

Suposiciones (sin confirmar):
- Que los ejemplos se pueden reutilizar en proyectos personales sin cambios importantes.

## Avisos
Hechos:
- Requiere GPUs de NVIDIA y configuración distribuida (TP, EP, PP).
- Algunos archivos tienen licencia Apache-2.0.
- Exportación con ModelOpt antiguo requiere TP=1 (y a veces PP=1).
- Algunas arquitecturas no son soportadas por Megatron-Bridge (por ejemplo Qwen3 y Llama 4).
- ModelOpt debe ser versión 0.49 o más nueva para exportación cuantificada con Bridge.
- Entrenar modelos grandes tiene costos altos de hardware y electricidad.

Suposiciones (sin confirmar):
- Que es fácil de instalar sin experiencia en entrenamiento distribuido.
- Que no hay costos ocultos más allá del hardware.

## ¿Sirve para sus proyectos?
No. Megatron-LM está diseñado para entrenamiento a gran escala con muchas GPUs. Para proyectos personales con IA gratis, conectores a APIs, modelos propios pequeños, apps web y automatizaciones, es demasiado complejo y requiere hardware potente que probablemente no esté disponible gratis. Las utilidades de exportación podrían servir si ya se tiene un modelo entrenado, pero el repositorio en general no está enfocado en esos casos de uso.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
