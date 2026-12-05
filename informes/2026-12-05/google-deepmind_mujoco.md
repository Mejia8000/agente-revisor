# google-deepmind/mujoco

_Se revisaron los cambios: 7 commits, 34 archivos._

EN UNA LÍNEA: MuJoCo, un simulador de física gratuito de Google DeepMind, agregó modelos de conectores reales, mejoró su consola de depuración y optimizó el cálculo de colisiones.

UTILIDAD: media

## Qué es
MuJoCo es un programa libre que simula cómo se mueven y chocan objetos con muchas partes unidas, como robots o estructuras. Lo desarrolla Google DeepMind y se puede usar sin pagar bajo la licencia Apache 2.0. Tiene versión en lenguaje C y también se puede usar desde Python.

## Qué cambió
Hechos (lo que muestra el material):
- Se agregaron tres modelos de conectores a escala real: OSFP-800G, USB-C y RJ45, con sus archivos XML y mallas 3D.
- La consola de Studio ahora permite filtrar mensajes, ajustar líneas largas, seleccionar texto, navegar entre advertencias y errores, y tiene una barra de herramientas nueva.
- El código de colisiones continuas fue optimizado: hace menos cálculos repetidos, recorre más rápido las estructuras de búsqueda y filtra mejor los pares de objetos deformables.
- El modo de contacto sin intersecciones (IPC) ahora evita trabajo innecesario cuando no hay fuerza de contacto.
- Se relajó una revisión de distancia en la autocolisión de almohadas presionadas.
- En Python, la parte de renderizado se separó del módulo de Studio.

Suposiciones (sin confirmar):
- Que los modelos de conectores sirven para probar ensamblaje de hardware real.
- Que las optimizaciones hacen que las simulaciones corran más rápido en cualquier computadora.

## Cosas útiles
- Modelos gratis para reutilizar: model/flex/osfp.xml, model/flex/usbc.xml, model/flex/rj45.xml y sus archivos .obj.
- Ejemplos de código XML de MuJoCo para simular contacto físico con resortes y piezas rígidas.
- Visualizador en vivo: live.mujoco.org (mencionado en la documentación de los modelos).
- Código de la consola de Studio en C++ (studio/ux/console.cc y console.h) con filtrado, selección y copia al portapapeles.
- Bindings de Python para usar MuJoCo desde Python.

## Avisos
- Licencia: Apache 2.0 (se lee al inicio de los archivos XML y C).
- Requisitos: hay que compilar MuJoCo o instalar sus bindings de Python; no es un programa listo para usar sin configuración.
- Límites: el modo IPC está marcado como experimental en la documentación. Algunos modelos exigen un paso de tiempo de 2 milisegundos y ajustes específicos.
- Riesgos: no es una API de inteligencia artificial ni una herramienta para crear páginas web; es solo un simulador de física.

## ¿Sirve para sus proyectos?
No, salvo que necesiten simular física. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. MuJoCo no es una API de IA ni sirve para hacer apps web. Solo sería útil si sus modelos propios o automatizaciones necesitan probar cómo se mueven o chocan objetos físicos, por ejemplo un robot o un mecanismo. Si no necesitan simulación física, no les será útil.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
