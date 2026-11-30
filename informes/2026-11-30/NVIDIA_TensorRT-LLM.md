# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 6 commits, 27 archivos._

EN UNA LÍNEA: TensorRT-LLM es una herramienta de NVIDIA para ejecutar modelos de lenguaje grandes rápido en tarjetas gráficas NVIDIA.

UTILIDAD: baja

## Qué es
TensorRT-LLM es un programa de NVIDIA. Sirve para definir y correr modelos de lenguaje (LLMs) de forma eficiente en tarjetas gráficas NVIDIA. Tiene una interfaz de programación en Python y componentes en C++ para organizar la inferencia. El repositorio tiene más de 15 mil estrellas en GitHub.

## Qué cambió
Hechos:
- Se actualizó la guía y el panel de rendimiento para modelos tipo MoE, agregando soporte para la tarjeta Vera Rubin (SM107) y nuevos modelos como DeepSeek v4.1 Flash, Kimi K3.1 Pro, GLM 5.3 Flash, MiniMax M3.1 Flash e Inkling 2 Small.
- Se agregó un nuevo sistema para ejecutar pruebas automáticas en el desarrollo (paquete ci_test_runner y script run_tests.py).
- Se modificó el script slurm_run.sh para usar el nuevo sistema de pruebas en tareas de un solo nodo.
- Se actualizaron librerías en archivos de seguridad (poetry.lock), como lxml, soxr, boto3 y botocore.
- Se corrigió el orden de liberación de memoria TMEM y las esperas de buzón en kernels para GLM-5.2 en arquitectura SM107.
- Se optimizó el parser de herramientas MuseSpark para que no sea lento con muchos espacios en blanco seguidos.
- Se agregaron pruebas de sincronización para kernels GEMM que no necesitan tarjeta gráfica para correr.
- Se agregó una excepción en una prueba de LoRA con MoE y FP8.

Suposiciones (sin confirmar):
- Que los cambios hacen que el software corra más rápido en tarjetas específicas.
- Que las versiones nuevas de las librerías corrigen problemas de seguridad.
- Que el nuevo sistema de pruebas es más estable que el anterior.

## Cosas útiles
- Interfaz de programación en Python para definir LLMs.
- Runtimes de Python y C++ para orquestar inferencia.
- Código de ejemplo para medir rendimiento de MoE (bench_moe).
- Pruebas de sincronización de kernels reutilizables.
- Código fuente disponible públicamente en GitHub.

## Avisos
- Requisito: necesita tarjetas gráficas NVIDIA (especialmente H100, B200, GB200, GB300, Rubin y similares).
- No es un servicio en la nube gratuito: el usuario debe tener el hardware.
- Algunos archivos nuevos usan licencia Apache-2.0, pero el material no muestra la licencia de todo el repositorio.
- Está dirigido a centros de datos y despliegues grandes, no a proyectos pequeños.
- Los cambios son recientes en partes críticas del software, por lo que podrían haber errores no detectados.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. TensorRT-LLM requiere tarjetas gráficas NVIDIA potentes y está hecho para inferencia de alto rendimiento en servidores, no para conectarse a APIs externas ni para apps web ligeras. Si no tiene una GPU NVIDIA compatible, no puede usarlo.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
