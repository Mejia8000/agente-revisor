# google/oss-fuzz

_Se revisaron los cambios: 24 commits, 110 archivos._

EN UNA LÍNEA: OSS-Fuzz es un sistema gratuito de Google que prueba automáticamente software de código abierto con fuzzing, y esta revisión cubre 24 cambios recientes en proyectos como c-ares, estoraged, gpowerd y otros.
UTILIDAD: media

## Qué es
Hechos: OSS-Fuzz es un proyecto de Google para hacer fuzzing continuo (pruebas automáticas con datos aleatorios) a software de código abierto. Tiene más de 13,000 estrellas en GitHub. El material muestra cambios en 24 proyectos, incluyendo la adición de nuevos proyectos como autogpt y lodestar, y actualizaciones en c-ares, estoraged, gpowerd, nsmd, onnx, openssh, perfetto, wireshark, zebra, entre otros. Los archivos incluyen Dockerfile, build.sh, project.yaml, código de fuzzers en C/C++, diccionarios y archivos de semillas. Los archivos nuevos de Google tienen licencia Apache 2.0.

## Qué cambió
Hechos: Se agregaron fuzzers nuevos para c-ares (respuesta DNS, construcción de registros, archivos de configuración), estoraged (configuración, LUKS, fuzzer principal), gpowerd (validación de acciones, condiciones, parser de texto proto, redfish, servicio), nsmd (más modos de decodificación para configuración de dispositivos, firmware, puertos de red, plataforma ambiental, suavizado de energía, FPGA), pldm (parser de paquetes y tabla FRU), y otros. Se corrigieron builds en cmake, connectedhomeip, estoraged, gpowerd, libfido2, onnx, openssh, perfetto, wireshark, zebra. Se cambiaron correos de contacto de varios proyectos de cloud-ti-fuzzing+bugs@google.com a cloud-ti-fuzzing-external+bugs@google.com. Se actualizaron dependencias en go-git, libfido2, libyal, onnx, perfetto, turbohtml, wasmer. Se agregaron semillas y diccionarios para varios fuzzers.
Suposiciones (sin confirmar): Que estos cambios permiten encontrar más errores o fallos de seguridad en esos proyectos. Que los nuevos fuzzers pasan las pruebas de compilación y ejecución en el entorno de OSS-Fuzz.

## Cosas útiles
Hechos: Código de fuzzers en C/C++ reutilizable (por ejemplo, en projects/estoraged/, projects/gpowerd/, projects/nsmd/, projects/pldm/). Diccionarios (.dict) y opciones (.options) para libFuzzer. Scripts de generación de semillas (generate_seeds.py) para estoraged, gpowerd, nsmd, pldm. Ejemplos de Dockerfile y build.sh para integrar proyectos en OSS-Fuzz. Uso de sanitizadores: address, undefined, memory, introspector. Motores de fuzzing: libfuzzer.

## Avisos
Hechos: Requiere conocimientos de C/C++, Python, Go, Rust u otros según el proyecto. Requiere Docker y herramientas de compilación (cmake, ninja, meson, etc.). Licencia Apache 2.0 para los archivos nuevos de Google; otras dependencias pueden tener licencias distintas (no se revisaron todas). Algunos cambios requieren bibliotecas específicas como libssl-dev, libboost-dev, nlohmann-json3-dev, zig, etc. No hay costos mencionados para usar OSS-Fuzz en proyectos de código abierto, pero ejecutarlo localmente consume recursos de computación. Riesgo: los fuzzers pueden encontrar falsos positivos o no cubrir todos los caminos del código.
Suposiciones (sin confirmar): Que el usuario puede ejecutar estos fuzzers en su propio entorno sin problemas. Que todas las dependencias están disponibles y son compatibles.

## ¿Sirve para sus proyectos?
No. OSS-Fuzz es una infraestructura para probar software de código abierto con fuzzing, no es una herramienta de IA, ni un conector de APIs, ni una plataforma para apps web o automatizaciones. Sus proyectos (IA gratis, conectores, apps web, automatizaciones) no se benefician directamente de este material a menos que estén desarrollando software de código abierto en C/C++ u otros lenguajes soportados y quieran integrarlo en OSS-Fuzz para buscar errores automáticamente.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
