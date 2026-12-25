# NVIDIA/warp

_Se revisaron los cambios: 92 commits, 300 archivos._

EN UNA LÍNEA: NVIDIA actualizó Warp, un framework de Python para simulación, robótica y aprendizaje automático acelerado por GPU, con nuevas herramientas de derivación, solvers lineales y mejoras en gráficos CUDA.

UTILIDAD: baja

## Qué es
- Warp es un framework de Python de NVIDIA para simulación acelerada por GPU, robótica y aprendizaje automático. (hecho)
- El repositorio público tiene 7495 estrellas. (hecho)
- La versión en desarrollo es 1.22.0.dev0. (hecho)

## Qué cambió
- Se eliminó el soporte para Python 3.10; ahora se requiere Python 3.11 o superior. (hecho)
- Se agregaron `wp.JetSpace()` y `wp.JetSpace2()` para calcular derivadas y matrices Hessiana en un solo pase hacia adelante (experimental). (hecho)
- Se agregó soporte experimental para cuTile, que permite llamar funciones de Warp desde kernels cuTile. (hecho)
- Se agregó `KrylovSolve`, un solver lineal que se prepara una vez y se reutiliza para varios lados derechos. (hecho)
- Se agregaron consultas de punto más cercano entre punto y triángulo, segmento y segmento, y segmento y triángulo. (hecho)
- Se agregó la función `tid_linear()` para obtener el índice lineal del hilo en el lanzamiento. (hecho)
- Se agregó `CaptureDependency` y las funciones `capture_get_dependencies()` y `capture_set_dependencies()` para gestionar dependencias en capturas de gráficos CUDA. (hecho)
- Se agregaron los decoradores `native_type` y `native_func` en `warp.experimental.build` para usar tipos y funciones C++ externos en kernels. (hecho)
- Se agregó ensamblado `"matrix_free"` en FEM para usar operadores lineales sin formar la matriz dispersa completa. (hecho)
- Se actualizó NanoVDB a la versión 32.11.0 (basado en OpenVDB 14.0.0). (hecho)
- Se mejoró el rendimiento de llamadas a funciones integradas desde Python, construcción de vectores y matrices, y operaciones en CPU. (hecho)
- Se corrigieron errores en gradientes, capturas de gráficos, mallas, volúmenes y matrices dispersas. (hecho)
- Los flujos de integración continua (CI) ahora usan `uv run --no-build` y se agregó un flujo de pruebas para Windows ARM64 con GPU GB300. (hecho)

## Cosas útiles
- Ejemplos de código reutilizables en `warp/examples/` para kernels, lanzamientos y arreglos. (hecho)
- Documentación pública en `https://nvidia.github.io/warp/`. (hecho)
- Instalación gratuita desde PyPI con `pip install warp-lang`. (hecho)
- Dependencias opcionales para ejemplos con `pip install "warp-lang[examples]"`. (hecho)
- Ejemplos de optimización, FEM, geometría y programación GPU basada en tiles. (hecho)

## Avisos
- La aceleración principal requiere GPU NVIDIA y CUDA; hay soporte limitado para CPU. (hecho)
- Se requiere Python 3.11 o superior; Python 3.10 ya no es compatible. (hecho)
- Varias funciones están marcadas como experimentales y pueden cambiar sin aviso formal (por ejemplo, `wp.JetSpace`, cuTile, API Capture, tipos nativos). (hecho)
- Cambios rotundos: en captura de gráficos de CPU no se pueden construir ciertas mallas, volúmenes o BVH durante la captura; NumPy lee vectores float16/bfloat16 como valores numéricos en Python 3.12+. (hecho)
- Licencia: Warp usa Apache-2.0, pero incluye componentes de NVIDIA CUDA Toolkit y código de terceros con sus propias licencias. (hecho)
- No hay costo de licencia por usar Warp, pero se necesita hardware NVIDIA para usar la aceleración por GPU. (sin confirmar)

## ¿Sirve para sus proyectos?
No. Warp está enfocado en simulación física, robótica y computación GPU con NVIDIA CUDA. No es una librería general para apps web, conectores a APIs o automatizaciones simples. Sus proyectos (IA personal gratis, conectores a APIs, modelos propios, apps web y automatizaciones) no encajan con el propósito principal de Warp, además de que requiere GPU NVIDIA para su uso principal.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
