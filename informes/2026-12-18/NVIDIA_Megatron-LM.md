# NVIDIA/Megatron-LM

_Se revisaron los cambios: 9 commits, 104 archivos._

EN UNA LÍNEA: Herramienta avanzada de NVIDIA para entrenar y ajustar modelos gigantes de IA en grandes clústeres de tarjetas gráficas empresariales.

UTILIDAD: baja

## Qué es
Megatron-LM es un sistema de código abierto desarrollado por NVIDIA diseñado para preentrenar y realizar ajuste fino (post-training) de modelos generativos de lenguaje y visión (LLMs y VLMs) a escala masiva, repartiendo el cálculo entre múltiples tarjetas gráficas (GPUs) de alto rendimiento.

## Qué cambió
- **Integración de Megatron-Bridge Data**: Se incorporó al repositorio el código para gestionar y procesar datos de ajuste fino (SFT) y datos multimodales (usando Energon y formatos directos de Hugging Face).
- **Manejo de secuencias empaquetadas (*packing*)**: Se añadieron algoritmos de empaquetado (*first-fit*, optimización en lote global) para agrupar textos de distintas longitudes y aprovechar mejor la memoria durante el entrenamiento.
- **Ajustes en Docker y dependencias**: Se agregaron dependencias nativas para aceleración de comunicación MoE (DeepEP, parches de NVSHMEM y compatibilidad con PyTorch).
- **Exportación de modelos cuantizados**: Soporte en la exportación para esquemas de atención cuantizados en formato NVFP4/FP8 provenientes de NVIDIA ModelOpt.
- **Reversión en servidor de inferencia**: Se deshizo un cambio previo que detenía el servidor de inmediato cuando fallaba un nodo/proceso distribuido.
- **Documentación y CI**: Se enlazó el reporte técnico sobre paralelismo tensorial generalizado (GTP) y se optimizaron las imágenes de pruebas automáticas.

## Cosas útiles
- **Algoritmos de empaquetado de texto reutilizables**: La lógica de `megatron/bridge/data/packing/algorithms.py` muestra cómo empaquetar secuencias en lotes para reducir el relleno (*padding*), lo cual puede ser útil como referencia si procesas grandes volúmenes de texto.
- **Formatos y adaptadores para datasets de Hugging Face**: Ejemplos de normalización de datos de chat y plantillas conversacionales.
- *Nota sobre modelos o APIs gratis*: El repositorio no ofrece APIs gratuitas para consumir ni modelos listos para usar directamente sin infraestructura propia.

## Avisos
- **Requisitos extremos de hardware**: Está pensado para servidores con GPUs NVIDIA empresariales de gama alta (como H100 o arquitecturas Blackwell); no está pensado para funcionar en ordenadores personales estándar.
- **Licencia**: Código bajo licencia de código abierto Apache-2.0.
- **Costos**: Entrenar o ajustar modelos con esta biblioteca requiere alquilar o poseer infraestructura de servidores en la nube con costos elevados.
- **Dificultad técnica**: Muy alta, orientada a ingenieros de computación distribuida y especialistas en clústeres Linux/Docker.

## ¿Sirve para sus proyectos?
**No.** 
Sus proyectos se centran en aplicaciones web, automatizaciones y consumo de APIs de IA gratuitas o modelos ligeros. Megatron-LM es una herramienta de ingeniería pesada para crear o reentrenar modelos desde cero en supercomputadoras; para conectar APIs existentes o crear automatizaciones web resultaría innecesariamente complejo y costoso.
