# google/oss-fuzz

_Se revisaron los cambios: 2 commits, 2 archivos._

EN UNA LÍNEA: Google mantiene una herramienta gratuita que prueba automáticamente programas de código abierto para encontrar errores.
UTILIDAD: baja
## Qué es
Es un repositorio de Google llamado oss-fuzz con más de 12,000 estrellas. Su descripción dice que hace pruebas continuas en software de código abierto para encontrar fallos.
## Qué cambió
Se registraron dos cambios recientes:
1. libvips: se arregló la compilación. Se agregó una instrucción temporal para entrar a la carpeta del código antes de construir. El material incluye un comentario TODO para quitar este cambio después (sin confirmar cuándo se hará).
2. ffms2: se cambió cómo se empaquetan las librerías de FFmpeg. Ahora se copian menos librerías y se configura para que busquen las demás en la misma carpeta donde está el programa.
## Cosas útiles
- El repositorio es gratuito y público.
- Sus scripts de compilación pueden servir como ejemplo para integrar pruebas automáticas en proyectos propios.
- El material no menciona modelos de IA, APIs gratuitas ni ejemplos para apps web.
## Avisos
- Está orientado a software nativo (como las librerías libvips y ffms2), no a apps web ni a IA directamente.
- Requiere entender cómo se compilan programas y cómo funcionan las librerías del sistema.
- El cambio en libvips es una solución temporal (sin confirmar si ya se removió en versiones posteriores).
- El material no menciona licencia, costos ni límites de uso.
## ¿Sirve para sus proyectos?
No. Sus proyectos se centran en IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Esta herramienta sirve para probar programas nativos con datos aleatorios, no para crear conectores, modelos de IA ni apps web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
