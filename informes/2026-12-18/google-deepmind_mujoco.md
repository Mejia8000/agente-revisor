# google-deepmind/mujoco

_Se revisaron los cambios: 26 commits, 58 archivos._

EN UNA LÍNEA: MuJoCo recibió 26 commits que mejoran su motor de física, el visor web Studio, el soporte para Windows (MinGW) y el filtrado de objetos durmientes.
UTILIDAD: alta

## Qué es
MuJoCo es un simulador de física de propósito general para dinámica de múltiples articulaciones con contacto. Incluye motor en C/C++, enlaces para Python, aceleración en GPU con MuJoCo Warp y un visor web llamado Studio.

## Qué cambió
Hechos del material:
- 26 commits desde la última revisión.
- Se agregaron fuerzas de adhesión para contactos flexibles y fuerzas pasivas balanceadas.
- Se corrigió el escalado de distancia y la verificación de duplicados en ccd_hfield_kernel.
- El visor web Studio ahora registra activos pre-cargados (MEMFS), descarga modelos por partes con chunking equilibrado y valida tamaños de fragmentos HTTP.
- Se agregaron materiales PBR tipo cubemap (pbr_cube, pbr_cube_transparent, pbr_cube_reflect) para metalicidad y rugosidad escalar.
- Se corrigieron errores de compilación en MinGW.
- Se optimizó la detección de contactos IPC con pre-culling por AABB barrido y extracción perezosa de vértices y aristas de geométricas estáticas (se afirma hasta 2.01x más rápido en escenas densas estáticas: sin confirmar).
- Se filtran objetos flexibles y tendones durmientes en el integrador discreto y en el cálculo de fuerzas.
- Se validan y limitan las cajas envolventes (AABB) al cargar mallas SDF definidas por el usuario.
- Se actualizó la documentación de devoluciones de llamada (callbacks) de mjwarp.
- Se agregaron pruebas nuevas para colisiones continuas, IPC, sueño de objetos y mallas SDF.

## Cosas útiles
- Código fuente en C/C++ y Python (reutilizable).
- Enlaces oficiales para Python (mujoco) y MuJoCo Warp (GPU).
- Visor web Studio para apps web.
- Ejemplos de código en la carpeta test/.
- Materiales Filament PBR (pbr_cube, pbr_cube_transparent, pbr_cube_reflect).
- Archivo de prueba para mallas SDF (test/render/testdata/pbr_cube.xml).

## Avisos
- Requiere compilar con CMake o Bazel para usar desde C++.
- Algunos cambios son específicos de MinGW (Windows) y pueden no aplicar en otros sistemas.
- El visor web Studio depende de Emscripten/WASM.
- La licencia general del repositorio no se muestra completa en el material; los archivos nuevos tienen encabezado Apache 2.0 (sin confirmar para todo el repositorio).
- Los cambios en el núcleo de colisiones (IPC/CCD) pueden cambiar el comportamiento de simulaciones existentes; se recomienda probar antes de actualizar.
- No se mencionan costos de uso (software de código abierto).

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis, apps web y automatizaciones porque tiene enlaces oficiales para Python, un visor web (Studio) y es software de código abierto. Se puede usar para conectores a APIs y modelos propios de física o IA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
