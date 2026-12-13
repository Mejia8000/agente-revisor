# NVIDIA/cudf

_Se revisaron los cambios: 156 commits, 300 archivos._

EN UNA LÍNEA: Biblioteca de NVIDIA para manipular tablas de datos aceleradas por tarjeta gráfica (GPU) en C++, Python y Java.

UTILIDAD: Baja

## Qué es
cuDF es una herramienta de código abierto de NVIDIA diseñada para procesar millones de filas de datos rápidamente. Funciona de manera similar a bibliotecas populares como Pandas o Polars en Python, pero traslada todo el trabajo pesado a la tarjeta gráfica (GPU) mediante la tecnología CUDA para acelerar cálculos y consultas analíticas.

## Qué cambió
- **Manejo de memoria en GPU:** Se actualizaron estructuras internas pasando de vectores antiguos (`rmm::device_uvector`) a búferes estándar de CUDA (`cuda::device_buffer`), optimizando cómo se reserva la memoria temporal en cruces de tablas (*joins*), búsquedas y filtros.
- **División de números decimales:** Se agregó la función `divide_decimal`, que permite dividir columnas de números decimales de punto fijo con reglas de redondeo específicas y soporte para cálculos intermedios de alta precisión (hasta 256 bits).
- **Control para valores "no numéricos" (NaN):** Se introdujo una opción (`nan_semantics`) para elegir si los valores `NaN` se comparan como indeterminados (estándar tradicional) o si se consideran iguales entre sí y mayores a cualquier número.
- **Mejoras en lectura de archivos (Parquet, ORC, JSON):** Ahora Parquet decodifica únicamente las filas necesarias en lugar de páginas completas, se corrigieron fallos al filtrar archivos ORC y se afinó el uso de memoria temporal en lectores de datos.
- **Rendimiento en texto:** La comparación interna de textos (`string_view::compare`) se aceleró comparando 4 bytes a la vez en la GPU.
- **Compatibilidad con Polars y Pandas:** Se agregaron mejoras para ejecutar Polars sobre GPU (`cudf-polars`), como soporte para medir el tamaño de listas (`arr.len`), mejores estrategias para rellenar vacíos (`fill_null`) y ajustes en el perfilado de Pandas.

## Cosas útiles
- **Acelerador de Pandas y Polars:** Permite ejecutar código existente de Pandas (`python -m cudf.pandas tu_script.py`) o Polars en una GPU sin reescribir la lógica de análisis.
- **Herramientas de bajo nivel:** Código en C++ y algoritmos CUDA reutilizables para desarrolladores que necesiten construir motores de consulta o procesar datos tabulares directamente en hardware NVIDIA.
- *Nota:* No ofrece modelos de lenguaje, ni conectores para APIs web, ni servicios en la nube gratuitos.

## Avisos
- **Requisitos de hardware:** Requiere obligatoriamente una computadora o servidor con tarjeta gráfica NVIDIA compatible con CUDA. No funciona con procesadores comunes (CPU) de forma eficiente ni con tarjetas gráficas de otras marcas (AMD, Intel, Apple).
- **Licencia:** Apache-2.0 (código abierto, gratuita y de uso comercial permitido).
- **Costos asociados:** Aunque la biblioteca no cuesta nada, alquilar o comprar servidores con tarjetas GPU suele ser costoso.
- **Límites:** Para volúmenes pequeños de datos (miles de filas), usar la GPU introduce una sobrecarga que resulta más lenta que usar bibliotecas estándar en CPU.

## ¿Sirve para sus proyectos?
**No.**
Sus proyectos consisten en aplicaciones web, automatizaciones y conectores a APIs de inteligencia artificial gratuitas o modelos ligeros. cuDF está diseñado para ingeniería y análisis masivo de datos (Big Data) en servidores con tarjetas NVIDIA dedicadas. Para crear páginas web, bots y flujos de automatización estándar, esta biblioteca añade una complejidad técnica y un requisito de hardware que no necesita.
