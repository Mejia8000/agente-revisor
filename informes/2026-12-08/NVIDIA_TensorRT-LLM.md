# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 20 commits, 154 archivos._

EN UNA LÍNEA: TensorRT-LLM es una biblioteca de NVIDIA para optimizar y ejecutar modelos de lenguaje grandes en GPUs NVIDIA mediante una API de Python.

UTILIDAD: media

## Qué es
Hecho: TensorRT-LLM es un repositorio de NVIDIA con 15,216 estrellas que ofrece una API de Python para definir modelos de lenguaje grandes (LLMs) y ejecutar inferencia eficiente en GPUs NVIDIA.
Hecho: Incluye componentes para crear entornos de ejecución (runtimes) en Python y C++ que coordinan la inferencia.
Hecho: El código está bajo licencia Apache-2.0, según se ve en los encabezados de los archivos nuevos.
Suposición: Se usa principalmente en servidores de inferencia de producción (sin confirmar).

## Qué cambió
Hecho: Se agregó soporte para Python 3.14 y Ubuntu 26.04 en la instalación y en las imágenes de Docker.
Hecho: Se agregó CUDA 13.5.0 como versión soportada.
Hecho: Se agregaron ejemplos y configuraciones para medir el rendimiento de capas de modelos (layer-wise benchmarks) con modelos como Kimi K3.1 y GLM-5.3-Flash.
Hecho: Se actualizaron dependencias de Python (PyYAML, h5py, apache-tvm-ffi, aiperf) con condiciones según la versión de Python.
Hecho: Se agregó un archivo `jenkins/scripts/phase_timeline.py` y un plugin de pytest para subir tiempos de ejecución a OpenSearch.
Hecho: Se movieron varias pruebas de MoE de `test_moe_backend.py` a `test_moe_impl.py` y se creó `test_moe_impl_identity.py`.
Suposición: Todos los cambios están probados y listos para producción (sin confirmar).
Suposición: El soporte para Python 3.14 es estable en todos los sistemas (sin confirmar).

## Cosas útiles
Hecho: API de Python para definir LLMs y optimizar inferencia en GPUs NVIDIA.
Hecho: Ejemplos de código reutilizables en `examples/layer_wise_benchmarks/` para medir rendimiento de capas de modelos.
Hecho: Archivos de configuración YAML para benchmarks de modelos como Kimi K3.1.
Hecho: Herramientas gratuitas (código abierto bajo licencia Apache-2.0).
Suposición: Los ejemplos de código funcionan sin modificar en otros proyectos (sin confirmar).

## Avisos
Hecho: Requiere GPUs NVIDIA y CUDA (se menciona la versión 13.5.0).
Hecho: Requiere Python 3.12 o 3.14 según la configuración.
Hecho: Licencia Apache-2.0 (permisiva, código abierto).
Hecho: Es un proyecto grande y complejo con muchas dependencias.
Límite: Solo funciona en hardware NVIDIA (no es compatible con otras GPUs).
Riesgo: La complejidad del proyecto puede dificultar su uso en proyectos pequeños.
Suposición: No hay costos de licencia por usar el software (sin confirmar, aunque la licencia Apache-2.0 lo sugiere).

## ¿Sirve para sus proyectos?
No. Razón: Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. TensorRT-LLM requiere hardware NVIDIA específico y está orientado a optimizar inferencia de modelos grandes en servidores, lo cual excede lo necesario para conectores a APIs o automatizaciones simples. Además, no es práctico si no se tiene una GPU NVIDIA disponible.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
