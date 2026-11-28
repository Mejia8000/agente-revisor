# NVIDIA/warp

_Se leyeron 15,000 de 449,431 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: Warp es un framework de Python de NVIDIA que acelera simulaciones, robótica y machine learning usando la GPU.
UTILIDAD: media

## Qué es
- Framework de Python para ejecutar código rápido en CPU o GPU.
- Convierte funciones normales de Python en kernels que se compilan automáticamente (JIT).
- Incluye herramientas para física, geometría y optimización.
- Sus kernels son diferenciables y pueden usarse con PyTorch, JAX y Paddle.
- Tiene licencia Apache 2.0, por lo que es gratis para usar.

## Qué hay nuevo
- El material no menciona novedades específicas de una versión reciente.
- Se sabe que requiere Python 3.11 o más nuevo y que las versiones de PyPI usan CUDA Toolkit 13.4 por defecto (sin confirmar si esto es nuevo respecto a versiones anteriores).

## Cosas útiles
- Ejemplo de código para simular un millón de partículas con gravedad en unas 20 líneas.
- Tutoriales en cuadernos de Colab: introducción, modelo de Ising, solver de Navier-Stokes y simulaciones diferenciables.
- Ejemplos listos para usar en carpetas: física, geometría, optimización, tiles e interoperabilidad.
- Funciones para conectar con NumPy, JAX, PyTorch, Paddle y DLPack.
- Instalación gratuita con `pip install warp-lang`.

## Avisos
- Requiere Python 3.11 o más nuevo.
- Para aceleración CUDA se necesita una GPU NVIDIA Turing o más nueva y controlador R580-series o más reciente (sin confirmar si funciona en GPUs más viejas).
- En macOS solo funciona en CPU; no soporta aceleración Metal según el material.
- La instalación por defecto usa CUDA 13.4; para CUDA 12 hay que buscar ruedas especiales o compilar desde código fuente.
- Algunos ejemplos generan archivos USD que necesitan un visor compatible (sin confirmar qué visores son gratuitos).
- El proyecto descarga software adicional de terceros; hay que revisar sus licencias antes de usarlo, según el material.
- Está enfocado en simulación y computación científica, no en apps web ni conectores de IA prediseñados (sin confirmar si se puede adaptar para esos usos).

## ¿Sirve para sus proyectos?
No. El material muestra que Warp sirve para simulaciones físicas y machine learning con GPU, pero no menciona conectores a APIs de IA, modelos propios listos para usar, creación de apps web ni herramientas de automatización. Es gratis (licencia Apache 2.0), pero su enfoque es diferente a los proyectos que describen.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
