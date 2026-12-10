# google/magika

_Se revisaron los cambios: 5 commits, 6 archivos._

EN UNA LÍNEA: Google actualizó los procesos automáticos de prueba y publicación de Magika, su herramienta de IA para identificar tipos de archivo.
UTILIDAD: media

## Qué es
Magika es una herramienta gratuita de Google que usa inteligencia artificial para detectar el tipo de contenido de un archivo (por ejemplo, si es un documento, imagen, video o código). El repositorio tiene más de 18 mil estrellas.

## Qué cambió
Hechos (lo que muestra el material):
- Se modificaron los flujos automáticos de GitHub Actions que se usan para probar, publicar y desplegar el código de JavaScript.
- Se eliminó el flujo llamado "JS - generate docs" (js-docs-builder.yml), que creaba documentación automáticamente.
- Se reescribió el flujo de publicación del paquete JavaScript en npm (js-publish.yml). Ahora tiene tres partes separadas: construir y probar, publicar, y crear un borrador de versión en GitHub.
- Se agregó un límite de 20 minutos a dos flujos de prueba de JavaScript.
- En el archivo js/package.json, la información del repositorio cambió de un texto simple a un objeto con tipo, enlace y carpeta (js).
- Se movieron los permisos de escritura de GitHub Pages del flujo general al trabajo específico de despliegue.

Suposiciones (sin confirmar):
- Los cambios buscan publicar el paquete en npm sin usar contraseñas fijas (tokens), usando un sistema más seguro llamado OIDC.
- Se eliminó la generación automática de documentación porque ya no se necesita.

## Cosas útiles
- Herramienta gratuita de detección de tipos de archivo basada en IA.
- Paquete JavaScript/TypeScript listo para usar en proyectos web (se publica en npm).
- Ejemplos de código en la carpeta js/simple_examples que se pueden reutilizar.
- Código bajo licencia Apache-2.0 (permite uso gratuito).

## Avisos
- Requiere Node.js (los flujos mencionan versiones 22 y 24).
- Los flujos de publicación requieren aprobación en un entorno de GitHub antes de subir el paquete (sin confirmar quién da la aprobación).
- Algunos flujos mencionan sistemas operativos como ubuntu-26.04 y macos-26 (sin confirmar si están disponibles para todos los usuarios).
- No se mencionan costos directos, pero publicar paquetes públicos en npm es gratuito.
- Los cambios revisados son de infraestructura y publicación, no de nuevas funciones de detección de archivos.

## ¿Sirve para sus proyectos?
Sí. Puede ser útil para apps web y automatizaciones personales que necesiten saber qué tipo de archivo se está procesando, sin confiar solo en la extensión del archivo. Es gratuito y se puede integrar con APIs propias o conectores.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
