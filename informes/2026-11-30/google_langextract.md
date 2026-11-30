# google/langextract

_Se revisaron los cambios: 1 commits, 5 archivos._

EN UNA LÍNEA: Se ajustaron y mejoraron las pruebas automáticas internas del repositorio en GitHub, incluyendo la verificación de Ollama y permisos de colaboradores.

UTILIDAD: Baja

## Qué es
Es una biblioteca en Python desarrollada por Google para extraer datos estructurados (organizados) a partir de texto sin formato usando modelos de inteligencia artificial, indicando de forma exacta de qué parte del texto original proviene cada dato y ofreciendo visualizaciones interactivas.

## Qué cambió
Solo hubo cambios en los archivos de mantenimiento y pruebas automáticas internas (GitHub Actions); el código principal de la biblioteca no sufrió modificaciones:
* Se corrigió la forma en que los sistemas automáticos leen los roles y permisos de los colaboradores (`role_name`).
* Se mejoraron las pruebas automáticas con Ollama (herramienta para ejecutar IA local): ahora tienen un límite de tiempo de 15 minutos, revisan mejor si el contenedor ya inició antes de continuar y reintentan hasta 3 veces la descarga del modelo `gemma2:2b` si la red falla.
* Se ajustaron las condiciones para no ejecutar pruebas innecesarias cuando no se tocan archivos relevantes.

## Cosas útiles
* **Modelos y herramientas gratuitas:** Los archivos confirman que el proyecto tiene integración y pruebas con **Ollama** y el modelo ligero gratuito **gemma2:2b**, lo que permite usarlo sin pagar por APIs externas.
* **Ejemplo reutilizable:** El script en bash para comprobar si un contenedor de Ollama está listo mediante peticiones a `http://127.0.0.1:11434/api/version` y el ciclo de reintentos para descargar modelos.

## Avisos
* **Sin cambios en funciones:** Esta actualización no añade herramientas nuevas ni corrige fallos en el uso diario de la biblioteca.
* **Requisitos:** Si quieres usar las pruebas o funciones locales de Ollama, necesitas tener Docker o la aplicación de Ollama instalada en tu equipo.
* **Costos:** La biblioteca es gratis, pero el costo de uso dependerá de si usas modelos locales (gratis) o decides conectarla a APIs de pago (sin confirmar proveedores específicos en este cambio).

## ¿Sirve para sus proyectos?
Sí. Aunque esta actualización específica solo tocó pruebas internas de desarrollo, la herramienta en general sirve para tus proyectos personales:
* Te permite extraer información estructurada en automatizaciones o aplicaciones web.
* Admite modelos locales y gratuitos a través de Ollama (como `gemma2:2b`), evitando costos de APIs comerciales.
