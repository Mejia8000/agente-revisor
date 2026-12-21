# NVIDIA/cudf

_Se revisaron los cambios: 1 commits, 49 archivos._

EN UNA LÍNEA: NVIDIA agregó a cuDF soporte para reducciones definidas por el usuario en GPU y cambió cómo se pasan los índices de fila en transformaciones y uniones.
UTILIDAD: baja
## Qué es
Hechos:
- cuDF es una librería de NVIDIA para trabajar con tablas (DataFrames) en GPU. Tiene 9836 estrellas en el repositorio.
- El cambio se titula "LTO Reduce 2: Add Scalar Reductions" y viene en un commit.
- Agrega la función cudf::reduce para hacer operaciones de reducción (sumar, contar, promediar, etc.) escritas por el usuario y ejecutadas en la GPU.
- Agrega los tipos row_index, left_row_index y right_row_index para enviar el número de fila a funciones definidas por el usuario.
- Cambia transform_input para que acepte columnas, escalares, datos de usuario o índices de fila mediante un tipo común llamado udf_input.
- Quita el campo bool indexed de transform_udf.
- El código principal está en C++ y usa CUDA, NVRTC y JIT (compilación en tiempo de ejecución).
- Los archivos nuevos llevan encabezado con licencia Apache-2.0.

Suposiciones:
- Este cambio ya está disponible en una versión estable para descargar (sin confirmar).
- El código es más rápido que hacer lo mismo en CPU (sin confirmar).

## Qué cambió
Hechos:
- Se agregaron archivos: cpp/src/reductions/jit/reduce_kernel.cu, reduce_kernel.cuh, reduce.cu, cpp/tests/reductions/reduce_lto.cpp, cpp/tests/reductions/udfs/udf.cu.
- Se agregó cpp/include/cudf/udf_input.hpp y cpp/include/cudf/detail/layout.hpp.
- Se modificó cpp/include/cudf/reduction.hpp para añadir reduce_udf y la función reduce.
- Se modificó cpp/include/cudf/transform.hpp: transform_input ahora es udf_input; se eliminó la definición previa.
- Se modificó cpp/include/cudf/types.hpp: se añadieron row_index, left_row_index, right_row_index.
- Se modificó cpp/include/cudf/udf.hpp: se eliminó el campo bool indexed de transform_udf.
- Se modificó cpp/include/cudf/join/join.hpp: documentación sobre índices de fila en uniones.
- Se modificaron archivos de JIT (caché, helpers, reflexión, kernels) para aceptar los nuevos tipos de entrada y eliminar el parámetro indexed.
- Se modificaron enlaces de Java y Python para aceptar RowIndex y eliminar indexed.
- Se agregaron pruebas para transform con índice de fila, unión con índices izquierdo/derecho y reducciones con estado amplio, strings, datos de usuario y filtros.

Suposiciones:
- Todos los archivos modificados pertenecen al mismo commit (sin confirmar).
- Los cambios de Java y Python están completamente probados con el nuevo C++ (sin confirmar).

## Cosas útiles
(modelos, APIs o herramientas gratis, ejemplos de código que se puedan reutilizar)
Hechos:
- Función cudf::reduce con parámetros: udf, inputs, state_types, outputs, filter_inputs, stream y mr.
- Estructura reduce_udf con símbolos para init, update, merge, finalize y opcionalmente filter.
- Ejemplos de código C++ modificados en cpp/examples/string_transforms/format_phone_jit.cpp y localize_phone_jit.cpp.
- Pruebas de reducción en cpp/tests/reductions/reduce_lto.cpp que muestran suma, conteo, promedio, manejo de nulos, strings, datos de usuario y filtros.
- Archivo de funciones de usuario para pruebas en cpp/tests/reductions/udfs/udf.cu.
- Soporte para índice de fila en transformaciones (row_index) y para uniones (left_row_index, right_row_index).
- Licencia Apache-2.0, que permite uso, modificación y distribución gratuitos.

Suposiciones:
- Los ejemplos se pueden copiar a un proyecto propio sin cambios importantes (sin confirmar).

## Avisos
(requisitos, licencia, costos, límites, riesgos)
Hechos:
- El código usa CUDA, NVRTC y kernels de dispositivo, por lo que está hecho para GPU NVIDIA.
- El núcleo está en C++; no es una herramienta lista para usar desde Python o Java sin los bindings correspondientes.
- La función reduce lanza excepciones std::invalid_argument y cudf::evaluation_error si hay errores de entrada o de callback.
- Los callbacks de reducción deben ser asociativos y conmutativos, porque las filas y los estados parciales se combinan en orden no definido.
- Con null_aware::YES los valores se pasan como cuda::std::optional<T>; con NO se omiten las filas con nulos y la salida no tiene máscara de nulos.
- El estado y los tipos de salida deben ser de ancho fijo o strings.
- En uniones no se soporta row_index, solo left_row_index y right_row_index.
- No se mencionan costos de suscripción ni pagos en el material.

Suposiciones:
- La licencia Apache-2.0 permite uso comercial sin restricciones adicionales (sin confirmar).
- No hay costos ocultos de NVIDIA (sin confirmar).

## ¿Sirve para sus proyectos?
(sus proyectos: proyectos personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones). Di sí o no y por qué.
No.
Por qué: Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. cuDF es una librería de bajo nivel en C++ para procesar datos en GPU NVIDIA. No es un modelo de IA, ni un conector a APIs de IA, ni una herramienta típica para apps web. Solo sería útil si necesita procesar tablas muy grandes en una GPU NVIDIA antes de alimentar un modelo de IA y sabe compilar código C++ con CUDA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
