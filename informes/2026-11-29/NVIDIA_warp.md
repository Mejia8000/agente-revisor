# NVIDIA/warp

_Se revisaron los cambios: 1 commits, 7 archivos._

EN UNA LÍNEA: NVIDIA reescribió la documentación y los ejemplos de Warp para conectar sus funciones con cuTile, una herramienta de kernels en Python para GPU.

UTILIDAD: baja

## Qué es
- Warp es un framework de Python de NVIDIA para simulación, robótica y machine learning acelerado por GPU.
- El repositorio tiene 7370 estrellas.
- cuTile es una tecnología de NVIDIA para escribir kernels en Python que se ejecutan en GPU.
- Este cambio permite exportar una función de Warp (@wp.func) para que un kernel escrito en cuTile Python pueda llamarla, elemento por elemento.
- El punto de entrada es la función warp.experimental.cutile.export_func.

## Qué cambió
- Se agregó "cutile" a los archivos de generación automática de documentación en los procesos de integración continua (Linux y Windows).
- Se agregó el enlace a la documentación de cuTile en el archivo de configuración de la documentación (docs/conf.py).
- Se reescribió la guía de usuario de interoperabilidad con cuTile: ahora incluye requisitos, ejemplos de código, reglas de llamada, tipos soportados, limitaciones y solución de problemas.
- Se actualizó el código fuente (warp/_src/cutile.py): cambió nombres internos (por ejemplo, TILE por TILE_SIZE) y mensajes de error.
- Se actualizó el ejemplo de red neuronal para distancia con signo (example_cutile_neural_sdf.py).
- Se actualizaron las pruebas automáticas (test_cutile.py) para coincidir con los nuevos nombres y mensajes.

## Cosas útiles
- API gratuita: warp.experimental.cutile.export_func.
- Ejemplo reutilizable: calcular la distancia con signo a una malla triangular desde un kernel cuTile.
- Ejemplo reutilizable: red neuronal DeepSDF que combina Warp y cuTile en la misma GPU.
- Instalación gratuita con: pip install "warp-lang[cutile]"
- Código de ejemplo y documentación dentro del repositorio.

## Avisos
- Requisitos: GPU con capacidad de cómputo 8.0 o superior, driver R580 o superior, CUDA 13.5, cuTile Python 1.8.1 o superior y el compilador tileiras de CUDA Toolkit 13.5.
- Solo funciona en GPU. No está disponible en macOS.
- Es experimental: puede cambiar sin aviso formal.
- No soporta los tipos float16, bfloat16 ni bool.
- No soporta diferenciación automática (solo cálculo hacia adelante).
- No se integra con la captura de gráficos de API de Warp (APIC).
- Licencia: no se menciona en el material revisado.
- Costo: el software es gratis, pero requiere hardware y toolkit específicos.
- sin confirmar: se asume que la nueva documentación es más clara, pero el material solo muestra una reescritura de documentos y ejemplos.

## ¿Sirve para sus proyectos?
No. Está enfocado en simulación avanzada y kernels de GPU de bajo nivel, no en conectores a APIs, apps web ni automatizaciones típicas. Además requiere una GPU NVIDIA compatible y CUDA 13.5, lo cual excede lo habitual en proyectos personales con IA gratis o apps web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
