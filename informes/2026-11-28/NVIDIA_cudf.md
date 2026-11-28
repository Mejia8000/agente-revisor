# NVIDIA/cudf

_Se leyeron 15,000 de 1,081,691 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: Biblioteca de NVIDIA para manipular y procesar grandes tablas de datos a gran velocidad usando la tarjeta gráfica (GPU).

UTILIDAD: Baja

## Qué es
Es una herramienta pensada para acelerar el procesamiento de datos tabulares (filas y columnas). Permite hacer las mismas tareas que bibliotecas populares como *pandas* o *Polars* (leer archivos, filtrar, agrupar información), pero ejecutando los cálculos en tarjetas gráficas NVIDIA mediante CUDA, lo que permite trabajar con volúmenes de datos masivos mucho más rápido que con un procesador tradicional (CPU).

## Qué hay nuevo
Según los archivos del repositorio:
- Desarrollo activo con soporte para CUDA 12 y CUDA 13 sobre Python 3.12 o superior.
- Integración de módulos de transmisión y flujo de datos continuo (`cudf_streaming` y `libcudf_streaming`).
- Inclusión del componente `cudf-polars-quent` (un puente compilado con Rust para conectar con el motor de Polars).
- Preparación del entorno para futuras versiones numeradas como 27.2 en sus archivos de configuración y empaquetado.

## Cosas útiles
- **Acelerador automático para pandas (`cudf.pandas`):** Permite correr programas ya hechos en *pandas* directamente en la GPU sin reescribir el código, lanzándolos con el comando `python -m cudf.pandas tu_script.py` o con `%load_ext cudf.pandas` en libretas Jupyter.
- **Soporte en Polars:** Puedes pasar consultas perezosas (*lazy*) a la GPU agregando el parámetro `collect(engine="gpu")`.
- **Ejemplo básico de código para reutilizar:**
```python
import cudf

# Lee un archivo y realiza agrupaciones en la tarjeta gráfica
df = cudf.read_parquet("datos.parquet")
resultado = df.dropna().groupby(["A", "B"]).mean()
```
- **Herramienta libre y gratuita:** Es de código abierto y no cobra por su descarga o uso.

## Avisos
- **Requisitos de hardware estrictos:** Exige obligatoriamente tener instalada una tarjeta gráfica NVIDIA compatible con controladores y herramientas CUDA (versiones 12 o 13).
- **Sistema operativo y entorno:** Diseñado y empaquetado principalmente para sistemas Linux en procesadores x86_64 y ARM64, requiriendo versiones recientes de Python (>= 3.12).
- **Costos indirectos:** La biblioteca es gratuita, pero contar con hardware NVIDIA o alquilar servidores en la nube con GPU tiene un costo económico elevado.
- **Licencia:** Apache 2.0 (permite uso comercial, modificación y distribución).
- **Límites:** No está pensado para ejecutarse en computadoras o servidores comunes que solo dispongan de procesador estándar (CPU) sin tarjeta NVIDIA dedicada.

## ¿Sirve para sus proyectos?
**No.** 

Para crear conectores a APIs de inteligencia artificial, páginas web o automatizaciones habituales, no se requiere procesamiento masivo de datos en tarjeta gráfica. Para esas tareas, herramientas normales de CPU (como *pandas* común, *Polars* o el manejo nativo de listas y diccionarios de Python) son más que suficientes, consumen menos recursos y se pueden desplegar gratis en cualquier servidor. 

*Nota:* Solo tendría utilidad si en tus proyectos con modelos propios manejas archivos de datos con millones de filas y cuentas previamente con una tarjeta NVIDIA en tu equipo *(sin confirmar)*.
