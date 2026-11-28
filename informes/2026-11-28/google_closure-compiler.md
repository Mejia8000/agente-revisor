# google/closure-compiler

_Se leyeron 15,000 de 1,038,134 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: Google Closure Compiler es una herramienta gratuita de Google que revisa, reduce y optimiza código JavaScript para que descargue y ejecute más rápido.

UTILIDAD: baja

## Qué es
- Es un programa de Google que lee código JavaScript y entrega JavaScript más pequeño y optimizado.
- Elimina código que no se usa, acorta nombres de variables y revisa errores de sintaxis y tipos.
- Tiene varios niveles de compresión: SIMPLE (el predeterminado), ADVANCED, WHITESPACE_ONLY y BUNDLE.
- Se puede instalar con NPM o usar desde Node.js, y también hay una versión para compilar desde código fuente con Java y Bazel.
- Incluye archivos de definición (externs) para navegador, ECMAScript 3/5/6, colecciones, arreglos tipados y más.
- Su código está bajo licencia Apache 2.0.

## Qué hay nuevo
- El repositorio incluye definiciones recientes para APIs como AsyncContext, BigInt, TypedArray (incluyendo Float16Array), Promise, Iterator y RegExp.
- El script release.sh muestra que se preparan versiones para publicar en Maven (Sonatype).
- Sin confirmar: no hay información clara en el material sobre qué cambió exactamente en la última versión.

## Cosas útiles
- Es gratis y de código abierto (licencia Apache 2.0).
- Se puede usar desde la línea de comandos: `google-closure-compiler --js archivo.js --js_output_file salida.js`
- Se puede usar desde Node.js importando el paquete `google-closure-compiler`.
- Hay una herramienta web externa: https://jscompressor.treblereel.dev/
- El README incluye ejemplos de código reutilizable para comprimir archivos.
- Incluye `lib/base.js` con funciones como `goog.module` y `goog.require` para organizar módulos.

## Avisos
- El modo ADVANCED solo funciona bien si el código JavaScript fue escrito pensando en esta herramienta.
- Puede romper el código si no ve todos los usos de variables o propiedades (por ejemplo, si se mezclan `obj[p]` y `obj.prop`).
- Los modos distintos a ADVANCED están obsoletos según el proyecto.
- El soporte para Node.js no es activo y el texto dice que "nunca funcionó muy bien".
- El soporte para módulos ES6 (`import`/`export`) no se mantiene activamente dentro de Google.
- El soporte para CommonJS como entrada podría eliminarse en 2024.
- Asume que el entorno es un navegador web; los WebWorkers están soportados pero sin advertencias completas.
- Requiere Java 21 o más si se quiere compilar el código fuente desde cero.
- Los paquetes de NPM no son construidos por Google, sino por un colaborador externo.
- Licencia principal: Apache 2.0; algunas dependencias tienen otras licencias (MIT, BSD, etc.).

## ¿Sirve para sus proyectos?
No. Según el material, esta herramienta está pensada para aplicaciones grandes de Google y requiere escribir el JavaScript de una forma muy específica. No menciona nada sobre inteligencia artificial, conectores a APIs de IA o modelos propios. Para proyectos personales pequeños, apps web sencillas o automatizaciones, puede ser demasiado restrictivo y fácil de romper si no se siguen todas sus reglas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
