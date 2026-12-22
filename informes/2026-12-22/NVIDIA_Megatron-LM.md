# NVIDIA/Megatron-LM

_Se revisaron los cambios: 3 commits, 40 archivos._

EN UNA LÍNEA: Actualización de Megatron-LM que añade configuraciones para ajuste fino con LoRA en 11 familias de modelos, un núcleo optimizado para capas MoE y una corrección en cuantización.

UTILIDAD: Baja

## Qué es
Megatron-LM es un entorno de trabajo de NVIDIA especializado en entrenar y personalizar modelos de lenguaje e inteligencia artificial gigantescos, distribuyendo la carga de trabajo entre clústeres de muchas tarjetas gráficas empresariales.

## Qué cambió
- **Recetas de LoRA para 11 familias de modelos:** Se incorporaron archivos de configuración directa para realizar ajuste fino ligero (PEFT/LoRA) en modelos como Llama 3/3.1/3.2, Qwen 3.5 VL, Nemotron 3/3.5, Gemma 4 VL, DeepSeek/Moonlight, GLM-5, entre otros.
- **Fusión de gradientes en MoE (`moe_fuse_input_grad`):** Se añadió una optimización basada en Triton (`fused_multi_read_rmsnorm`) que agrupa la suma de gradientes cuando varias partes de una capa de expertos (el enrutador y los expertos compartidos) leen la misma entrada, reduciendo operaciones intermedias de memoria.
- **Corrección numérica en cuantización:** Se ajustó la función `scale_from_amax` para evitar que números extremadamente pequeños se redondeen a cero al calcular escalas de cuantización, lo que causaba errores de cálculo numérico no válido (`NaN`).

## Cosas útiles
- **Parámetros de referencia para LoRA:** Dentro de las recetas (`megatron/bridge/models/.../recipes/`) se muestran valores probados por NVIDIA (capas a intervenir como `linear_qkv`, valores de rango alfa, tasas de aprendizaje y tamaño de lote) que pueden servir como guía de consulta técnica para configurar LoRA en otras herramientas más ligeras.
- No ofrece modelos listos para descargar directamente, ni APIs gratuitas ni código reutilizable para consumo directo en apps convencionales.

## Avisos
- **Requisitos de hardware inaccesibles para proyectos personales:** Las recetas y pruebas están diseñadas para funcionar en servidores empresariales con tarjetas NVIDIA H100, H200 o GB200 (la mayoría exige entre 4, 16, 32 o más de 100 GPUs funcionando en paralelo).
- **Prerrequisitos estrictos:** El uso de LoRA exige tener previamente el modelo base descargado y convertido al formato distribuido interno de Megatron (`torch_dist`).
- **Costos y límites:** No es una biblioteca para inferencia rápida ni para consumo de bajo costo. Intentar ejecutarlo en ordenadores domésticos fallará por falta de memoria y arquitectura GPU incompatible.

## ¿Sirve para sus proyectos?
No. Para proyectos personales con herramientas gratuitas, automatizaciones y desarrollo web conectado a APIs, Megatron-LM no es aplicable. Es un software de infraestructura pesada pensado para centros de datos de investigación o entrenamiento a escala masiva, no para crear aplicaciones o integrar servicios de IA.
