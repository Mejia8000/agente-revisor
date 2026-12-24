# NVIDIA/cutlass

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: Este cambio reorganiza un ejemplo de código de NVIDIA para multiplicar matrices muy rápido en tarjetas gráficas Rubin con Python y CUDA.

UTILIDAD: baja

## Qué es
- Cutlass es una colección de herramientas de NVIDIA para álgebra lineal de alto rendimiento en GPUs NVIDIA.
- El archivo modificado es un ejemplo en Python que prepara datos, lanza un núcleo de GPU y mide cuánto tarda en multiplicar matrices con factores de escala (blockscaled).
- El código menciona la arquitectura Rubin y el identificador sm107 de NVIDIA.
- El archivo nuevo helpers/cuda_utils.py sirve para consultar información del hardware CUDA sin crear tensores antes.

## Qué cambió
- Se dividió una función grande en varias funciones más pequeñas (preparar argumentos, compilar el núcleo, crear espacios de trabajo, verificar resultados y medir tiempo).
- Se agregó la función run_dynamic_standalone para probar tamaños de matriz sin una comprobación previa de forma fija.
- Se agregó el archivo nuevo helpers/cuda_utils.py con licencia BSD-3-Clause de NVIDIA.
- Se cambió la forma de obtener información del hardware: ahora usa get_hardware_info() del nuevo archivo helpers.

## Cosas útiles
- Ejemplo de código reutilizable en Python para lanzar kernels de GEMM en GPU NVIDIA con Cutlass y CuTeDSL.
- Funciones para medir rendimiento de multiplicación de matrices en GPU (benchmarking).
- Código para crear y organizar tensores en memoria de GPU con PyTorch.
- Licencia del archivo nuevo: BSD-3-Clause (permite uso, modificación y distribución con condiciones).

## Avisos
- Requiere una tarjeta gráfica NVIDIA con CUDA disponible (el código falla si no hay GPU).
- Requiere instalar PyTorch, Cutlass y librerías de NVIDIA (cuda.bindings.driver).
- Está escrito para una arquitectura específica llamada Rubin (sm107); si sirve en otras tarjetas está sin confirmar.
- Es código de ejemplo de bajo nivel, no una aplicación lista para usar.
- El código usa tipos de datos "emulados"; qué significa exactamente en este contexto está sin confirmar.
- No se mencionan costos, pero se necesita hardware NVIDIA.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Este ejemplo es para optimizar multiplicación de matrices directamente en tarjetas gráficas NVIDIA nuevas con CUDA y Cutlass, lo cual no encaja en apps web típicas ni en conectores a APIs. Solo sería útil si usted programa núcleos de GPU de bajo nivel para IA local con tarjetas NVIDIA Rubin.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
