# google/guava

_Se revisaron los cambios: 3 commits, 59 archivos._

EN UNA LÍNEA: Corrección de errores de bloqueo en la memoria caché concurrente de Java y optimizaciones internas en la librería Guava de Google.

UTILIDAD: Baja

## Qué es
Guava es una librería de código abierto para desarrolladores del lenguaje Java, creada por Google. Proporciona herramientas comunes como nuevas estructuras de datos, utilidades para manejar memoria caché y componentes para programación concurrente (múltiples tareas a la vez).

## Qué cambió
- **Corrección de bloqueos en caché:** Se solucionó un problema de bloqueo mutuo (*deadlock*) y fallos de concurrencia en `LocalCache` cuando varios hilos procesan o recargan datos al mismo tiempo con el método `compute`.
- **Optimización de memoria en Android:** En la versión de `AtomicDouble` para Android, se cambió la estructura interna para usar `AtomicLongFieldUpdater` en lugar de crear objetos `AtomicLong` adicionales, reduciendo el gasto de memoria.
- **Actualización de pruebas internas:** Se actualizaron decenas de archivos de pruebas unitarias para usar la sintaxis moderna de la herramienta *Truth* al verificar tipos de datos (`isInstanceOf`).

## Cosas útiles
- No hay modelos de IA, APIs gratuitas ni herramientas listas para usar en este paquete.
- **Código de referencia:** Para quienes programen en Java, los cambios en `AtomicDouble.java` y `LocalCache.java` sirven como ejemplo avanzado de cómo manejar variables numéricas compartidas y resolver bloqueos entre hilos de ejecución.

## Avisos
- **Requisitos:** Requiere programar en Java o Android.
- **Licencia:** Apache 2.0 (código abierto, gratuita y de uso comercial permitido).
- **Costos y límites:** No tiene costos ni límites de uso de servidores, funciona de manera local en el código.
- **Idioma:** Todo el código fuente, reportes de errores y documentación oficial están en inglés.

## ¿Sirve para sus proyectos?
No. 

**Por qué:** Estos cambios son arreglos internos de fontanería para programas escritos en Java. No ofrece conectores a modelos de IA, no incluye modelos propios, ni facilita directamente la creación de aplicaciones web o automatizaciones (a menos que decida programar todo el servidor de sus apps en Java y requiera caché de alto rendimiento, suposición sin confirmar).
