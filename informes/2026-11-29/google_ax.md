# google/ax

_Se revisaron los cambios: 2 commits, 15 archivos._

EN UNA LÍNEA: Google AX simplificó los estados de sus agentes eliminando el estado "en cola" y ahora permite inyectar claves de acceso en conexiones seguras hacia dominios con comodín.

UTILIDAD: Baja

## Qué es
Es un sistema de infraestructura de código abierto de Google (escrito en lenguaje Go) para coordinar y ejecutar agentes de inteligencia artificial en entornos aislados y controlados. Utiliza una base de datos PostgreSQL para guardar datos y se conecta con una plataforma llamada *Agent Substrate*.

## Qué cambió
* **Eliminación del estado "en cola" (`TASK_STATE_QUEUED`):** Antes, si una tarea fallaba por un error temporal al intentar reactivarse, el sistema la marcaba y guardaba como "en cola". Ahora ese estado desaparece por completo; el sistema simplemente reporta el error directamente al usuario o cliente mediante un código de error gRPC (`Unavailable`) para que se vuelva a intentar.
* **Inyección de credenciales con comodines:** Antes no se permitía inyectar claves secretas en reglas de red que usaran comodines (por ejemplo, `*.ejemplo.com`). Ahora sí se permite para conexiones HTTPS seguras. Cada subdominio que coincida con el comodín recibirá la credencial de forma automática en sus cabeceras.

## Cosas útiles
* No contiene modelos de inteligencia artificial gratis ni APIs gratuitas para consumir directamente.
* Ejemplos de arquitectura en código Go para programar pasarelas de red seguras (*egress gateways*) que añaden tokens o contraseñas a las peticiones web fuera del entorno del agente, evitando que el agente tenga acceso directo al secreto.

## Avisos
* **Requisitos:** Requiere conocimientos de Go, gestión de bases de datos PostgreSQL y la infraestructura de *Agent Substrate* (sin confirmar si esta plataforma externa está completamente abierta al público general).
* **Riesgo de seguridad:** Al usar comodines (`*.ejemplo.com`) con inyección de credenciales, cualquier subdominio al que se conecte el agente recibirá la clave privada.
* **Costos y Licencia:** No se especifica la licencia ni costos en el texto provisto. El gasto dependerá de los servidores donde se despliegue PostgreSQL y el sistema.

## ¿Sirve para sus proyectos?
No. Es una herramienta de infraestructura compleja pensada para servidores empresariales y orquestación pesada. Para proyectos personales con APIs gratuitas, automatizaciones simples o aplicaciones web ligeras, resulta excesivamente compleja y no ofrece conectores listos para usar ni modelos de IA incluidos.
