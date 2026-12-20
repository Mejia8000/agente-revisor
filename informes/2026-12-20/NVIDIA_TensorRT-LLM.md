# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 10 commits, 48 archivos._

EN UNA LÍNEA:
NVIDIA actualiza TensorRT-LLM mejorando el reparto de tareas entre servidores por red (gRPC) y optimizando el rendimiento interno del motor en Python.

UTILIDAD:
Baja

## Qué es
TensorRT-LLM es una biblioteca de programación creada por NVIDIA para hacer que los modelos de lenguaje grandes (inteligencias artificiales de texto) funcionen de la manera más rápida posible en tarjetas gráficas (GPU) de NVIDIA.

## Qué cambió
- **Conexión avanzada entre servidores (servicio desagregado por red):** Se implementó la comunicación mediante gRPC para dividir el trabajo del modelo (separar el proceso que lee el texto de entrada del proceso que genera las palabras de respuesta en distintos servidores o tarjetas), intercambiando el estado de la memoria caché y eventos de sincronización.
- **Optimización de memoria en Python:** Se eliminaron copias redundantes de objetos durante la preparación de datos y la búsqueda de gráficos de ejecución en la GPU (CUDA graphs), reduciendo el consumo innecesario de procesador.
- **Corrección en subprocesos:** Se configuró para que los trabajadores que procesan la salida utilicen específicamente el método `fork` (copia rápida del proceso en memoria) en los sistemas que lo admiten.
- **Mantenimiento interno:** Se cambiaron rutas de descargas internas de NVIDIA, se actualizaron versiones de librerías secundarias en los archivos de bloqueo (`poetry.lock`) y se ajustaron pruebas automáticas de desarrollo.

## Cosas útiles
- **Ejemplos de pruebas en Python:** El archivo `tests/unittest/llmapi/engine_client/test_engine_grpc_disagg.py` contiene ejemplos detallados de cómo simular y probar servidores gRPC para modelos distribuidos.
- No se incluyen modelos nuevos ni accesos a APIs gratuitas en estos cambios.

## Avisos
- **Requisitos de hardware:** Requiere tarjetas gráficas (GPU) NVIDIA compatibles y controladores CUDA actualizados. Gran parte de estas mejoras están dirigidas a entornos de varios chips de alta gama (como servidores Hopper o Blackwell; compatibilidad y utilidad en tarjetas domésticas sin confirmar).
- **Licencia:** El repositorio utiliza la licencia de código abierto Apache 2.0.
- **Costos:** El software es gratuito, pero ejecutar estos modelos a este nivel requiere hardware propio de alto costo o alquilar servidores en la nube.
- **Complejidad:** La configuración de servicio desagregado y gRPC es avanzada y está pensada para centros de datos o ingenieros de infraestructura.

## ¿Sirve para sus proyectos?
**No.** 
Sus proyectos se centran en automatizaciones, aplicaciones web y uso de APIs gratuitas o modelos ligeros. TensorRT-LLM está orientado a exprimir hardware físico especializado de NVIDIA en entornos de producción o servidores propios de alta capacidad; para conectar APIs existentes o crear automatizaciones web no aporta ventajas directas y añade una complejidad de instalación y mantenimiento innecesaria.
