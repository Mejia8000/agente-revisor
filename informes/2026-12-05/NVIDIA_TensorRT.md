# NVIDIA/TensorRT

_Se revisaron los cambios: 7 commits, 12 archivos._

EN UNA LÍNEA: Correcciones técnicas en herramientas de NVIDIA para depurar y editar modelos de inteligencia artificial en formato ONNX.
UTILIDAD: Baja

## Qué es
Es un conjunto de herramientas de código abierto que forman parte de NVIDIA TensorRT. El proyecto completo sirve para acelerar la velocidad con la que funcionan los modelos de inteligencia artificial dentro de tarjetas gráficas (GPU) de NVIDIA. Este repositorio incluye utilidades como *Polygraphy* (para probar y comparar que los modelos den las respuestas correctas) y *onnx-graphsurgeon* (para modificar internamente la estructura de archivos de modelos ONNX).

## Qué cambió
Los últimos cambios son correcciones de errores puntuales:
* **Soporte para modelos de más de 2 GiB:** Se corrigió un error que impedía guardar modelos ONNX con datos o pesos mayores a 2 gigabytes.
* **Solución a cuelgues por recursión:** Se arregló un fallo (`RecursionError`) al ordenar funciones y subestructuras (como condiciones o bucles) dentro de un modelo.
* **Cálculos matemáticos más estables:** En la herramienta de comparación, se evita que los números muy grandes o diminutos rompan el cálculo de similitud de coseno (evitando resultados erróneos o valores `NaN`).
* **Generación de datos en PyTorch:** Ahora el límite de valores (`--val-range`) se aplica correctamente a números decimales generados con PyTorch.
* **Corrección en optimizaciones de tipo de dato:** Se arregló un problema que desconectaba partes del modelo al intentar simplificar cambios de formato numérico (*Casts*).
* **Conservación de datos del autor:** Al exportar o copiar modelos, ahora se guardan correctamente el nombre y la versión de la herramienta que los creó.
* **Fallo al unir resultados:** Se corrigió un error de código (`TypeError`) al combinar archivos de pruebas de rendimiento previos.

## Cosas útiles
* **Herramienta `onnx-graphsurgeon`:** Es gratuita y permite abrir, cortar o modificar modelos en formato `.onnx` mediante código en Python.
* **Truco matemático reutilizable:** En el archivo `compare.py`, se incluye una función corta para normalizar listas de números dividiendo entre el valor máximo, lo que evita que las multiplicaciones se desborden al calcular similitud de coseno.

## Avisos
* **Requisitos:** El motor principal de TensorRT requiere obligatoriamente una computadora con tarjeta gráfica NVIDIA (sin confirmar si todas las pequeñas herramientas de Python se pueden usar al 100% solo con procesador normal / CPU).
* **Licencia y Costos:** Estas herramientas son gratuitas y de código abierto (licencia Apache 2.0).
* **Nivel técnico:** Requiere conocimientos avanzados sobre la estructura interna de redes neuronales y formatos binarios (ONNX, Protobuf).

## ¿Sirve para sus proyectos?
**No.**
Para crear automatizaciones, páginas web o aplicaciones conectadas a APIs de IA externas (como OpenAI u otras gratuitas), no necesitas optimizar modelos a tan bajo nivel. Solo tendría utilidad si decides alojar y ejecutar modelos propios y muy pesados directamente en tus propios servidores con tarjetas NVIDIA, y necesitaras reparar a mano los archivos del modelo o reducir su tiempo de respuesta. Para el uso cotidiano que buscas, añade demasiada complejidad técnica sin aportar ventajas prácticas.
