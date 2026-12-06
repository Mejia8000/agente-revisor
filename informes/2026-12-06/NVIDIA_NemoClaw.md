# NVIDIA/NemoClaw

_Se revisaron los cambios: 1 commits, 7 archivos._

EN UNA LÍNEA: Se corrigieron los scripts internos de publicación para que solo tomen en cuenta versiones anteriores que pertenezcan a la rama principal (`main`).

UTILIDAD: Baja

## Qué es
NVIDIA NemoClaw es una herramienta diseñada para ejecutar agentes de inteligencia artificial (como Hermes, OpenClaw o agentes de LangChain) de forma segura dentro de un entorno llamado NVIDIA OpenShell con inferencia gestionada.

## Qué cambió
Es un cambio de mantenimiento técnico interno en el proceso de publicación del proyecto:
* Se actualizaron los scripts (`release-cut-tag.sh`, `release-latest-tag.sh`, `release-plan.mts`) y las instrucciones para que, al calcular la versión anterior, solo se consideren las etiquetas de versión (tags) que formen parte del historial de la rama `origin/main`.
* Se descartan las etiquetas que pertenezcan a ramas o historiales no relacionados para evitar que alteren el orden de las versiones.
* Se añadieron validaciones para asegurar que la rama `main` no cambie de commit mientras se están leyendo las versiones.
* Se actualizaron las pruebas automatizadas para comprobar este comportamiento.

## Cosas útiles
* No se incluyen modelos de IA ni APIs gratuitas en este cambio.
* Para quien construya automatizaciones de Git: los scripts contienen ejemplos en Bash y Node.js que muestran cómo filtrar etiquetas remotas (`git ls-remote`) y verificar si sus commits descienden de una rama específica usando `git rev-list`.

## Avisos
* **Requisitos:** Los scripts modificados necesitan Git, Bash y Node.js para ejecutarse.
* **Costos y licencias:** El material no muestra la licencia ni los costos del servicio de inferencia gestionada de NVIDIA (sin confirmar).
* **Riesgos:** Ninguno para los usuarios, ya que este cambio no modifica el funcionamiento de la herramienta ni rompe la compatibilidad; solo afecta a los mantenedores al empaquetar una nueva versión.

## ¿Sirve para sus proyectos?
No.
Por qué: Esta actualización no incluye conectores a APIs, no ofrece modelos de IA propios ni herramientas útiles para aplicaciones web. Es únicamente una corrección técnica en los scripts internos que usan los desarrolladores de NemoClaw para organizar sus versiones en GitHub.
