# google/guava

_Se revisaron los cambios: 4 commits, 16 archivos._

EN UNA LÍNEA: Google corrigió errores en su librería Java Guava al calcular números muy grandes y al liberar memoria de archivos y tareas asíncronas.
UTILIDAD: media

## Qué es
Hechos:
- Guava es un conjunto de librerías básicas para el lenguaje Java, creado por Google.
- El repositorio tiene 51,935 estrellas.
- El material muestra cambios en el código fuente y en las pruebas automáticas de la librería.

Suposiciones:
- Es una librería ampliamente usada en proyectos Java (sin confirmar).

## Qué cambió
Hechos:
- Se corrigió un error de desbordamiento (overflow) en la clase Quantiles al interpolar valores muy grandes, como los cercanos al máximo del tipo double. Ahora usa fórmulas alternativas para evitar resultados incorrectos o infinitos.
- Se cambiaron las clases FileBackedOutputStream y ClosingFuture para que liberen sus referencias de limpieza automática lo antes posible, en lugar de esperar al recolector de basura. Antes usaban un conjunto (Set) y ahora usan un mapa (ConcurrentMap) vinculado al estado del objeto.
- Se agregó un método para probar si un objeto sigue registrado para limpieza automática (isRegisteredForFinalization).
- Se agregaron muchas pruebas nuevas para verificar estos comportamientos con valores extremos y con el cierre de objetos.
- Se actualizó el ejemplo de documentación de FinalizableReferenceQueue para usar el nuevo mapa y una función de protección de alcance (reachabilityFence).
- Se abordaron advertencias de la herramienta Error Prone sobre excepciones verificadas que no se lanzan.

Suposiciones:
- Estos cambios reducen el uso de memoria y evitan que archivos o tareas queden abiertos por olvido (sin confirmar).
- Los cálculos de Quantiles son ahora más precisos con números extremos (sin confirmar, aunque las pruebas nuevas lo indican).

## Cosas útiles
- Código fuente gratuito y de código abierto de Guava para Java.
- Ejemplos reutilizables de cómo manejar limpieza automática de recursos con FinalizableReferenceQueue, FileBackedOutputStream y ClosingFuture.
- Pruebas de código que muestran cómo validar cálculos matemáticos con valores muy grandes.
- API de Quantiles para calcular medianas, cuartiles y percentiles en Java.

## Avisos
- Requiere conocimiento de programación en Java.
- No se menciona la licencia en el material revisado.
- No se mencionan costos en el material revisado.
- Es una librería de apoyo general, no una herramienta de IA ni de conectores a APIs por sí misma.
- Algunos cambios internos (como que openStream() ya no declara IOException) podrían requerir ajustes si se heredan o sobrescriben estas clases.

## ¿Sirve para sus proyectos?
No, a menos que sus proyectos usen Java. Guava es una librería para Java y los proyectos que mencionó (IA gratis, apps web y automatizaciones) no indican que usen ese lenguaje. Si usa Java en el backend o en automatizaciones, sí puede ser útil como librería de apoyo, pero no es una herramienta directa de IA ni de conectores.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
