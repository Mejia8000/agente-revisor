# google/ax

_Se revisaron los cambios: 1 commits, 43 archivos._

EN UNA LÍNEA: Google cambió su herramienta AX para que solo cree recursos y no los actualice, renombrando el comando `ax apply` a `ax create`.

UTILIDAD: baja

## Qué es
Hecho: AX (Agent Executor) es el sistema de código abierto de Google para organizar y ejecutar tareas de agentes de inteligencia artificial.
Hecho: Usa archivos de configuración en un formato llamado YAML para definir tareas, espacios de trabajo, puertas de enlace y modelos.
Hecho: Tiene un programa de línea de comandos llamado `ax`, un servidor llamado `ax-server` y un ejecutor llamado `ax-runner`.
Hecho: Guarda información en una base de datos PostgreSQL y se coordina con un sistema llamado Agent Substrate.
Suposición: Está pensado para equipos o empresas que necesitan ejecutar muchos agentes al mismo tiempo (sin confirmar).

## Qué cambió
Hecho: Se eliminó el comando `ax apply` y ahora se usa `ax create`.
Hecho: Se quitaron las opciones de actualizar recursos; ya no existen las operaciones `UpdateGateway` y `UpdateModel` en la interfaz de programación.
Hecho: Los recursos (tareas, espacios de trabajo, puertas de enlace y modelos) se crean una sola vez y no se pueden modificar después; si ya existe uno con el mismo nombre, crear otro falla con un error.
Hecho: Se actualizaron la documentación, los ejemplos, las pruebas y los archivos de compilación para usar `create` en lugar de `apply`.
Hecho: Se eliminó la lógica que permitía volver a aplicar un recurso sin cambios.
Suposición: Este cambio hace que el sistema sea más simple o más seguro (sin confirmar).
Suposición: Google quitará por completo el comportamiento anterior en versiones futuras (sin confirmar).

## Cosas útiles
Hecho: Ejemplo de archivo de configuración en `examples/simple.yaml` para crear una tarea sencilla.
Hecho: Comandos que se pueden reutilizar: `ax create -f archivo.yaml`, `ax get tasks`, `ax describe task`, `ax resume task`, `ax suspend task`, `ax ssh`, `ax delete`.
Hecho: Interfaz de programación llamada `ax.v1alpha1.AX` con métodos para crear tareas, espacios de trabajo, puertas de enlace y modelos.
Hecho: Tipos de datos listos para usar en Go en la carpeta `pkg/apis/v1alpha1`.
Suposición: Todo el software es gratuito porque es de código abierto (sin confirmar; no se vio la licencia en el material).

## Avisos
Hecho: Se necesita Kubernetes (versión 1.36 o superior según la documentación) y una base de datos PostgreSQL.
Hecho: Se necesita Agent Substrate (sin confirmar si se instala por separado o viene incluido).
Hecho: Los recursos no se pueden cambiar después de crearlos; para modificar algo hay que borrarlo y crearlo de nuevo.
Hecho: Las imágenes de contenedor deben especificarse por un código único llamado digest (por ejemplo `sha256:...`), no solo por una etiqueta.
Hecho: Para usar `ax ssh` la tarea debe tener `spec.debug: true`; si no, hay que borrar y crear la tarea otra vez.
Hecho: Aún no hay migraciones versionadas de la base de datos.
Hecho: La versión de la interfaz es `v1alpha1`, lo que suele indicar que está en etapa temprana y puede cambiar.
Suposición: Usar esto en la nube puede generar costos por servidores y bases de datos (sin confirmar).

## ¿Sirve para sus proyectos?
No.
Por qué: Sus proyectos son personales, con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. AX es una plataforma pesada para orquestar agentes que requiere instalar Kubernetes, PostgreSQL y Agent Substrate. No es una herramienta ligera para conectar APIs ni para hacer automatizaciones web sencillas. Solo sería útil si quieren montar su propia infraestructura de agentes con servidores propios.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
