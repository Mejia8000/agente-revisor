# google/go-cloud

_Se revisaron los cambios: 2 commits, 4 archivos._

EN UNA LÍNEA: Google corrigió dos errores en su biblioteca Go Cloud para que los documentos no reusen versiones antiguas y los parámetros de direcciones de Kafka no se mezclen entre sí.

UTILIDAD: media

## Qué es
Hechos:
- Es una biblioteca y un conjunto de herramientas para crear aplicaciones en la nube usando el lenguaje de programación Go.
- El repositorio se llama google/go-cloud y tiene 9939 estrellas.
- Los cambios revisados afectan dos partes: el almacenamiento de documentos en memoria (docstore/memdocstore) y la conexión con Kafka para publicar y recibir mensajes (pubsub/kafkapubsub).

Suposiciones:
- Que el proyecto es de la empresa Google (por el nombre del repositorio): sin confirmar.

## Qué cambió
Hechos:
1. Almacenamiento de documentos: cuando se carga una colección desde un archivo, el programa ahora busca la revisión más alta entre los documentos guardados y empieza desde ahí. Antes empezaba en cero, lo que podía hacer que dos escrituras diferentes se confundieran y una se sobrescribiera sin avisar. Se agregó una prueba que comprueba que guardar un documento con una revisión vieja después de recargar falla con un error.
2. Conexión con Kafka: al abrir un tema o una suscripción usando una dirección URL con parámetros (como key_name o offset), el programa ahora copia la configuración antes de modificarla. Antes, esos cambios se quedaban guardados en el objeto original y podían afectar a otras direcciones URL abiertas después. Se agregaron pruebas para verificar que los parámetros de una URL no se apliquen a otras URLs y que los valores oldest y newest funcionen de forma independiente.

Suposiciones:
- Que estos errores ocurrían en situaciones reales de uso: sin confirmar.
- Que todas las nuevas pruebas pasan en entornos normales: sin confirmar (una de ellas se salta si no hay un servidor Kafka con Docker).

## Cosas útiles
- Ejemplos de código en Go para abrir colecciones de documentos y manejar revisiones.
- Ejemplos de código en Go para abrir temas y suscripciones de Kafka mediante direcciones URL con parámetros.
- Pruebas listas para reutilizar: TestRevisionsAfterLoad, TestURLOpenerDoesNotShareParameters y TestOpenSubscriptionURLOffsets.
- No se mencionan modelos de IA, APIs gratuitas ni herramientas externas en este material.

## Avisos
- Se necesita saber programar en Go para usar esta biblioteca.
- Para ejecutar algunas pruebas de Kafka se requiere un servidor Kafka (una prueba se salta si no hay entorno con Docker).
- El material no menciona licencia, costos, límites de uso ni riesgos de seguridad.
- Estos son cambios de corrección de errores, no funciones nuevas principales.

## ¿Sirve para sus proyectos?
Sí, solo si usan el lenguaje Go y necesitan almacenar documentos o conectarse a Kafka en sus apps web o automatizaciones personales. Corrige errores que podrían causar pérdida de datos o configuraciones mezcladas. Si no programan en Go o no usan esos componentes, no les sirve directamente.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
