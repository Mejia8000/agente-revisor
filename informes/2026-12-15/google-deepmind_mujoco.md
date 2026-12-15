# google-deepmind/mujoco

_Se revisaron los cambios: 20 commits, 182 archivos._

EN UNA LÍNEA: MuJoCo 4.2.0 es una actualización del simulador de física de Google DeepMind que añade fricción de capstan a tendones y mejora el rendimiento de cuerpos deformables.
UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio de código abierto llamado google-deepmind/mujoco.
- Es un simulador de física de propósito general (dinámica de múltiples articulaciones con contacto).
- Lo desarrolla Google DeepMind.
- Tiene 18 995 estrellas en el repositorio.
- La versión anterior era 4.1.1 y la nueva es 4.2.0.
- Se puede usar desde C, Python y otros entornos.

Suposiciones (sin confirmar): ninguna.

## Qué cambió
Hechos:
- Se actualizó la versión de 4.1.1 a 4.2.0 en los archivos de compilación y los ejecutables de Windows.
- Se añadió fricción de capstan a los tendones espaciales. Esto permite que un tendón que pasa sobre un sitio o alrededor de un objeto sostenga una carga más pesada que la fuerza que se aplica al otro extremo.
- Se añadió un nuevo tipo de restricción llamado fricción de capstan.
- Un tendón puede tener como máximo 8 dobleces con fricción de capstan.
- Se mejoró el rendimiento: hasta unas 2 veces más rápido en simulaciones de cuerpos deformables y hasta 8 veces más rápido en algunos cálculos de rayos.
- Se añadió soporte experimental para contacto sin intersección (IPC) en cuerpos flexibles.
- Se añadió adhesión entre cuerpos flexibles y superficies.
- Se añadieron ejemplos de modelos para fricción de capstan y para conectores de hardware (USB, RJ45, OSFP).
- Se hicieron cambios que rompen compatibilidad con versiones anteriores: algunos campos internos se eliminaron o cambiaron, y ciertos modos de simulación de conchas ya no se soportan.
- Las versiones pre-compiladas para macOS ahora solo funcionan en procesadores Apple Silicon (arm64), no en Intel.

Suposiciones (sin confirmar):
- Que la versión 4.2.0 ya está publicada para todos los usuarios.

## Cosas útiles
Hechos:
- El código es gratis y de código abierto (licencia Apache 2.0 en los encabezados de los archivos mostrados).
- Hay ejemplos de modelos XML listos para usar en las carpetas model/tendon y model/flex.
- Hay enlaces para Python, JAX (MJX) y MuJoCo Warp.
- MuJoCo Studio incluye una interfaz gráfica y una consola para depurar.
- Hay documentación técnica en la carpeta doc/.

Suposiciones (sin confirmar):
- Que los ejemplos de código se pueden copiar y usar sin cambios importantes.

## Avisos
Hechos:
- Licencia: Apache 2.0 (según los encabezados de los archivos mostrados).
- Se necesita Bazel 8.0.0 o superior para compilar con Bazel.
- Límite: máximo 8 dobleces de fricción de capstan por tendón.
- La fricción de capstan no se puede poner en los extremos del tendón, en tendones fijos ni en tambores de spool.
- Un tendón con fricción de capstan no puede tener poleas.
- Algunos modelos antiguos pueden cambiar de comportamiento tras la actualización, especialmente cuerpos flexibles y conchas.
- En MJX no se puede eliminar el deslizamiento lento de los dobleces con fricción de capstan; se necesita usar MuJoCo o MuJoCo Warp directamente.
- En MuJoCo Warp puede ser necesario aumentar el tamaño de ciertos buffers (nconmax, njmax, njmax_nnz) para evitar errores.

Suposiciones (sin confirmar):
- Que todos los archivos del repositorio usan la misma licencia.

## ¿Sirve para sus proyectos?
No. MuJoCo es un simulador de física para robótica y cuerpos deformables, no una herramienta de inteligencia artificial ni de desarrollo de aplicaciones web. No incluye conectores a APIs de IA ni funciones para crear apps web. Solo sería útil si su proyecto necesita simulación física realista y puede conectarse a través de Python o sus propias APIs.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
