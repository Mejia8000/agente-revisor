# google/ax

_Se revisaron los cambios: 2 commits, 19 archivos._

EN UNA LÍNEA: Google cambió su runtime de agentes AX para esperar a que cada tarea termine antes de responder y para iniciar la base de datos antes de arrancar el sistema.

UTILIDAD: media

## Qué es
Hecho: AX es el runtime de código abierto de Google para orquestar agentes de IA.
Hecho: El repositorio tiene 15,341 estrellas.
Hecho: Incluye herramientas para instalar y ejecutar agentes en clústeres con Kubernetes y Postgres.
Suposición: Es fácil de usar para alguien sin experiencia en servidores. (sin confirmar)

## Qué cambió
Hecho: Al iniciar el sistema local (`ax local start`), ahora se enciende ax-postgres antes de preparar el resto del sistema.
Hecho: El espacio de nombres `ax-system` recibe una etiqueta nueva (`ate.dev/api-access: "true"`).
Hecho: El envío de tareas al ejecutor cambió de "envía y consulta después" a "envía y espera hasta que termine".
Hecho: Las respuestas del ejecutor son: 200 (ok), 500 (error con motivo), 409 (conflicto), 400 (datos inválidos).
Hecho: Si se corta la conexión, el ejecutor sigue trabajando y una nueva petición se reconecta al mismo trabajo.
Hecho: El tiempo máximo de espera pasó de 15 segundos a 5 minutos.
Hecho: Se quitó la consulta `/readyz?check=workspace`; ahora `/readyz` dice si el ejecutor puede recibir trabajo.
Suposición: Estos cambios hacen el sistema más rápido o más confiable en uso real. (sin confirmar)

## Cosas útiles
Hecho: Es código abierto y se puede leer y reutilizar.
Hecho: El material incluye ejemplos de código para manejar peticiones síncronas, reintentos y errores del ejecutor.
Hecho: Hay pruebas y documentación actualizada que sirven de referencia.
Suposición: Estos ejemplos funcionan en otros proyectos sin cambios. (sin confirmar)

## Avisos
Hecho: Se necesita un clúster de Kubernetes y la herramienta kubectl.
Hecho: Se usa Postgres y contenedores.
Hecho: El material no menciona licencia ni costos.
Suposición: Es gratis porque es código abierto. (sin confirmar)
Suposición: Funciona sin servicios de Google Cloud. (sin confirmar)

## ¿Sirve para sus proyectos?
No. Es un sistema pesado para orquestar agentes que requiere clúster de Kubernetes y base de datos. No es adecuado para proyectos personales simples, conectores a APIs o apps web pequeñas que busquen algo gratuito y fácil de instalar.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
