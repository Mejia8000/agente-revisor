# google-gemini/gemini-cli

_Se revisaron los cambios: 2 commits, 11 archivos._

EN UNA LÍNEA: Se actualizó el contenedor Docker a Node.js 22 con empaquetado directo y se actualizaron dependencias internas.

UTILIDAD: Baja

## Qué es
Es un asistente de inteligencia artificial oficial de código abierto que permite usar Gemini (el modelo de IA de Google) directamente desde la terminal de comandos de tu computadora.

## Qué cambió
* **Nuevo entorno Docker:** Se reconstruyó el archivo `Dockerfile` para usar **Node.js 22** (antes usaba la versión 20) y se organizó en 3 etapas para que la imagen final sea más limpia y segura.
* **Empaquetado directo:** Ahora el programa se compila y empaqueta en un solo archivo ejecutable dentro de Docker, en lugar de generar archivos comprimidos temporales (`.tgz`).
* **Actualización de dependencias:** Se actualizaron varias librerías internas del proyecto (como `tar`, `ws`, `uuid`, `cross-spawn` y `glob`).
* **Scripts de construcción simplificados:** Se limpió el script `build_sandbox.js` eliminando pasos redundantes de empaquetado.

## Cosas útiles
* **Ejemplo de Docker multi-etapa:** El archivo `Dockerfile` sirve como ejemplo de referencia si necesitas empaquetar aplicaciones de Node.js 22 de forma segura, usando usuarios sin permisos de administrador.
* No se agregaron nuevos modelos ni APIs gratuitas en estos cambios.

## Avisos
* **Licencia:** Apache 2.0 (código abierto, libre para uso y modificación).
* **Costos y límites:** Para usar este asistente necesitas una clave de API de Google Gemini; aunque Google AI Studio ofrece un nivel gratuito (sin confirmar si tus proyectos entran en sus cuotas), el uso intensivo puede requerir pago.
* **Requisitos:** Si usas el contenedor Docker, ahora se basa en Debian Bookworm y Node.js 22.

## ¿Sirve para sus proyectos?
**No.** 
Estos cambios son únicamente mantenimiento técnico interno (Docker y actualización de paquetes). No aportan conectores reutilizables para modelos locales o propios, no son librerías para aplicaciones web, ni agregan nuevas funciones de automatización para tus proyectos. Solo te serviría de manera indirecta si quisieras usar Gemini como asistente en tu consola de comandos mientras programas.
