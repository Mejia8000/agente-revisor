# NVIDIA/Model-Optimizer

_Se leyeron 15,000 de 584,532 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: NVIDIA Model Optimizer es una biblioteca gratuita de NVIDIA que comprime y acelera modelos de IA para que funcionen más rápido en tarjetas gráficas.

UTILIDAD: media

## Qué es
Hechos (según el material):
- Es una biblioteca de código abierto de NVIDIA con licencia Apache 2.0.
- Incluye técnicas para optimizar modelos de IA: cuantización, distilación, poda, búsqueda de arquitectura neuronal, decodificación especulativa y dispersión.
- Acepta modelos de Hugging Face, PyTorch y ONNX.
- Exporta modelos listos para TensorRT-LLM, TensorRT, vLLM y SGLang.
- Se instala con el comando `pip install nvidia-modelopt[all]`.
- Requiere Python entre 3.11 y 3.14, y PyTorch.

Suposiciones (sin confirmar):
- Ninguna en esta sección.

## Qué hay nuevo
Hechos (según las noticias del README):
- Se agregó soporte para NVFP4, un formato de compresión de 4 bits de NVIDIA.
- Ya hay modelos cuantizados listos para descargar en Hugging Face (por ejemplo, Nemotron, DeepSeek-R1 y Llama).
- Se publicó información sobre decodificación especulativa y entrenamiento consciente de cuantización.
- La biblioteca cambió su nombre de "NVIDIA TensorRT Model Optimizer" a "NVIDIA Model Optimizer".
- Está disponible como código abierto desde enero de 2025.

Suposiciones (sin confirmar):
- Que las fechas de 2026 que aparecen en el material son reales o futuras; esto no se puede verificar solo con este texto.

## Cosas útiles
Hechos:
- Ejemplos de código gratuito para copiar y reutilizar en carpetas como `examples/hf_ptq`, `examples/llm_qat`, `examples/llm_distill`, `examples/speculative_decoding` y `examples/pruning`.
- Scripts para cuantizar modelos (`hf_ptq.py`), entrenar con cuantización (`train.py`, `quantize.py`) y exportar modelos (`export.py`).
- Modelos ya optimizados listos para usar en la colección de NVIDIA en Hugging Face.
- Documentación en línea y una hoja de ruta pública.

Suposiciones (sin confirmar):
- Que los ejemplos funcionan en cualquier computadora sin cambios; muchos requieren tarjeta gráfica y librerías específicas.

## Avisos
Hechos:
- Se necesita una tarjeta gráfica (GPU) para usar los modelos optimizados en inferencia, según el código de ejemplo.
- Se requiere Python 3.11 a 3.14 y PyTorch 2.10 a 2.15.
- La biblioteca está en versión anterior a 1.0, por lo que sus comandos y APIs pueden cambiar.
- El paquete llamado "experimental" tiene APIs inestables y no se recomienda para uso serio.
- Al instalar con pip se descargan programas de otros creadores; hay que revisar sus licencias antes de usarlos.
- Algunos ejemplos piden aceptar condiciones en Hugging Face o usar `torchrun` para varias tarjetas gráficas.
- No se indica un costo directo por usar la biblioteca, pero se necesita hardware GPU y posiblemente servicios en la nube.

Suposiciones (sin confirmar):
- Que seguirá siendo gratuita para siempre; hoy es open source bajo licencia Apache 2.0.

## ¿Sirve para sus proyectos?
Sí, con condiciones. Sirve para proyectos personales con IA gratis y para modelos propios si usted tiene una tarjeta gráfica y sabe programar en Python, porque la biblioteca acepta modelos de Hugging Face, PyTorch y ONNX y es gratuita. No se confirma que sirva directamente para apps web o conectores a APIs, porque el material no muestra ejemplos de integración con páginas web ni con APIs REST; eso requeriría trabajo adicional.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
