# google/go-github

_Se revisaron los cambios: 9 commits, 18 archivos._

EN UNA LÍNEA: Actualización de la biblioteca de Go para GitHub que mejora la lectura de webhooks, añade ajustes de Copilot y elimina funciones obsoletas.
UTILIDAD: Media

## Qué es
Es una biblioteca en el lenguaje de programación Go para comunicarse con la API de GitHub. Permite crear programas o robots que leen datos de repositorios, gestionan tareas (*issues*), reciben avisos automáticos (*webhooks*) y administran opciones de GitHub.

## Qué cambió
* **Cambios incompatibles (pueden romper código previo):**
  * Se eliminaron por completo las funciones y estructuras para importar código desde otros sistemas (`StartImport`, `CancelImport`, etc.) debido a que GitHub cerró ese servicio.
  * El dato del commit principal (`HeadCommit`) en las pruebas de código (*checks*) y grupos de combinación (*merge groups*) cambió de tipo: ahora usa `HeadCommit` en vez de `Commit`.
  * Se rediseñó la estructura de datos que lee el estado de sincronización de licencias para servidores empresariales (`EnterpriseLicenseSyncStatus`).
* **Novedades y mejoras:**
  * **Eventos y webhooks:** Ahora reconoce cuándo se marca una respuesta, se agregan etiquetas o se editan discusiones de GitHub, y detecta cambios de nombre, color o descripción en etiquetas e hitos (*milestones*).
  * **Gestión de tareas (*issues*):** Se añadió el campo `RemoveType` a `UpdateIssueRequest` para permitir borrar el tipo de una tarea.
  * **Copilot:** Se agregaron campos para leer políticas de GitHub Copilot en organizaciones (chat en el editor, chat en la web, uso en terminal CLI y tipo de plan).
  * **Reglas de repositorio:** Se añadió soporte para rutas de archivos ignoradas (`ignored_file_paths`) en las reglas de tamaño y restricción de archivos.

## Cosas útiles
* **Ejemplo reutilizable (Go):** Cómo pedir a la API que elimine el tipo asignado a una tarea (*issue*):
  ```go
  solicitud := github.UpdateIssueRequest{
      RemoveType: true, // Envía "null" a GitHub para quitar el tipo
  }
  client.Issues.Update(ctx, "usuario-o-organizacion", "nombre-repositorio", 1, solicitud)
  ```
* No ofrece modelos de inteligencia artificial propios ni gratuitos.

## Avisos
* **Requisitos:** Requiere programar en el lenguaje Go.
* **Licencia:** Abierta y permisiva (tipo BSD de 3 cláusulas).
* **Costes y límites:** La biblioteca es gratuita, pero la API de GitHub tiene límites de peticiones por hora. Las opciones de GitHub Copilot mostradas en el código dependen de suscripciones comerciales de pago en GitHub.
* **Riesgos:** Si ya usabas esta librería en un proyecto, actualizar a esta versión requiere revisar si tu código usaba el antiguo importador de repositorios o el campo `HeadCommit`, ya que provocarán errores de compilación al cambiar de tipo.

## ¿Sirve para sus proyectos?
* **Sí**, para **automatizaciones** y **apps web**, siempre y cuando estén programadas en Go y necesiten interactuar con GitHub (por ejemplo, leer eventos mediante webhooks, modificar tareas o revisar estados de repositorios).
* **No**, para el desarrollo directo de **IA gratis**, ya que no contiene modelos de lenguaje, ni conectores para IAs libres; los campos añadidos de Copilot son únicamente para leer ajustes administrativos de pago. Tampoco sirve si desarrollas tus proyectos en otros lenguajes (como Python o JavaScript).
