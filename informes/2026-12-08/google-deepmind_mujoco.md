# google-deepmind/mujoco

_Se revisaron los cambios: 19 commits, 118 archivos._

EN UNA LÍNEA: MuJoCo optimiza la velocidad del motor físico y de rayos, renueva la física de telas 2D, permite elegir cámaras en el visor web y elimina ejecutables para Mac con Intel.
UTILIDAD: baja

## Qué es
MuJoCo es un motor de física avanzado (creado originalmente para robótica y animación 3D, propiedad de Google DeepMind) enfocado en simular movimientos, articulaciones, contactos y deformaciones de objetos en el espacio tridimensional. Se suele usar en investigación de inteligencia artificial para entrenar agentes virtuales mediante aprendizaje por refuerzo.

## Qué cambió
* **Trazado de rayos mucho más rápido:** La detección de rayos sobre terrenos o relieves (`mj_rayHfield`) ahora es entre 2 y 70 veces más veloz, y el lanzamiento múltiple de rayos (`mj_multiRay`) acelera unas 10 veces usando instrucciones directas del procesador (SIMD).
* **Nueva física de telas y láminas 2D:** Se reemplazó el modelo matemático de doblado por uno más preciso (CR1). Esto corrige deformaciones incorrectas, respeta las curvaturas naturales y elimina fuerzas artificiales cuando el objeto descansa en reposo. *(Aviso: cambia el comportamiento de modelos previos que usen elementos 2D)*.
* **Aceleración en cálculos del motor:** Se dejan de hacer cálculos de aceleración innecesarios en ciertas etapas del simulador (ahorro de entre 5% y 24% de tiempo de paso en escenas con deformables).
* **Mejoras en el visor web:** Las personas que se conectan en modo "espectador" a través del navegador web ahora pueden seleccionar y alternar entre las cámaras fijas definidas en el modelo 3D (desde la interfaz, con atajos de teclado o pasando `?camera=nombre` en el enlace).
* **Cambios en plataformas y compilación:**
  * Las versiones precompiladas para computadoras Mac ya no soportan procesadores Intel (`x86_64`); ahora solo funcionan directamente en procesadores Apple Silicon (`arm64`).
  * En computadoras con Linux y Windows (x86_64), se activan optimizaciones modernas de procesador (AVX) de forma predeterminada.

## Cosas útiles
* **Visor web interactivo:** Código para desplegar visualizadores de escenas 3D en el navegador web con gestión de roles (controlador y espectadores).
* **Librerías oficiales en Python:** La biblioteca `mujoco` y su extensión para tarjetas gráficas `mujoco-warp` (libres y de código abierto).
* **Algoritmos de detección de colisiones e intersección:** Implementaciones de alto rendimiento en C/C++ para calcular distancias e impactos en mallas y relieves.

## Avisos
* **Ruptura de compatibilidad (Breaking changes):** La estructura interna de datos de doblado en elementos 2D (`flex_bending`) cambió de formato; cualquier programa que lea esos arreglos directamente deberá actualizarse.
* **Mac Intel descontinuado:** Si trabajas en una Mac con procesador Intel antiguo, los paquetes oficiales listos para instalar dejarán de funcionar (requeriría compilar el código fuente a mano [sin confirmar]).
* **Requisitos de procesador:** Las nuevas opciones de compilación por defecto asumen procesadores con soporte para instrucciones AVX.
* **Licencia:** Apache 2.0 (gratuito y de código abierto).

## ¿Sirve para sus proyectos?
**No.** Sus proyectos están enfocados en aplicaciones web, automatizaciones y conectores de APIs de inteligencia artificial. MuJoCo es una herramienta especializada exclusivamente en simulación física y robótica, por lo que no aporta funciones prácticas para desarrollo web tradicional, automatización de tareas o integración de modelos de lenguaje.
