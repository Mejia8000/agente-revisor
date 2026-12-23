# google/oss-fuzz

_Se revisaron los cambios: 6 commits, 11 archivos._

EN UNA LÍNEA: Google actualizó la configuración de OSS-Fuzz para probar con fuzzing seis proyectos de software abierto.

UTILIDAD: baja

## Qué es
OSS-Fuzz es un proyecto de Google que prueba automáticamente software open source para encontrar errores. Usa una técnica llamada fuzzing, que envía datos inesperados a los programas para ver si fallan. El repositorio contiene los archivos de configuración para ejecutar esas pruebas en muchos proyectos diferentes.

## Qué cambió
Se modificaron archivos de seis proyectos:
- fontations: se desactivó una opción llamada LTO en Rust porque causaba problemas con herramientas de análisis de memoria.
- gson: se cambió la compilación en Java para saltarse las pruebas y ya no se usa ProGuard.
- jsoncpp: se movieron archivos de prueba de fuzzing al proyecto original de jsoncpp y se agregó un conjunto de ejemplos JSON para iniciar las pruebas.
- monero: se agregaron tres nuevos fuzzers para probar redes y transacciones.
- open5gs: se agregó un fuzzer para mensajes diameter y se ajustó qué pruebas se desactivan al analizar memoria.
- zebra: se agregó una regla para ignorar rutas de Rust en los reportes de cobertura.

## Cosas útiles
- Ejemplos de archivos build.sh y Dockerfile que se pueden copiar para configurar fuzzing en proyectos propios (sin confirmar que funcionen fuera de este repositorio).
- Archivos de ejemplo en JSON (seed corpus) para probar analizadores de JSON.
- Configuraciones de fuzzers para lenguajes como C, C++, Java y Rust.
- Repositorio público con 13 050 estrellas.

## Avisos
- Requiere saber usar Docker, compilar código y entender herramientas de fuzzing.
- No es una herramienta de inteligencia artificial ni un conector de APIs.
- Está enfocado en software open source compilado, no en apps web comunes ni automatizaciones personales.
- Puede consumir muchos recursos de computación.
- La licencia y los costos exactos no se muestran en el material (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son de inteligencia artificial gratis, conectores a APIs, apps web y automatizaciones. OSS-Fuzz sirve para buscar fallos en software open source compilado, no para crear IA ni para automatizaciones web típicas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
