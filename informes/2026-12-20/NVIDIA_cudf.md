# NVIDIA/cudf

_Se revisaron los cambios: 123 commits, 300 archivos._

EN UNA LÍNEA: cuDF es una librería gratuita de NVIDIA para procesar tablas de datos en tarjetas gráficas GPU con CUDA.

UTILIDAD: media

## Qué es
- cuDF es una librería de DataFrame para GPU creada por NVIDIA.
- El repositorio público tiene 9834 estrellas.
- Se revisaron 123 cambios (commits) desde la última revisión.
- Está diseñada para correr en tarjetas NVIDIA con CUDA.
- Trabaja con librerías como Polars, Pandas y Dask.
- Los archivos muestran licencia Apache-2.0.
- sin confirmar: que la librería esté lista para usar sin instalar nada más.

## Qué cambió
- Se quitaron las librerías cudf_kafka y custreamz (código, pruebas y recetas de instalación).
- Se cambiaron los archivos de automatización de pruebas (CI/CD) de GitHub Actions.
- Se agregó un archivo nuevo llamado package-build.yaml para compilar paquetes.
- Se eliminaron scripts viejos de compilación (por ejemplo, build_cpp.sh y build_python.sh).
- Se agregaron scripts nuevos de compilación (por ejemplo, build_conda.sh y build_common.sh).
- Se mejoró el soporte para expresiones de Polars en cudf-polars.
- Se mejoró la lectura y escritura de archivos Parquet y ORC.
- Se corrigieron errores en agrupaciones (groupby), índices y filtros.
- Se agregaron pruebas de velocidad (benchmarks) para operaciones de grupo y búsqueda de texto similar (Jaccard).
- sin confirmar: que todos los cambios funcionen igual en todas las computadoras.

## Cosas útiles
- Librería cuDF de código abierto y sin costo de licencia.
- Integración cudf-polars para usar Polars con GPU.
- Integración cuDF-pandas para usar Pandas con GPU.
- Ejemplos de código en las carpetas cpp/examples y python/.
- Scripts para crear paquetes de instalación (conda y wheels).
- Pruebas de rendimiento (benchmarks) que se pueden reutilizar.
- sin confirmar: que los ejemplos funcionen sin cambios en otros proyectos.

## Avisos
- Requiere tarjeta gráfica NVIDIA con CUDA (no sirve solo con procesador CPU).
- Requiere instalar CUDA y otras herramientas de NVIDIA (RAPIDS, RMM).
- La librería no cuesta dinero, pero la tarjeta NVIDIA sí tiene costo (sin confirmar: cuánto cuesta).
- Ya no incluye soporte para Kafka ni custreamz.
- Algunos cambios son solo para desarrolladores que compilan el código.
- Riesgo: necesita conocimientos avanzados de GPU y C++ para usarla bien.
- Licencia: Apache-2.0 (sin confirmar: si permite todos los usos comerciales).

## ¿Sirve para sus proyectos?
No, o solo parcialmente.
- Proyectos personales con IA gratis: solo si ya tienen una GPU NVIDIA. Si no, no sirve porque necesita ese hardware específico.
- Apps web: puede servir si la aplicación procesa muchos datos en GPU y el servidor tiene tarjeta NVIDIA.
- Automatizaciones: puede servir si la automatización maneja muchas tablas de datos en GPU.
- No es una herramienta de IA lista para conectar a APIs gratuitas; es para procesar datos en GPU.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
