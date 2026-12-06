# google/go-cloud

_Se revisaron los cambios: 19 commits, 52 archivos._

EN UNA LÍNEA: Actualización a la versión 0.50.0 que añade control de transporte HTTP en almacenamiento, nuevas opciones por llamada en cifrado y correcciones en bases de datos y colas.

UTILIDAD: Baja

## Qué es
Es una librería de herramientas para el lenguaje de programación Go desarrollada por Google. Permite escribir programas que se conecten a servicios en la nube (almacenamiento de archivos, bases de datos de documentos, colas de mensajes y gestión de claves secretas de proveedores como AWS, Google Cloud o Azure) usando un código estándar y común, para no quedar atado a un único proveedor.

## Qué cambió
- **Cifrado de claves y secretos:** Se crearon las funciones `EncryptWithOptions` y `DecryptWithOptions`. Permiten pasar funciones de configuración (`BeforeEncrypt` y `BeforeDecrypt`) para ajustar detalles específicos de la petición antes de enviarla al proveedor de claves (por ejemplo, AWS KMS, Google Cloud KMS o HashiCorp Vault).
- **Almacenamiento de archivos (Blob):** Se añadió la opción `ConfigureHTTPTransport`, que permite modificar cómo se conecta HTTP (como la cantidad de conexiones en espera por servidor) al abrir depósitos de almacenamiento por URL en AWS S3, Google Cloud Storage y Azure Blob.
- **Mensajería (PubSub):** En AWS SQS, los envíos por lotes que superan el límite de tamaño de 1 MiB ahora se dividen automáticamente en varios envíos para evitar que la petición sea rechazada. En Google Cloud PubSub se corrigió el manejo cuando se envían rutas completas de proyectos.
- **Bases de datos (Docstore):** En la base de datos en memoria (`memdocstore`), el sistema ahora copia los datos en lugar de compartir la misma memoria entre lo guardado y quien llama, evitando problemas de concurrencia. En AWS DynamoDB se corrigió un cierre inesperado del programa al usar claves en formato binario.
- **Variables de configuración (etcdvar):** Se mejoró la conexión con `etcd` para mantener la escucha abierta en tiempo real en lugar de hacer consultas repetitivas (polling).

## Cosas útiles
- **Ejemplo para ajustar conexiones HTTP de red al abrir almacenamiento:**
  ```go
  blob.DefaultURLMux().SetOptions(&blob.URLOpenerOptions{
      ConfigureHTTPTransport: func(scheme string, t *http.Transport) {
          switch scheme {
          case "s3":
              t.MaxIdleConnsPerHost = 64
          case "gs":
              t.MaxIdleConnsPerHost = 32
          }
      },
  })
  ```
- **Ejemplo para añadir datos de seguridad antes de cifrar:**
  ```go
  options := secrets.EncryptOptions{
      BeforeEncrypt: func(as func(any) bool) error {
          // Permite modificar los parámetros del proveedor antes de enviar
          return nil
      },
  }
  cifrado, err := keeper.EncryptWithOptions(ctx, []byte("texto secreto"), &options)
  ```

## Avisos
- **Lenguaje obligatorio:** Solo se puede utilizar si estás programando en el lenguaje Go.
- **Cambio que rompe compatibilidad interna:** Se modificó la interfaz interna `driver.Keeper` para quienes escriben controladores propios de cifrado (aunque las funciones generales de usuario `Encrypt` y `Decrypt` siguen existiendo).
- **Costos:** Aunque la librería es gratuita, conectarse a los servicios de nube de AWS, Azure o Google Cloud puede generar cargos si se superan los límites de uso gratuito de cada plataforma.
- **Licencia:** Es de código abierto (licencia Apache 2.0 habitual del proyecto, sin confirmar en este extracto de cambios).

## ¿Sirve para sus proyectos?
No.
El proyecto no contiene funciones de inteligencia artificial, no incluye conectores para modelos de lenguaje ni ayuda a gestionar modelos locales propios. Solo te serviría si decides construir el backend de tus aplicaciones web o automatizaciones en lenguaje Go y requieres conectarte a infraestructura de almacenamiento o colas en la nube comercial (como AWS o Google Cloud). Para proyectos enfocados en IA gratuita, no tiene aplicación directa.
