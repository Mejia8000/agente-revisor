# google/go-github

_Se revisaron los cambios: 9 commits, 21 archivos._

EN UNA LÍNEA: go-github es una biblioteca de Go para la API de GitHub que ya está archivada y dejará de mantenerse en 2026.

UTILIDAD: media

## Qué es
Es una biblioteca escrita en el lenguaje Go para acceder a la API versión 3 de GitHub.
Tiene 11,361 estrellas en GitHub.
El repositorio está marcado como ARCHIVED.
El aviso en el archivo README dice que no se mantiene a partir del 31 de diciembre de 2026.
Los problemas y solicitudes de cambios se cierran automáticamente.
Se discute un nuevo hogar en el reporte 4636 (sin confirmar dónde se mudará el proyecto).

## Qué cambió
Según los 9 cambios recientes y los archivos mostrados:
- Se agregaron los campos `Sponsorship` y `Enterprise` al evento `SponsorshipEvent`, y se creó el tipo `Sponsorship`.
- Se agregaron dos campos a `CodeSecurityConfiguration`: `DependabotReachability` y `SecretScanningGenericSecretsPushProtection`.
- Se agregó un aviso en el README de que el repositorio está archivado.
- Se dividió el tipo `RepositoryContentFileOptions` en tres tipos separados: `CreateFileRequest`, `UpdateFileRequest` y `DeleteFileRequest`.
- Se corrigió la lectura del campo `milestone` en eventos de solicitud de extracción (pull request).
- Se cambió el nombre `CreateUpdateEnvironment` por `CreateUpdateEnvironmentRequest` y ahora se envía por valor, no por puntero.
- Los secretos de Codespaces ahora usan tipos separados (`SecretRequest`, `SecretUserRequest`, `SecretOrgRequest`) y se envían por valor.
- Se corrigió la lectura del permiso anterior en eventos de miembros.
- Se corrigió la lectura del usuario asignado en eventos de alerta de escaneo secreto.
- Se agregaron funciones `Get...` para leer campos de forma segura.
- Se actualizaron ejemplos de código y pruebas automáticas.

## Cosas útiles
Código gratuito y público para conectar con GitHub desde Go.
Ejemplos reutilizables para crear, editar y borrar archivos en un repositorio.
Ejemplos reutilizables para manejar secretos cifrados en Codespaces y Acciones de GitHub.
Ejemplos para crear o actualizar entornos de despliegue.
Funciones de acceso (`Get...`) que evitan errores si un campo está vacío.
Soporte para procesar avisos automáticos de GitHub (webhooks) sobre solicitudes de extracción, miembros, escaneo secreto y patrocinios.

## Avisos
El repositorio está archivado y no recibirá mantenimiento después del 31 de diciembre de 2026.
Algunos cambios usan `refactor!`, lo que significa que pueden romper programas que ya usen versiones anteriores.
Está escrito en Go; se necesita saber ese lenguaje para usarlo.
No se muestra la licencia en el material revisado.
No se mencionan costos de la biblioteca; los costos dependen del uso que se haga de la API de GitHub (sin confirmar detalles de precios).
Que el proyecto se mudará a otro repositorio (sin confirmar).
Que seguirá funcionando con la API de GitHub en el futuro (sin confirmar, porque no hay mantenimiento).

## ¿Sirve para sus proyectos?
Sí, si su proyecto está escrito en Go y necesita conectar con la API de GitHub (por ejemplo, automatizaciones, apps web que lean repositorios o gestionen secretos). No lo recomiende para proyectos nuevos a largo plazo porque el repositorio está archivado y dejará de mantenerse el 31 de diciembre de 2026.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
