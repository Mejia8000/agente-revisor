# google/elephant-goldfish-model

_Se revisaron los cambios: 2 commits, 16 archivos._

EN UNA LÍNEA:
Se incorpora una validación previa obligatoria de archivos (texto, imágenes y adjuntos) antes de iniciar revisiones con agentes y se añaden módulos para soportar documentos en formato clásico y OpenSpec.

UTILIDAD:
Baja

## Qué es
Es un complemento (*plugin*) de código abierto desarrollado para entornos de desarrollo con agentes de IA (como Claude Code o herramientas internas basadas en LLMs). Su objetivo es estructurar, redactar y auditar documentos de arquitectura y especificaciones técnicas de software utilizando agentes especializados.

## Qué cambió
* **Comprobación previa de entradas (*Input Preflight*)**: Antes de que los agentes comiencen a revisar un documento, el sistema ahora inventaría y verifica que todos los archivos (texto, imágenes y adjuntos) existan y se puedan leer. Si falta un archivo o tiene un formato/codificación ilegible, la ejecución se detiene de inmediato para no desperdiciar turnos ni llamadas a la IA.
* **Módulos de formato (*Format Modules*)**:
  * `classic.md`: Gestiona el flujo tradicional de documentos de diseño en un único archivo Markdown dentro de `docs/designs/`.
  * `openspec.md`: Agrega compatibilidad con la herramienta externa OpenSpec (versiones 1.x entre 1.2.0 y menor a 2.0.0) para estructurar cambios de especificación en múltiples archivos.
  * `resolver.md`: Resuelve automáticamente qué formato usar según las carpetas detectadas en el repositorio.
* **Empaquetado y pruebas**: Se actualizaron los scripts de empaquetado del plugin y se crearon pruebas automatizadas para asegurar que estos módulos se incluyan y que la validación de archivos funcione tanto en Linux como en Windows.

## Cosas útiles
* **Script de validación de archivos reutilizable (`tests/input_preflight.py`)**: Código en Python sencillo y sin dependencias pesadas que clasifica archivos (por extensiones de texto, imágenes o binarios), comprueba permisos de lectura y valida que el texto esté codificado correctamente en UTF-8 leyendo en bloques. Puede copiarse directamente en cualquier script o API para validar archivos subidos por usuarios antes de procesarlos.
* *Nota*: El repositorio no regala modelos ni da acceso gratuito a APIs comerciales.

## Avisos
* **Dependencias externas**: Para aprovechar el formato OpenSpec se requiere Node.js y tener instalado en el sistema el paquete `@fission-ai/openspec` (`npm install -g @fission-ai/openspec@^1.2.0`). Si no está instalado, esa parte no funcionará.
* **Licencia**: Código bajo licencia permisiva Apache-2.0.
* **Consumo de IA**: Este sistema está pensado para lanzar múltiples agentes revisores en paralelo ("swarms"), lo que genera un consumo elevado de tokens si se utiliza con APIs de pago.

## ¿Sirve para sus proyectos?
**No.**
Este proyecto no es una librería para conectar APIs de IA gratis, no sirve como base para construir aplicaciones web ni es un motor de automatizaciones generales. Es únicamente una metodología y conjunto de instrucciones (*prompts* y plugins) para diseñar especificaciones de software con agentes dentro de asistentes de código comerciales. Salvo la pequeña rutina en Python para revisar si un archivo existe y se puede leer, no tiene aplicación práctica para sus proyectos.
