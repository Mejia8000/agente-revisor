# NVIDIA/cudf

_Se revisaron los cambios: 27 commits, 92 archivos._

EN UNA LÍNEA: cuDF es una biblioteca gratuita de NVIDIA para manejar tablas de datos (DataFrames) en tarjetas gráficas GPU, con mejoras recientes en pruebas, compilación y compatibilidad con pandas 3.1.

UTILIDAD: media

## Qué es
- El repositorio NVIDIA/cudf contiene cuDF, una biblioteca para crear y manipular DataFrames (tablas de datos) en tarjetas gráficas GPU.
- Tiene 9844 estrellas en el repositorio.
- Incluye componentes como cudf-polars (Polars en GPU), cudf.pandas (compatibilidad con pandas), dask-cudf y libcudf.
- El código tiene licencia Apache-2.0 (se lee en los encabezados de varios archivos).
- Los cambios recientes se enfocan en pruebas de GPU, flujos de compilación automática (CI), soporte para pandas 3.1, funciones matemáticas como arctan2, manejo de fechas y zonas horarias, y búsquedas en índices.

## Qué cambió
- Se agregaron y actualizaron decenas de pruebas de GPU para cudf-polars.
- Se corrigieron errores al importar datos de Arrow en la GPU y al calcular quantiles.
- Se agregó soporte para la función polars.arctan2.
- Se mejoró la construcción de paquetes conda y wheels (archivos instalables) con caché de compilación (sccache).
- Se corrigió nlargest para que no coloque filas NaN antes de valores finitos.
- Se preservaron zonas horarias y precisión al importar y rellenar marcas de tiempo.
- Se adaptó el código para pandas 3.1 (advertencias, ejes compartidos, constructor de DataFrame).
- Se mejoró RangeIndex (búsqueda, toma de elementos, límites enteros).
- Se eliminaron pruebas de notebooks y trabajos duplicados de integración continua.
- Se agregó un archivo de prueba para renombrar índices (test_index_rename_alias.py).

## Cosas útiles
- cuDF: biblioteca gratuita de código abierto para DataFrames en GPU NVIDIA.
- cudf-polars: permite ejecutar consultas de Polars con aceleración de GPU.
- cudf.pandas: capa para ejecutar código de pandas en GPU.
- Ejemplos de código reutilizable en las carpetas de pruebas y scripts de CI (Python, Bash, YAML).
- APIs y funciones como from_arrow_device, quantile, RangeIndex.searchsorted y operaciones de groupby.

## Avisos
- Requisito principal: tarjeta gráfica NVIDIA con CUDA compatible; las operaciones principales no corren solo en CPU.
- El código es gratis (licencia Apache-2.0), pero el hardware NVIDIA puede tener costo (sin confirmar cuánto ni dónde conseguirlo).
- Algunas pruebas son lentas y se omiten en versiones específicas (sin confirmar si afecta a usuarios finales).
- La compatibilidad con pandas 3.1 está en curso y genera advertencias de deprecación en algunas operaciones.
- Cambios en flujos de compilación y prueba pueden afectar cómo se instalan o prueban las versiones nuevas (sin confirmar impacto en usuarios que no compilan desde código fuente).

## ¿Sirve para sus proyectos?
No, salvo que ya tengan una GPU NVIDIA con CUDA.
- El material no menciona inteligencia artificial, conectores a APIs ni modelos propios; cuDF se enfoca en tablas de datos, no en IA directamente.
- Para apps web y automatizaciones, solo sirve si el servidor o la máquina donde corren tiene GPU NVIDIA y CUDA instalados (sin confirmar si es fácil de configurar en servicios gratuitos típicos).
- Para proyectos personales gratuitos sin GPU NVIDIA, no es aplicable.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
