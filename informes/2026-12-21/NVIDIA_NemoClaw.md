# NVIDIA/NemoClaw

_Se revisaron los cambios: 2 commits, 10 archivos._

EN UNA LÍNEA: Una plataforma de NVIDIA para ejecutar agentes de IA de forma segura en contenedores, que actualizó textos de configuración y limpieza de pruebas.

UTILIDAD: Baja

## Qué es
Es una herramienta de NVIDIA para desplegar y ejecutar agentes de inteligencia artificial (como Hermes, LangChain Deep Agents u OpenClaw) dentro de entornos aislados y seguros (OpenShell) con gestión de modelos de IA.

## Qué cambió
En las últimas dos actualizaciones se hicieron ajustes internos:
- **Limpieza tras fallos:** En las pruebas automáticas del sistema, si un proceso se cancela o se corta a la fuerza por tiempo límite, ahora se comprueba que todos los procesos hayan terminado para eliminar de forma segura los contenedores de prueba sobrantes.
- **Corrección de textos del asistente:** Se mejoraron las explicaciones en pantalla durante la configuración inicial. Por ejemplo, al pedir claves de API, ahora aclara que "se mantienen fuera del archivo YAML" (antes decía que nunca se guardaban en disco), y los estados de las imágenes pasaron a decir "compatible" en lugar de "listo".

## Cosas útiles
- **Asistente por terminal:** Incluye un comando (`nemoclaw onboard --output ...`) que hace preguntas paso a paso para armar el archivo de configuración sin tener que escribir el YAML a mano.
- *Nota:* En estos cambios específicos no se añadieron modelos gratuitos, APIs libres ni código reutilizable para aplicaciones externas.

## Avisos
- **Requisitos de hardware elevados:** La documentación oficial hace referencia a equipos y servidores de alto rendimiento de NVIDIA (como DGX Spark, DGX Station y GPUs GB10 o GB300).
- **Entorno de ejecución:** Requiere tener instalado y funcionando Docker o Podman.
- **Costos:** Menciona que las pruebas con inferencia en la nube pueden generar cobros en las cuentas de los proveedores.
- **Licencia:** El fragmento no especifica el tipo de licencia abierta o propietaria (sin confirmar).

## ¿Sirve para sus proyectos?
No. Está pensado para infraestructura avanzada y servidores con hardware especializado de NVIDIA enfocado en seguridad estricta para agentes corporativos. Para proyectos personales con APIs gratis, modelos propios sencillos o automatizaciones web, resulta demasiado complejo, pesado e innecesario.
