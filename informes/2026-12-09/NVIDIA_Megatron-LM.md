# NVIDIA/Megatron-LM

_Se revisaron los cambios: 6 commits, 27 archivos._

EN UNA LÍNEA: NVIDIA actualizó Megatron-LM con redondeo estocástico para parámetros BF16, mejoras en el entrenamiento distribuido FSDP v2 y soporte para LLaVA con normalización configurable.
UTILIDAD: baja
## Qué es
Megatron-LM es un repositorio de NVIDIA para investigar el entrenamiento de modelos transformer a gran escala. Tiene 18,659 estrellas en GitHub. (Hecho)
Es una biblioteca de código para entrenar modelos de lenguaje grandes en muchas GPUs, no una aplicación lista para usar. (Hecho, según la descripción y el código)
## Qué cambió
- Se agregó una opción de redondeo llamado "stochastic" al copiar parámetros principales (FP32) a parámetros del modelo (BF16) después de cada paso del optimizador. Se agregaron los argumentos `--main-params-rounding` y `--main-params-rounding-seed`. (Hecho)
- Se creó el archivo `megatron/core/optimizer/rounding.py` con la lógica de redondeo estocástico. (Hecho)
- Se actualizó la especificación del decodero LLaVA para aceptar `qk_layernorm` y `normalization` (por ejemplo, RMSNorm). (Hecho)
- Se modificó el sistema de entrenamiento distribuido FSDP v2 para registrar el orden de ejecución entre llamadas hacia atrás en tuberías (pipeline). (Hecho)
- Se agregó `mypy` a las herramientas de revisión de código en `pyproject.toml` y en los scripts de formato automático. (Hecho)
- Se limpiaron importaciones no usadas de ModelOpt en el guardado de puntos de control. (Hecho)
- Se hicieron cambios en los archivos de integración continua (CI) para que la generación de caché de pruebas sea opcional. (Hecho)

Suposiciones:
- El redondeo estocástico puede evitar que los pesos del modelo se queden sin cambios cuando las actualizaciones son muy pequeñas, útil en entrenamiento de RL con tasas de aprendizaje bajas. (sin confirmar)
- Los cambios en FSDP v2 mejoran la estabilidad o el rendimiento en entrenamientos con múltiples etapas de tubería. (sin confirmar)
- El código nuevo funciona correctamente en todos los casos, porque los tests incluidos solo muestran el código de las pruebas, no que hayan pasado. (sin confirmar)

## Cosas útiles
- Código de ejemplo para redondeo estocástico FP32 a BF16 en `megatron/core/optimizer/rounding.py`. (Hecho)
- Pruebas unitarias reutilizables en `tests/unit_tests/optimizer/test_stochastic_rounding.py` y `tests/unit_tests/models/test_llava_spec.py`. (Hecho)
- Especificación de modelo LLaVA actualizada en `megatron/core/models/multimodal/llava_spec.py`. (Hecho)
- Todo es de código abierto y gratuito para descargar y usar. (Hecho, por ser repositorio público de GitHub)

## Avisos
- Requiere conocimientos avanzados de entrenamiento distribuido, GPUs NVIDIA y PyTorch. (Hecho, por la naturaleza del código)
- El redondeo estocástico solo funciona con el optimizador distribuido, entrenamiento BF16, y no es compatible con Megatron FSDP, parámetros FP8/FP4, ni con el optimizador consciente de precisión sin descarga de CPU. (Hecho, según las validaciones en el código)
- Cambia los números del entrenamiento y añade ruido de hasta una unidad BF16 a los pesos del modelo. (Hecho, según la documentación en el código)
- Es software de investigación en curso, no necesariamente listo para producción. (Hecho, según la descripción del repositorio)
- No se menciona costo en el material revisado. Usarlo requiere hardware de GPU, que suele ser costoso. (sin confirmar)
- No se menciona la licencia en el material revisado. (sin confirmar)

## ¿Sirve para sus proyectos?
No. Megatron-LM está diseñado para entrenar modelos transformer grandes en clusters de GPUs, no para proyectos personales con IA gratis, conectores a APIs, apps web o automatizaciones simples. No ofrece conectores a APIs listas para usar ni herramientas para automatización web; es una biblioteca de entrenamiento de bajo nivel.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
