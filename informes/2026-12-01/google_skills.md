# google/skills

_Se revisaron los cambios: 2 commits, 6 archivos._

EN UNA LÍNEA: El repositorio de Google agregó guías para actualizar anuncios web y para revisar redes privadas y enrutadores en Google Cloud.
UTILIDAD: media

## Qué es
Hechos:
- Es un conjunto de guías ("skills") de Google para sus productos y tecnologías.
- Se agregó una guía nueva para cambiar código de anuncios web (Google Publisher Tag) de comandos antiguos a comandos nuevos llamados setConfig y getConfig.
- Se actualizó una guía para revisar problemas de redes en Google Cloud, agregando información sobre Cloud VPN y Cloud Router.
- Se agregó un archivo de referencia con pasos para revisar túneles VPN, sesiones BGP y rutas de red.

Suposiciones:
- Que estas guías se usan con un asistente de inteligencia artificial o agente: sin confirmar.

## Qué cambió
Hechos:
- Se agregó una lista de comandos antiguos de anuncios que ya no se deben usar (como setTargeting, clearTargeting, enableSingleRequest) y su reemplazo con setConfig y getConfig.
- Se agregaron ejemplos de código en JavaScript y TypeScript para hacer el cambio.
- La guía de redes de Google Cloud pasó de la versión 1.0.10 a la 1.0.11.
- Se movió la información de métricas de VPN a un archivo aparte llamado vpn-and-router-analysis.md.
- Se agregaron comandos de gcloud para listar y revisar túneles VPN, routers, reglas de firewall y métricas.
- Se agregaron advertencias de seguridad: no editar claves SSH manualmente y pedir aprobación antes de conectar a máquinas virtuales.

Suposiciones:
- Que quien usa estas guías tiene acceso a un proyecto de Google Cloud y puede ejecutar comandos gcloud: sin confirmar.

## Cosas útiles
Hechos:
- Tablas que muestran qué comando antiguo se reemplaza por cuál nuevo, tanto para anuncios como para redes.
- Ejemplos de código listos para copiar y reutilizar en páginas web.
- Comandos de gcloud listos para copiar para investigar problemas de red, VPN y routers.
- Pasos ordenados para revisar fallas (primero el túnel, luego BGP, luego rutas y finalmente métricas).

Suposiciones:
- Que los ejemplos de código funcionan sin cambios en cualquier proyecto web: sin confirmar.

## Avisos
Hechos:
- Algunos comandos antiguos de Google Publisher Tag están obsoletos y pueden dejar de funcionar.
- setConfig no acepta valores undefined; en algunos casos hay que usar null o un objeto vacío {}.
- Las claves privadas de VPN y las claves MD5 de BGP no se pueden leer por la API; son de solo escritura.
- Para conectar a una máquina virtual con gcloud compute ssh se necesita aprobación explícita del usuario y ciertos roles de permiso.
- Algunos comandos requieren que ciertas APIs de Google Cloud estén activadas.
- El material revisado no menciona costos.
- El material revisado no menciona la licencia de uso.

Suposiciones:
- Que usar estas guías es gratuito: sin confirmar.

## ¿Sirve para sus proyectos?
Sí, solo en parte. Sirve para apps web que usen anuncios de Google Publisher Tag y para automatizaciones que revisen redes de Google Cloud. No sirve directamente para proyectos personales con inteligencia artificial gratis ni para conectores de IA o modelos propios, porque no es una herramienta de IA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
