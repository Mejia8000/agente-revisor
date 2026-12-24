# google/go-github

_Se revisaron los cambios: 16 commits, 79 archivos._

EN UNA LÍNEA: La librería go-github pasó de la versión 93 a la 94 con cambios en funciones, eliminación de endpoints de facturación y nuevas opciones para Copilot Spaces.
UTILIDAD: alta

## Qué es
[Hecho] Es una librería escrita en el lenguaje Go para acceder a la API REST v3 de GitHub.
[Hecho] El repositorio tiene 11 362 estrellas.
[Hecho] La versión nueva es v94.0.0; la anterior era v93.0.0.

## Qué cambió
[Hecho] Se actualizaron todas las referencias internas de la versión v93 a la v94 en código, ejemplos, documentación y archivos de configuración.
[Hecho] Se eliminaron funciones de facturación de GitHub Packages y almacenamiento compartido (por ejemplo, GetOrganizationPackagesBilling y GetStorageBilling) porque GitHub cerró esos endpoints.
[Hecho] Se agregaron funciones para gestionar colaboradores de un Copilot Space de un usuario: listar, agregar, cambiar rol y eliminar.
[Hecho] La función GetOrganizationCustomPropertySchema ahora devuelve una lista directa de propiedades en lugar de un objeto que las contiene.
[Hecho] En eventos de revisión de despliegue, el campo se renombró de Requester a Requestor.
[Hecho] En eventos de patrocinio, los cambios de nivel y privacidad ahora incluyen el valor anterior (campo From).
[Hecho] La función para editar un repositorio se renombró de Edit a Update y ahora recibe un objeto UpdateRepositoryRequest.
[Hecho] La solicitud de revisión de pull request (PullRequestReviewRequest) ahora se envía por valor y no por puntero, y se eliminó el campo NodeID.
[Hecho] La búsqueda de patrones de escaneo de secretos ahora usa paginación con cursor (Before/After) en lugar de número de página.
[Hecho] En la herramienta scrape, CreateApp envía el manifiesto como campo de formulario y get reporta error si la respuesta no es exitosa (no 2xx).
[Hecho] Las pruebas de integración que modifican datos solo se ejecutan si se define la variable GITHUB_TEST_WRITE=true.
[Suposición: sin confirmar] Que estos cambios son obligatorios para seguir usando la librería con la API actual de GitHub.

## Cosas útiles
[Hecho] Hay ejemplos de código reutilizables en la carpeta example/ para crear repositorios, subir archivos, crear pull requests, gestionar secretos de Codespaces y autenticarse con token personal.
[Hecho] El código está disponible públicamente en GitHub.
[Hecho] El README enlaza a la documentación de referencia en pkg.go.dev.
[Suposición: sin confirmar] Que los ejemplos funcionan sin cambios en otros proyectos.

## Avisos
[Hecho] Requiere instalar el lenguaje Go; el archivo go.mod pide la versión 1.26.0.
[Hecho] Hay cambios que rompen compatibilidad con la versión anterior (por ejemplo, Edit pasó a llamarse Update y cambió el tipo de parámetro).
[Hecho] Algunos endpoints de facturación ya no existen en la librería porque GitHub los eliminó.
[Hecho] La librería se conecta a la API de GitHub, que puede tener límites de uso y requerir tokens de acceso personal.
[Hecho] No se incluye el archivo de licencia en el material revisado.
[Suposición: sin confirmar] Que la librería es gratuita para uso comercial.
[Suposición: sin confirmar] Que no hay costos ocultos por usar la API de GitHub.

## ¿Sirve para sus proyectos?
Sí.
[Hecho] Sus proyectos incluyen conectores a APIs, apps web y automatizaciones, y esta librería permite conectarse a la API de GitHub desde Go, lo que sirve para crear automatizaciones y conectores.
[Suposición: sin confirmar] Que usan el lenguaje Go en sus proyectos; si usan otro lenguaje, esta librería no aplica directamente.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
