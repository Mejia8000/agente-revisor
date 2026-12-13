# NVIDIA/cutlass

_Se revisaron los cambios: 2 commits, 13 archivos._

EN UNA LÍNEA: NVIDIA publicó ejemplos y una guía para crear epílogos personalizados en kernels rápidos de álgebra lineal en GPUs Blackwell con su herramienta cutlass.
UTILIDAD: baja

## Qué es
Hechos:
- cutlass es un repositorio de NVIDIA con plantillas CUDA y DSLs de Python para álgebra lineal de alto rendimiento. Tiene 10 830 estrellas.
- El material muestra dos cambios recientes: uno agrega un paquete llamado helpers/efc con ejemplos y una guía de usuario; el otro corrige un problema de reuso de memoria compartida en un ejemplo de canalización TMA.
- EFC significa Epilogue Fusion Configuration. Sirve para escribir una función de Python que defina qué hacer después de una multiplicación de matrices (epílogo) dentro del mismo kernel de GPU.
- Los ejemplos están en la carpeta examples/python/CuTeDSL/cute/blackwell/efc/ y apuntan a la arquitectura Blackwell (SM100) de NVIDIA.
- Los archivos nuevos incluyen ejemplos de epílogos con activaciones, transmisión de datos (broadcast), reducción escalar y pruebas sintéticas.
- La licencia de los archivos nuevos es BSD-3-Clause.

Suposiciones (sin confirmar):
- Que el paquete helpers/efc funcione completo fuera de los ejemplos mostrados.
- Que los cambios no rompan otros proyectos que usaran los archivos eliminados common_efc.py y common_dense_gemm_efc.py.

## Qué cambió
Hechos:
- Se agregó la carpeta helpers/efc con el núcleo del framework EFC y operaciones de GEMM densa para arquitectura sm100 (Blackwell) y sm107 (Rubin, mencionada en la documentación).
- Se agregaron ejemplos: custom_epilogue_dense_gemm.py, activation_custom_epilogue_dense_gemm.py, broadcast_custom_epilogue_dense_gemm.py, scalar_reduction_dense_gemm.py, synthetic_custom_epilogue_dense_gemm.py y un README.
- Se eliminaron los archivos comunes common_efc.py y common_dense_gemm_efc.py; su contenido parece haberse movido a helpers/efc.
- Los ejemplos ahora importan desde helpers.efc en lugar de archivos locales comunes.
- Se agregaron parámetros como warmup_iterations, iterations, skip_ref_check, use_cold_l2, swizzle_size y raster_along en varios ejemplos.
- Se cambió la fórmula de un ejemplo de epílogo: antes era Aux = alpha * acumulador + beta * C + sesgo; ahora es Aux = (alpha * escala_a * escala_b) * acumulador + (beta * escala_c) * C + sesgo.
- Se corrigió una condición de carrera (race) en el ejemplo tma_pipeline_single_warp.py: se movió una barrera de CTA para que ocurra después de escribir a memoria global, no antes de leer memoria compartida.
- La documentación cambió la instalación: ahora se sugiere agregar la carpeta de ejemplos a PYTHONPATH y se menciona que solo se necesita nvidia-cutlass-dsl.

Suposiciones (sin confirmar):
- Que la arquitectura Rubin (sm107) ya esté disponible o sea solo planeada.
- Que el ejemplo de corrección de carrera elimine por completo el problema en todos los casos de uso.

## Cosas útiles
- Código de ejemplo gratuito y reutilizable para kernels de GEMM con epílogos personalizados en Python (CuTe DSL).
- Funciones de activación integradas: identity, relu, leaky_relu, tanh, sigmoid, silu, hardswish, gelu.
- Ejemplo de reducción escalar atómica (sum_sq += sum(acc * acc)) entre bloques de GPU.
- Ejemplo de transmisión de datos (broadcast) y lectura-escritura del mismo tensor en el epílogo.
- Guía de usuario en media/docs/pythonDSL/guides/epilogue_fusion_configuration.rst.
- Licencia BSD-3-Clause (permisiva y gratuita).

## Avisos
- Requisitos: GPU NVIDIA (los ejemplos de GEMM apuntan específicamente a Blackwell SM100), CUDA, PyTorch y la librería cutlass/nvidia-cutlass-dsl.
- No está pensado para ejecutar en CPU común ni en GPUs de otras marcas sin cambios.
- Límites de los ejemplos: alineación de 16 bytes en dimensiones contiguas, tipos de datos específicos (fp16, bf16, tf32, int8, uint8, fp8), tamaño de cluster máximo 16 y reglas para el tamaño del tile MMA.
- Es código de bajo nivel: requiere entender memoria compartida, registros, tensor memory y programación de GPU.
- Los archivos eliminados (common_efc.py, common_dense_gemm_efc.py) podrían afectar a quien los usara directamente (sin confirmar alcance).

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. Este material es para escribir kernels de GPU de bajo nivel con NVIDIA CUDA, no para conectar APIs, crear apps web ni hacer automatizaciones típicas. Solo sería útil si usted programa sus propios kernels de CUDA y necesita optimizar multiplicaciones de matrices en GPUs NVIDIA Blackwell.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
