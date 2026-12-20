# google/go-cloud

_Se revisaron los cambios: 15 commits, 35 archivos._

EN UNA LÍNEA: El kit de desarrollo de nube para Go de Google, llamado Go CDK, lanzó cambios en su versión 0.51.0 para corregir errores y mejorar la conexión con servicios como Amazon S3, Google Firestore y Azure Key Vault.

UTILIDAD: media

## Qué es
Hechos:
- Es una colección de herramientas y librerías para el lenguaje de programación Go.
- Se llama Go Cloud Development Kit (Go CDK).
- Sirve para que un programa en Go use servicios de nube (guardar archivos, bases de datos, mensajería, claves secretas) sin cambiar mucho el código si se cambia de proveedor de nube.
- El repositorio tiene 9940 estrellas.
- En el material se muestra la versión 0.51.0.

## Qué cambió
Hechos:
- En el almacenamiento de archivos de Amazon S3 (blob/s3blob): ahora se manejan mejor dos errores de S3: el conflicto de escritura condicional y el aviso de reducir la velocidad (SlowDown).
- En la base de datos de documentos para Amazon DynamoDB (docstore/awsdynamodb): los cambios en documentos existentes ahora guardan los valores igual que al crear documentos, respetando las etiquetas de los datos; también se aplican el desplazamiento y el límite después de ordenar los resultados.
- En la base de datos de documentos para Google Firestore (docstore/gcpfirestore): se corrigieron consultas que necesitan filtros hechos dentro del programa; el límite y el desplazamiento se aplican después de esos filtros.
- En la base de datos en memoria (docstore/memdocstore): las creaciones de documentos sin clave ahora se respetan dentro de operaciones grupales (escrituras atómicas).
- En la comparación de números (docstore/driver): ya no se detiene el programa (panic) al comparar el valor "NaN", que significa "no es un número".
- En mensajería de Amazon (pubsub/awssnssqs): se vuelven a intentar los errores temporales al recibir mensajes.
- En mensajería de Google (pubsub/gcppubsub y gcppubsubv2): los errores temporales al recibir mensajes ya no se tratan como permanentes; en la versión nueva no se reinicia la conexión después de un error permanente.
- En mensajería en memoria (pubsub/mempubsub): al cerrar una suscripción, se quita del tema para que no queden mensajes sin destinatario.
- En secretos de Azure (secrets/azurekeyvault): ahora soporta claves simétricas y algoritmos de envoltura de clave, como A256KW.
- En el registro de peticiones del servidor (server/requestlog): los estados 1xx (respuestas informativas, como 103 Early Hints) ya no se registran como la respuesta final.
- Varios módulos se actualizaron de la versión 0.50.0 a la 0.51.0.
- Se agregaron pruebas de código para validar estos cambios.

## Cosas útiles
Hechos:
- Código de prueba que se puede leer y adaptar, por ejemplo: cómo manejar errores de S3, cómo comparar números sin detener el programa, cómo reintentar recibir mensajes de SQS, cómo usar claves simétricas en Azure Key Vault y cómo registrar peticiones de servidor.
- Conectores gratis (código abierto) para AWS, Google Cloud, Azure, MongoDB, Kafka, NATS, RabbitMQ, etcd y HashiCorp Vault.
- Ejemplos de uso en la carpeta samples.
Suposición (sin confirmar): que esos ejemplos de prueba se puedan copiar y usar directamente en un proyecto real sin cambios importantes.

## Avisos
Hechos:
- Se necesita saber programar en Go para usarlo.
- La librería es gratis, pero los servicios de nube (Amazon, Google, Azure) pueden cobrar por su uso.
- Los cambios son específicos de ciertos servicios; no todos aplican a todos los proyectos.
- No se indica la licencia en el material proporcionado.
Suposiciones (sin confirmar):
- Que la versión 0.51.0 ya está publicada y lista para descargar.
- Que todos los cambios funcionan sin problemas en uso real.

## ¿Sirve para sus proyectos?
Sí, si usan Go y necesitan conectarse a servicios de nube como almacenamiento de archivos, bases de datos de documentos, mensajería o guardar claves secretas. Puede ayudar en apps web y automatizaciones personales. No sirve si no usan Go o si no usan esos servicios de nube. Hay que revisar los costos de cada servicio de nube antes de usarlo.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
