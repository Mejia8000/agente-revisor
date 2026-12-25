# google/closure-compiler

_Se revisaron los cambios: 37 commits, 57 archivos._

EN UNA LÍNEA: Closure Compiler es un programa de Google que revisa y optimiza código JavaScript, y esta actualización mejora cómo trata las clases privadas, los módulos ES6 y los archivos ZIP dañados.
UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio llamado google/closure-compiler con 7714 estrellas en GitHub.
- Su descripción dice que es un "JavaScript checker and optimizer" (revisador y optimizador de JavaScript).
- El código está escrito principalmente en Java y también incluye código JavaScript para el tiempo de ejecución ($jscomp).
- Los archivos nuevos llevan licencia Apache 2.0 y derechos de autor de The Closure Compiler Authors.

Suposiciones:
- Es una herramienta madura usada en proyectos grandes (sin confirmar).

## Qué cambió
Hechos:
- Se agregaron dos archivos de ayuda para transpilación: es6/util/reflectget.js y es6/util/reflectset.js, que implementan Reflect.get y Reflect.set sin depender de polyfills externos.
- Se modificó SourceFile.fromZipFile para usar ZipFile en lugar de ZipInputStream; ahora rechaza archivos ZIP corruptos o que no son ZIP con un error (ZipException) en lugar de devolver una lista vacía en silencio.
- Se agregó validación en el analizador (Parser) para rechazar funciones async, generadoras y flecha (arrow) como raíz de @closureUnaware.
- Se mejoró MakeDeclaredNamesUnique para renombrar nombres privados (#x) de clases cuando hay colisiones entre clases diferentes.
- Se optimizó Es6RewriteModules para no hacer trabajo si no hay módulos ES6 en la compilación.
- Se corrigió el análisis de flujo de control (ControlFlowAnalysis) para bloques finally, break, continue, for-of y try sin catch.
- Se documentó que la transpilación prefiere las librerías runtime $jscomp sobre los polyfills.
- Se agregaron muchos tests nuevos que cubren estos cambios.

Suposiciones:
- Estos cambios hacen que el compilador sea más estable o más rápido en casos comunes (sin confirmar).
- Los nuevos helpers reflectGet y reflectSet se usarán automáticamente en proyectos que transpilen código moderno (sin confirmar).

## Cosas útiles
- Herramienta gratuita y de código abierto.
- Helpers $jscomp.reflectGet y $jscomp.reflectSet para usar en código generado por el compilador.
- Ejemplos de código reutilizable en los tests, como cómo usar SourceFile.fromZipFile, cómo leer regiones de código y cómo manejar nombres privados en clases.
- Tests que muestran cómo detectar archivos ZIP corruptos.

Suposiciones:
- La licencia Apache 2.0 permite uso en proyectos personales y comerciales (sin confirmar, revise la licencia completa).

## Avisos
- Requiere instalar y ejecutar un compilador basado en Java; no es una librería que se agregue directamente al navegador.
- La transpilación y optimización pueden cambiar el comportamiento del código si no se configura bien.
- Algunos cambios son internos del compilador y no afectan al usuario final directamente.
- Los archivos ZIP corruptos ahora lanzan error en lugar de ignorarse; esto puede romper flujos que esperaban silencio ante archivos dañados.
- No se menciona costo explícito, pero al ser de código abierto probablemente es gratuito (sin confirmar).

## ¿Sirve para sus proyectos?
Sí, si sus apps web o automatizaciones están escritas en JavaScript y quiere revisar errores o reducir el tamaño del código. No es directamente útil para conectores a IA o modelos propios a menos que ese código sea JavaScript que quiera optimizar.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
