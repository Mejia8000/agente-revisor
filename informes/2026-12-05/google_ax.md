# google/ax

_Se revisaron los cambios: 6 commits, 25 archivos._

EN UNA LÍNEA: Google actualizó ax, su programa gratuito para organizar tareas de agentes de IA, con cambios en la instalación, reglas de GitHub y búsquedas más rápidas.

UTILIDAD: baja

## Qué es
Hechos:
- ax es el runtime de código abierto de Google para orquestar agentes (programas que actúan por sí mismos).
- El repositorio tiene 15,079 estrellas.
- Se usa para ejecutar, guardar y borrar tareas de agentes en un sistema.

Suposiciones sin confirmar:
- Que el programa está listo para que cualquiera lo use sin problemas.
- Que Google lo seguirá actualizando a largo plazo.

## Qué cambió
Hechos:
- Se agregaron reglas de protección en GitHub para ramas que empiezan con release- y para etiquetas (versiones como v0.4.0).
- Las pruebas automáticas ahora también corren en esas ramas de release.
- La guía de instalación ahora pide permisos de administrador del clúster de Kubernetes (cluster-admin) para instalar ax.
- El ejemplo de WorkerPool ahora permite hasta 2 procesadores (CPU) y 6 GiB de memoria.
- Se agregó una espera con reintentos para que los nodos de prueba (Kind) estén listos antes de configurarlos.
- Ahora se buscan tareas por espacio de trabajo o por puerta de enlace usando índices, en lugar de revisar todas las tareas una por una.
- Se agregaron esos métodos de búsqueda al almacenamiento en memoria y a PostgreSQL, junto con nuevos índices en la base de datos.
- Se agregaron y actualizaron pruebas automáticas.
- La documentación explica que solo main y release-X.Y son ramas largas, y que las etiquetas deben tener formato de versión (vX.Y.Z).

Suposiciones sin confirmar:
- Que las nuevas búsquedas son más rápidas en la vida real (el código lo sugiere, pero no hay pruebas de velocidad en el material).
- Que estos cambios hacen que el programa sea más estable.

## Cosas útiles
Hechos:
- Código en Go para buscar nombres de tareas por espacio de trabajo o puerta de enlace sin leer todo el contenido (ListTaskNamesByWorkspace y ListTaskNamesByGateway).
- Archivo de ejemplo workerpool.yaml con límites de CPU y memoria para Kubernetes.
- Archivos JSON con reglas de protección de ramas y etiquetas que se pueden copiar a otros proyectos de GitHub.
- Pruebas de ejemplo para clústeres locales de Kubernetes (Kind) y para PostgreSQL.

Suposiciones sin confirmar:
- Que ese código se puede copiar y usar en otros proyectos sin cambios importantes.

## Avisos
Hechos:
- Para instalar ax se necesita un clúster de Kubernetes con permisos de administrador (en GKE, el rol roles/container.admin).
- Se necesita un registro de contenedores donde subir imágenes y que el clúster pueda descargarlas.
- Se necesita una unidad de almacenamiento (StorageClass) que pueda crear un volumen de PostgreSQL de 10 GiB, o uno ya creado.
- La documentación menciona otros requisitos: Control API, atenet router, gVisor-default SandboxConfig, capacidad de WorkerPool y almacenamiento de snapshots escribible.
- Al borrar un espacio de trabajo o una puerta de enlace, el sistema rechaza la operación si hay una tarea vinculada a ellos.
- El material revisado no menciona la licencia del programa.
- El material revisado no menciona costos de uso.

Suposiciones sin confirmar:
- Que se puede usar ax sin Kubernetes (el material solo muestra instalación en Kubernetes).
- Que usar este programa implica pagar por servidores, base de datos y registro de imágenes, aunque el programa en sí pueda ser gratuito.
- Que es adecuado para proyectos pequeños o personales.

## ¿Sirve para sus proyectos?
No.
Por qué: sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones simples. ax parece un sistema para clústeres de Kubernetes que requiere permisos de administrador, base de datos PostgreSQL dedicada y registro de contenedores. El material no muestra modelos de IA gratis ni conectores listos para usar; es un runtime de orquestación de agentes, no una herramienta ligera para apps web o automatizaciones personales.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
