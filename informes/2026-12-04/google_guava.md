# google/guava

_Se revisaron los cambios: 3 commits, 5 archivos._

EN UNA LÍNEA: Google hizo cambios menores en su librería Guava para Java, principalmente en pruebas, documentación y una lista inmutable.

UTILIDAD: baja

## Qué es
Guava es un conjunto de librerías básicas de Google para el lenguaje Java. Según el material, su repositorio tiene 51 923 estrellas. Incluye herramientas para trabajar con colecciones de datos, memoria temporal, tareas simultáneas y pruebas de software.

## Qué cambió
Hechos (lo que muestra el material):
- Se eliminaron métodos repetidos de una prueba (`MultimapBuilderTest`). Ahora esa prueba usa un método compartido de Guava llamado `SerializableTester.reserializeAndAssert`.
- Se actualizaron ejemplos en la documentación de una clase de cola (`MonitorBasedPriorityBlockingQueue`). Ahora usan la etiqueta `{@snippet : ... }` en lugar de la antigua `<pre>{@code ... }</pre>`.
- Se modificó el método `ImmutableList.jsOf` para que no copie el arreglo dos veces cuando se llama desde JavaScript. Ahora llama directamente a un método interno llamado `construct`.

Suposiciones (sin confirmar):
- Que estos cambios hacen que el programa corra más rápido.
- Que la documentación nueva es más fácil de leer.
- Que se eliminó código que ya no se necesitaba.

## Cosas útiles
- Librería Guava de Google, disponible públicamente para Java.
- Ejemplo de código reutilizable del material: convertir una cola en un arreglo de textos con `String[] y = x.toArray(new String[0]);`.
- Método `ImmutableList.of` para crear listas que no se pueden modificar en Java.

## Avisos
- Es una herramienta para Java, no para JavaScript, Python u otros lenguajes (hecho del material).
- Los cambios mostrados son de pruebas y documentación interna, no funciones nuevas para usuarios finales (hecho del material).
- No se menciona el costo ni la licencia en el material proporcionado (hecho).
- Si se actualiza la librería, podría haber efectos en proyectos existentes (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son de inteligencia artificial gratis, aplicaciones web y automatizaciones, y los cambios mostrados no añaden conectores a APIs de IA, modelos propios ni herramientas de automatización web. Solo serían útiles si están programando en Java y necesitan esta librería específica (sin confirmar si encaja en su stack).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
