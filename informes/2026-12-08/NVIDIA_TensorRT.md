# NVIDIA/TensorRT

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: NVIDIA corrigió un error en Polygraphy, parte de TensorRT, al rellenar tensores de PyTorch en el lado equivocado.

UTILIDAD: baja

## Qué es
Hechos:
- TensorRT es un kit de herramientas de NVIDIA para usar modelos de aprendizaje profundo rápido en tarjetas gráficas NVIDIA.
- Este repositorio guarda partes de código abierto de TensorRT.
- Tiene 13,508 estrellas en su página de código.
- Polygraphy es una herramienta incluida en el repositorio, dentro de la carpeta tools/Polygraphy.
- El cambio afecta a dos funciones: `util.array.pad` y `RunResults.update()`.

Suposiciones: ninguna confirmada en el material.

## Qué cambió
Hechos:
1. Se corrigió `util.array.pad` para tensores de PyTorch: antes ponía el relleno al principio cuando debía ir al final, y viceversa; ahora respeta el orden correcto.
2. Se corrigió `RunResults.update()` que fallaba con un error al combinar resultados de corredores con nombre.
3. Se agregó una prueba nueva llamada `test_pad` que comprueba el relleno en NumPy y PyTorch con distintos ejes y cantidades.

Suposiciones: sin confirmar que estos cambios eviten problemas en modelos reales.

## Cosas útiles
- Código reutilizable: la función `torch_impl` en `tools/Polygraphy/polygraphy/util/array.py` muestra cómo preparar listas de relleno para PyTorch respetando el orden (antes, después).
- Prueba reutilizable: `test_pad` en `tools/Polygraphy/tests/util/test_array.py` muestra cómo probar el relleno de tensores en NumPy y PyTorch.
- Polygraphy está disponible como parte del código abierto del repositorio.

## Avisos
- TensorRT está hecho para tarjetas gráficas NVIDIA; sin ese hardware no se usa el SDK completo.
- El material no menciona licencia, costos ni límites específicos de este cambio.
- No se confirma si Polygraphy es apto para uso en productos finales o solo para pruebas (sin confirmar).
- El código mostrado usa las librerías PyTorch y NumPy.

## ¿Sirve para sus proyectos?
No. Este cambio es muy específico de una herramienta de prueba dentro de TensorRT, que está orientada a modelos en GPUs NVIDIA. No es un conector a APIs, no sirve para apps web comunes ni para automatizaciones generales, y requiere hardware NVIDIA para aprovechar TensorRT.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
