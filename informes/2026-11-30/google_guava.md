# google/guava

_Se revisaron los cambios: 6 commits, 12 archivos._

EN UNA LÍNEA: La biblioteca Guava de Google para Java recibió mejoras en mapas, manejo de errores y acceso a memoria.

UTILIDAD: media

## Qué es
Hecho: Guava es la biblioteca principal de Google para Java, según la descripción del repositorio.
Hecho: El repositorio tiene más de 51 mil estrellas.
Hecho: Incluye código para Android y para Java estándar.

## Qué cambió
Hechos (lo que muestra el material):
- En la versión para Android, se cambió cómo se crean mapas que recuerdan el orden de inserción, ahora usa `CompactHashMap.createWithExpectedSize`.
- Se agregaron pruebas para verificar que al borrar entradas de un mapa, el orden de los elementos restantes se mantiene.
- En la clase `Throwables`, se movió la búsqueda de funciones internas de Java (`sun.misc.SharedSecrets` y `sun.misc.JavaLangAccess`) a una clase auxiliar llamada `JlaHolder`, para que solo se cargue cuando se necesite y no cause problemas al iniciar en Android o JDK 9+.
- Se optimizó la creación de mapas inmutables (`ImmutableMap`): ahora falla más rápido si hay claves repetidas y reduce el tamaño de la tabla interna cuando hay duplicados.
- En `LittleEndianByteArray.UnsafeByteArray`, se agregaron comprobaciones de límites para leer y escribir grupos de 8 bytes, evitando accesos fuera del arreglo. Se quitaron aserciones que solo servían en pruebas.
- Se actualizó la herramienta Gradle a la versión 9.9.3 en las pruebas de integración.

Suposición: que estos cambios hacen la biblioteca más rápida y estable (sin confirmar).

## Cosas útiles
Ejemplos y herramientas del código que se pueden reutilizar (todo es parte de Guava, de Google):
- `ImmutableMap.builder()` y `buildKeepingLast()`: para crear mapas que no se pueden modificar y que conservan el último valor si se repite una clave.
- `ImmutableMap.copyOf()`: para copiar entradas a un mapa inmutable.
- `Throwables.lazyStackTrace()`: para obtener el rastreo de errores solo cuando se pide, sin ralentizar el inicio del programa.
- `LittleEndianByteArray.load64` y `store64`: para leer y escribir números de 8 bytes en arreglos de bytes.
- `MapRemoveTester`: ejemplo de cómo probar que un mapa conserva el orden después de eliminar elementos.

## Avisos
Requisitos: Se necesita Java (JDK) para usar esta biblioteca. Algunos cambios son solo para la rama de Android.
Licencia: no se menciona en el material revisado (sin confirmar).
Costos: no se mencionan en el material (sin confirmar).
Límites: Las clases `sun.misc.SharedSecrets` y `sun.misc.JavaLangAccess` no existen en Android, JDK 9+ ni AppEngine; el código usa reflexión y puede fallar si el entorno bloquea esos paquetes.
Riesgos: Al crear mapas inmutables con claves repetidas, el comportamiento cambia según el método usado (puede lanzar error o quedarse con el último valor). Las nuevas comprobaciones de límites lanzan `IndexOutOfBoundsException` si la posición está fuera del arreglo.

## ¿Sirve para sus proyectos?
No, a menos que usen Java. Guava es una biblioteca solo para Java y sus proyectos (IA gratis, conectores a APIs, apps web y automatizaciones) no especifican que usen Java. Además, no es una herramienta de inteligencia artificial ni de conectores a APIs por sí misma, aunque puede ayudar a manejar datos si programan en Java.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
