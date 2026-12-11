# google-deepmind/mujoco

_Se revisaron los cambios: 100 commits, 249 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de código abierto para cuerpos rígidos y deformables usado en robótica e investigación.

UTILIDAD: baja

## Qué es
- Es un simulador de física general llamado Multi-Joint dynamics with Contact (MuJoCo).
- El repositorio tiene 18,904 estrellas.
- Simula dinámica de múltiples articulaciones con contacto.
- Soporta cuerpos rígidos, cuerpos deformables (flexes), contactos, sensores, actuadores y renderizado.
- Tiene código en C y enlaces para Python.

## Qué cambió
(Hechos del material)
- Se agregó soporte experimental de contacto adhesivo para cuerpos deformables bajo el modo IPC, con los atributos adhesion y adhesionside.
- Se agregaron dos modelos de ejemplo: tape_peel.xml y tape_lift.xml.
- Se mejoró el rendimiento de simulaciones de cuerpos deformables discretas (entre 1.3x y 2.1x más rápido en varios modelos).
- Se agregó la bandera primalnoslip para el solucionador.
- Se dividió el motor en más bibliotecas separadas (por ejemplo, engine_inverse, engine_ipc, engine_step, engine_metric, engine_passive).
- Se corrigieron errores en el solucionador, visualización, sensores, E/S, hilos y enlaces de Python para Dear ImGui e ImPlot.
- Se actualizó la documentación de la API, XML y computación.
- Se agregó LayerSink para escribir poses de cuerpos a capas USD.

(Suposiciones)
- Algunos cambios de rendimiento pueden depender del hardware específico. sin confirmar
- La nueva función de adhesión puede no estar lista para producción porque está marcada como experimental. sin confirmar

## Cosas útiles
- Modelos gratis: tape_peel.xml y tape_lift.xml en model/flex/.
- Ejemplos de código: scripts de benchmark para MuJoCo Warp, pruebas de sysid y timeseries.
- Herramientas gratis: enlaces de Python para Dear ImGui e ImPlot, LayerSink para USD.
- Código reutilizable: funciones de matemáticas (mju_*), funciones de colisión, funciones de sensores y actuadores.

## Avisos
- Requiere conocimientos de programación en C o Python para usar la API.
- Algunas funciones están marcadas como experimentales (adhesión IPC, materiales 3D elásticos).
- La licencia de los archivos nuevos es Apache 2.0.
- Puede haber costos de computación si se usa con GPU (MuJoCo Warp) en la nube.
- Los cambios en estructuras internas (mjModel, mjData) pueden romper compatibilidad con código existente.
- No es una herramienta de IA generativa ni de conectores a APIs web por sí mismo.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. MuJoCo es un simulador de física para robótica y modelado físico, no está diseñado para conectores a APIs, apps web o automatizaciones generales. Solo sería útil si sus proyectos necesitan simulación física o robótica.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
