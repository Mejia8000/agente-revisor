# google/filament

_Se revisaron los cambios: 2 commits, 18 archivos._

EN UNA LÍNEA: Filament es un motor de gráficos 3D en tiempo real de Google que sirve para celulares, computadoras y páginas web.
UTILIDAD: media

## Qué es
Filament es un motor de renderizado basado en la física de la luz, creado por Google. Sirve para dibujar gráficos 3D realistas en tiempo real. Funciona en Android, iOS, Windows, Linux, macOS y en la web con WebGPU y WebGL2. El proyecto tiene más de 20 mil estrellas.

## Qué cambió
Hechos (lo que muestra el material):
- Se agregó un archivo con versiones fijas y códigos de verificación para librerías de Python que se usan al compilar el motor (Mako, PyYAML, setuptools y MarkupSafe).
- Un programa de ayuda ahora instala esas librerías leyendo ese archivo y verificando los códigos.
- Se agregó otro archivo similar para una herramienta que crea imágenes de la luna (usa numpy y pillow).
- En la documentación para Android, se cambiaron enlaces internos de una sección a otra.
- Se agregó una opción nueva llamada HALTON_23_SCALED para suavizar bordes en el tiempo (anti-aliasing temporal).
- Se reordenó la lista de tono mapeadores en la documentación.
- Se cambiaron solo la apariencia de ejemplos de código en la documentación; no se ve que cambien la lógica del motor.

Suposiciones:
- Los cambios en los enlaces de la documentación de Android pueden indicar una reestructuración de la interfaz de programación, pero esto no se confirma con este material. (sin confirmar)
- Los cambios de apariencia en los ejemplos de código no afectan el funcionamiento del motor. (sin confirmar)

## Cosas útiles
- Ejemplos de código en lenguajes de sombreadores y C++ para iluminación, materiales y efectos de luz.
- Opción HALTON_23_SCALED para mejorar el suavizado de bordes en apps de Android.
- Archivos con librerías de Python listas para reutilizar en programas de compilación.
- Soporte para tecnologías de gráficos en la web (WebGL2 y WebGPU).

## Avisos
- Es un motor de gráficos 3D, no una herramienta de inteligencia artificial.
- Requiere saber programar en C++, Java/Kotlin o JavaScript según la plataforma.
- Compilar desde el código fuente puede necesitar herramientas como Python y programas de compilación del sistema.
- El material no muestra la licencia, ni los costos, ni los límites de uso.

## ¿Sirve para sus proyectos?
No. Sus proyectos se centran en inteligencia artificial gratis, conectores a otros servicios, modelos propios y automatizaciones. Filament es un motor de renderizado 3D para gráficos, no para IA ni para conectar APIs. Solo sería útil si sus páginas web necesitan gráficos 3D avanzados con WebGL2 o WebGPU, lo cual no se indica en sus proyectos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
