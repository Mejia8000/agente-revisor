# NVIDIA/Megatron-LM

_Se revisaron los cambios: 19 commits, 59 archivos._

EN UNA LÍNEA: Actualización de Megatron-LM enfocada en optimizaciones de memoria en inferencia y mejoras para entrenamiento a gran escala en múltiples tarjetas gráficas.
UTILIDAD: baja

## Qué es
Es el código fuente de NVIDIA para entrenar y servir modelos gigantescos de inteligencia artificial repartidos entre decenas o miles de tarjetas gráficas (GPUs).

## Qué cambió
* **Ahorro de memoria en inferencia**: se optimizó la compactación de datos de salida (`logits`) en memoria sin crear duplicados innecesarios y se transfieren tokens a la GPU sin bloquear el proceso principal.
* **Alineación con entrenamiento (MoE)**: las funciones matemáticas de activación (`SwiGLU`) en inferencia ahora dan exactamente el mismo resultado a nivel de bits que en el entrenamiento.
* **Nuevo núcleo rápido de conversión numérica**: se añadió `fused_float_upcast` (usando Triton) para transformar bloques de datos de formato ligero (`BF16`/`FP16`) a alta precisión (`FP32`) con mayor velocidad.
* **Correcciones en puntos de control (checkpoints)**: 
  * Se corrigió la numeración global de capas al usar paralelismo por etapas (`pipeline parallelism`), evitando que una etapa sobreescriba los datos de otra al guardar.
  * Se mejoró la restauración del generador de números aleatorios (`RNG`) por tarjeta y la integración con la librería `ModelOpt`.
* **Mejoras en el optimizador**: cálculo más rápido de gradientes agrupados usando librerías de Transformer Engine y soporte para parámetros compartidos.

## Cosas útiles
* Contiene ejemplos de núcleos Triton para conversiones de datos de alto rendimiento (`upcast_storage_range_to_fp32` en `megatron/core/fusions/fused_float_upcast.py`).
* Capas personalizadas en PyTorch como `LinearForLastLayer` en `megatron/bridge/models/common/layers.py`.

## Avisos
* **Requisitos extremos**: pensado para clústeres de servidores con tarjetas NVIDIA potentes (Ampere, Hopper, Blackwell); muchas funciones exigen librerías como CUDA, Triton y Transformer Engine.
* **Complejidad y costos**: no es una herramienta para correr en computadoras comunes ni para presupuestos bajos. Requiere infraestructura especializada.
* **Licencia**: Apache-2.0 (código abierto comercial y personal).

## ¿Sirve para sus proyectos?
**No.** 
Para crear aplicaciones web, automatizaciones o herramientas con modelos propios pequeños e interfaces de programación (APIs) gratuitas, este proyecto es excesivamente complejo y pesado. Está diseñado exclusivamente para infraestructura industrial de cómputo distribuido. Para sus objetivos es mejor usar librerías más accesibles y ligeras como Ollama, llama.cpp, vLLM o conectarse a proveedores de API externos.
