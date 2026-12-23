# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 32 commits, 300 archivos._

EN UNA LÍNEA: TensorRT-LLM es una biblioteca de NVIDIA para crear y ejecutar modelos de lenguaje grandes rápido en tarjetas gráficas NVIDIA con Python y C++.

UTILIDAD: baja

## Qué es
- Es el repositorio NVIDIA/TensorRT-LLM, con 15350 estrellas en GitHub.
- Ofrece una API de Python para definir Modelos de Lenguaje Grandes (LLM).
- Tiene optimizaciones avanzadas para hacer inferencia eficiente en GPUs NVIDIA.
- Incluye partes en Python y C++ para armar tiempos de ejecución que organizan la inferencia.
- Desde la última revisión tiene 32 cambios nuevos (funciones, correcciones, infraestructura, velocidad y reorden de código).

## Qué cambió
- Cambio importante en DeCo-Attention (Q/K smoothing), ahora activado por defecto.
- Corrección del fin de secuencia (EOS) en decodificación especulativa.
- Ahora se acepta imagen por ruta de archivo o base64 en /v1/images/edits.
- Corrección de un error de carrera en softmax para decodificación MLA FP8 persistente.
- Transfiere caché KV y cabezas de borrador entre servidores en servicio desagregado.
- Paralelismo amplio de expertos para DeepSeek-R1 en modeling_v2.
- Soporte para multi-frontend remoto, plugins de enrutador, calibración de reloj y OpenEngine remoto desagregado.
- Calentamiento MoE con costos de teja SM103.
- Nuevo módulo C++ _postproc para procesamiento posterior en transmisión.
- Cambios en el equilibrador de carga de expertos MoE (EPLB) y en la documentación de servicio desagregado.
- Actualizaciones de librerías de seguridad (pygments, openai, protobuf, tritonclient y otras).
- Nuevo núcleo de atención DSpark para SM103 con 64 cabezas.
- Nuevos archivos para evasión de tokens y compresión de caché KV.

## Cosas útiles
- API de Python de código abierto de NVIDIA para definir LLMs.
- Optimizaciones de inferencia para GPUs NVIDIA.
- Ejemplos de código reutilizables en examples/ (scaffolding, visual_gen, wide_ep y más).
- Documentación de características: servicio desagregado, atención quantizada, decodificación especulativa.
- Scripts para crear ruedas de Python y esquemas del servicio de inferencia.

## Avisos
- Requiere tarjetas gráficas NVIDIA (el material dice que optimiza inferencia en GPUs NVIDIA).
- Algunos archivos nuevos usan licencia Apache-2.0.
- Hay cambios importantes (breaking) que pueden obligar a modificar código existente.
- No es una herramienta para conectarse a APIs de IA gratuitas; es infraestructura para servir modelos propios.
- Algunas partes están en etapa de prototipo (por ejemplo, entrada/salida de cliente mientras la GPU espera).
- Se necesita conocimiento avanzado de CUDA, TensorRT y despliegue de modelos de lenguaje.
- El hardware (GPUs NVIDIA) tiene costo propio y no está incluido (sin confirmar precios exactos).

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. TensorRT-LLM es infraestructura de bajo nivel para optimizar inferencia en GPUs NVIDIA, no un conector sencillo a APIs gratuitas ni una herramienta para automatizaciones web. Además, requiere hardware NVIDIA y experiencia en despliegue de modelos de lenguaje.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
