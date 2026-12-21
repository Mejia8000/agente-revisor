# google/oss-fuzz

_Se revisaron los cambios: 2 commits, 2 archivos._

EN UNA LÍNEA: OSS-Fuzz es una herramienta de Google para buscar errores automáticamente en software de código abierto usando fuzzing.
UTILIDAD: baja

## Qué es
OSS-Fuzz es un proyecto de Google que hace "fuzzing continuo" para software de código abierto. El fuzzing envía datos inesperados a un programa para encontrar fallos, caídas o problemas de seguridad. El repositorio tiene 13 045 estrellas.

## Qué cambió
Hechos del material:
- En ntopng/build.sh se cambiaron las opciones de enlazado (LDFLAGS) para usar glib y pcre2 de forma estática.
- En pybind11/build.sh se cambió la búsqueda de carpetas de ejemplos (corpus): ahora busca primero una carpeta con el nombre del fuzzer (corpus_<nombre>) y, si no existe, usa la carpeta general.
Suposición (sin confirmar): que estos cambios hacen que los fuzzers funcionen mejor o encuentren más errores.

## Cosas útiles
- Ejemplos de scripts build.sh para configurar fuzzers en proyectos de C/C++.
- Forma de empaquetar carpetas de ejemplos (corpus) en archivos zip para cada fuzzer.
No se mencionan modelos de IA, APIs gratis ni herramientas de IA en el material.

## Avisos
- Está enfocado en software de código abierto, especialmente en C y C++.
- No se menciona licencia, costo ni requisitos de hardware en el material proporcionado.
- No es una herramienta de inteligencia artificial ni un servicio para conectar APIs.
- Los cambios mostrados son solo de scripts de compilación; no se muestra el código completo de los fuzzers.

## ¿Sirve para sus proyectos?
No. Sus proyectos son de IA gratis, conectores a APIs, apps web y automatizaciones. OSS-Fuzz está hecho para probar software de código abierto (sobre todo C/C++) con fuzzing, no para crear IA, conectores, apps web ni automatizaciones personales.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
