# NVIDIA/Megatron-LM

_Se revisaron los cambios: 8 commits, 73 archivos._

EN UNA LÍNEA: NVIDIA actualizó Megatron-LM, su código para entrenar modelos de lenguaje grandes, con mejoras en la exportación de modelos, la inferencia con imágenes y videos, y el entrenamiento distribuido.

UTILIDAD: baja

## Qué es
- Es un repositorio de código de NVIDIA para investigar y entrenar modelos transformer a gran escala.
- Tiene 18,655 estrellas en su plataforma de alojamiento.
- Incluye código para entrenamiento, conversión de modelos de Hugging Face, inferencia con texto, imágenes y videos, y aprendizaje por refuerzo (RL).
- Un archivo menciona la licencia Apache-2.0.

## Qué cambió
Hechos:
- Se movió el script de comprobación de compatibilidad de API de `scripts/` a `tools/`.
- Se actualizó la ruta del script de recetas: ahora está en `examples/bridge/recipes/run_recipe.py`.
- Se mejoró la exportación de pesos a Safetensors: los rangos que no escriben ahora saltan cargas innecesarias de Hugging Face y los errores se comparten entre rangos para evitar que el programa se quede esperando.
- Se agregó soporte para caché de prefijos y afinidad de medios en inferencia con imágenes y videos: se calculan claves de contenido por imagen o video y se colapsan tokens repetidos de medios al hacer hash del prompt.
- Se reorganizó el código de wrappers de inferencia multimodal: se creó `MultimodalInferenceWrapperMixin` y se eliminó `utils.py`.
- En el entrenamiento con aprendizaje por refuerzo, ahora se conservan los tokens de relleno (PAD) muestrados durante el entrenamiento GRPO y se pasan las longitudes reales de las secuencias al empaquetado.
- Se agregaron muchas pruebas unitarias nuevas para exportación de modelos, inferencia multimodal, caché de prefijos y empaquetado de secuencias.

Suposición: estos cambios hacen que la exportación de modelos grandes sea más estable en varias GPUs (sin confirmar).
Suposición: los cambios de inferencia multimodal reducen el tiempo de respuesta al reusar cachés de imágenes y videos (sin confirmar).

## Cosas útiles
- Código para convertir modelos de Hugging Face a Megatron (`megatron/bridge`).
- Herramienta para verificar cambios en la API (`tools/check_api_backwards_compatibility.py`).
- Ejemplos de recetas de entrenamiento (`megatron/bridge/recipes`).
- Código para inferencia con modelos de lenguaje visual (VLM) y Nemotron Omni.
- Pruebas unitarias que sirven como referencia de cómo usar las APIs.

## Avisos
- Requiere conocimientos avanzados de entrenamiento distribuido y GPUs potentes.
- No es una herramienta ligera para apps web simples o conectores a APIs; está enfocado en entrenamiento a escala.
- Algunas rutas cambiaron (por ejemplo, `scripts/run_recipe.py` ahora está en `examples/bridge/recipes/run_recipe.py`), lo que puede romper scripts antiguos.
- Solo se ve una mención a la licencia Apache-2.0 en un archivo; no se confirma para todo el repositorio (sin confirmar).
- No hay mención de modelos gratuitos listos para usar; los modelos propios requieren infraestructura propia.

## ¿Sirve para sus proyectos?
No. Este repositorio está diseñado para entrenamiento de modelos muy grandes con múltiples GPUs, no para proyectos personales con IA gratis, conectores a APIs, modelos propios ligeros, apps web o automatizaciones sencillas. Solo sería útil si se quiere entrenar modelos propios a gran escala y se tiene el hardware necesario.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
