# google/guava

_Se revisaron los cambios: 4 commits, 34 archivos._

EN UNA LÍNEA: Guava, una librería de Java de Google, recibió mejoras de seguridad en la deserialización, cambios en el manejo de caché y limpieza de código de pruebas.

UTILIDAD: media

## Qué es
Hecho: Es el repositorio google/guava, descrito como "Google core libraries for Java". Tiene 51 926 estrellas según el material.
Hecho: Es una colección de librerías básicas para el lenguaje Java.

## Qué cambió
Hechos (mostrados en los archivos):
- Las clases ImmutableIntArray, ImmutableLongArray e ImmutableDoubleArray ahora validan al deserializar: rechazan arreglos nulos y valores de "end" fuera de rango (menor que 0 o mayor que el largo del arreglo). Si fallan, lanzan InvalidObjectException.
- Al deserializar esas tres clases, ahora se devuelve una copia del arreglo interno en lugar del mismo objeto (copia defensiva).
- En LocalCache (caché de Guava): se agregó un límite llamado DRAIN_RECENCY_MAX con valor 256 para limitar cuántas entradas se procesan en una limpieza desencadenada por lectura.
- Se simplificó el orden de la cola de acceso (AccessQueue) a un agregado al final en tiempo O(1), eliminando métodos complejos de reordenamiento.
- Las pruebas de caché ahora incluyen casos nuevos sobre ese límite de drenaje y expiración de entradas.
- En AbstractIteratorTester (pruebas de iteradores), se reemplazaron clases anónimas por expresiones lambda y interfaces funcionales, haciendo el código más corto.
- Se agregó la anotación @CanIgnoreReturnValue a varios métodos que sobrescriben otros métodos con esa misma anotación, en clases como Maps, Sets, Multisets, AbstractMapBasedMultimap, ForwardingBlockingDeque, ForwardingSortedSetMultimap y AbstractInvocationHandler.

Suposiciones (sin confirmar):
- Que estos cambios hacen la caché más rápida (el material menciona O(1), pero no muestra mediciones de velocidad).
- Que la copia defensiva al deserializar evita problemas de seguridad en aplicaciones que reciben datos de fuentes no confiables (es una inferencia razonable, pero no está declarada explícitamente como objetivo de seguridad).

## Cosas útiles
- Código de ejemplo reutilizable: las pruebas nuevas en Immutable*ArrayTest muestran cómo serializar y validar objetos con ObjectInputStream y ObjectOutputStream en Java.
- Las pruebas nuevas en CacheExpirationTest muestran cómo probar límites de drenaje y expiración en cachés locales con FakeTicker.
- Las clases ImmutableIntArray, ImmutableLongArray e ImmutableDoubleArray son inmutables y listas para usar en proyectos Java.
- La anotación @CanIgnoreReturnValue se puede reutilizar para marcar métodos cuyo resultado no es obligatorio revisar.

## Avisos
- Requisito: es para proyectos en Java. No sirve directamente en otros lenguajes.
- Licencia: el material no menciona la licencia (sin confirmar cuál aplica).
- Costo: el material no menciona costos (sin confirmar si es gratuito).
- Límites: el nuevo límite DRAIN_RECENCY_MAX es 256 entradas por limpieza de lectura; esto puede cambiar el comportamiento de caché en usos intensivos.
- Riesgos: el cambio en readResolve (devuelve copia en lugar de la misma instancia) puede afectar código que dependa de la identidad del objeto tras deserialización (sin confirmar si es un cambio rompedor en la práctica).

## ¿Sirve para sus proyectos?
Sí, si sus proyectos personales, apps web o automatizaciones están escritos en Java. Es una librería básica y muy usada que ofrece estructuras de datos, caché y utilidades listas para usar. No aplica si no usan Java.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
