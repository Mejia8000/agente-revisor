# google/guava

_Se revisaron los cambios: 8 commits, 59 archivos._

EN UNA LÍNEA: Optimización interna de colecciones inmutables, correcciones de seguridad en la caché local y limpieza de pruebas de rendimiento en la librería de utilidades para Java de Google.

UTILIDAD: Baja

## Qué es
Es una biblioteca de código abierto muy popular desarrollada por Google para proyectos en el lenguaje de programación Java. Proporciona herramientas fundamentales para el manejo de colecciones de datos, memoria caché interna, concurrencia (hilos) y utilidades de texto.

## Qué cambió
- **Mejoras de velocidad en conjuntos (`ImmutableSortedSet`):** Se optimizó la búsqueda binaria y la eliminación de elementos repetidos al aprovechar directamente los métodos nativos de Java cuando se usa el orden natural de los datos.
- **Acceso más directo en listas (`ImmutableList.SubList`):** Ahora permite consultar los límites del arreglo interno para que las búsquedas binarias sobre sublistas sean más rápidas.
- **Mayor robustez en la memoria caché (`LocalCache`):** Ahora se calcula el peso de los datos y se asigna el espacio antes de alterar el estado interno; así, si la función que pesa los datos falla con un error, la caché no se corrompe.
- **Ajuste de tipos:** Se corrigió el tipo de dato que devuelve el método `add()` dentro del constructor de colecciones inmutables para no exponer clases privadas internas pensadas solo para Android.
- **Limpieza de pruebas de rendimiento:** Se eliminaron múltiples archivos antiguos de pruebas de rendimiento (benchmarks de matemáticas, cadenas de texto, eventos y futuros) que usaban un sistema viejo llamado Caliper, ya que Google los reemplazó internamente por JMH.

## Cosas útiles
- **Código de referencia:** Para programadores de Java, el código de `ImmutableSortedSet.java` sirve de ejemplo sobre cómo optimizar algoritmos de ordenamiento y deduplicación evitando operaciones repetitivas en memoria.
- *Nota:* El repositorio no ofrece modelos de IA, APIs en la nube ni herramientas de automatización listas para usar.

## Avisos
- **Requisitos:** Requiere programar en Java o Android.
- **Licencia:** Apache 2.0 (gratuita, libre y de código abierto).
- **Costos:** Ninguno.
- **Límites y riesgos:** Son ajustes internos de bajo nivel. Si no estás usando Java como lenguaje principal de tu sistema, esta librería no tiene aplicación directa.

## ¿Sirve para sus proyectos?
No. Tus proyectos se centran en inteligencia artificial (conectores a APIs y modelos propios), aplicaciones web y automatizaciones. Guava no es una herramienta de IA ni un sistema de automatización, sino una librería de base para programación general en Java. Los cambios actuales son detalles técnicos de rendimiento y limpieza interna. (Sin confirmar: únicamente tendría utilidad indirecta si decides construir el servidor web de tus aplicaciones programando desde cero en Java).
