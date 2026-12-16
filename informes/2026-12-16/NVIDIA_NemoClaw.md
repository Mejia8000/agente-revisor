# NVIDIA/NemoClaw

_Se revisaron los cambios: 5 commits, 50 archivos._

EN UNA LÍNEA: NVIDIA agregó soporte para ejecutar agentes de IA en RTX Spark con WSL2, reutilizar cachés de inferencia entre pruebas y verificar la identidad de la GPU N1X en desarrollo.
UTILIDAD: baja

## Qué es
Hecho: NemoClaw es un repositorio de NVIDIA. Según su descripción, permite ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw dentro de NVIDIA OpenShell con inferencia gestionada.
Hecho: los archivos nuevos muestran la licencia Apache-2.0 en sus encabezados.
Hecho: el material reporta 23 213 estrellas.
Suposición: que el proyecto está listo para usar sin configuración adicional — sin confirmar.

## Qué cambió
Hecho: se agregó un archivo para definir el alcance de características nuevas (scope-feature).
Hecho: se agregó soporte para el hardware "rtx-spark" (RTX Spark bajo WSL2) en los flujos de integración continua y en el código Rust.
Hecho: se agregó código para guardar y reutilizar cachés del motor de inferencia (vLLM, kernels de FlashInfer y Triton, resultados de autotune) entre casos de prueba.
Hecho: se agregó detección de la GPU N1X en desarrollo (nombre genérico, ID de PCI 10de:2e2a, compute capability 12.1) solo en hosts ARM64 con WSL2.
Hecho: se modificó el cálculo de memoria para RTX Spark en WSL2, separando el carveout de GPU de la RAM de Windows/WSL.
Hecho: se agregaron ejemplos de despliegue para Hermes y OpenClaw en RTX Spark con WSL2.
Hecho: se actualizó la documentación de límites y se dejaron de citar issues cerrados.
Suposición: que todos estos cambios están disponibles en una versión publicada — sin confirmar.

## Cosas útiles
Hecho: ejemplo de YAML para Hermes en RTX Spark con WSL2 (hermes-windows-wsl2-rtx-spark.yaml).
Hecho: ejemplo de YAML para OpenClaw en RTX Spark con WSL2 (openclaw-windows-wsl2-rtx-spark.yaml).
Hecho: README del ejemplo con configuración de memoria y GPU.
Hecho: código en Rust para manejar cachés de motor de inferencia (engine_cache.rs).
Hecho: licencia Apache-2.0 en los archivos nuevos, que permite reutilización según lo que muestra el material.
Suposición: que estos ejemplos se pueden copiar y usar en otros proyectos sin cambios — sin confirmar.

## Avisos
Hecho: el material menciona requisitos de hardware específicos, como RTX Spark, DGX Station o DGX Spark.
Hecho: para RTX Spark se requiere host ARM64 con WSL2, una sola GPU observada, identidad de PCI 10de:2e2a y compute capability 12.1.
Hecho: el material dice que el registro de proveedores (nvidia.github.io/nemoclaw) no está publicado y se instala desde un espejo de archivos del paquete.
Hecho: el documento de límites del material indica que no hay política de soporte ni calificación empresarial, y que varios estados están "no verificados".
Suposición: que no hay costos ocultos — sin confirmar (el material no habla de precios).
Suposición: que los modelos mencionados son gratuitos — sin confirmar.
Riesgo: requiere hardware NVIDIA específico y no se confirma que funcione en computadoras comunes sin GPU compatible.

## ¿Sirve para sus proyectos?
No. Según lo que muestra el material, NemoClaw está enfocado en infraestructura de inferencia para agentes con hardware NVIDIA específico (RTX Spark, DGX, WSL2, ARM64). El material no menciona conectores a APIs gratuitos, modelos propios sin GPU NVIDIA, apps web ni automatizaciones generales. Tampoco confirma que sea gratuito para proyectos personales. Por lo tanto, no parece adecuado para los proyectos descritos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
