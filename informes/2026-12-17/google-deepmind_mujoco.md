# google-deepmind/mujoco

_Se revisaron los cambios: 24 commits, 97 archivos._

EN UNA LÍNEA: Actualización del motor de física MuJoCo que incorpora partículas 0D para materiales granulares, optimizaciones en Python y mejoras en el visor web.

UTILIDAD: Baja

## Qué es
MuJoCo (desarrollado por Google DeepMind) es un motor de simulación física avanzada orientado a la robótica, biomecánica y el aprendizaje por refuerzo. Es software libre y gratuito.

## Qué cambió
* **Partículas 0D (`dim="0"`)**: Se añadió soporte para simular nubes de partículas esféricas (útil para materiales granulares como arena o perlas vertiéndose, como muestra el nuevo ejemplo `pour.xml`). Incluye colisión rápida $O(N)$, representación gráfica en OpenGL/Filament y compatibilidad con aceleración en GPU (MuJoCo Warp).
* **Visor Web**: Se separó la lógica de la página web del visor en un módulo JavaScript independiente y testeable (`web_client_page.js`), se aceleró la verificación de descargas de modelos (CRC-32) y se actualizó la herramienta web interna Vite a la versión 8.1.7.
* **Precisión en colisiones**: Se corrigieron errores de redondeo que causaban fallos en colisiones entre cápsulas y esferas cuando los objetos estaban ubicados lejos del centro del mundo simulado.
* **Optimizaciones en Python**: Se agilizaron 43 funciones matemáticas internas para que operen más rápido sin bloquear el intérprete de Python, y se mejoró la lectura de arreglos de datos fijos.
* **Cámaras y luces**: Se corrigió un problema donde las cámaras que siguen el centro de masa se quedaban congeladas al activarse el modo de ahorro/reposo ("sleep").
* **Compilación y dependencias**: Se actualizó la dependencia de Bazel `rules_python` a 2.5.0 y se añadió compatibilidad con herramientas de compilación C++ en sistemas anfitriones.

## Cosas útiles
* **Ejemplo listo para usar**: El archivo `model/flex/pour.xml` muestra cómo configurar una simulación de cientos de partículas granulares vertiéndose entre recipientes.
* **Módulo web reutilizable**: El archivo `web_client_page.js` contiene lógica en JavaScript para descargas paralelas por bloques, reintentos con pausa y control de caché en memoria del navegador (LRU).
* **Cálculo rápido de CRC-32**: Implementación en C++ de suma de verificación mediante técnica de corte en 8 bloques (*slicing-by-8*) en `state_payload.cc`.

## Avisos
* **Cambio incompatible (Breaking change)**: En el módulo de Python `mujoco.sysid`, ahora se lanza un error (`ValueError`) si la opción `inertiafromgeom` tiene el valor `"true"`. La migración exige cambiarla a `"auto"` o `"false"` con una inercia explícita.
* **Límites de las partículas 0D**: No admiten propiedades de elasticidad continua (como estiramiento o flexión), mallas intermedias ni ciertas restricciones de igualdad mecánica.
* **Licencia y costo**: Gratuito, bajo licencia Apache 2.0.

## ¿Sirve para sus proyectos?
No. Su enfoque son aplicaciones web generales, automatizaciones y conectores de IA con APIs o modelos propios. MuJoCo está diseñado para simular físicas complejas, fuerzas de contacto y cinemática de robots en 3D. Salvo que en el futuro requiera integrar un simulador de física interactivo en 3D dentro del navegador (suposición sin confirmar), esta herramienta añade una complejidad innecesaria a sus proyectos actuales.
