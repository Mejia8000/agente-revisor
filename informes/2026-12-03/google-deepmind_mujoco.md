# google-deepmind/mujoco

_Se revisaron los cambios: 18 commits, 63 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de propósito general que agregó soporte experimental de contacto IPC para cuerdas 1D y cizalladura en membranas 2D.

UTILIDAD: media

## Qué es
MuJoCo es un simulador de física de propósito general (Multi-Joint dynamics with Contact). Simula cuerpos rígidos y deformables con contacto. El repositorio google-deepmind/mujoco tiene 18 696 estrellas y contiene código en C/C++ y archivos de Python.

## Qué cambió
- El modo de contacto IPC (experimental) ahora soporta flexes 1D (cuerdas y cables) con radio positivo, además de flexes 2D. Evita que se atraviesen al hacer nudos o bajo impactos rápidos. Se agregó el ejemplo model/flex/knot.xml.
- El parámetro shear ahora también define el módulo de cizalladura en el plano de flexes 2D que se estiran, haciendo la membrana ortótropa (como tela tejida). Antes solo servía para torsión de cuerdas 1D.
- Mejoras de rendimiento en colisiones (caja-esfera, caja-cápsula), solucionador (factorización Cholesky dispersa, núcleos BLAS) y ensamblado de rigidez de flexes.
- La herramienta USD LayerSink escribe poses de cuerpos simulados a una capa SDF y guarda transformaciones de ancestros estáticos.
- Se reorganizaron las funciones de estado de sueño (sleep) en ayudantes independientes para articulaciones, grados de libertad, tendones, actuadores, flexes y sensores.
- Se agregaron pruebas y ejemplos nuevos.

## Cosas útiles
- Código fuente bajo licencia Apache 2.0 (visto en el encabezado de model/flex/knot.xml).
- Ejemplo reutilizable: model/flex/knot.xml (nudos en cuerdas 1D con contacto IPC).
- Documentación técnica en doc/XMLreference.rst, doc/changelog.rst y doc/skills/deformables/SKILL.md.
- Código de ejemplo en C++ para USD (include/mujoco/experimental/usd/layer_sink.h).
- Archivos de prueba en C++ y Python que se pueden reutilizar como referencia.

## Avisos
- El modo IPC está marcado como experimental (hecho).
- El modo IPC no se puede combinar con las banderas fwdinv o sleep, y el solucionador no puede ser PGS (hecho).
- El modo IPC se aplica a todo el modelo (hecho).
- Los vértices de los flexes en modo IPC deben estar sujetos a cuerpos estáticos o a cuerpos alcanzados solo por juntas deslizantes (hecho según el texto).
- El modo IPC asume modelos a escala de metros con flexes de grosor de milímetros; la banda de detección y la velocidad de convergencia están fijas en 3 mm y 0.05 m/s (hecho).
- El compilador advierte sobre triángulos delgados (sliver triangles) en flexes 2D que se estiran; por debajo de aproximadamente 1 grado, la rigidez está mal condicionada para precisión simple (hecho).
- Cambios en el comportamiento de modelos existentes que usan shear en flexes 2D (antes se ignoraba) (hecho).
- Requiere compilar el código C/C++ para usarlo desde esos lenguajes (sin confirmar: se infiere por la estructura del repositorio, pero no se dice explícitamente en el material).
- Tiene enlaces para Python (sin confirmar: hay carpetas de python/, pero el material no confirma que estén publicados o listos para usar).
- No se mencionan costos de uso (sin confirmar: no hay información de precios en el material).

## ¿Sirve para sus proyectos?
No. MuJoCo es un simulador de física especializado, no un conector a APIs de IA, ni un framework para apps web, ni una herramienta de automatización. Solo sería útil si sus proyectos personales con IA necesitan simulación física (por ejemplo, entrenamiento de robótica o aprendizaje por refuerzo), pero eso no se confirma en el material (sin confirmar).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
