# NVIDIA/Megatron-LM

_Se revisaron los cambios: 14 commits, 135 archivos._

EN UNA LÍNEA: NVIDIA actualizó Megatron-LM, un marco de trabajo gratuito para entrenar y ajustar modelos de IA generativa en muchas tarjetas gráficas al mismo tiempo, con nuevas recetas para modelos populares y cambios en el reparto de trabajo entre tarjetas.

UTILIDAD: baja

## Qué es
- Megatron-LM es un marco de trabajo de código abierto de NVIDIA para el entrenamiento previo y el ajuste posterior de modelos de IA generativa.
- Está diseñado para entrenamiento distribuido, es decir, usar muchas tarjetas gráficas en paralelo.
- El repositorio tiene 18,813 estrellas.
- El material muestra cambios recientes (14 cambios guardados) en código, documentación, recetas de modelos y pruebas.

## Qué cambió
- El modo predeterminado para repartir tokens en modelos de expertos mezclados (MoE) pasó a ser "flex" con la tecnología NCCL-EP.
- Se agregaron recetas de ajuste supervisado (SFT) nativas para: Moonlight-16B-A3B, Inkling 2 Small, K-EXAONE 2.0, MiniMax-M3, GLM-5, GLM-5.2, Llama 3, Llama 3.1 y Llama 3.2.
- Se corrigieron errores en la inferencia relacionados con expertos paralelos y toma de muestras especulativa.
- Se agregaron funciones de toma de muestras especulativa a las partes internas de inferencia.
- La documentación se publica automáticamente cada día a las 10:00 UTC desde la rama principal.
- Se agregaron guías y archivos de instrucciones para validar modelos nuevos (fases 1 y 2).
- La tecnología DeepEP versión 1 quedó obsoleta; se recomienda usar NCCL-EP.
- Muchos archivos de prueba se actualizaron porque el modo predeterminado cambió.

## Cosas útiles
- Recetas de entrenamiento y ajuste en el lenguaje de programación Python para varios modelos grandes (gratis y reutilizables).
- Archivos de instrucciones gratuitos para validar modelos y comparar resultados: validate_logits.py, verify_training.py, verify_layouts.py, verify_resume.py.
- Guías para agregar soporte de modelos nuevos al marco de trabajo.
- Plantilla de chat para Inkling 2.
- Todo el código es de acceso gratuito bajo la licencia Apache-2.0.

## Avisos
- Requiere muchas tarjetas gráficas y conocimientos avanzados de entrenamiento distribuido; no es una herramienta ligera.
- Algunas recetas están marcadas como "tempranas y no optimizadas" (sin confirmar que funcionen bien en proyectos reales).
- Se necesitan instalar dependencias como PyTorch, Transformer Engine y, en algunos casos, NCCL.
- DeepEP versión 1 está obsoleto y se eliminará en una versión futura (sin confirmar fecha exacta).
- Algunos modelos tienen acceso restringido en la plataforma Hugging Face.
- No se mencionan costos por usar el software, pero el hardware necesario (tarjetas gráficas en la nube o propias) tiene costo.
- Licencia Apache-2.0: permite uso gratuito, pero hay que revisar sus términos.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Megatron-LM está hecho para entrenar modelos grandes en conjuntos de computadoras conectadas con muchas tarjetas gráficas, no para crear apps web, conectores simples a APIs o automatizaciones ligeras. Aunque el código es gratis y se puede consultar, necesita infraestructura pesada y conocimientos avanzados, por lo que no es útil para esos proyectos específicos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
