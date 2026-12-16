# NVIDIA/TensorRT

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: Se corrigió un error en Polygraphy (herramienta de TensorRT) para evitar que considere iguales dos resultados cuando a uno le faltan datos.

UTILIDAD: baja

## Qué es
NVIDIA TensorRT es un conjunto de herramientas de código abierto diseñado para optimizar y acelerar la ejecución (inferencia) de modelos de inteligencia artificial en tarjetas gráficas (GPU) de la marca NVIDIA. Dentro de este proyecto se incluye Polygraphy, una herramienta auxiliar utilizada para probar, comparar y revisar modelos de IA.

## Qué cambió
Se solucionó un fallo en el sistema de comparación de Polygraphy:
- Antes, al comparar dos bloques de resultados (`RunResults` o `IterationResult`), la herramienta podía marcarlos como idénticos aunque a uno le faltaran salidas o componentes de ejecución.
- Ahora, el código comprueba la cantidad de elementos (`len(self) != len(other)`) para asegurar que dos resultados incompletos o distintos no se den por iguales.
- Se añadieron pruebas automáticas (`pytest`) para validar que se detecten componentes faltantes o cambios de orden.

## Cosas útiles
- El archivo de pruebas (`test_struct.py`) contiene ejemplos de pruebas unitarias en Python con `pytest` que muestran cómo validar la igualdad de objetos y el guardado/recuperado de datos JSON.
- No incluye nuevos modelos de IA, APIs gratuitas ni funciones nuevas para el usuario final.

## Avisos
- **Requisitos de hardware:** TensorRT requiere tarjetas gráficas de NVIDIA para su uso principal (sin confirmar compatibilidad con modelos antiguos).
- **Alcance del cambio:** Esta modificación solo afecta a quienes usan internamente Polygraphy para comparar ejecuciones de modelos.
- **Costos y límites:** El repositorio contiene código abierto, pero no ofrece servicios en la nube ni APIs listas para consumir por internet; requiere instalación y ejecución local.

## ¿Sirve para sus proyectos?
No. 
Por qué: El cambio es solo una corrección técnica menor en una herramienta interna de pruebas de TensorRT. Si tus proyectos consisten en conectar APIs gratuitas, crear páginas web o hacer automatizaciones, este ajuste no te aporta funciones útiles ni componentes que puedas integrar directamente. Solo sería relevante si estuvieras depurando y midiendo localmente modelos de IA propios sobre tarjetas NVIDIA con esta herramienta específica.
