# google/guava

_Se revisaron los cambios: 3 commits, 9 archivos._

EN UNA LÍNEA: Google actualizó su librería Java Guava para dejar de acceder a partes internas de Thread en Android y simplificar cómo se verifica si una colección Multiset está vacía.

UTILIDAD: media

## Qué es
Guava es un conjunto de librerías básicas de Google para el lenguaje Java. Tiene 51 926 estrellas en su repositorio. Sirve para tareas comunes de programación, como manejar colecciones de datos, cadenas de texto, caché y entrada/salida.

## Qué cambió
Hechos (lo que muestra el material):
- En la versión para Android, se eliminó el acceso a un campo privado de la clase Thread mediante reflexión. Ahora se usa un constructor de Thread disponible desde Java 9 y Android API 33 que controla si se heredan los valores de hilos locales.
- Se borraron restos de un conflicto de combinación en un comentario de documentación de la clase RegularImmutableMap.
- Varias clases de Multiset ya no definen su propio método isEmpty(); ahora usan el que heredan, que verifica si el tamaño es cero.
- En dos vistas internas de Multisets se agregó un método isEmpty() que consulta si el conjunto de elementos está vacío.

Suposiciones (sin confirmar):
- Que estos cambios corrigen un problema real en dispositivos Android.
- Que el constructor de Thread funciona correctamente en todas las versiones de Android API 33 en adelante.

## Cosas útiles
- Librería gratuita y de código abierto para Java.
- Clases reutilizables para colecciones (como Multiset), referencias y finalizadores.
- Código de ejemplo en el repositorio para usar estructuras inmutables y colecciones.

## Avisos
- Requiere saber programar en Java.
- Es una librería de propósito general, no está enfocada en inteligencia artificial ni en conectores a APIs web.
- Algunos cambios solo aplican a Java 9 o superior, y a Android API 33 o superior. En versiones anteriores el comportamiento puede ser distinto.
- No se menciona el costo ni la licencia en el material proporcionado.

## ¿Sirve para sus proyectos?
Sí, si sus apps web o automatizaciones están escritas en Java, porque ofrece utilidades listas para usar. No, si usan otro lenguaje, porque Guava es solo para Java. No es una herramienta específica para IA gratis ni para conectores a APIs, aunque puede ayudar en la lógica general de una app web Java.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
