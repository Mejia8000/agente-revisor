# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 44 commits, 300 archivos._

EN UNA LÍNEA: TensorRT-LLM de NVIDIA es un repositorio de código abierto con API de Python y kernels en C++ para ejecutar modelos de lenguaje grandes de forma eficiente en tarjetas NVIDIA GPU.

UTILIDAD: alta

## Qué es
- Repositorio NVIDIA/TensorRT-LLM con 15,339 estrellas.
- Proporciona una API de Python para definir modelos de lenguaje grandes (LLM).
- Soporta optimizaciones para hacer inferencia eficiente en tarjetas NVIDIA GPU.
- Contiene componentes en Python y C++ para crear tiempos de ejecución que coordinan la inferencia.
- Los archivos nuevos y modificados muestran encabezados de licencia Apache-2.0.

## Qué cambió
- 44 commits desde la última revisión.
- Cambios en el administrador de caché KV: permite cambiar el tamaño sin mover páginas mientras hay cachés activas, y libera memoria física de la GPU.
- Mejoras en el balanceo de carga de MoE (mezcla de expertos): señales entre CPU y GPU y soporte para varios rangos.
- Nuevos kernels CUDA para DSpark stage 0 en arquitectura SM103.
- Nuevos kernels Engram para SM103 con operaciones de puerta y colapso.
- Soporte para multicast en UserBuffers (comunicación entre GPUs).
- Servidor gRPC directo para rango 0 y anillo de memoria compartida (POSIX SHM) para postprocesamiento.
- Actualización de encabezados de derechos de autor al año 2026.
- Nuevas pruebas unitarias para el relleno de enrutamiento MoE.
- Cambios en documentación: paneles de rendimiento MoE, guía de atención dispersa, servicio desdisgregado, decodificación guiada y decodificación especulativa.

## Cosas útiles
- API de Python para definir y ejecutar LLM (código abierto y gratis).
- Códigos de ejemplo en C++ y Python reutilizables (kernels, enlaces de Python, pruebas unitarias).
- Herramientas de referencia (benchmarks) para modelos MoE.
- Ejemplos de configuración para modelos como DeepSeek, Qwen, GLM y Kimi.
- Código de kernels CUDA para arquitecturas SM100, SM103 y SM107.

## Avisos
- Requiere tarjetas NVIDIA GPU para la inferencia acelerada (sin confirmar que funcione bien solo en CPU).
- Muchos cambios requieren arquitecturas específicas de NVIDIA (SM103, SM107, etc.) (sin confirmar que funcione en tarjetas más antiguas).
- Algunas funciones están marcadas como prototipo o experimental (sin confirmar que estén listas para producción).
- Licencia Apache-2.0.
- El código es principalmente C++ y CUDA; necesita compilación para usar los kernels (sin confirmar que haya binarios precompilados).
- Algunos cambios afectan solo a tarjetas de centros de datos (GB200, GB300, H100, etc.).
- No se mencionan costos en el material (sin confirmar costos de uso en la nube).

## ¿Sirve para sus proyectos?
Sí, si sus proyectos personales usan tarjetas NVIDIA GPU y quieren ejecutar modelos de lenguaje grandes con inferencia optimizada. El repositorio tiene API de Python y ejemplos de código reutilizables para conectores a APIs y modelos propios. No sirve si no tiene tarjetas NVIDIA GPU o si solo quiere apps web simples sin IA local (sin confirmar que se adapte a su caso específico sin probarlo).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
