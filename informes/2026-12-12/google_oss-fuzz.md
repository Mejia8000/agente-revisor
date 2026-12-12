# google/oss-fuzz

_Se revisaron los cambios: 8 commits, 13 archivos._

EN UNA LÍNEA: Actualizaciones de mantenimiento y correcciones de compilación para proyectos de pruebas de seguridad dentro de la plataforma OSS-Fuzz.

UTILIDAD: Baja

## Qué es
OSS-Fuzz es un servicio y repositorio de Google que ejecuta pruebas automáticas y continuas de seguridad (llamadas "fuzzing") en programas de código abierto para encontrar errores de memoria, fallos y vulnerabilidades.

## Qué cambió
* **Bitcoin Core:** Dejó de usar el compilador GCC para ciertas herramientas y pasó a usar Clang; además, eliminó un código temporal que parchaba pruebas de memoria (MSan).
* **BLS Signatures:** Corrigió problemas al compilar fijando versiones fijas de varias librerías (MCL, Botan, Constantine y la dependencia "pest" en Rust) y desactivó la librería Botan cuando se revisan errores de memoria (MSan) debido a datos sin inicializar.
* **Envoy:** Adaptó la compilación para funcionar con Ubuntu 24.04 y el gestor Bazel 9, actualizando librerías del sistema (`libunwind-18-dev`) y parámetros de recursos de CPU.
* **bios-bmc-smm-error-logger:** Se retiró una librería secundaria que ya no era necesaria (`function2`).
* **fuzz-introspector-webapp:** Agregó una instrucción en su contenedor (Dockerfile) para actualizar paquetes del sistema operativo y recibir parches de seguridad de Debian.
* **Gestión de contactos:** Se cambiaron los correos de las personas responsables de recibir avisos en proyectos como Log4j2, Apache Log4cxx, MsQuic, Wt y Envoy.

## Cosas útiles
* No contiene modelos de inteligencia artificial, APIs públicas ni herramientas gratuitas listas para integrar.
* Únicamente contiene ejemplos de scripts de consola (Bash) y archivos Dockerfile para compilar software en C, C++ y Rust bajo entornos de prueba estrictos.

## Avisos
* **Requisitos:** Requiere conocimientos avanzados de sistemas Linux, compiladores (Clang, GCC), herramientas de construcción (Bazel, CMake) y contenedores Docker.
* **Límites y riesgos:** Estos archivos corresponden a la infraestructura interna de pruebas de OSS-Fuzz; modificarlos o usarlos fuera de este contexto carece de sentido práctico.
* **Costos y licencias:** El uso del repositorio es gratuito y abierto (licencia general de OSS-Fuzz, sin confirmar términos específicos de cada proyecto externo listado).

## ¿Sirve para sus proyectos?
No. 
Tus proyectos se enfocan en aplicaciones web, automatizaciones y conectores de inteligencia artificial gratuitos. Este repositorio está pensado para encontrar fallos de bajo nivel en el código interno de librerías de terceros (como Bitcoin o Envoy) mediante pruebas de estrés en C/C++, por lo que no aporta componentes, APIs ni modelos que puedas aprovechar.
