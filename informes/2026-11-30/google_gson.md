# google/gson

_Se revisaron los cambios: 1 commits, 9 archivos._

EN UNA LÍNEA: Gson mejoró cómo lee y escribe números en JSON para no perder precisión y trabajar más rápido.

UTILIDAD: media

## Qué es
Gson es una librería de Java con 24 237 estrellas en GitHub. Sirve para convertir objetos de Java en texto JSON y para convertir texto JSON en objetos de Java.

## Qué cambió
Hechos (según el material):
- Al leer números como `Number` con la opción `LAZILY_PARSED_NUMBER`, Gson ahora devuelve `Integer` o `Long` cuando el número cabe en esos tipos, en lugar de siempre crear un objeto `LazilyParsedNumber`.
- Se agregó a `LazilyParsedNumber` un indicador (`isGuaranteedValidJsonNumber`) que dice si el número es un número JSON válido.
- Se agregó un método interno (`isPeekedLong`) para detectar si un número cabe en un `long`.
- El método `nextJsonElement` de `JsonTreeReader` ahora es público y permite reutilizar objetos existentes para ahorrar trabajo.
- `JsonWriter` ahora puede escribir `LazilyParsedNumber` cuando está marcado como número JSON válido.
- Se agregaron pruebas para números enteros grandes, decimales, lectores personalizados y `JsonTreeReader`.
- Solo se cambió el texto de un comentario en `DOUBLE`, sin cambiar su funcionamiento.

Suposiciones (sin confirmar):
- Que estos cambios hacen que los programas corran más rápido en la práctica (el material no muestra mediciones de velocidad).
- Que reutilizar objetos de `JsonTreeReader` no causa errores en código existente (una prueba advierte que podría no ser deseable en todas las situaciones).

## Cosas útiles
- Librería para Java (no se menciona costo en el material).
- Ejemplo de código reutilizable: las pruebas muestran cómo leer un número y saber si es `Integer`, `Long` o `LazilyParsedNumber`.
- Herramienta reutilizable: `JsonTreeReader.nextJsonElement()` para obtener un elemento JSON sin duplicarlo.

## Avisos
- Requisito: el proyecto debe estar en Java.
- Licencia: no se menciona en el material proporcionado.
- Costos: no se mencionan en el material proporcionado.
- Límites: los números que no caben en `long` siguen usando `LazilyParsedNumber`. Los lectores de JSON personalizados no se confían como números válidos (`isGuaranteedValidJsonNumber` es falso).
- Riesgos: como ahora se devuelve `Integer` o `Long` en lugar de siempre un objeto especial, código que espere un tipo exacto podría comportarse distinto (sin confirmar si esto rompe proyectos existentes).
- `JsonWriter` rechaza números que no son finitos ni válidos, salvo que sean `LazilyParsedNumber` marcado como válido.

## ¿Sirve para sus proyectos?
Sí, solo si sus proyectos usan Java y necesitan leer o escribir JSON en conectores a APIs, apps web o automatizaciones. Gson es útil para esos casos y este cambio mejora el manejo de números. No sirve si sus proyectos no usan Java.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
