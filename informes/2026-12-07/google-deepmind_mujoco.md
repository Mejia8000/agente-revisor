# google-deepmind/mujoco

_Se revisaron los cambios: 5 commits, 44 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de propósito general de Google DeepMind que se actualizó con correcciones de errores, mejoras de velocidad y cambios internos que rompen compatibilidad con código antiguo.
UTILIDAD: media

## Qué es
- MuJoCo simula el movimiento y el contacto de cuerpos con múltiples articulaciones. (Hecho)
- Es un proyecto de Google DeepMind con más de 18 000 estrellas en GitHub. (Hecho)
- Incluye una versión para GPU llamada MuJoCo Warp. (Hecho)
- Tiene enlaces para programar en C, C++, Python, C#, Unity y WebAssembly. (Hecho)

## Qué cambió
- Se eliminaron campos internos llamados `efm0_*` y `nefm0*` de la estructura del modelo y de MuJoCo Warp. Quien los usaba directamente debe cambiar a los campos `mjData.efm_K_*`. Esto rompe la compatibilidad con versiones anteriores. (Hecho)
- Se agregó una opción nueva llamada `primalnoslip` para el motor de física. (Hecho)
- Se corrigió un error: la compensación de gravedad de los actuadores ahora se aplica incluso si el modelo no tiene actuadores. (Hecho)
- Se corrigió el sensor `e_kinetic`, que mostraba la energía cinética del paso anterior en lugar de la actual. (Hecho)
- Se mejoró el solucionador de fricción para contactos con escalas muy diferentes. (Hecho)
- Para telas 2D con solo curvatura, la métrica efectiva ahora se arma en una matriz estándar por paso, lo que acelera el solucionador CG entre 1.8 y 2.1 veces. (Hecho)
- Se agregaron datos de casco a las mallas para hacer más rápidas las colisiones en GPU. (Hecho)
- Se agregaron pruebas nuevas para gravedad sin actuadores, temporizadores de métrica discreta, IPC y energía cinética. (Hecho)

## Cosas útiles
- Código fuente gratuito y público en GitHub (google-deepmind/mujoco). (Hecho)
- Ejemplos de código en C y Python para gravedad de actuadores y medición de temporizadores. (Hecho)
- Enlaces para usar MuJoCo en C#, Unity y navegadores web mediante WebAssembly. (Hecho)
- Documentación de cambios en `doc/changelog.rst`. (Hecho)

## Avisos
- Cambio rompedor: los campos `efm0_*` ya no existen. Si su código los lee directamente, dejará de funcionar y debe usar `mjData.efm_K_*`. (Hecho)
- Se necesita saber programar en C, C++ o Python para integrarlo en un proyecto. (Hecho)
- La aceleración en GPU requiere NVIDIA CUDA y MuJoCo Warp. (Hecho)
- El material revisado no muestra la licencia, por lo tanto no se confirma si hay costos o restricciones de uso (sin confirmar).
- Algunos cambios pertenecen a una versión que aún no se ha lanzado. (Hecho)

## ¿Sirve para sus proyectos?
Sí, si sus proyectos personales con IA necesitan simulación física realista, por ejemplo para modelos propios o robótica, porque es gratuito y tiene ejemplos de código reutilizables.
No, si solo busca conectores a APIs de IA o automatizaciones web simples, porque MuJoCo es un simulador de física, no una herramienta de conexión a APIs ni de automatización web.
Tiene soporte para WebAssembly, sin confirmar que funcione fácilmente en todas las apps web sin configuración adicional (sin confirmar).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
