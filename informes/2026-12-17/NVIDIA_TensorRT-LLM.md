# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 40 commits, 300 archivos._

EN UNA LÍNEA: Herramienta de NVIDIA para acelerar la ejecución de modelos de lenguaje gigantes en tarjetas gráficas empresariales.
UTILIDAD: Baja

## Qué es
Es un conjunto de herramientas y código (escrito en C++ y Python) creado por NVIDIA para exprimir al máximo el rendimiento de tarjetas gráficas profesionales al ejecutar modelos de lenguaje de inteligencia artificial (LLMs).

## Qué cambió
* **Optimizaciones para supercomputadoras nuevas:** Se agregaron mejoras profundas de velocidad para la arquitectura más reciente de NVIDIA (Blackwell / GB300 / SM103) y formatos numéricos ultracompactos (FP4/MXFP4).
* **Mejoras para modelos específicos:** Se añadieron ajustes para modelos avanzados como DeepSeek-V4/V4.1 y Kimi K3.1.
* **Procesamiento de video unificado:** Se estandarizó la forma en que los modelos multimodales (que entienden video e imagen, como Qwen-VL y Gemma 4) seleccionan los fotogramas para no procesar datos duplicados.
* **Comunicación entre múltiples tarjetas gráficas:** Mejoras de velocidad para conectar varias GPUs trabajando juntas mediante NVLink y PyTorch.
* **Actualizaciones de mantenimiento:** Correcciones internas en la gestión de memoria caché de texto y actualización de librerías base (como GitPython y Uvicorn).

## Cosas útiles
* **Ejemplos técnicos de alto rendimiento:** Para programadores avanzados, contiene código en CUDA y C++ sobre cómo acelerar operaciones matemáticas en GPUs de última generación.
* *(Nota: No ofrece APIs gratuitas, servicios en la nube ni modelos listos para consumir sin costo).*

## Avisos
* **Hardware indispensable y muy costoso:** Requiere tarjetas gráficas NVIDIA modernas, diseñadas principalmente para centros de datos (como Hopper o Blackwell, por ejemplo H100 o B200). No está pensado para computadoras de escritorio comunes ni portátiles.
* **Licencia:** Código abierto bajo licencia Apache 2.0.
* **Dificultad técnica alta:** Su instalación, compilación y despliegue exigen conocimientos profundos de Linux, controladores de NVIDIA y entornos de computación distribuida.

## ¿Sirve para sus proyectos?
**No.**
Para proyectos personales, aplicaciones web y automatizaciones que buscan usar IA gratis (o mediante conectores a APIs), esta herramienta es innecesaria y demasiado compleja. Está diseñada para empresas o centros de datos que gestionan su propia infraestructura de servidores de millones de dólares. Para tus proyectos es mucho más práctico, rápido y económico conectar directamente con APIs en la nube (como las opciones gratuitas de Google Gemini, Groq u OpenAI) o usar programas ligeros como Ollama en tu propia máquina.
