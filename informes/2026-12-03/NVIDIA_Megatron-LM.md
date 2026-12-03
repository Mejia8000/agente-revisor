# NVIDIA/Megatron-LM

_Se revisaron los cambios: 2 commits, 35 archivos._

EN UNA LÍNEA: NVIDIA actualizó su código Megatron-LM para entrenar modelos de lenguaje grandes con gráficos CUDA y conexiones mHC, y cambió quién revisa el código de distilación.
UTILIDAD: baja

## Qué es
Hechos:
- Megatron-LM es un repositorio de NVIDIA con 18.614 estrellas para investigar el entrenamiento de modelos transformer a gran escala.
- Los cambios más recientes activan gráficos CUDA de Transformer Engine y gráficos de iteración completa para una función llamada mHC.
- Se movió la revisión del código de distilación posterior al entrenamiento a un equipo específico de NVIDIA.
- Se agregaron documentos y pruebas para entrenar modelos híbridos con mHC y gráficos CUDA.

Suposiciones (sin confirmar):
- mHC es una técnica interna de NVIDIA para conectar capas del modelo; el material no explica qué significa exactamente la sigla.
- Los cambios ya están listos para usar en entornos reales; el material solo muestra el código y las pruebas.

## Qué cambió
Hechos:
- Documentación: nueva guía sobre cómo usar mHC con gráficos CUDA, con comandos de ejemplo y límites.
- Código: se modificaron decenas de archivos dentro de `megatron/core` para soportar gráficos CUDA en capas híbridas, MoE, MTP y recompute selectivo.
- Pruebas: se agregaron archivos de prueba nuevos y casos funcionales con valores de referencia para GPU H100.
- Gestión de código: el equipo de post-training de NVIDIA ahora es dueño de la carpeta de distilación.

Suposiciones (sin confirmar):
- Que todos estos cambios funcionan juntos sin errores en cualquier computadora; las pruebas solo se mencionan para GPUs NVIDIA específicas.

## Cosas útiles
Hechos:
- Ejemplos de comandos en la documentación para activar mHC con gráficos CUDA, por ejemplo: `--enable-mhc-connections --cuda-graph-impl transformer_engine --cuda-graph-modules attn moe_router moe_preprocess`.
- Código de ejemplo en Python para pruebas de gráficos CUDA y entrenamiento con mHC.
- Archivos de configuración de prueba (`model_config.yaml`) y valores esperados (`golden_values...json`) para validar resultados.
- Todo es de acceso público en el repositorio.

Suposiciones (sin confirmar):
- Que estos ejemplos se pueden copiar y usar en proyectos personales sin cambios; requieren hardware y software específicos.
- Que no hay modelos gratuitos listos para usar; el material solo muestra ejemplos de código y configuración.

## Avisos
Hechos:
- El código requiere GPUs NVIDIA; las pruebas mencionan H100 y GB200.
- Algunas funciones solo funcionan con Transformer Engine y versiones específicas de PyTorch, por ejemplo TE 2.10 o 2.18 y NGC PyTorch 26.08.
- Límites: no soporta offloading de activaciones, solapamiento de comunicación de expertos, ni ciertos tamaños de secuencia dinámicos en algunos modos.
- Riesgo: puede haber errores de memoria del allocador en PyTorch 26.08 que el código no corrige.
- No se menciona una licencia específica en el material.

Suposiciones (sin confirmar):
- Que es gratis para uso personal; no se muestra la licencia en el material.
- Que no cuesta dinero usarlo; depende del hardware en la nube o propio.

## ¿Sirve para sus proyectos?
No.
Por qué: Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Este código es para entrenar modelos transformer muy grandes en clusters con GPUs NVIDIA, no para crear apps web, conectores simples ni automatizaciones ligeras. Además, requiere hardware caro y conocimientos avanzados.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
