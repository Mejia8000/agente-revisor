# google-deepmind/mujoco

_Se revisaron los cambios: 26 commits, 184 archivos._

EN UNA LÍNEA: MuJoCo 4.1.1 es un simulador de física de Google DeepMind con mejoras de rendimiento, tendones tipo carrete y sensores de colisión para sitios.
UTILIDAD: baja

## Qué es
MuJoCo es un simulador de física de propósito general para dinámica de múltiples articulaciones con contacto, desarrollado por Google DeepMind. El repositorio tiene 18,654 estrellas.

## Qué cambió
- La versión pasó de 4.1.0 a 4.1.1.
- Se agregaron "spools": tendones que se enrollan alrededor de un cilindro cualquier cantidad de vueltas, como el tambor de un cabrestante.
- Los sensores de colisión distancia, normal y fromto ahora admiten sitios además de geometrías y cuerpos.
- El rendimiento del paso de CPU mejoró aproximadamente 1.4 veces en promedio en x86-64 y ARM64 según los benchmarks del proyecto.
- Se agregó el solucionador mju_QP para problemas cuadráticos convexos con límites y restricciones lineales.
- La cámara ahora admite proyección ojo de pez (fisheye) y hasta 8 coeficientes de distorsión de lentes.
- La biblioteca mujoco_filament se construye como biblioteca compartida en escritorio.
- Se restauró la extensión Python mujoco._render_filament como módulo independiente de MuJoCo Studio.
- Se corrigieron compilaciones en Windows (definición global de NOMINMAX y macros min/max).
- Se agregó soporte para prismas de campo de altura en el pipeline de colisiones nativo.

## Cosas útiles
- Código fuente gratuito en el repositorio google-deepmind/mujoco.
- Ejemplos de modelos en model/tendon (winch.xml e idler_elbow.xml).
- API de renderizado Filament con enlaces de Python (mujoco._render_filament, mujoco.rendering.filament).
- Ejemplos de Python en doc/python/mujoco/sample/studio/ para superposiciones, gráficos y bucles de simulación personalizados.
- Vinculaciones de Python para controlar la simulación desde código.

## Avisos
- Requiere instalar paquetes Python (mujoco-core, mujoco-studio) o compilar desde código fuente.
- Algunos cambios afectan la renderización existente (colores de materiales, tono, sombras, reflejos) y pueden requerir actualizar modelos antiguos.
- Los spools tienen limitaciones: el ángulo de la bisagra es la única memoria de las vueltas, el ancla no puede estar en el eje del cilindro, y el punto de referencia no debe cruzar cierto límite alrededor del tambor.
- La licencia general no se confirma explícitamente en el material revisado (sin confirmar), aunque algunos archivos muestran encabezados de Apache 2.0.
- No se mencionan costos de uso en el material.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. MuJoCo es un simulador de física para robótica y mecánica, no una herramienta para conectar APIs de IA ni para automatización web. Solo sería útil si sus proyectos necesitan simulación física de robots o cuerpos rígidos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
