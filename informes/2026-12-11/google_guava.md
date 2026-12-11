# google/guava

_Se revisaron los cambios: 1 commits, 7 archivos._

EN UNA LÍNEA: Google modificó su librería Guava para Java para que una función que obtiene resultados de tareas pendientes evite pasos innecesarios en ciertos casos.
UTILIDAD: media

## Qué es
Guava es un conjunto de herramientas básicas de Google para el lenguaje Java. Sirve para tareas comunes de programación, como manejar listas, textos y operaciones que no terminan al instante. El repositorio tiene más de 51 mil estrellas.

## Qué cambió
Se modificó la función `Futures.getDone`. Ahora, si la tarea ya terminó y es de un tipo especial (`ImmediateFuture` o `AbstractFuture.Trusted`), devuelve el resultado directamente. Antes siempre revisaba si la tarea estaba lista y luego obtenía el valor.
También se cambió el aviso de error cuando la tarea no está lista: antes decía "No se puede obtener() en un futuro pendiente" y ahora dice "Se esperaba que la tarea estuviera terminada: ...".
Se agregaron pruebas para casos con valor nulo, errores, tareas que delegan a otras y cuando se pasa una tarea nula.

## Cosas útiles
- Ejemplos de código reutilizable: las pruebas muestran cómo usar `Futures.getDone` y cómo capturar errores como `IllegalStateException`, `ExecutionException` y `NullPointerException`.
- Guava es gratis y de código abierto.
- Este cambio no incluye modelos de inteligencia artificial ni conectores a APIs.

## Avisos
- Requisito: se necesita programar en Java.
- Licencia: el material no muestra la licencia (sin confirmar si es la habitual de Guava).
- Costos: no se mencionan costos en el material.
- Límites: solo sirve para programas en Java; no es una herramienta de inteligencia artificial ni un conector a servicios web.
- Riesgos: cambiar el texto del error puede romper programas que busquen ese mensaje exacto (sin confirmar).

## ¿Sirve para sus proyectos?
Sí, si usan Java en sus apps web o automatizaciones, porque ayuda a manejar tareas que tardan en completar. No, si no usan Java o si buscan específicamente inteligencia artificial gratis o conectores a APIs de IA, porque este cambio no trata de eso.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
