# google-deepmind/mujoco

_Se revisaron los cambios: 6 commits, 9 archivos._

EN UNA LÍNEA: MuJoCo actualizó su código interno para clasificar cuerpos simples, mostrar colores de volúmenes de contención y ajustar mallas en modelos adjuntos.

UTILIDAD: baja

## Qué es
MuJoCo es un simulador de física de propósito general. Calcula cómo se mueven cuerpos con varias articulaciones y cómo chocan entre sí. Se usa para probar movimientos y entornos físicos en computadora.

## Qué cambió
Hechos (lo que muestra el material):
- Se corrigió la documentación sobre cuerpos simples: ahora dice que las articulaciones deslizantes no deben compartir el mismo eje.
- Se agregaron en Python dos opciones de color para ver volúmenes de contención: bv y bvactive.
- Se cambió el ajuste de mallas para modelos adjuntos: ahora usan su propia regla fitaabb en lugar de la del modelo padre.
- Se creó la función SimpleBodyLevel para clasificar cuerpos simples: nivel 0 no es simple, nivel 1 es simple, nivel 2 tiene solo deslizadores en ejes distintos.
- Se agregaron pruebas automáticas para los nuevos colores, el ajuste de mallas y los cuerpos con deslizadores repetidos.

Suposiciones:
- Que estos cambios mejoran el rendimiento o la estabilidad de las simulaciones (sin confirmar).
- Que los colores de volúmenes de contención ayudan a depurar visualmente (sin confirmar).

## Cosas útiles
- Ejemplos de código en C++ y Python dentro de las pruebas del repositorio para cargar modelos XML y ejecutar simulaciones.
- La función SimpleBodyLevel (src/user/user_model.cc y src/user/user_model.h), que se puede reutilizar para clasificar cuerpos simples.
- Prueba de Python en bindings_test.py que muestra cómo leer y modificar colores bv y bvactive desde Python.
- Prueba en user_api_test.cc que muestra cómo adjuntar un modelo a otro y usar su propia configuración de mallas.

## Avisos
- Se necesita saber programar en C++ o Python y entender archivos XML para usar este simulador.
- El material no menciona la licencia, los costos ni los límites de uso (sin confirmar si es gratuito para proyectos comerciales).
- No es una herramienta de inteligencia artificial, ni un conector a APIs, ni una plataforma para crear apps web.
- Los cambios son internos del simulador y no agregan funciones de IA ni conectores externos.

## ¿Sirve para sus proyectos?
No. Sus proyectos se centran en IA gratis, conectores a APIs, apps web y automatizaciones. MuJoCo es un simulador de física, no una herramienta de IA ni de desarrollo web. Solo sería útil si necesitan simular movimiento físico o robots, lo cual no está incluido en sus proyectos descritos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
