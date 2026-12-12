# NVIDIA/Megatron-LM

_Se revisaron los cambios: 16 commits, 80 archivos._

EN UNA LÍNEA: NVIDIA actualizó Megatron-LM con nuevas recetas de entrenamiento para varios modelos de IA, cambió la librería cuDNN a la versión 1.35 y eliminó pruebas de MBridge de su sistema automático de pruebas.

UTILIDAD: baja

## Qué es
Hecho: Megatron-LM es un framework de NVIDIA para entrenar y ajustar modelos de IA generativa de forma distribuida en muchas GPUs.
Hecho: El repositorio tiene 18,688 estrellas en GitHub.
Hecho: El material muestra 16 cambios recientes y muchas modificaciones de código en entrenamiento, exportación de modelos y pruebas automáticas.

## Qué cambió
Hecho: Se agregaron recetas de entrenamiento para DeepSeek-V3, Moonlight, GLM-5, Kimi K3, MiniMax-M3, Nemotron-3, Qwen3.5 y Qwen3.8-Flash-Next.
Hecho: Se actualizó la librería nvidia-cudnn-frontend de la versión 1.33 a la 1.35.
Hecho: Se eliminó la prueba downstream de Megatron-Bridge (MBridge) del archivo de integración continua (CI).
Hecho: Ahora se pueden exportar borradores EAGLE-3 con ModelOpt en cualquier configuración TP/PP.
Hecho: Se expusieron helpers públicos de NCCL M2N para reorganizar pesos (resharding).
Hecho: Se actualizaron valores esperados (golden values) de pruebas funcionales.
Suposición: Las nuevas recetas funcionan correctamente en hardware real. (sin confirmar)
Suposición: Eliminar MBridge de CI no afecta la calidad del código. (sin confirmar)

## Cosas útiles
Hecho: Hay ejemplos de código para exportar checkpoints de EAGLE y Medusa.
Hecho: Hay recetas de entrenamiento listas para usar con modelos específicos.
Hecho: Hay pruebas unitarias nuevas que se pueden revisar como referencia.
Suposición: El código de exportación es reutilizable en proyectos propios. (sin confirmar)

## Avisos
Hecho: Este framework está diseñado para entrenamiento distribuido en muchas GPUs (los ejemplos muestran configuraciones de 8, 16, 64, 256 y 512 GPUs).
Hecho: Las recetas son de "entrenamiento desde cero" con datos simulados (mock), no descargan pesos reales de modelos.
Hecho: Se requiere NCCL 2.30.5 o más nuevo para algunas funciones de reorganización de pesos.
Hecho: La versión 1.35 de cuDNN-frontend requiere que ciertas dimensiones de cabeza de clave sean múltiplos de 64 para el backend Transformer Engine.
Suposición: El uso en producción tiene costos altos de hardware y nube. (sin confirmar)

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Megatron-LM necesita muchas GPUs potentes y está enfocado en entrenamiento a gran escala, no en integración simple de APIs ni automatizaciones web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
