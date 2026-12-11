# NVIDIA/Megatron-LM

_Se revisaron los cambios: 13 commits, 57 archivos._

EN UNA LÍNEA: NVIDIA actualizó Megatron-LM con recetas de entrenamiento para Llama 3 y GPT-OSS, mejoras en entrenamiento distribuido y automatización para asignar issues de la comunidad.
UTILIDAD: baja

## Qué es
- Megatron-LM es un framework de NVIDIA para entrenamiento previo y post-entrenamiento distribuido de modelos de IA generativa. (hecho)
- Tiene 18,684 estrellas en GitHub. (hecho)
- El código está bajo licencia Apache 2.0. (hecho)

## Qué cambió
- Se agregó CheckpointManager para gestionar puntos de control del entrenamiento. (hecho)
- Se agregaron recetas nativas de pre-entrenamiento para Llama 3, 3.1 y 3.2. (hecho)
- Se agregaron recetas nativas de pre-entrenamiento para GPT-OSS (20B y 120B). (hecho)
- Se mejoró Megatron-FSDP con memoria simétrica y all-gather desigual. (hecho)
- Se automatizó la asignación de issues con la etiqueta "community-request" al ingeniero de guardia. (hecho)
- Se agregó soporte para atención dispersa (DSA) en servicio de prellenado y descodificación desdisgregados. (hecho)
- Se corrigieron pasos especulativos MTP bajo paralelismo de secuencia para modelos multimodales. (hecho)
- Se eliminó el uso de `torch_save_to_dcp`. (hecho)
- Se hizo traducible los parámetros de muestreo del adaptador Dynamo. (hecho)
- Se actualizó AnyIO a la versión 4.14.2 o superior por una vulnerabilidad CVE-2026-63374. (hecho)

## Cosas útiles
- Recetas de código para entrenar Llama 3, 3.1, 3.2 y GPT-OSS en GPUs H100. (hecho)
- Ejemplos de código para asignación automática de issues y revisores de pull requests en GitHub. (hecho)
- Adaptador para Dynamo con parámetros de muestreo personalizables. (hecho)
- Código de checkpoint manager reutilizable. (hecho)

## Avisos
- Requiere muchos GPUs y conocimientos avanzados de entrenamiento distribuido. (sin confirmar: el material muestra recetas para 1, 2, 16, 32, 64 y 256 GPUs, pero no dice el mínimo necesario)
- Las recetas leen configuraciones de Hugging Face pero no descargan pesos; algunos modelos como Llama requieren acceso aprobado. (hecho)
- Algunos cambios son para automatización interna de NVIDIA (asignación de issues, on-call) y pueden no servir fuera de su organización. (sin confirmar)
- No está diseñado para apps web simples ni para proyectos personales con IA gratis sin hardware potente. (sin confirmar)

## ¿Sirve para sus proyectos?
No. Megatron-LM está diseñado para entrenamiento distribuido a gran escala de modelos de IA generativa, lo que requiere muchos GPUs y experiencia técnica avanzada. No es adecuado para proyectos personales con IA gratis, conectores simples a APIs, apps web o automatizaciones ligeras.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
