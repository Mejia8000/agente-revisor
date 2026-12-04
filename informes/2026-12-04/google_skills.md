# google/skills

_Se revisaron los cambios: 3 commits, 11 archivos._

EN UNA LÍNEA: Actualización de guías para agentes de IA sobre cómo configurar Google Cloud Operator y desplegar servicios en Cloud Run.
UTILIDAD: Media

## Qué es
Es un repositorio de Google que contiene guías de instrucciones en formato texto (llamadas "habilidades" o *skills*). Están diseñadas para que asistentes o agentes de inteligencia artificial aprendan a interactuar, configurar y solucionar problemas con herramientas de Google Cloud (como Cloud Run o Google Cloud Operator).

## Qué cambió
- **Manejo de esperas en Cloud Operator:** Ahora la IA sabe que al crear un nuevo agente en una organización puede tardar hasta 15 minutos en estar listo, por lo que debe reintentar cada 30-60 segundos en vez de mostrar un fallo de permisos al usuario inmediatamente.
- **Acceso público en Cloud Run:** Se cambió la recomendación para hacer servicios web públicos; ahora se usa la opción `--no-invoker-iam-check` en la consola y `invoker_iam_disabled = true` en Terraform (reemplazando el método antiguo que daba problemas con ciertas políticas).
- **Límites de tareas con GPU:** Se actualizó el tiempo máximo de ejecución para trabajos con procesadores gráficos (GPU), que pasa de 1 hora a 12 horas (en fase preliminar).
- **Aclaración sobre el servidor MCP de Cloud Run:** Se especifica que el servidor remoto MCP (`https://run.googleapis.com/mcp`) solo gestiona "servicios" web; no permite controlar tareas por lotes (*jobs*), procesos en segundo plano (*worker pools*) ni consultar registros (*logs*).
- **Comandos y ejemplos corregidos:** Se añadieron comandos de limpieza (para borrar servicios y no gastar de más), pasos de autenticación local (`application-default login`) y correcciones en archivos de configuración para Java, Go y Python.

## Cosas útiles
- **Código reutilizable para conectar apps:** Bloques de código listos para copiar y pegar en Python, Node.js, Go y Java que muestran cómo listar y gestionar servicios de Cloud Run desde tus programas.
- **Plantillas de infraestructura:** Ejemplos listos para Terraform para crear servicios, tareas y procesos en Cloud Run.
- **Servidor MCP oficial:** La dirección del servidor MCP remoto de Google (`https://run.googleapis.com/mcp`) para conectar herramientas de IA compatibles con el protocolo MCP directamente a Cloud Run.
- **Despliegues rápidos:** Comandos para desplegar aplicaciones web directamente desde el código fuente (`gcloud run deploy --source .`) sin necesidad de armar contenedores Docker en tu computadora.

## Avisos
- **Requiere tarjeta de pago:** Para usar Cloud Run se necesita una cuenta de Google Cloud con facturación activa (tarjeta de crédito/débito vinculada), aunque no se supere la cuota gratuita mensual.
- **Incompatible con cuentas personales comunes:** Google Cloud Operator indica explícitamente que no funciona con cuentas personales de Google (como correos terminados en `@gmail.com`); exige una cuenta corporativa o institucional.
- **Límites de MCP:** El conector remoto MCP no admite claves de API simples (*API Keys*); requiere autenticación mediante cuentas de Google (OAuth 2.0 / IAM) y el rol `roles/mcp.toolUser`.
- **Riesgo de cobros:** Si despliegas servicios y no usas los comandos de borrado (*teardown*) incluidos en la guía, los recursos que mantengan instancias encendidas generarán cobros continuos.

## ¿Sirve para sus proyectos?
**Sí.** Para la creación de tus aplicaciones web y automatizaciones, te sirve como un manual técnico muy claro para poner a funcionar tus contenedores o scripts en internet mediante Cloud Run (incluso controlándolos con scripts de Python o Node.js). 

Sin embargo, para la parte de "proyectos con IA gratis", su utilidad es limitada: Cloud Run exige ingresar un método de pago obligatorio para activarse (sin confirmar si podrías mantenerte siempre en el consumo cero/gratis) y las funciones de Google Cloud Operator rechazan cuentas personales gratuitas de Gmail.
