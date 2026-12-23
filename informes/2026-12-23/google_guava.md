# google/guava

_Se revisaron los cambios: 2 commits, 20 archivos._

EN UNA LÍNEA: Google actualizó su librería Guava para Java, ajustando avisos de Android y cambiando cómo se elimina un valor de una tabla.
UTILIDAD: baja

## Qué es
Hecho: Guava es un conjunto de librerías principales de Google para Java, según la descripción del repositorio.
Hecho: El repositorio tiene 51.933 estrellas.
Suposición: sin confirmar que sea la librería más usada de Java.

## Qué cambió
Hecho: Se agregó la anotación `@SuppressWarnings("ImmutableEnumChecker")` en varios archivos de características de colecciones (CollectionFeature, CollectionSize, ListFeature, MapFeature, SetFeature, MultimapFeature), tanto en la versión para Android como en la versión estándar.
Hecho: Se modificó `EscaperAsserts.java` para agregar más avisos que ignorar dentro de pruebas.
Hecho: Se cambiaron avisos en `FreshValueGenerator.java` de "removal" a "UseValueOf".
Hecho: Se agregó la prueba `testColumnValuesRemove` en `AbstractTableTest.java`.
Hecho: En `StandardTable.java`, el método `remove` de los valores de una columna ahora elimina solo una celda coincidente, no todas.
Suposición: sin confirmar que este cambio arregle un error reportado por usuarios.

## Cosas útiles
- Ejemplo de código reutilizable: la prueba `testColumnValuesRemove` muestra cómo verificar que se elimine un valor de una columna en una tabla.
- Cambio en `StandardTable.java` que permite eliminar una sola celda de una columna.
- Código disponible públicamente en el repositorio de Google.

## Avisos
- Es una librería para Java y Android, como se ve en las carpetas `android/` y `guava/`.
- El material no menciona licencia, costos ni requisitos de instalación.
- Los cambios son en su mayoría internos y de pruebas; pueden no afectar directamente a quien usa la librería.
Suposición: sin confirmar que no haya cambios rotos en versiones anteriores.

## ¿Sirve para sus proyectos?
No, a menos que usen Java o Android. Es una librería de utilidades generales para Java, no una herramienta de inteligencia artificial ni de conectores a APIs. Si sus apps web o automatizaciones están escritas en Java, puede ser útil; en otro lenguaje, no aplica.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
