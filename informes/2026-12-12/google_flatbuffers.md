# google/flatbuffers

_Se revisaron los cambios: 5 commits, 204 archivos._

EN UNA LÍNEA: Lanzamiento de la versión 26.12.11 de FlatBuffers con correcciones de seguridad, soporte moderno para Swift/Python y ajustes de seguridad en sus procesos internos.
UTILIDAD: Baja

## Qué es
Es una herramienta gratuita desarrollada por Google para empaquetar y transferir información (serialización de datos) de manera binaria. Su ventaja principal es que permite a los programas leer los datos directamente en memoria sin tener que transformarlos o desempaquetarlos primero, ahorrando tiempo y memoria en comparación con formatos como JSON.

## Qué cambió
* **Nueva versión oficial 26.12.11:** Se actualizó el número de versión en todo el proyecto.
* **Seguridad y validación:** Se añadieron revisiones de seguridad y comprobaciones de límites para evitar fallos de memoria en Swift, C++, Rust y Go.
* **Python:** Se eliminó por completo el soporte a la versión antigua (Python 2), se modernizó la estructura del paquete y se mejoró el tipado de datos para gRPC.
* **TypeScript:** Se agregó una opción (`--ts-undefined-for-optionals`) para manejar datos opcionales como indefinidos y se arreglaron rutas de importación de archivos.
* **Swift:** Se migró a Swift 6.0, se integró el sistema moderno de pruebas (*Swift Testing*) y se reportan mejoras de velocidad de 3 a 6 veces más rápido.
* **Ajustes internos de seguridad:** Se protegieron las tareas automáticas de GitHub (CI/CD) limitando permisos de lectura y fijando las versiones exactas de las herramientas externas utilizadas.

## Cosas útiles
* **Herramienta gratuita y abierta:** Soporta múltiples lenguajes (Python, JavaScript/TypeScript, Go, Rust, C++, Java, C#, Swift).
* **Compilador (`flatc`):** Genera código automático para tus lenguajes a partir de una plantilla de datos, lo que evita escribir funciones de lectura a mano.
* *Nota:* No incluye modelos de inteligencia artificial ni conexiones a servicios externos.

## Avisos
* **Licencia y costo:** Es gratuito, de código abierto bajo la licencia Apache-2.0.
* **Requisitos:** Si usas Python, es obligatorio usar Python 3 moderno.
* **Riesgo de compatibilidad de versiones:** Si actualizas la biblioteca base, estás obligado a regenerar los archivos de datos con el nuevo compilador, ya que el código generado tiene revisiones estrictas que bloquean el programa si las versiones no coinciden con exactitud (`FLATBUFFERS_26_12_11`).
* **Publicación pausada:** En los archivos internos se muestra que la publicación automática a gestores de paquetes como NPM (JavaScript) y NuGet (C#) está desactivada temporalmente por renovación de claves de acceso.

## ¿Sirve para sus proyectos?
**No.**
* **Por qué:** En proyectos personales de inteligencia artificial (APIs de OpenAI, Gemini, etc.), páginas web comunes y flujos de automatización, el estándar casi universal es el texto en formato JSON. FlatBuffers añade una capa de complejidad alta (requiere diseñar esquemas, compilar archivos y manejar datos binarios) que solo se justifica en sistemas con recursos muy limitados, videojuegos pesados o conexiones masivas de muy baja latencia. *(Sin confirmar: solo te serviría si en el futuro decides correr modelos locales muy específicos con TensorFlow Lite en dispositivos móviles o microcontroladores donde este formato sea un requisito obligatorio).*
