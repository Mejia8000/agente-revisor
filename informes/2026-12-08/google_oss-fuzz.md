# google/oss-fuzz

_Se revisaron los cambios: 5 commits, 7 archivos._

EN UNA LÍNEA: OSS-Fuzz es una herramienta gratuita de Google que busca errores automáticamente en programas de código abierto usando pruebas con datos aleatorios.
UTILIDAD: baja

## Qué es
Hechos:
- Es un repositorio de Google llamado oss-fuzz con 13 012 estrellas.
- Su descripción dice que hace pruebas continuas automáticas con datos aleatorios (fuzzing) para software de código abierto.
- Contiene configuraciones para probar proyectos como lua, erigon, libyal, loki y msquic.
- Algunos archivos muestran la licencia Apache 2.0.

Suposiciones:
- Que su propósito es encontrar fallos de seguridad antes de que los atacantes los exploiten (sin confirmar).

## Qué cambió
Hechos:
- lua: se agregaron reglas para ignorar archivos de prueba y de fuzzing en los reportes de cobertura.
- erigon: el contacto principal de seguridad cambió a security-notifications@erigon.tech y se agregó otro correo a la copia automática.
- libyal: se agregó una línea para descargar el código de libfsclfs en el archivo Dockerfile.
- loki: se eliminaron los archivos Dockerfile, build.sh y project.yaml, sacando al proyecto Loki de OSS-Fuzz.
- msquic: se simplificó el archivo build.sh para usar los scripts de compilación oficiales del proyecto en lugar de comandos largos y manuales.

Suposiciones:
- Que estos cambios mejoran la precisión o velocidad de las pruebas (sin confirmar).
- Que Loki se removió por una decisión del equipo de OSS-Fuzz o del proyecto (sin confirmar).

## Cosas útiles
- Es gratuito y de código abierto.
- Ejemplos de archivos de configuración (project.yaml, Dockerfile, build.sh) que se pueden reutilizar para agregar un proyecto propio a OSS-Fuzz.
- Ejemplos de scripts de compilación para pruebas automáticas en Go y C++.

## Avisos
- Requiere saber compilar software en lenguajes como C, C++, Go u otros similares.
- Está orientado a programas instalables en la computadora, no a aplicaciones web, conectores de API ni modelos de IA.
- No se muestra una API pública para usar desde una aplicación web.
- Los costos no están especificados en este material, aunque al ser de Google y de código abierto se asume que no tiene costo (sin confirmar).
- La licencia completa del repositorio no se muestra en este material; solo se ve Apache 2.0 en algunos archivos de Loki (sin confirmar si aplica a todo).

## ¿Sirve para sus proyectos?
No. Sus proyectos son de IA gratis, conectores a APIs, apps web y automatizaciones. OSS-Fuzz está diseñado para buscar errores de memoria y seguridad en programas creados en lenguajes como C, C++ o Go, no para probar APIs, modelos de IA ni automatizaciones web. Solo sería útil si usted escribe software en esos lenguajes y quiere buscar fallos de seguridad de bajo nivel.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
