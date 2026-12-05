# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 7 commits, 300 archivos._

EN UNA LÍNEA: Actualización técnica que añade un nuevo protocolo de comunicación interna y soporte para el modelo Qwen3.8-27B en tarjetas gráficas NVIDIA de última generación.
UTILIDAD: baja

## Qué es
Es un conjunto de herramientas y código creado por NVIDIA para hacer que los modelos de inteligencia artificial grandes funcionen de manera rápida y eficiente dentro de servidores que usan tarjetas gráficas (GPUs) de la marca NVIDIA.

## Qué cambió
* **Nuevo sistema de comunicación interna:** Se integraron contratos y definiciones de mensajes (usando la tecnología Protobuf sobre ZeroMQ) para comunicar el motor de ejecución con sus componentes internos de forma más estructurada y segura.
* **Soporte para Qwen3.8-27B:** Se añadió soporte experimental para correr este modelo cuantizado (en formato NVFP4, que reduce el tamaño en memoria) en tarjetas gráficas con arquitectura Blackwell (como la RTX PRO 6000).
* **Eliminación de código antiguo:** Se retiró la versión previa (V1) del modelo MiniMax-H3 en el área de generación visual, dejando únicamente la versión moderna (V2).
* **Actualización de dependencias:** Se elevó el requisito obligatorio de la librería `protobuf` a la versión 6.33.6 o superior.
* **Pruebas en nuevos chips:** Se añadieron pruebas automáticas preparadas para servidores con chips de alta gama (H100, B200 y B300).

## Cosas útiles
* No ofrece APIs gratuitas en la nube ni modelos descargables sin coste de infraestructura.
* Para desarrolladores avanzados con servidores propios, contiene código y ejemplos de cómo optimizar operaciones matemáticas complejas (kernels de CUDA y CUTLASS) para exprimir al máximo GPUs NVIDIA modernas.

## Avisos
* **Hardware indispensable y muy costoso:** Requiere forzosamente contar con tarjetas gráficas dedicadas de NVIDIA de nivel profesional o empresarial (Blackwell, Hopper, Ada). No funciona en computadoras normales sin GPU potente.
* **Licencia del software:** El código fuente del proyecto usa licencia permisiva de código abierto (Apache 2.0).
* **Restricciones de licencias en modelos:** El texto advierte explícitamente que modelos concretos (como MiniMax-H3) tienen restricciones legales de uso según el territorio donde se utilicen.
* **Dificultad técnica:** Requiere conocimientos avanzados de compilación, controladores de NVIDIA y desarrollo en C++ y Python.

## ¿Sirve para sus proyectos?
**No.** Sus proyectos se centran en automatizaciones, aplicaciones web y uso de IA gratuita mediante conectores de APIs o modelos propios ligeros. Este repositorio no es un servicio ni una API para consumir por internet, sino un motor de bajo nivel pensado exclusivamente para centros de datos y computadoras con tarjetas gráficas profesionales de coste muy elevado.
