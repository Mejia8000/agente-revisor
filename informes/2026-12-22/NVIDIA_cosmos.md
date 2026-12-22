# NVIDIA/cosmos

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: NVIDIA añadió una guía para usar el modelo Cosmos3-Nano-Sim-Bimanual con el servidor TensorRT-LLM y crear videos de robots de dos brazos.
UTILIDAD: baja

## Qué es
Hechos:
- NVIDIA Cosmos es una plataforma abierta con modelos, datos y herramientas para crear IA para el mundo físico (robots, autos autónomos, infraestructura inteligente).
- El repositorio NVIDIA/cosmos tiene 12,676 estrellas.
- El cambio agrega TensorRT-LLM como otra forma de poner a disposición el modelo Cosmos3-Nano-Sim-Bimanual, junto a vLLM-Omni y SGLang.
- Ese modelo recibe una imagen y una secuencia de acciones de un robot con dos brazos, y devuelve un video de lo que haría el robot. No elige las acciones del robot.
- Se agregó un archivo de referencia (references/trt-llm.md) y un caso de prueba automático.
Suposiciones (sin confirmar):
- Ninguna del material.

## Qué cambió
Hechos:
- Se modificó el archivo SKILL.md para nombrar a TensorRT-LLM en la descripción, los requisitos y la tabla de servidores.
- Se agregó el archivo references/trt-llm.md con instrucciones paso a paso: descargar el modelo, iniciar un contenedor Docker, generar dos videos de ejemplo y validarlos.
- Se agregó una prueba en eval.config llamada "trtllm-nano-sim-bimanual-rollout".
- Los ejemplos generan 901 frames a 30 FPS con semilla 2026.
- La imagen de Docker es nvcr.io/nvidia/tensorrt-llm/release:1.4.0rc8.dev202612170007, que es una versión nocturna de prueba (no una versión oficial estable).
Suposiciones (sin confirmar):
- Que esta guía funcionará igual en versiones futuras de TensorRT-LLM.

## Cosas útiles
Hechos:
- Código de ejemplo en Python (client.py) que llama a la interfaz para generar video y guarda el resultado con FFmpeg.
- Archivo de configuración YAML para TensorRT-LLM (cosmos3-nano-sim-1gpu.yaml).
- Comandos de Bash para levantar el servidor con Docker y revisar el video con ffprobe.
- Ejemplos de acciones y manifiestos que se descargan desde Hugging Face (modelo nvidia/Cosmos3-Nano-Sim-Bimanual).
Suposiciones (sin confirmar):
- Que ese código se puede reutilizar sin cambios para otros modelos o casos de uso.

## Avisos
Hechos:
- Se necesita Linux con una GPU NVIDIA, Docker y NVIDIA Container Toolkit.
- Se necesita FFmpeg y ffprobe instalados en el equipo cliente.
- Se necesita acceso de lectura a Hugging Face para descargar el modelo nvidia/Cosmos3-Nano-Sim-Bimanual.
- La imagen de TensorRT-LLM es nocturna de prueba; el soporte para este modelo aún no está en una versión oficial estable.
- En este ejemplo se desactivan los filtros de seguridad (guardrails) con TRTLLM_DISABLE_COSMOS3_GUARDRAILS=1 y use_guardrails: false. En otros usos hay que aplicar la política de seguridad correspondiente.
- Cada video de 901 frames devuelve unos 600 MB de datos.
- La licencia del archivo de referencia es OpenMDW-1.1.
- Este material es solo para usar el modelo (inferencia), no para entrenarlo ni crear una versión más pequeña (distilación).
Suposiciones (sin confirmar):
- Que el costo principal es el hardware GPU y el tiempo de cómputo; el material no menciona precios.

## ¿Sirve para sus proyectos?
No. Porque requiere una GPU NVIDIA y Docker, está enfocado en simulación de robots de dos brazos y no en conectores a APIs simples, apps web o automatizaciones generales. Además, la imagen de TensorRT-LLM es nocturna de prueba y no una versión estable, lo que añade complejidad para proyectos personales con IA gratis.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
