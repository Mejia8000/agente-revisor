# google/guice

_Se revisaron los cambios: 8 commits, 17 archivos._

EN UNA LÍNEA: Guice es un framework gratuito de Java para inyección de dependencias que se actualizó con mejoras de velocidad y seguridad en rutas web.
UTILIDAD: media

## Qué es
Hechos:
- Guice es un framework ligero de inyección de dependencias para Java 11 y versiones superiores.
- Lo desarrolla Google.
- El repositorio tiene 12 741 estrellas.
- Se usa para conectar automáticamente clases y objetos en programas Java.

Suposiciones:
- Ninguna sin confirmar.

## Qué cambió
Hechos:
- En la parte de servlets (guice-servlet), ahora se quitan los parámetros de ruta (como ;jsessionid=...) al normalizar direcciones de solicitud.
- En guice-servlet, ahora se resuelven segmentos de puntos (por ejemplo, ..) en la ruta calculada getPathInfo().
- Se agregó una ruta rápida sin bloqueos para buscar enlaces ya creados en el momento (JIT bindings) dentro de InjectorImpl.
- Se eliminó el caché por enlace en ProvisionListenerCallbackStore; ahora se crean las devoluciones de llamada bajo demanda y no se guardan en caché.
- Se agregó una ruta rápida de 4 espacios en línea para detectar ciclos en InternalContext.WithoutProxySupport, y las tablas hash Robin Hood se crean solo cuando se necesitan.
- En ServletScopes, se guardan en caché los nombres de atributos y las claves de contexto de solicitud.
- Se agregaron pruebas nuevas para inyección de dependencias, concurrencia, scopes de servlet y manejo de rutas.
- Se actualizaron archivos de compilación Bazel para usar el entorno de Java del host.

Suposiciones (sin confirmar):
- Que estos cambios hacen que Guice funcione más rápido.
- Que los cambios de rutas de servlet corrigen problemas de seguridad al acceder a archivos.

## Cosas útiles
Hechos:
- Es software gratuito y de código abierto.
- Está escrito en Java.
- Se puede compilar con Bazel.
- Ejemplos de código reutilizable: las clases de prueba muestran cómo usar inyección de dependencias, scopes de solicitud de servlet, enlaces JIT y escuchas de provisión.
- APIs disponibles: Injector, ProvisionListener, ServletScopes, Key, Binding, entre otras del paquete com.google.inject.

Suposiciones:
- Ninguna sin confirmar.

## Avisos
Hechos:
- Requiere Java 11 o superior.
- Solo sirve para programas escritos en Java.
- Licencia: Apache 2.0 (se lee en los encabezados de los archivos de prueba).
- Algunos cambios son internos; si actualiza Guice, puede que necesite recompilar su programa.
- No se menciona costo porque es de código abierto.

Suposiciones (sin confirmar):
- Que actualizar a la última versión no romperá programas existentes.

## ¿Sirve para sus proyectos?
No. Guice es solo para Java. Si sus proyectos personales, apps web o automatizaciones no están escritos en Java, no puede usarlo directamente. Solo sería útil si desarrolla en Java y necesita inyección de dependencias.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
