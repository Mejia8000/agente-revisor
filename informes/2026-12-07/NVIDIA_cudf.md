# NVIDIA/cudf

_Se revisaron los cambios: 1 commits, 4 archivos._

EN UNA LÍNEA: cuDF-polars ahora configura por defecto 16 hilos de kvikio para leer archivos Parquet locales en el backend MULTI_POLL.
UTILIDAD: media

## Qué es
Hechos:
- cuDF es una librería de NVIDIA para trabajar con tablas (DataFrames) en GPU.
- cudf-polars es el componente que conecta Polars con la GPU de NVIDIA.
- El repositorio NVIDIA/cudf tiene 9819 estrellas.
- El cambio pertenece a cudf-polars y afecta la lectura de archivos Parquet locales.

Suposiciones (sin confirmar): ninguna.

## Qué cambió
Hechos:
- Se modificaron varios archivos Python de cudf-polars (engine/core.py, engine/options.py, utils/config.py, entre otros).
- En el backend MULTI_POLL, el grupo de hilos de kvikio para I/O local ahora usa por defecto 16 hilos. Antes podía quedar sin valor definido y depender de la configuración interna de kvikio.
- En el backend EASY_THREADPOOL, el valor por defecto sigue siendo 256 hilos.
- Se agregó la opción kvikio_nthreads para definir manualmente la cantidad de hilos.
- Se pueden usar las variables de entorno CUDF_POLARS__EXECUTOR__KVIKIO_NTHREADS y KVIKIO_NTHREADS.
- Al crear el motor de streaming, se configura el grupo de hilos y esta operación espera a que terminen las operaciones de I/O en curso antes de continuar.
- Los tests automatizados se actualizaron para esperar el valor 16 por defecto en MULTI_POLL.

Suposiciones (sin confirmar):
- Que 16 hilos es una buena cantidad para mantener ocupado un disco NVMe local al leer Parquet.

## Cosas útiles
- Opción de configuración kvikio_nthreads al iniciar polars.GPUEngine con executor="streaming".
- Variables de entorno CUDF_POLARS__EXECUTOR__KVIKIO_NTHREADS y KVIKIO_NTHREADS para controlar los hilos sin cambiar el código.
- La lógica de resolución de hilos se puede reutilizar como referencia en proyectos que usen cudf-polars.
- El material no incluye ejemplos de código completos listos para copiar y pegar.

## Avisos
- Este cambio solo aplica si se usa cudf-polars con GPU de NVIDIA.
- Cambio de comportamiento: antes kvikio_nthreads podía ser None bajo MULTI_POLL; ahora siempre se resuelve a un número entero (16 por defecto).
- Crear el motor bloquea el proceso hasta que finalicen las operaciones de kvikio en curso, lo cual puede afectar a otro código que use kvikio al mismo tiempo.
- Los 256 hilos de EASY_THREADPOOL están pensados para almacenamiento en la nube; para archivos locales pueden ser demasiados.
- El material no menciona costos, licencia ni requisitos de hardware específicos más allá de lo implícito en cuDF.

## ¿Sirve para sus proyectos?
No, salvo que usen cudf-polars con Polars en GPU y lean archivos Parquet locales. Para proyectos personales con IA gratis, apps web y automatizaciones que no usen cuDF ni GPU de NVIDIA, este cambio no aplica.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
