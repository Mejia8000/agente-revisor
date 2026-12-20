# NVIDIA/Megatron-LM

_Se revisaron los cambios: 4 commits, 33 archivos._

EN UNA LÍNEA: Megatron-LM añade recetas y procesadores de datos para entrenar y ajustar modelos multimodales (visión y texto) como Qwen3.5-VL, Muse e Inkling 2 en clústeres de GPUs NVIDIA.

UTILIDAD: Baja

## Qué es
Es una herramienta especializada de NVIDIA para preentrenar y ajustar modelos de inteligencia artificial gigantescos repartiendo el trabajo de cálculo entre muchas tarjetas gráficas (GPUs) de alto rendimiento conectadas en red.

## Qué cambió
Se agregaron plantillas de configuración («recetas»), funciones de agrupamiento de datos («collators») y procesadores de imágenes para tres familias de modelos multimodales:
- **Muse:** Nuevas recetas de ajuste fino (SFT) y preentrenamiento para los modelos Muse Glimmer (30B) y Muse Spark Open (816B) usando datos de imagen y texto (dataset CORD-v2).
- **Qwen3.5-VL:** Recetas de ajuste fino y preentrenamiento para varias escalas del modelo (desde 800M hasta 397B) adaptadas a hardware H100, GB200 y GB300, junto con soporte para procesar imágenes y secuencias de video.
- **Inkling 2 Small:** Receta de ajuste supervisado multimodal (SFT) y su procesador dedicado de imágenes en parches de 40x40 píxeles.
- Ajuste menor de configuración de bots de GitHub (sin confirmar impacto funcional).

## Cosas útiles
- **Procesamiento de imágenes y video:** Código listo para reutilizar en PyTorch que recorta, escala (usando Lanczos3) y normaliza imágenes para modelos de visión (`inkling2_image_processing.py`, `qwen35_vl_collate.py`).
- **Compatibilidad con datasets públicos:** Ejemplos de integración directa con datasets abiertos de Hugging Face como `naver-clova-ix/cord-v2` (recibos escaneados).

## Avisos
- **Requisitos de hardware extremos:** Estas recetas están diseñadas para ejecutarse en supercomputadoras o clústeres empresariales (usan configuraciones que van desde 1 GPU H100 hasta 192 GPUs GB200 simultáneas). No funcionan en computadoras personales normales.
- **Dependencias específicas:** Exigen bibliotecas como PyTorch, Transformer Engine, y en el caso de Qwen, instalar `qwen-vl-utils`.
- **Licencia:** El repositorio y los nuevos archivos usan la licencia Apache 2.0 (código abierto permisivo).
- **Modelos restringidos:** Se hace referencia a modelos bajo acceso restringido («gated repositories») como `meta-models/Muse-Glimmer-30B`, que requieren permisos previos de descarga.

## ¿Sirve para sus proyectos?
**No.** 
Megatron-LM es una herramienta pensada exclusivamente para entrenamiento distribuido a nivel industrial y centros de datos. Para proyectos personales con APIs gratuitas, desarrollo de aplicaciones web o automatizaciones ligeras, este repositorio resulta excesivamente complejo, costoso e innecesario, ya que no ofrece servicios de inferencia simple ni conectores ligeros para aplicaciones de consumo.
