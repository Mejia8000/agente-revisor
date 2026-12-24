# NVIDIA/Megatron-LM

_Se revisaron los cambios: 2 commits, 15 archivos._

EN UNA LÍNEA: Se añade la capacidad de entrenar y ajustar el modelo DiffusionGemma dentro del flujo de Megatron-LM y se mejora el manejo de gradientes en su sistema distribuido MFSDP v2.

UTILIDAD: Baja

## Qué es
Megatron-LM es una biblioteca técnica desarrollada por NVIDIA para entrenar modelos de lenguaje e inteligencia artificial gigantescos repartiendo la carga de cálculo entre decenas o cientos de tarjetas gráficas (GPUs) de alto rendimiento.

## Qué cambió
* **Entrenamiento para DiffusionGemma:** Se incorporó todo el código necesario para entrenar y hacer ajuste fino (*fine-tuning*) del modelo `google/diffusiongemma-26B-A4B-it`:
  * Módulos para cargar y procesar datos desde archivos de texto e imágenes locales (`data.py`).
  * Fórmulas matemáticas de pérdida específicas para modelos de difusión de texto (`loss.py`).
  * Pasos de avance (*forward step*) para corromper texto con ruido y enseñarle al modelo a reconstruirlo (`diffusion_gemma_step.py`).
  * Una plantilla o receta preconfigurada para servidores con procesadores NVIDIA GB200 y 8 GPUs (`recipes/gb200/diffusion_gemma.py`).
* **Múltiples funciones de retorno (*hooks*) en MFSDP v2:** En el sistema experimental de reparto de memoria entre GPUs, ahora es posible registrar más de una función de aviso cuando se terminan de acumular los gradientes de un módulo.

## Cosas útiles
* **Ejemplos de código PyTorch:** Las funciones en `loss.py` y `diffusion_gemma_step.py` sirven como referencia matemática y técnica reutilizable si se quiere entender o implementar algoritmos de difusión sobre texto.
* **Procesador de datos multimodal:** La clase `DiffusionGemmaJSONLDataset` muestra cómo estructurar lecturas de archivos `.jsonl` que contienen tanto texto de conversación como imágenes locales.

## Avisos
* **Hardware muy exigente y costoso:** La receta está diseñada para clústeres de nivel empresarial (8 GPUs para un modelo de 26 mil millones de parámetros). Entrenar esto en la nube implica costos muy altos.
* **Licencia:** El código utiliza la licencia permisiva Apache-2.0.
* **Restricciones de datos:** El cargador de datos no admite URLs de imágenes remotas (obliga a usar rutas locales en disco) y exige un tamaño de micro-lote de 1 (`micro_batch_size=1`).

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en el uso de IA gratuita, conectores a APIs comerciales, aplicaciones web y automatizaciones. Este repositorio es para el preentrenamiento y ajuste a gran escala de modelos pesados en supercomputadoras y centros de datos; no ofrece APIs listas para consultar ni herramientas ligeras para integrar en páginas web cotidianas.
