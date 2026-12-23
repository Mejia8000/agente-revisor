# NVIDIA/TensorRT

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: Corrección en un script de ejemplo para que los modelos en formato ONNX puedan procesar varios datos a la vez (lotes dinámicos) sin fallos de tamaño.

UTILIDAD: Baja

## Qué es
NVIDIA TensorRT es un conjunto de herramientas para acelerar la ejecución de modelos de inteligencia artificial en tarjetas gráficas NVIDIA. Dentro de sus herramientas incluye **ONNX-GraphSurgeon**, una utilidad para revisar y modificar la estructura de modelos en formato ONNX.

## Qué cambió
Se corrigió un error en un archivo de ejemplo (`modify.py`) que enseña cómo modificar un modelo para que acepte tamaños de lote variables (dinámicos):
- Antes solo cambiaba la dimensión de las entradas; ahora también actualiza las salidas para indicar que el tamaño es variable ("N").
- Se borra la información de tamaño fijo que tenían las capas intermedias y se vuelve a recalcular automáticamente con la herramienta de inferencia de formas de ONNX (`infer_shapes`).
- Se actualizó el archivo de lectura (`README.md`) del ejemplo y se añadió una prueba técnica para verificar que el modelo funcione con lotes de 1, 2 y 5 elementos.

## Cosas útiles
- **Código reutilizable:** Si tienes un modelo ONNX que falla al recibir más de un dato a la vez, el patrón de código añadido en el script sirve para solucionarlo:
  ```python
  # Poner entradas y salidas con tamaño dinámico "N"
  for tensor in graph.inputs + graph.outputs:
      tensor.shape[0] = "N"

  # Borrar tamaños fijos intermedios
  for tensor in graph.tensors().values():
      if isinstance(tensor, gs.Variable) and tensor not in graph.inputs + graph.outputs:
          tensor.shape = None

  # Recalcular formas y guardar
  model = onnx.shape_inference.infer_shapes(gs.export_onnx(graph))
  onnx.save(model, "dynamic.onnx")
  ```

## Avisos
- **Requisitos:** Requiere instalar en Python bibliotecas específicas como `onnx` y `onnx-graphsurgeon`.
- **Límites:** El cambio es únicamente un arreglo dentro de una carpeta de ejemplos didácticos; no cambia ni añade funciones al motor principal de TensorRT.
- **Hardware:** Aunque la prueba del ejemplo corre en procesador normal (CPU), el ecosistema general de TensorRT está diseñado para tarjetas gráficas de marca NVIDIA.

## ¿Sirve para sus proyectos?
**No.** 
Para crear automatizaciones, aplicaciones web o conectarse a APIs gratuitas de inteligencia artificial, este cambio no tiene utilidad práctica. Solo tendría sentido si conviertes y optimizas modelos locales propios en formato ONNX para que atiendan múltiples peticiones simultáneas en tus propios servidores.
