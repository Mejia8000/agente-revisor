# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 1 commits, 6 archivos._

EN UNA LÍNEA: TensorRT-LLM añadió soporte de paralelismo de datos en el procesador de imágenes para modelos multimodales Nemotron Shortcut en entornos con varias tarjetas gráficas.

UTILIDAD: baja

## Qué es
TensorRT-LLM es una herramienta técnica desarrollada por NVIDIA que permite optimizar y ejecutar modelos de lenguaje grande (LLMs) a gran velocidad utilizando tarjetas gráficas (GPUs) de la misma marca.

## Qué cambió
Se añadió soporte para dividir el trabajo del codificador visual (la parte del modelo que analiza imágenes y videos) entre varias tarjetas gráficas a la vez (paralelismo de datos) en los modelos de tipo Nemotron Shortcut (`ShortcutMultimodalModel`). Además, se agregaron validaciones para asegurar que la configuración de GPUs coincida exactamente con las exigencias del modelo y pruebas automáticas que comprueban este reparto de tareas.

## Cosas útiles
No se incluyen modelos nuevos gratuitos listos para descargar, ni conectores para APIs, ni código reutilizable para aplicaciones cotidianas. Los cambios son exclusivos de la arquitectura interna de TensorRT-LLM para servidores.

## Avisos
- **Requisitos de hardware:** Requiere tarjetas gráficas NVIDIA; para aprovechar este cambio específico se necesitan múltiples GPUs (en las pruebas del código se menciona hardware de gama muy alta como NVIDIA GB300).
- **Costos y límites:** Aunque la librería es de código abierto, montar servidores con varias tarjetas gráficas avanzadas implica un costo económico alto.
- **Complejidad:** Es una herramienta técnica orientada a ingenieros de infraestructura; configurarla y compilarla suele ser difícil si no se tiene experiencia previa.

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en aplicaciones web, automatizaciones y conectores con APIs de inteligencia artificial gratuitas. TensorRT-LLM y esta mejora en particular están pensados para centros de datos o servidores con múltiples tarjetas gráficas caras, por lo que resulta demasiado complejo e innecesario para su caso.
