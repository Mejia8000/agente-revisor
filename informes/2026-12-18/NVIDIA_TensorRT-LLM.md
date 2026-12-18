# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 60 commits, 300 archivos._

EN UNA LÍNEA: Sistema de NVIDIA para optimizar y ejecutar modelos de lenguaje propios a máxima velocidad en tarjetas gráficas NVIDIA.

UTILIDAD: baja

## Qué es
Es un software especializado que permite tomar modelos de inteligencia artificial de lenguaje (como los de Hugging Face) y acelerarlos para que respondan mucho más rápido. Está pensado para funcionar en servidores o computadoras que tengan tarjetas de video (GPUs) de la marca NVIDIA.

## Qué cambió
- **Verificación simplificada de modelos:** Se integró un comando (`trtllm-modeling-v2 accept`) para comprobar y validar modelos adaptados directamente en la tarjeta gráfica sin necesidad de agentes de planificación intermedios.
- **Mejoras en el manejo de memoria (KV Cache V2):** Ahora permite cambiar el tamaño de la memoria de varios modelos o peticiones en un solo lote (`resizeMany`), reduciendo los tiempos muertos.
- **Optimizaciones para nuevas tarjetas:** Se incorporaron aceleraciones matemáticas y núcleos de procesamiento para hardware reciente de NVIDIA (arquitectura Blackwell y formatos de precisión reducida como FP8 y NVFP4).
- **Mejoras para modelos multimodales:** Se añadieron nuevos conectores para pasar datos de imágenes, texto y memoria compartida entre procesos de forma directa y rápida.
- **Limpieza de flujos de trabajo:** Se eliminaron componentes antiguos de inspección previa en el sistema de adaptación de modelos para reducir pasos innecesarios.

## Cosas útiles
- **Código reutilizable:** Todo el repositorio es de código abierto y contiene ejemplos de integración para familias de modelos abiertas (como Qwen, Gemma o DeepSeek).
- **Herramientas sin costo de software:** No cobra por descargarse ni por usarse; sin embargo, no incluye modelos en la nube ni créditos de API gratuitos.

## Avisos
- **Requisitos obligatorios:** Exige contar físicamente con una tarjeta gráfica NVIDIA compatible con CUDA y preferentemente un sistema operativo Linux. No funciona con tarjetas AMD, Intel ni chips de Apple.
- **Licencia:** Es software libre bajo licencia Apache 2.0.
- **Dificultad técnica:** Su instalación, compilación y configuración técnica son complejas en comparación con herramientas estándar para usuarios finales.

## ¿Sirve para sus proyectos?
No. Para proyectos personales orientados a conectar APIs gratuitas, crear páginas web y automatizaciones, esta herramienta no es necesaria. Está diseñada para quienes montan y operan sus propios servidores de modelos pesados en tarjetas gráficas dedicadas. (Solo tendría utilidad si a futuro decides comprar o alquilar una GPU NVIDIA potente para hospedar tus propios modelos localmente, sin confirmar).
