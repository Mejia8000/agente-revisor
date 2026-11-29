# NVIDIA/Megatron-LM

_Se revisaron los cambios: 2 commits, 13 archivos._

EN UNA LÍNEA: NVIDIA agregó una opción opcional de pérdida de entropía cruzada con Liger y actualizó FlashInfer a la versión 0.7.6 en Megatron-LM.

UTILIDAD: baja

## Qué es
Hecho: Megatron-LM es un código de NVIDIA para investigar cómo entrenar modelos de lenguaje grandes (transformers) usando muchas GPUs a la vez. Tiene 18 587 estrellas en su repositorio.

## Qué cambió
Hechos:
- Se agregó una nueva opción llamada "liger" para calcular la pérdida de entropía cruzada. Antes solo existían "native" y "te".
- Se agregó un archivo nuevo (liger_cross_entropy.py) que usa la librería opcional liger-kernel, versión 0.8.5 o superior.
- Se actualizó FlashInfer de la versión 0.7.2 a la 0.7.6 en los archivos de instalación y dependencias.
- Se agregaron pruebas nuevas para verificar que la pérdida de Liger funciona con varios tamaños de grupo de GPUs.
- Se cambió una prueba de inferencia para que FlashInfer MXFP8 solo se use en tarjetas NVIDIA Blackwell o más nuevas.
Suposición: Que usar Liger hace el entrenamiento más rápido o consume menos recursos (sin confirmar).
Suposición: Que FlashInfer 0.7.6 es mejor que la versión anterior (sin confirmar).

## Cosas útiles
- Código de ejemplo: el archivo liger_cross_entropy.py muestra cómo agregar una pérdida de entropía cruzada opcional que no modifica los datos originales.
- Pruebas reutilizables: los archivos test_liger_cross_entropy.py y test_liger_loss.py sirven como plantilla para probar pérdidas distribuidas en varias GPUs.
- FlashInfer 0.7.6: herramienta para kernels de GPU, aunque requiere instalación por separado.

## Avisos
- Requiere tarjetas NVIDIA y CUDA para funcionar (hecho).
- Liger no viene instalado por defecto; hay que instalar liger-kernel>=0.8.5 aparte (hecho).
- La opción Liger reserva memoria extra: un búfer del tamaño de los resultados del modelo (logits) (hecho).
- FlashInfer MXFP8 solo funciona en tarjetas NVIDIA Blackwell o más recientes (SM 100+) (hecho).
- No se menciona el precio ni la licencia de Liger en este material, por lo que no se sabe si es gratis (sin confirmar).
- No está pensado para apps web sencillas ni conectores a APIs (inferencia del propósito del repositorio).

## ¿Sirve para sus proyectos?
No. Este código sirve para entrenar modelos de IA grandes en clusters con muchas GPUs NVIDIA. No es útil para proyectos personales con conectores a APIs, modelos propios pequeños, apps web o automatizaciones simples, porque requiere configuración avanzada de paralelismo y hardware específico.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
