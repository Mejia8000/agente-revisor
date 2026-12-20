# google/go-github

_Se revisaron los cambios: 23 commits, 76 archivos._

EN UNA LÍNEA: google/go-github es una librería de Go para conectar con la API v3 de GitHub, con funciones nuevas y cambios que pueden romper código antiguo.
UTILIDAD: alta

## Qué es
Hecho: Es una librería escrita en el lenguaje Go que permite usar la API v3 de GitHub.
Hecho: El repositorio es google/go-github y tiene 11 364 estrellas.
Hecho: Incluye funciones para organizaciones, empresas, repositorios, pull requests, acciones, código escaneado, reglas y más.
Suposición: Es una herramienta madura y estable por su cantidad de estrellas (sin confirmar).

## Qué cambió
Hechos:
- Se agregaron endpoints para ver, editar y borrar anuncios (announcement banners) de organizaciones y empresas.
- Se agregaron endpoints para crear, ver, editar y borrar campañas de seguridad de organizaciones.
- Se agregó soporte para artefactos de pull request: listar, obtener, crear, actualizar y borrar.
- Se agregó la función GetWorkflowJobStepLogs para descargar logs de pasos de un trabajo de flujo de trabajo.
- Se agregó soporte para elegir el algoritmo de hash de un repositorio (sha1 o sha256) al crearlo.
- Se agregaron endpoints para ver rule suites de repositorios.
- Se agregó la opción bypass_rules en fusiones asíncronas de pull requests.
- Se corrigió GetBranch para devolver errores tipificados y respetar el tiempo de espera del cliente HTTP.
- Se renombraron tipos importantes: ProtectionRequest pasa a llamarse UpdateBranchProtectionRequest, RequiredStatusChecksRequest pasa a llamarse UpdateRequiredStatusChecksRequest, y PullRequestReviewsEnforcementUpdate pasa a llamarse UpdatePullRequestReviewEnforcementRequest. Algunos ahora se pasan por valor en lugar de por puntero.
- Se cambió Discussion.AnswerChosenBy de texto a un objeto de tipo Usuario.
- Se marcaron como obsoletos campos como CVSS en avisos de seguridad y Assignee en problemas, por cambios previstos en la API de GitHub para la versión 2026-03-10.
- Se actualizaron varias dependencias (OpenTelemetry, go-openapi y otras).
- Se agregó una regla de contribución: no poner bots o agentes de IA como co-autores de commits, porque no pueden firmar el CLA de Google.
Suposiciones:
- Que los cambios con signo de exclamación (!) en los commits rompen la compatibilidad con código anterior (sin confirmar, aunque es lo que suele indicar ese símbolo).
- Que todos los nuevos endpoints responden exactamente como documenta GitHub (sin confirmar).

## Cosas útiles
Hechos:
- Ejemplos de código en archivos de prueba (_test.go) que se pueden reutilizar para llamar a endpoints como ListCampaigns, CreateCampaign, GetAnnouncementBanner, ListArtifacts, GetArtifact, CreateOrUpdateArtifact, UpdateArtifact, DeleteArtifact, GetWorkflowJobStepLogs, GetHashAlgorithm, ListRuleSuites y GetRuleSuite.
- Iteradores para recorrer listas paginadas (por ejemplo, ListCampaignsIter, ListArtifactsIter, ListRuleSuitesIter).
- Funciones de acceso (getters) seguras para leer campos de objetos sin causar errores si están vacíos.
- Licencia BSD-style (se lee en los encabezados de los archivos nuevos).
Suposiciones:
- Que los ejemplos de prueba se pueden copiar directamente a un proyecto personal sin cambios (sin confirmar).
- Que la librería es gratuita para usar (sin confirmar en este material, aunque es de código abierto).

## Avisos
Hechos:
- Requiere saber programar en Go.
- Varios cambios rompen compatibilidad con versiones anteriores (renombrados de tipos y firmas de funciones).
- Algunos campos dejarán de funcionar en la versión 2026-03-10 de la API de GitHub.
- Para contribuir al repositorio, cada autor de commit debe firmar el CLA de Google; no se aceptan bots como co-autores.
Suposiciones:
- Que usar la API de GitHub puede tener límites de uso o costos según el plan de la cuenta (sin confirmar en este material).
- Que la versión v93.0.0 es estable para producción (sin confirmar).

## ¿Sirve para sus proyectos?
Sí, si sus proyectos están escritos en Go y necesitan conectarse a la API de GitHub para hacer conectores, automatizaciones o apps web. No sirve directamente si no usan Go, porque es una librería exclusiva de ese lenguaje.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
