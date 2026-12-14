# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 7 commits, 106 archivos._

EN UNA LÍNEA: Actualización centrada en optimizar el rendimiento de video con ffmpeg, mejoras en atención para modelos visuales y estabilidad en servidores distribuidos.

UTILIDAD: Baja

## Qué es
Es el software oficial de NVIDIA diseñado para acelerar y ejecutar modelos de inteligencia artificial (modelos de lenguaje y modelos visuales) a máxima velocidad en tarjetas gráficas (GPU) NVIDIA.

## Qué cambió
- **Generación de video más eficiente:** Al procesar video (`VisualGen`), ahora puede arrancar `ffmpeg` primero y enviarle los fotogramas poco a poco por grupos (`chunked`), en lugar de acumular todo el video completo en la memoria antes de empezar a codificarlo.
- **Mejoras en DeCo-Attention:** Los núcleos de cálculo para modelos visuales/difusión ahora aceptan entradas de texto e imagen con longitudes separadas (atención cruzada) y cabezales agrupados (GQA).
- **Servidores divididos (desagregados):** Cuando se divide la carga de trabajo entre un servidor de contexto y uno de generación (`generation_first`), ahora se admiten representaciones numéricas directas de texto (`prompt_embeds`), validando que ambos servidores usen exactamente los mismos datos mediante una clave de comprobación (SHA-256).
- **Optimización para el modelo Kimi K3:** Se reorganiza el momento en que se ejecutan los cálculos de expertos compartidos en lotes pequeños (32 tokens o menos) para que no compitan por los recursos de la GPU.
- **Menos ruido en pantalla:** Se eliminaron mensajes repetitivos e innecesarios que el sistema imprimía en la consola al usar núcleos precompilados de atención (`FMHA`).
- **Reorganización interna:** Se reestructuraron las carpetas y archivos de pruebas automáticas para modelos tipo mezcla de expertos (MoE).

## Cosas útiles
- **Patrón de código reutilizable:** La lógica implementada en `tensorrt_llm/media/encoding.py` muestra cómo enviar datos pesados por fragmentos a un subproceso de `ffmpeg` usando hilos en Python sin saturar la memoria.
- No incluye nuevos modelos descargables gratuitos ni créditos para APIs.

## Avisos
- **Requisitos de hardware muy altos:** Gran parte de las funciones optimizadas (como DeCo-Attention) exigen tarjetas gráficas NVIDIA de arquitectura moderna (como series Blackwell o arquitecturas avanzadas para centros de datos).
- **Licencia:** Apache 2.0 (código abierto, permite uso comercial).
- **Complejidad:** Requiere conocimientos avanzados de compilación en Linux, controladores CUDA y entornos de computación de alto rendimiento.

## ¿Sirve para sus proyectos?
No. Sus proyectos están orientados a automatizaciones, aplicaciones web y conectores con APIs de IA gratuitas o modelos ligeros propios. TensorRT-LLM está diseñado para gestionar infraestructura local pesada con hardware empresarial de NVIDIA, por lo que resulta excesivamente complejo e innecesario para flujos basados en llamadas a servicios externos o servidores convencionales.
