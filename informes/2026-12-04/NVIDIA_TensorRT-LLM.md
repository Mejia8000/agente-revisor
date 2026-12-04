# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 205 commits, 300 archivos._

EN UNA LÍNEA: Actualización del motor de NVIDIA para acelerar modelos de inteligencia artificial en sus tarjetas gráficas, sumando compatibilidad con modelos recientes y optimizaciones avanzadas de memoria.
UTILIDAD: Baja

## Qué es
Es un conjunto de herramientas y código (en Python y C++) creado por NVIDIA para hacer que los modelos de lenguaje (LLMs) y de IA funcionen de la manera más rápida y eficiente posible cuando se ejecutan localmente en tarjetas gráficas (GPUs) de NVIDIA.

## Qué cambió
* **Actualización de versión y requisitos:** Sube a la versión 1.4.0rc6 y actualiza sus dependencias base a CUDA 13.5.0 y PyTorch 2.15.0 sobre Python 3.12.
* **Soporte para modelos nuevos y ajustes:** Se añade o mejora el soporte para modelos como Mistral Large 4, DeepSeek V4 y V4.1 Flash, Kimi K3, FLUX 3 / FLUX.2 y Nemotron-Ultra-V3.
* **Optimización en el uso de memoria (Caché KV):** Se añadió una función para "suspender" y liberar la memoria de la GPU (modo descanso o descarte) cuando no se están procesando peticiones activas, permitiendo recuperar o limpiar esa memoria después.
* **Nuevos componentes de cálculo y aceleración:** Se integraron mejoras para modelos tipo MoE (mezcla de expertos) y balanceo de carga entre tarjetas (módulos HALO-R y MegaMoE), además de actualizar librerías internas de cálculo matricial (CUTLASS a la versión 4.8.0).
* **Nuevas herramientas de desarrollo:** Se agregaron sistemas internos para medir tiempos de ejecución (un generador de perfiles con metadatos JSON) y scripts automatizados de control de calidad para revisar errores en el código (Pyrefly).

## Cosas útiles
* **Ejemplos de carga de modelos:** Código en Python para estructurar y cargar modelos complejos y modernos (como cargadores para Kimi K3 o configuraciones de DeepSeek).
* **Scripts de integración de calidad:** Herramientas reutilizables en Python y JavaScript (`pyrefly_diff.py` y `pyrefly_report.js`) para comparar y publicar reportes de análisis estático de código en GitHub.
* *Nota:* Este repositorio no regala modelos ni da saldo; solo proporciona el software ejecutor (los pesos de los modelos se obtienen por separado, por ejemplo en Hugging Face, sin confirmar si todos son de uso libre).

## Avisos
* **Requisitos técnicos estrictos:** Es obligatorio contar con tarjetas gráficas de NVIDIA. Muchas de las mejoras recientes están enfocadas en hardware de gama alta empresarial (como arquitecturas Hopper o Blackwell).
* **Licencia mixta (¡Atención!):** Aunque gran parte del proyecto usa la licencia libre Apache 2.0, varias partes y archivos binarios precompilados añadidos incluyen la licencia propietaria de NVIDIA (*NVIDIA Software License Agreement*), la cual impone condiciones comerciales y restricciones de uso.
* **Complejidad y costos:** No es un servicio en la nube listo para usar; requiere compilar código C++, configurar entornos complejos de CUDA y contar con hardware propio muy potente (lo que implica costos elevados si no se tiene la máquina adecuada).

## ¿Sirve para sus proyectos?
No. No sirve para lo que buscas porque este proyecto no ofrece APIs gratuitas ni simplifica la creación de páginas web o automatizaciones. Está pensado exclusivamente para optimizar servidores con tarjetas gráficas NVIDIA de alto rendimiento. Para proyectos personales con IA gratuita y automatizaciones, es mucho más sencillo y económico conectarse directamente a las APIs existentes mediante librerías web estándar.
