# NVIDIA/Megatron-LM

_Se revisaron los cambios: 4 commits, 28 archivos._

EN UNA LÍNEA: Actualización técnica de Megatron-LM que añade soporte para entrenar el modelo Xiaomi MiMo V2 y optimiza el reparto de datos entre varias tarjetas gráficas.

UTILIDAD: Baja

## Qué es
Megatron-LM es un sistema creado por NVIDIA para entrenar y ajustar modelos muy grandes de inteligencia artificial repartiendo el trabajo entre muchas tarjetas gráficas (GPUs) de alto rendimiento conectadas en red.

## Qué cambió
- **Soporte para el modelo Xiaomi MiMo V2:** Se añadió la estructura necesaria para importar, convertir y entrenar el modelo de texto de Xiaomi MiMo V2 (incluyendo arquitecturas híbridas con expertos MoE y atención con ventana deslizante).
- **Nueva opción para acelerar la comunicación (`--param-gather-in-forward-order`):** Permite solicitar los pesos de las capas en orden (de la primera a la última capa) durante el entrenamiento repartido, lo que ayuda a evitar esperas innecesarias entre las tarjetas gráficas.
- **Ajustes en Gemma:** Se renombró internamente una clase de incrustación de texto de Gemma 3 a Gemma 4.
- **Mejoras en pruebas internas (CI):** Se corrigió cómo el sistema de pruebas automáticas en la nube asigna los servidores temporales al reintentar tareas.

## Cosas útiles
- **Ejemplos de conversión de formatos numéricos:** Si trabajas con modelos avanzados en PyTorch, el archivo `megatron/bridge/models/xiaomi_mimo/xiaomi_mimo_bridge.py` contiene código para desempacar y transformar pesos comprimidos en formatos FP8 y MXFP4.
- *(Nota: Este repositorio no ofrece APIs gratuitas ni servicios listos para consumir por internet).*

## Avisos
- **Requisitos de hardware extremos:** Está pensado para servidores con múltiples GPUs de centros de datos (como NVIDIA H100); no funciona de manera práctica en ordenadores convencionales ni en niveles gratuitos estándar.
- **Límites del soporte de Xiaomi MiMo:** Por ahora solo admite la parte de texto (deja fuera módulos de visión y audio). Ciertas funciones de atención exigen GPUs modernas con arquitectura SM90 o superior.
- **Licencia:** Código abierto bajo licencia Apache 2.0.

## ¿Sirve para sus proyectos?
**No.** 
Tus proyectos consisten en conectar APIs gratuitas, crear aplicaciones web, hacer automatizaciones o usar modelos propios ligeros. Megatron-LM es una herramienta de ingeniería pesada pensada para supercomputadores y entrenamiento a gran escala; no te servirá para conectar servicios externos, ni para automatizar tareas, ni para desplegar webs.
