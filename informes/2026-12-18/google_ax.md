# google/ax

_Se revisaron los cambios: 4 commits, 32 archivos._

EN UNA LÍNEA: Google publicó cambios en ax, su sistema gratuito para organizar tareas de agentes de IA, ahora con control de versiones de la base de datos PostgreSQL y un ejemplo de auto-reparación con verificación independiente.

UTILIDAD: alta

## Qué es
Hechos:
- ax es un runtime de código abierto de Google para orquestar agentes de IA (Agent Executor).
- El repositorio tiene más de 15 000 estrellas en GitHub.
- Usa PostgreSQL para guardar tareas, espacios de trabajo, puertas de enlace, modelos, sesiones y eventos.
- Se puede ejecutar localmente con "ax local start" o en clústeres Kubernetes.
- Los archivos nuevos tienen licencia Apache 2.0, que permite usar y modificar el código gratis.

Suposiciones:
- Es un proyecto oficial de Google mantenido activamente (sin confirmar).
- Es apto para uso en producción (sin confirmar).

## Qué cambió
Hechos:
- Se agregó un ejemplo de referencia llamado "verifier" donde un agente escribe código y otro agente independiente lo verifica en un entorno aislado, con reintentos hasta que pasa.
- La base de datos PostgreSQL ahora usa migraciones versionadas con la herramienta Goose. Cada cambio se guarda en un archivo SQL con número (por ejemplo, 000001_initial.sql).
- Se agregó una tabla schema_compat para indicar la versión mínima de ax-server que puede usar la base de datos.
- ax-server tiene un nuevo comando "ax-server migrate" para aplicar migraciones sin límite de tiempo, aparte del inicio normal que espera máximo un minuto.
- Se agregaron pruebas automáticas para verificar que una versión nueva y la anterior pueden usar la misma base de datos (rollback y roll-forward).
- Se agregaron scripts de revisión (hack/verify-migrations.sh y hack/test-postgres-rollback.sh) que se ejecutan en GitHub Actions.
- Se agregó un sondeo de inicio (startupProbe) en Kubernetes para que no detengan el servidor mientras aplica migraciones.
- Se actualizaron archivos de configuración (go.mod, Makefile, AGENTS.md, documentación).

Suposiciones:
- Los cambios ya están fusionados en la rama principal (sin confirmar).
- Todas las pruebas nuevas pasan en el entorno de Google (sin confirmar).

## Cosas útiles
Hechos:
- Ejemplo reutilizable en examples/verifier: archivos YAML para workspace, tarea, gateway y un script run.sh que muestra cómo hacer auto-reparación con verificación oculta.
- Código de migración de PostgreSQL en internal/store/postgres/migrations que se puede estudiar o adaptar.
- Scripts de prueba de rollback y verificación de migraciones en hack/.
- Licencia Apache 2.0, por lo que se puede usar y modificar gratis.
- El ejemplo usa la API de Gemini a través de un Gateway que inyecta la clave desde un secreto de Kubernetes.

Suposiciones:
- El código de ejemplo se puede copiar para proyectos personales sin pagar a Google (salvo el uso de la API de Gemini, sin confirmar costos).
- Las herramientas de migración sirven para otros proyectos que usen PostgreSQL y Go (sin confirmar).

## Avisos
Hechos:
- Requiere PostgreSQL para ax-server.
- El inicio de ax-server falla si las migraciones tardan más de un minuto; entonces hay que ejecutar "ax-server migrate" por separado.
- Las migraciones solo avanzan hacia adelante; no se pueden deshacer con una migración "down".
- No se debe editar ni borrar una migración ya fusionada; los errores se corrigen con una migración nueva.
- El ejemplo de verifier necesita una clave de API de Gemini y un clúster de ax en ejecución (por ejemplo, "ax local start").
- Los límites del ejemplo son 16 KiB para spec.config y 31 KiB para la tarea codificada.
- La documentación dice que las versiones N y N+1 pueden compartir la base de datos, pero se debe actualizar una versión a la vez.

Suposiciones:
- Puede haber costos al usar la API de Gemini según el uso (sin confirmar precios).
- No está claro si ax-server funciona sin Kubernetes en entornos de producción (sin confirmar).
- La compatibilidad de versiones anteriores no está garantizada para todos los casos posibles (sin confirmar).

## ¿Sirve para sus proyectos?
Sí.
Por qué:
- Es gratuito y de código abierto (Apache 2.0), adecuado para proyectos personales con IA.
- El ejemplo de verifier es directamente reutilizable para conectores a APIs y automatizaciones que necesiten revisar el trabajo de un agente.
- Las migraciones de PostgreSQL ayudan a guardar estado de automatizaciones y apps web sin perder datos al actualizar.
- Requiere saber usar PostgreSQL y, para desplegar en la nube, Kubernetes; puede ser complejo si solo se busca algo muy simple.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
