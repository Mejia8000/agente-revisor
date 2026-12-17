# google-gemini/gemini-cli

_Se revisaron los cambios: 3 commits, 26 archivos._

EN UNA LÍNEA: Actualización centrada en la seguridad que valida la integridad de las extensiones instaladas y evita fallos al recortar textos largos o no confiables.

UTILIDAD: Media

## Qué es
Es la aplicación oficial de consola (terminal) y código abierto de Google para interactuar con la inteligencia artificial de Gemini. Funciona como un agente interactivo capaz de ejecutar comandos, leer archivos y usar herramientas externas.

## Qué cambió
* **Firmas de integridad en extensiones:** Ahora el sistema calcula una firma digital (SHA-256) del contenido de las carpetas de extensiones. Si alguien altera los archivos por fuera o faltan registros, la extensión no se carga para evitar riesgos.
* **Copia limpia de extensiones:** Al instalar o actualizar complementos, se excluyen deliberadamente archivos locales del sistema y archivos sensibles (como `.env` que suele tener claves o carpetas `.git`), evitando sobrescribir configuraciones del usuario.
* **Cierre forzado de contextos no confiables:** Cuando la respuesta de un comando externo o herramienta es gigante y se recorta por memoria, el sistema garantiza cerrar siempre la etiqueta `<untrusted_context>`. Esto evita que la IA interprete datos externos sin validar como si fueran órdenes directas del usuario.
* **Mantenimiento interno:** Se mejoró la caché de pruebas y validaciones automáticas de código (linters).

## Cosas útiles
* **Ejemplo de recorte de texto seguro en Node.js:** En `packages/core/src/utils/tool-utils.ts`, la función `truncateToolOutput` muestra cómo cortar textos respetando caracteres internacionales (UTF-8/grafemas) sin romper etiquetas de seguridad.
* **Validación de carpetas:** El código en `computeExtensionDirectorySignature` sirve como ejemplo para calcular un resumen criptográfico de una carpeta ignorando archivos específicos.

## Avisos
* **Licencia y costes:** El proyecto es de código abierto (Apache-2.0). Para usarlo necesitas una clave de API de Gemini; el acceso a la API dispone de un nivel gratuito sujeto a cuotas y límites (sin confirmar si las condiciones de la capa gratuita varían según el país).
* **Requisitos:** Requiere un entorno con Node.js moderno instalado.
* **Riesgo en extensiones:** Si modificas manualmente los archivos de una extensión ya instalada, el nuevo chequeo de integridad la marcará como inválida y no la cargará hasta que la reinstales.

## ¿Sirve para sus proyectos?
Sí. Aunque es una aplicación para la terminal y no una librería para hacer páginas web directamente, sirve para tus proyectos de dos formas:
1. Como asistente de consola diario con IA gratis para ayudarte a programar tus automatizaciones y páginas web.
2. Como base y referencia de código real para aprender a comunicar modelos de lenguaje con herramientas externas y cómo aplicar medidas de seguridad al manejar datos de APIs ajenas.
