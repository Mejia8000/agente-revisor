# google/highway

_Se leyeron 15,000 de 177,907 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: Biblioteca de C++ para acelerar operaciones matemáticas aprovechando las instrucciones vectoriales (SIMD) del procesador de forma portátil y automática.

UTILIDAD: Baja

## Qué es
Es una biblioteca de código abierto en C++ desarrollada principalmente por ingenieros de Google. Permite escribir algoritmos que procesan múltiples datos al mismo tiempo usando las capacidades vectoriales (SIMD) de las CPUs modernas (Intel/AMD x86, ARM, RISC-V, WebAssembly, entre otras). Su característica principal es el "despacho en tiempo de ejecución" (*runtime dispatch*), lo que significa que el programa detecta automáticamente en qué procesador se está ejecutando y elige las instrucciones más rápidas disponibles sin requerir ejecutables separados.

## Qué hay nuevo
* **Versión y licencias:** El código define la versión 1.4.0 (en `base_c.h`) y ahora cuenta con doble licencia Apache 2.0 / BSD-3 (anteriormente solo Apache 2).
* **Módulo de autoajuste (`auto_tune.h`):** Añade un sistema para medir y seleccionar en tiempo de ejecución la configuración o parámetros óptimos de ejecución con base en el costo o tiempo consumido.
* **Módulo de estado ligero (`status.h`):** Implementa una estructura de 8 bytes para manejar códigos de resultado, información, advertencias y errores sin necesidad de reservar memoria dinámica.
* **Detección de hardware ampliada:** Soporta hasta 27 plataformas e instrucciones recientes como AVX10.2 en procesadores x86, además de perfiles para contadores de rendimiento en Linux (`perf_counters.h`).

## Cosas útiles
* **Gratuito:** Todo el código es libre y abierto.
* **Estructuras reutilizables en C++:**
  * `hwy/status.h`: Un manejador de estados y errores compacto y eficiente listo para usar en proyectos de C++.
  * `hwy/bit_set.h`: Clases para manejar conjuntos de bits rápidos (estándar, atómicos y de 2 niveles hasta 4096 bits).
  * `hwy/nanobenchmark.h`: Sistema para medir el tiempo de funciones extremadamente cortas con alta precisión (hasta unos 40 ciclos de reloj).
* **Ejemplos prácticos:** Incluye demostraciones en `hwy/examples/` (como multiplicaciones de matrices, sumas de arreglos y algoritmos de ordenamiento vectorizado).

## Avisos
* **Requisitos técnicos:** Exige saber programar en C++ moderno (requiere estándar C++17) y utilizar sistemas de construcción como CMake o Bazel.
* **Licencia:** Doble licencia permisiva (Apache 2.0 y BSD-3).
* **Costos:** Ninguno.
* **Límites y riesgos:**
  * Debe compilarse con optimizaciones (`-O2` o superior); sin optimización, el código puede ser entre 10 y 100 veces más lento.
  * No es un producto oficialmente soportado por Google (aclarado formalmente en el proyecto).
  * El uso incorrecto de variables estáticas o instrucciones no soportadas por la máquina puede provocar cierres inesperados del programa (error de instrucción ilegal o *SIGILL*).

## ¿Sirve para sus proyectos?
**No.** 
Tus proyectos consisten en automatizaciones, aplicaciones web y conectores a APIs de inteligencia artificial. Highway es una herramienta de bajo nivel pensada para ingenieros de sistemas o desarrollo de motores de cálculo en C++. Las herramientas, modelos y librerías de IA que utilizas (o ejecutarás de forma gratuita) ya implementan internamente este tipo de optimizaciones. Salvo que decidas programar desde cero tu propio motor de inferencia de modelos en C++ *(sin confirmar)*, no la necesitarás para el desarrollo web o de integraciones.
