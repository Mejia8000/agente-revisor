# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 10 commits, 131 archivos._

EN UNA LÍNEA: TensorRT-LLM de NVIDIA recibió actualizaciones para optimizar la inferencia de modelos de lenguaje en GPUs NVIDIA, incluyendo un nuevo destino para Kimi K3.1 y mejoras en el enrutamiento de solicitudes.

UTILIDAD: baja

## Qué es
TensorRT-LLM es una biblioteca de NVIDIA con una API de Python para definir y ejecutar Modelos de Lenguaje Grandes (LLM) de forma eficiente en GPUs NVIDIA. Incluye optimizaciones de inferencia y runtimes de Python y C++. (hecho)

## Qué cambió
- Se agregó soporte para el modelo Kimi K3.1 Pro con un nuevo destino de rendimiento llamado helix8 para GPUs sm_103. (hecho)
- Se agregó una opción `queue_order` con el valor `shortest_previous_turn` para el enrutador de servidores de generación en servicio desagregado. (hecho)
- Se actualizaron documentos de implementación para Kimi K3.1 y servicio desagregado. (hecho)
- Se modificaron pruebas de C++ del administrador de caché KV para agregar sincronización de dispositivos. (hecho)
- Se actualizaron scripts de integración continua (CI) para limpiar procesos huérfanos y manejar tiempos de espera de pruebas. (hecho)
- Se agregaron y actualizaron archivos de licencia y atribución de muchos componentes de terceros. (hecho)
- Se actualizó el esquema de configuración del servicio para validar la nueva opción `queue_order`. (hecho)
- Se actualizaron archivos de dependencias en ejemplos de escaneo de seguridad. (hecho)
- El nuevo destino helix8 mejora el rendimiento en GB300. (sin confirmar)
- La opción `shortest_previous_turn` reduce tiempos de espera en tráfico de agentes. (sin confirmar)

## Cosas útiles
- API de Python para definir LLMs y ejecutar inferencia en GPUs NVIDIA.
- Ejemplos de código en C++ y Python para pruebas y despliegue.
- Documentación de despliegue para Kimi K3.1 Pro y servicio desagregado.
- Herramientas de atribución de licencias para componentes de terceros.
- Ejemplo de configuración YAML para `queue_order: shortest_previous_turn`.

## Avisos
- Requiere GPUs NVIDIA (específicamente menciona arquitecturas sm_100, sm_103, sm_107).
- Algunas características dependen de hardware específico como memoria multicast (MNNVL) y NVLink.
- Las licencias de terceros incluyen Apache 2.0, MIT, BSD, GPL y otras; hay que revisar cada componente.
- El código es complejo y está orientado a despliegues a gran escala.
- No se mencionan costos directos, pero el uso de GPUs NVIDIA puede tener costos de infraestructura.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. TensorRT-LLM está especializado en optimizar inferencia en GPUs NVIDIA para servidores a gran escala, no es una herramienta simple para conectar a APIs gratuitas ni para automatizaciones web básicas. Además, requiere hardware NVIDIA específico y conocimientos avanzados de configuración.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
