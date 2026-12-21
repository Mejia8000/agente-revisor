# NVIDIA/Isaac-GR00T

_Se leyeron 15,000 de 56,225 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: NVIDIA Isaac GR00T N1.7 es un modelo de visión, lenguaje y acción de código abierto para controlar robots humanoides y brazos robóticos.

UTILIDAD: media

## Qué es
- Es un modelo VLA (visión-lenguaje-acción) que recibe imágenes y texto, y produce acciones de movimiento para robots. (hecho)
- La versión es N1.7, estado General Availability (versión estable con soporte y garantías de estabilidad). (hecho)
- El modelo base tiene 3 mil millones de parámetros. (hecho)
- El código está bajo licencia Apache 2.0 y los pesos del modelo bajo la licencia NVIDIA Open Model License. (hecho)
- Está disponible en Hugging Face (modelos y conjuntos de datos). (hecho)

## Qué hay nuevo
- Nueva columna vertebral de visión-lenguaje: Cosmos-Reason2-2B (arquitectura Qwen3-VL), en lugar de la usada antes (Eagle). (hecho)
- Usa acciones relativas del efector final (movimientos desde la posición actual, no metas absolutas), compartidas entre datos de humanos y robots. (hecho)
- Fue pre-entrenado con 20,000 horas de video humano (EgoScale) además de datos de robots. (hecho)
- Mejora la generalización y el seguimiento de instrucciones en lenguaje. (hecho)
- Ejecuta a unos 40 ciclos por segundo en una GPU RTX PRO 6000 Blackwell y unos 28 en Jetson AGX Thor, usando TensorRT. (hecho)
- Soporta exportación completa a ONNX y TensorRT. (hecho)

## Cosas útiles
- Modelos disponibles para descargar en Hugging Face: base (GR00T-N1.7-3B) y ajustados para tareas específicas (DROID, LIBERO, SimplerEnv). (hecho)
- Código de ejemplo para inferencia, ajuste fino, evaluación y servidor de políticas (Policy Server/Client). (hecho)
- Scripts para descargar datos de ejemplo de robots (DROID, SimplerEnv). (hecho)
- Ejemplos de código para robots específicos: SO100, DROID, reBot Arm B601-DM. (hecho)
- Integración con LeRobot (biblioteca para robótica). (hecho)
- Notebook de inferencia para probar el modelo paso a paso. (hecho)

## Avisos
- Requisitos de hardware: inferencia necesita una GPU con 16 GB o más de memoria VRAM (por ejemplo RTX 4090, Jetson AGX Thor/Orin). Ajuste fino recomienda 40 GB o más (H100 o L40). (hecho)
- Requisitos de software: Python 3.12, CUDA 12.8 o 13.x según la plataforma, FFmpeg versión 4 a 7 (no funciona con FFmpeg 8), git-lfs y uv. (hecho)
- El modelo descarga automáticamente unos 6 GB desde Hugging Face la primera vez. (hecho)
- Requiere autenticación en Hugging Face (token) para cargar el modelo de visión-lenguaje con restricción (nvidia/Cosmos-Reason2-2B). (hecho)
- Los requisitos y scripts de instalación indican entornos Linux (CUDA, JetPack, Docker). (hecho)
- Está enfocado en robótica física, no en aplicaciones web ni automatizaciones de software comunes. (hecho)
- La configuración del entorno es compleja y depende de herramientas de NVIDIA (TensorRT, CUDA). (hecho)
- Para uso comercial, revisar los términos de la licencia NVIDIA Open Model License. (hecho)

## ¿Sirve para sus proyectos?
No, para aplicaciones web y automatizaciones de software comunes, porque este modelo está diseñado para controlar robots físicos (brazos, pinzas, humanoides) y necesita una GPU NVIDIA potente. Sí, solo si su proyecto personal incluye robótica física con IA y dispone del hardware requerido.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
