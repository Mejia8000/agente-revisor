# NVIDIA/Megatron-LM

_Se revisaron los cambios: 5 commits, 84 archivos._

EN UNA LÍNEA: Megatron-LM reorganiza sus recetas de modelos y añade operaciones aceleradas de bajo nivel para entrenar arquitecturas complejas en centros de datos.

UTILIDAD: baja

## Qué es
Es un sistema desarrollado por NVIDIA para entrenar modelos de inteligencia artificial muy grandes repartiendo el trabajo entre decenas, cientos o miles de tarjetas gráficas empresariales.

## Qué cambió
- **Núcleos acelerados para capas residuales:** Se programaron rutinas especiales de bajo nivel (usando Triton y Gluon) que combinan la suma residual, la normalización (RMSNorm) y la preparación de datos en un solo paso, reduciendo transferencias de memoria.
- **Ajuste en Gemma 4 MoE:** Se corrigió la asignación interna para que el modelo conserve correctamente los grupos de paralelismo de tensores (TP) y de contexto (CP) en las capas de incrustación y posición.
- **Reorganización de recetas:** Se reordenaron las carpetas de recetas de entrenamiento de varios modelos (como DeepSeek-V3, GLM-5, Qwen, Nemotron-3, Kimi-K3 y MiniMax-M3) para separarlas por variante de modelo y tipo de tarjeta.
- **Ajustes internos:** Se retiró una prueba de optimización previa (Muon MFSDP) de las listas de verificación y se actualizó el rol de turnos de guardia del equipo.

## Cosas útiles
- **Ejemplos de comandos distribuidos:** Los archivos de recetas renombrados muestran cómo estructurar comandos con `torch.distributed.run` para tareas con múltiples nodos y GPUs.
- **Referencia técnica en Triton/Gluon:** El directorio `megatron/core/fusions/wide_residual_shortcut/` sirve como ejemplo técnico avanzado para desarrolladores que estudien cómo programar operaciones personalizadas para tarjetas gráficas modernas.
- *Nota sobre recursos gratuitos:* No contiene modelos listos para descargar gratis de uso personal ni APIs gratuitas para integrar en aplicaciones.

## Avisos
- **Hardware muy exclusivo:** Las nuevas funciones de fusión para entrenamiento exigen explícitamente tarjetas NVIDIA GB300 (familia Blackwell con especificaciones fijas de memoria y procesadores de flujo); no funcionan en GPUs domésticas comunes.
- **Costos extremadamente altos:** Las configuraciones del repositorio están diseñadas para ejecutarse en entornos masivos (desde 8 hasta 1024 GPUs como H100 o GB200/GB300), lo cual representa un costo inaccesible para proyectos individuales o gratuitos.
- **Restricciones matemáticas estrictas:** Las nuevas operaciones exigen parámetros precisos (dimensiones múltiplos de 32 o 1024, límites de tokens por llamada y eliminación de ciertas funciones como dropout o sesgos).
- **Licencia:** El código incluye avisos de derechos reservados de NVIDIA (*sin confirmar* los términos de redistribución específicos en esta actualización, aunque habitualmente el proyecto usa licencia Apache 2.0).

## ¿Sirve para sus proyectos?
No. Sus proyectos consisten en aplicaciones web, automatizaciones y conectores a APIs gratuitas. Megatron-LM no es una librería para consumir APIs ni para crear sitios web; es una herramienta pesada de ingeniería para entrenar modelos masivos desde cero en infraestructuras multimillonarias. Para sus necesidades resultaría innecesariamente compleja e inutilizable sin tarjetas gráficas de centro de datos.
