# NVIDIA/cutlass

_Se revisaron los cambios: 4 commits, 100 archivos._

EN UNA LÍNEA: CUTLASS 4.9.0 es una herramienta de NVIDIA para crear programas rápidos de álgebra lineal en tarjetas gráficas NVIDIA, especialmente multiplicación de matrices.

UTILIDAD: baja

## Qué es
Hechos:
- CUTLASS es una colección de plantillas de CUDA y herramientas de Python para álgebra lineal de alto rendimiento (descripción del repositorio).
- Se usa principalmente para multiplicar matrices (GEMM) en tarjetas gráficas NVIDIA.
- La versión revisada es la 4.9.0.
- Tiene 10,804 estrellas en GitHub.
- Incluye ejemplos de código, documentación y un programa gratuito para medir rendimiento llamado cutlass_profiler.
- La mayoría del código tiene licencia BSD-3-Clause; algunos archivos usan la licencia de usuario final de NVIDIA y una carpeta de ejemplos usa licencias CC-BY-4.0 y Apache-2.0.

Suposición: ninguna.

## Qué cambió
Hechos:
- Ahora soporta Windows en procesadores ARM64.
- Agregó soporte para la arquitectura Rubin de NVIDIA, enfocada en kernels de baja latencia y mejor rendimiento en formato FP6.
- Agregó soporte para cargar datos con TMA y reportar si son válidos, y para dispersión estructurada 2:4 en multiplicación de matrices FP4.
- Agregó soporte experimental para un tipo de enlace llamado LTOIR en CuTeDSL, solo en Linux y en versiones específicas del paquete; no funciona en Windows.
- Agregó un ejemplo nuevo de multiplicación de matrices persistente para la arquitectura Rubin.
- Agregó un ejemplo nuevo de sincronización entre un programa que produce datos y otro que los consume, usando reporte de validez de TMA.
- Ahora se puede compilar sin tener una tarjeta gráfica conectada, usando datos falsos.
- La función gelu ahora coincide con la de PyTorch.
- Las reducciones de EFC ahora guardan el resultado en un formato de 32 bits.
- Se actualizó la lista de programas con los que se probó la versión (FlashAttention, PyTorch, TensorRT-LLM, vLLM, entre otros).

Suposición: algunas fechas del documento dicen diciembre de 2026, lo que parece futuro; no se pudo confirmar si es un error (sin confirmar).

## Cosas útiles
Hechos:
- Ejemplo de código Python para multiplicación de matrices persistente en Rubin: `examples/python/CuTeDSL/cute_ext/rubin/dense_gemm_persistent.py`.
- Ejemplo de código Python para sincronización productor-consumidor: `examples/python/CuTeDSL/cute_ext/rubin/dense_gemm_persistent_data_driven.py`.
- cutlass_profiler: programa gratuito para probar, verificar y medir kernels de CUTLASS en Python.
- Guía nueva de configuración de fusión de epílogo (EFC) en la documentación.
- Tipos de números soportados: varios formatos de coma flotante de 8, 16 y 32 bits, incluido FP4.
- Ejemplos de fusión de epílogo en la carpeta de ejemplos de Blackwell.

Suposición: se puede usar y modificar el código de los ejemplos sin pagar (sin confirmar, aunque la licencia BSD-3 lo sugiere para la mayor parte del repositorio).

## Avisos
Hechos:
- Se necesita una tarjeta gráfica NVIDIA compatible (arquitecturas como Blackwell o Rubin).
- Algunos ejemplos requieren arquitecturas muy nuevas que quizá no estén disponibles en computadoras comunes.
- El enlace experimental LTOIR no funciona en Windows.
- Algunas funciones antiguas están marcadas para eliminar en versiones futuras (a partir de la 4.14 en muchos casos).
- Es código de bajo nivel para tarjetas gráficas, no para páginas web ni automatizaciones comunes.
- La licencia principal es BSD-3-Clause, pero hay excepciones con la licencia de usuario final de NVIDIA.

Suposición: no se mencionan costos de uso, pero se debe revisar la licencia de NVIDIA para ciertos archivos (sin confirmar).

## ¿Sirve para sus proyectos?
No.
Por qué: sus proyectos son personales con IA gratuita, conectores a APIs, modelos propios, páginas web y automatizaciones. CUTLASS es una biblioteca avanzada para escribir programas que corren directamente en la tarjeta gráfica NVIDIA, principalmente para multiplicar matrices. No sirve para conectores a APIs, páginas web ni automatizaciones generales. Solo le sería útil si programa sus propios modelos de IA y necesita optimizar la multiplicación de matrices a nivel de kernel en una GPU NVIDIA, lo cual no parece ser el caso de sus proyectos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
