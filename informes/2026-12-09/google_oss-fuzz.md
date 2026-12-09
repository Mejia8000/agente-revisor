# google/oss-fuzz

_Se revisaron los cambios: 6 commits, 29 archivos._

EN UNA LÍNEA: Google actualizó OSS-Fuzz para usar solo Ubuntu 24.04, eliminó soporte de Ubuntu 20.04 y agregó un nuevo proyecto de pruebas automáticas en JavaScript.
UTILIDAD: baja

## Qué es
Hechos:
- OSS-Fuzz es un proyecto de Google para hacer pruebas automáticas de seguridad (envío de datos inesperados para encontrar errores, llamado fuzzing) en software de código abierto de forma continua.
- El repositorio tiene 13,014 estrellas en GitHub.
- Varios archivos del repositorio muestran licencia Apache 2.0.

Suposiciones (sin confirmar):
- Ninguna adicional basada solo en este material.

## Qué cambió
Hechos:
- Se eliminaron archivos de configuración e imágenes Docker de Ubuntu 20.04 en la carpeta infra/base-images.
- Ahora el sistema solo soporta Ubuntu 24.04 como versión base.
- Se actualizó un archivo de GitHub Actions para sincronizar versiones de Ubuntu.
- Se modificó el código de cifuzz para cambiar a un contenedor de Ubuntu 24.04 cuando se necesita, guardando la carpeta de trabajo actual y sin enviar ciertas variables de entorno (como PWD).
- Se agregó el proyecto ayakaleaf-pro para pruebas automáticas en JavaScript, con su archivo Dockerfile, build.sh y project.yaml.
- Se actualizó el proyecto gson para usar Maven 3.9.16 en lugar de 3.8.7.
- Se actualizó la lista de correos de contacto del proyecto libxaac.
- Se agregó un nuevo objetivo de pruebas llamado fuzz_client y su corpus de semillas al proyecto rabbitmq-c.

Suposiciones (sin confirmar):
- Que eliminar Ubuntu 20.04 no afecta a proyectos externos que aún lo usen.
- Que los nuevos correos de libxaac son los responsables actuales del proyecto.

## Cosas útiles
(modelos, APIs o herramientas gratis, ejemplos de código que se puedan reutilizar)
- Ejemplo de archivo build.sh para compilar pruebas automáticas de JavaScript con esbuild y Jazzer.js (proyecto ayakaleaf-pro).
- Ejemplo de archivo project.yaml para registrar un proyecto en OSS-Fuzz.
- Scripts de GitHub Actions para sincronizar versiones de sistemas operativos.
- El repositorio completo contiene ejemplos de Dockerfiles y scripts para pruebas automáticas en C, JavaScript, Java, Python, Rust, Go y Ruby.

## Avisos
(requisitos, licencia, costos, límites, riesgos)
- Requiere saber usar Docker, compilar software y entender qué es el fuzzing.
- Está hecho para software de código abierto, no para aplicaciones privadas ni para modelos de IA.
- Ya no se da soporte a Ubuntu 20.04; las imágenes antiguas de esa versión no recibirán más actualizaciones en este sistema.
- Los archivos mostrados usan licencia Apache 2.0, pero el material no muestra la licencia completa del repositorio.
- No hay información sobre costos ni sobre APIs de inteligencia artificial en este material.

## ¿Sirve para sus proyectos?
(sus proyectos: proyectos personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones). Di sí o no y por qué.
No. OSS-Fuzz es una herramienta para buscar errores de seguridad en software abierto mediante pruebas automáticas. No ofrece modelos de IA, conectores a APIs de IA ni funciones para crear apps web. Solo sería útil si el usuario quiere probar la seguridad de una librería open source propia.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
