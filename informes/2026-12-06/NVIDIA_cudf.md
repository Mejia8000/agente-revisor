# NVIDIA/cudf

_Se revisaron los cambios: 97 commits, 300 archivos._

EN UNA LÍNEA: Librería para manipular tablas de datos a gran escala aprovechando la aceleración por tarjetas gráficas NVIDIA (GPU).

UTILIDAD: Baja

## Qué es
Es una herramienta de código abierto desarrollada por NVIDIA (dentro del proyecto RAPIDS). Funciona de forma similar a Pandas en Python, pero traslada todas las operaciones de datos tabulares a la memoria y procesadores de tarjetas gráficas (GPU) para obtener una velocidad de procesamiento mucho mayor.

## Qué cambió
- **Mejoras en formato Parquet:** Se añadió compatibilidad con el tipo lógico "FILE", se arreglaron problemas al leer páginas con valores vacíos (nulos) o cadenas de texto gigantes, y se incorporó control sobre el tamaño al que se recortan las estadísticas internas.
- **Cálculos matemáticos más estables:** Las operaciones de mínimo y máximo para números decimales ahora siguen de forma estricta el estándar IEEE 754-2019, garantizando resultados idénticos y predecibles cuando aparecen valores no numéricos (`NaN`) o ceros con signo (`-0.0` y `+0.0`).
- **Cruces de tablas (joins) más flexibles:** Se añadió soporte para optimizaciones de compilación (LTO) y paso de datos de usuario personalizados al filtrar cruces de datos en tiempo de ejecución (JIT).
- **Limpieza de funciones antiguas:** Se eliminaron utilidades obsoletas para manipular bits y tipos en C++.
- **Mantenimiento interno:** Se mejoraron los flujos de integración continua (CI) y automatizaciones de seguimiento de tareas en GitHub.

## Cosas útiles
- Implementaciones de algoritmos y operadores matemáticos optimizados para hardware GPU en C++ y CUDA (útil como referencia si diseñas motores de cómputo).
- *Sin confirmar:* No incluye modelos de IA preentrenados, ni servicios en la nube o APIs web gratuitas listas para conectar.

## Avisos
- **Requisitos de hardware estrictos:** Requiere obligatoriamente un ordenador o servidor con tarjeta gráfica NVIDIA compatible con CUDA.
- **Licencia:** Apache-2.0 (código abierto gratuito y de uso libre comercial).
- **Complejidad:** La instalación y compilación local es pesada y técnica; no está pensada para entornos de desarrollo web básicos ni equipos sin tarjeta gráfica dedicada.

## ¿Sirve para sus proyectos?
**No.**
Para crear aplicaciones web, automatizaciones habituales o conectores con APIs de inteligencia artificial gratuitas, cuDF no es la herramienta adecuada. Es un motor de cálculo numérico pesado diseñado exclusivamente para procesar millones de filas de datos en hardware NVIDIA avanzado, por lo que añadirlo a proyectos web o scripts ligeros complicaría el sistema sin aportar valor directo.
