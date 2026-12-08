# NVIDIA/Megatron-LM

_Se revisaron los cambios: 5 commits, 36 archivos._

EN UNA LÍNEA: NVIDIA actualizó Megatron-LM con soporte para convertir y entrenar modelos grandes como Ling 2.0, DiffusionGemma, Kimi K3, Inkling2 y Qwen4-Exp, además de mejorar la verificación de puntos de control y la selección de pasos de entrenamiento.

UTILIDAD: media

## Qué es
Megatron-LM es un repositorio de NVIDIA para investigación y entrenamiento de modelos transformer a gran escala. Tiene más de 18,000 estrellas en GitHub. Incluye "Megatron Bridge", una herramienta para convertir modelos entre Hugging Face y Megatron-Core. El código es gratuito y de código abierto (licencia Apache-2.0).

## Qué cambió
Según los cambios mostrados:
- Se corrigió un error en la verificación de integridad de puntos de control.
- Se ajustó la selección del paso de entrenamiento (texto o visión-lenguaje) en el script run_recipe.py.
- Se agregó soporte para convertir el modelo DiffusionGemma.
- Se agregaron estimaciones de costo de cómputo (FLOPs) para Kimi K3, Inkling2 y capas decodizador personalizadas.
- Las configuraciones de Ling 2.0 ahora se cargan como código remoto desde Hugging Face en lugar de incluirse localmente.
- Se agregaron o actualizaron muchas pruebas unitarias para estas funciones.

## Cosas útiles
- Código gratuito bajo licencia Apache-2.0.
- Ejemplos de código para convertir modelos de Hugging Face a Megatron-Core (puentes o bridges).
- Script de entrenamiento (run_recipe.py).
- Estimadores de FLOPs para calcular el costo de modelos.
- Pruebas unitarias que se pueden reutilizar como referencia.

## Avisos
- Requiere conocimientos avanzados de Python, PyTorch y entrenamiento de modelos de IA.
- Varias pruebas solo funcionan si hay GPU con CUDA disponible.
- No es una API lista para conectar a servicios web gratuitos; es una biblioteca de investigación para entrenamiento a gran escala.
- Algunos modelos pueden requerir descargar checkpoints grandes de Hugging Face, lo que consume tiempo y almacenamiento.
- Licencia Apache-2.0: permisiva, pero hay que revisar los términos si se usa con fines comerciales.
- Está enfocado en el ecosistema de NVIDIA Megatron Core, por lo que puede no funcionar fuera de él sin adaptaciones.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. El material solo describe entrenamiento e investigación de modelos transformer grandes con Megatron-Core; no menciona conectores a APIs gratuitas, apps web ni automatizaciones sencillas (sin confirmar: el material no incluye información sobre esos usos). Además, varias partes del código requieren GPU (CUDA), lo que puede no estar disponible en proyectos personales sencillos (sin confirmar: se infiere de las pruebas, pero el material no dice que sea obligatorio para todos los usos).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
