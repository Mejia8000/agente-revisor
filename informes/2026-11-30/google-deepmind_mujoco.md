# google-deepmind/mujoco

_Se revisaron los cambios: 35 commits, 188 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de código abierto de Google DeepMind que se actualizó a la versión 4.1.0 con nuevas opciones de contacto, tendones y mejoras de rendimiento.

UTILIDAD: baja

## Qué es
- MuJoCo es un simulador de física de propósito general para dinámica multi-articulada con contacto.
- Desarrollado por Google DeepMind.
- El repositorio tiene 18,617 estrellas.
- Está escrito principalmente en C++ con enlaces para Python.
- La versión actual es 4.1.0 (antes era 4.0.2).

## Qué cambió
- Se actualizó la versión de 4.0.2 a 4.1.0 en archivos de compilación, documentación y bibliotecas.
- Se agregó la opción `fricmix` para combinar fricción de contactos (reglas: máximo, media geométrica, mínimo).
- Se agregó la opción `solmix` para combinar parámetros del solucionador de contacto (reglas: promedio, serie).
- Se agregaron "cadenas de envoltura" para tendones espaciales: cilindros consecutivos sin sitios entre ellos, con despegue.
- Los cables (tendones con `springlength "0 L"`) ahora son de solo tracción: el resorte y el amortiguador se combinan en una tensión que nunca empuja.
- Se agregó `mju_QP`, un solucionador para programas cuadráticos convexos con límites.
- Se optimizaron las colisiones convexas (consultas de distancia GJK más rápidas) y las cónicas de fricción elípticas (~5-30% más rápido).
- Los contactos pasivos de flexibles ahora funcionan con cuerpos rígidos en movimiento y mocap (captura de movimiento).
- Se agregó importación de `google-deepmind/mujoco_warp` desde GitHub.
- Se corrigieron errores en exportación CSV, pausa del visor, advertencias de compilación y conversión MSH.
- Se actualizó el modelo de cubo 3x3x3 con física calibrada.
- Se agregaron coeficientes de proyección y distorsión de lente a la cámara.
- Cambios rotundos: se eliminó `mjContact.H`, se cambió el argumento `flg_coneHessian`, y el comportamiento de los cables cambió (ya no arrastra cuando está flojo).

## Cosas útiles
- Código fuente gratuito y abierto (repositorio público).
- Enlaces de Python para usar MuJoCo en Python.
- Ejemplos de modelos XML (como el cubo 3x3x3 y el codo con poleas en `model/tendon/idler_elbow.xml`).
- Documentación técnica incluida en el repositorio (`doc/`).
- Herramientas de compilación con CMake y Bazel.
- Soporte para MJX (backend JAX y Warp para GPU/TPU).
- MuJoCo Studio y Simulate (aplicaciones de visualización).

## Avisos
- Requiere compilación desde código fuente o instalación de bibliotecas precompiladas (paquetes Python como `mujoco`, `mujoco-core`, etc.).
- Hay cambios rotundos (breaking changes): modelos antiguos pueden comportarse diferente, especialmente con cables y contactos.
- La versión de la API cambió a 4001000, lo que puede requerir recompilación de código que use los encabezados.
- Algunas funciones avanzadas (como envoltura de tendones) tienen limitaciones: solo cilindros, ejes paralelos, no se permiten sitios dentro del cilindro en cadenas, etc.
- No se menciona el costo en el material, pero es de código abierto (sin confirmar si hay costos asociados a servicios relacionados).
- La licencia específica no se detalla en el material revisado (sin confirmar).
- Requiere conocimientos de C++ o Python y física de simulación para usarlo eficazmente (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. MuJoCo es un simulador de física para robótica y mecánica, no una librería de conectores a APIs de IA, ni está diseñado para apps web o automatizaciones web (sin confirmar si esto aplica a su caso específico).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
