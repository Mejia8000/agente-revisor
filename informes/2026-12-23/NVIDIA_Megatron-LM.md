# NVIDIA/Megatron-LM

_Se revisaron los cambios: 7 commits, 65 archivos._

EN UNA LÍNEA: Actualización del sistema de entrenamiento distribuido de NVIDIA para admitir modelos Kimi-Linear, mejorar el rendimiento de redes MoE y guardar configuraciones cuantizadas con ModelOpt.
UTILIDAD: baja

## Qué es
Megatron-LM es una herramienta técnica creada por NVIDIA para entrenar y ajustar modelos de lenguaje gigantescos repartiendo el trabajo entre decenas o cientos de tarjetas gráficas profesionales trabajando en equipo.

## Qué cambió
- **Conversión de modelos Kimi-Linear:** Se añadió un conector (puente) para transformar los pesos de los modelos `moonshotai/Kimi-Linear-48B-A3B` entre el formato de Hugging Face y Megatron.
- **Mejoras en modelos MoE (Mezcla de Expertos):** Se optimizó la comunicación con *Transformer Engine*, permitiendo capturar partes del proceso mediante gráficos CUDA para reducir la carga del procesador (CPU) y acelerar el cálculo.
- **Soporte de ModelOpt:** Al guardar y cargar puntos de control (checkpoints), ahora se conserva la información de modelos comprimidos o cuantizados creados con la herramienta NVIDIA ModelOpt.
- **Ajustes en el sistema de memoria distribuida (MFSDP v2):** Se limpió la forma en que se miden los pesos y gradientes distribuidos, eliminando métodos viejos de precarga.
- **Control de reinicios:** Se añadieron parámetros para vigilar el progreso y fijar límites de reintentos automáticos si un proceso de entrenamiento falla.

## Cosas útiles
- **Modelos soportados:** Da soporte para convertir y entrenar los modelos abiertos `moonshotai/Kimi-Linear-48B-A3B-Base` y `-Instruct`.
- No ofrece APIs web gratuitas ni herramientas listas para usar en proyectos ligeros; todo el código está orientado al entrenamiento avanzado en clústeres de servidores.

## Avisos
- **Requisitos de hardware extremos:** Requiere tarjetas gráficas empresariales con soporte CUDA avanzado; varias de las mejoras están pensadas específicamente para hardware de última generación como NVIDIA Hopper o Blackwell (GB200).
- **Dependencias técnicas complejas:** Requiere paquetes especializados como `transformer_engine` (versión 2.21 o superior) y, para Kimi-Linear, bibliotecas adicionales como `flash-linear-attention` (`fla`).
- **Licencia:** Código abierto bajo la licencia Apache 2.0.
- **Costos:** Ponerlo en marcha en la nube implica alquilar servidores con varias tarjetas GPU de nivel empresarial, lo que tiene un costo económico muy elevado.

## ¿Sirve para sus proyectos?
No. Esta herramienta sirve exclusivamente para entrenar y convertir modelos colosales en centros de datos con múltiples tarjetas gráficas. No ofrece funciones para construir aplicaciones web, no sirve para automatizaciones comunes ni incluye conectores para usar APIs de inteligencia artificial gratuitas.
