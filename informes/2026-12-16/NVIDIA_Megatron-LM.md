# NVIDIA/Megatron-LM

_Se revisaron los cambios: 21 commits, 148 archivos._

EN UNA LÍNEA: Megatron-LM es un framework de NVIDIA para entrenamiento distribuido de modelos de IA generativa con muchos cambios recientes en comunicación, exportación de modelos y kernels de GPU.
UTILIDAD: baja

## Qué es
- Framework de NVIDIA para pre-entrenamiento y post-entrenamiento distribuido de modelos de IA generativa (hecho).
- Repositorio público con 18,781 estrellas (hecho).
- Está escrito principalmente en Python y usa CUDA, NCCL y Transformer Engine (hecho, según el código y los requisitos que se ven en los cambios).

## Qué cambió
- Mejoras en GTP (tensor paralelo generalizado): flujos de comunicación dedicados para all-gather de pesos y reduce-scatter de gradientes, con menos sincronizaciones durante gráficos CUDA (hecho).
- Exportación a formato Hugging Face: nuevos modos "source" y "megatron" para el tipo de peso, mejor manejo de errores en exportación distribuida y renombrado de claves de tensores (hecho).
- Almacenamiento paginado (paged stash) para MoE: se agregaron kernels que copian páginas enteras en fragmentos contiguos, además de los kernels por fila; se selecciona automáticamente por ancho de fila (hecho).
- Integridad de checkpoints: manifiesto SHA-256 y hash distribuido entre varias GPUs (hecho).
- Optimizador distribuido: opción para reducir solo los fragmentos del gradiente de incrustación que se usan después (hecho).
- Nuevo modo batch-invariant para GDP (Gated Delta Product) con kernels Triton nuevos (hecho).
- Soporte para entradas de visión vacías o solo texto en Qwen3-VL (hecho).
- Pase único (single-pass) para DiffusionGemma que combina codificador y decodificador (hecho).
- Recetas de pre-entrenamiento para Muse Spark Open en 16, 192 y 256 GPUs GB200 (hecho).
- Cambios en modelos: DeepSeek-V4, Kimi-K3, Qwen4-Exp, Inkling2, Beam, Nemotron, Gemma4 y otros (hecho).
- Se agregaron y modificaron muchas pruebas unitarias (hecho).

## Cosas útiles
- Código para exportar modelos Megatron a Hugging Face (safetensors) con distintos modos de precisión (hecho).
- Recetas de pre-entrenamiento para Muse Spark Open (16, 192 y 256 GPUs) (hecho).
- Kernels Triton para GDP, convolución causal y atención (hecho).
- Pruebas unitarias reutilizables para exportación, integridad de checkpoints y entrenamiento distribuido (hecho).
- Licencia Apache-2.0 visible en encabezados de archivos nuevos (hecho).

## Avisos
- Requiere múltiples GPUs, CUDA, NCCL y Transformer Engine; no está pensado para un solo ordenador personal sin clúster (hecho, según el código y la descripción).
- Algunas partes mencionan arquitecturas específicas como SM100, Blackwell o GB200; el material no confirma que funcionen igual en otro hardware (sin confirmar).
- El material menciona validación inicial con PyTorch 2.13.0a0, CUDA 13.3 y NCCL 2.31.2; otras versiones pueden requerir ajustes (sin confirmar).
- Licencia Apache-2.0: uso gratuito, pero sin garantía y con obligación de incluir avisos (hecho).
- Es complejo y está orientado a entrenamiento a gran escala, no a conectores simples a APIs ni automatizaciones web (hecho, según su propósito).
- Algunas mejoras de velocidad que se mencionan en comentarios (por ejemplo, "hasta 9x más rápido") se refieren a pruebas específicas en hardware determinado; no se confirma que apliquen en general (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. Megatron-LM es un framework para entrenar modelos grandes en clústeres de varias GPUs, no para usar APIs existentes ni crear apps web sencillas. Requiere infraestructura de múltiples GPUs y conocimientos de entrenamiento profundo.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
