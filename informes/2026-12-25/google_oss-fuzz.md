# google/oss-fuzz

_Se revisaron los cambios: 2 commits, 3 archivos._

EN UNA LÍNEA: Google actualizó su herramienta gratuita OSS-Fuzz para probar software libre, con cambios en libtiff y phosphor-networkd.
UTILIDAD: baja

## Qué es
Hecho: OSS-Fuzz es un repositorio de Google con más de 13 000 estrellas. Su descripción dice que hace pruebas continuas de fuzzing (búsqueda automática de errores) para software de código abierto.

## Qué cambió
Hechos (según el material):
- Se agregó el correo wangdw.augustus@gmail.com como contacto del proyecto libtiff.
- En el archivo Dockerfile de libtiff se agregaron más herramientas de compilación (por ejemplo, mercurial, pkg-config, ninja-build, yasm) y se descargaron más librerías (Lerc, Libdeflate, OpenJPEG, WebP, XZ, Zstd, Libjxl con sus subrepositorios).
- Se cambió la carpeta de trabajo a $SRC/libtiff.
- Se agregaron archivos de prueba y un diccionario para probar archivos TIFF.
- En phosphor-networkd se agregó una estructura llamada flag y varias constantes (bin, dec, field8, field16, field32, field64, floating, hex, signed_val, str, unsigned_val) en el archivo lg2.hpp.

Suposiciones (sin confirmar):
- Que las nuevas librerías sirven para dar soporte a más formatos de imagen en libtiff.
- Que el nuevo contacto revisará cambios o reportes de libtiff.
- Que las constantes de lg2 sirven para dar formato a mensajes de registro.

## Cosas útiles
- El Dockerfile de libtiff es un ejemplo de cómo instalar herramientas de compilación y descargar varias librerías de compresión e imágenes.
- Los archivos afl_testcases.tgz y tiff.dict son ejemplos de entradas y diccionarios para pruebas de fuzzing.
- El código de lg2.hpp muestra cómo definir flags de formato en C++ para un sistema de logging.
- OSS-Fuzz es una herramienta gratuita de Google para automatizar pruebas de fuzzing en proyectos de código abierto.

## Avisos
- Requisitos: está orientado principalmente a software nativo (como C o C++), no a apps web ni modelos de IA.
- No se menciona la licencia en el material proporcionado.
- No se menciona el costo de usar la infraestructura de Google; ejecutarlo por cuenta propia requiere recursos propios (sin confirmar).
- Agregar muchas dependencias puede hacer la compilación más lenta o pesada (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son de IA gratis, apps web y automatizaciones, mientras que OSS-Fuzz está diseñado para hacer fuzzing continuo a software de código abierto, generalmente en lenguajes como C o C++. No parece útil directamente para conectores de IA, modelos propios o apps web, a menos que quieran probar la seguridad de alguna librería nativa que usen.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
