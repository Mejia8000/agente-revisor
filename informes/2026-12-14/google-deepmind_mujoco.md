# google-deepmind/mujoco

_Se revisaron los cambios: 4 commits, 72 archivos._

EN UNA LÍNEA: Actualización del simulador físico MuJoCo que elimina una función experimental de contacto elástico y añade soporte para compilarlo sin conexión a internet.

UTILIDAD: Baja

## Qué es
MuJoCo es un motor de simulación física avanzado desarrollado por Google DeepMind. Se utiliza principalmente en investigación de robótica, biomecánica y entrenamiento de inteligencia artificial mediante aprendizaje por refuerzo.

## Qué cambió
* **Eliminación de función:** Se quitó por completo la opción experimental de contacto pasivo para cuerpos deformables (`<contact passive="true"/>` y variables asociadas en C, Python, Unity y WebAssembly). A partir de ahora se deben usar los contactos estándar del simulador o el sistema IPC.
* **Compilación sin internet:** Se añadió un script en Python (`cmake/populate_dep_cache.py`) y documentación para descargar todas las dependencias previamente y poder compilar el proyecto en computadoras sin acceso a la red.
* **Archivos para desarrolladores:** Los paquetes descargables para Linux y Windows ahora incluyen metadatos para CMake y `pkg-config`, facilitando su uso en otros programas en C o C++.
* **Actualización interna:** Se actualizaron los entornos de pruebas automatizadas a Ubuntu 26.04 y el compilador Clang 20.

## Cosas útiles
* **Script de descarga (`cmake/populate_dep_cache.py`):** Código en Python útil si necesitas un ejemplo de cómo descargar y guardar dependencias de proyectos CMake de forma automatizada para trabajar sin conexión.
* **Archivos de configuración:** Facilidad para enlazar MuJoCo mediante CMake (`find_package(mujoco)`) en proyectos de C++.
*(Nota: No contiene modelos de lenguaje, APIs web ni funciones directas para IA generativa).*

## Avisos
* **Incompatibilidad (Breaking change):** Si tienes modelos antiguos que usen la etiqueta `passive="true"` en mallas deformables (`<flex>` o `<flexcomp>`), dejarán de funcionar y deberás actualizar el archivo XML.
* **Requisitos:** Para realizar compilaciones sin internet, aún se requiere tener instalado el programa `git` en el sistema para aplicar parches de código.
* **Licencia y costo:** Es código abierto bajo la licencia Apache 2.0 (gratuito).

## ¿Sirve para sus proyectos?
**No.** MuJoCo está diseñado para simular físicas complejas de robots o articulaciones biomecánicas. No es una herramienta necesaria ni aplicable para crear aplicaciones web, automatizaciones habituales ni conectores con APIs de inteligencia artificial (salvo que en el futuro decidas crear entornos de simulación física para entrenar robots virtuales, suposición sin confirmar).
