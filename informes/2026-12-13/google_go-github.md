# google/go-github

_Se revisaron los cambios: 7 commits, 34 archivos._

EN UNA LÍNEA:
Actualización de la biblioteca de Go para GitHub con corrección de fallos por datos nulos, mejoras de paginación y soporte de propiedades personalizadas en plantillas.

UTILIDAD:
Media

## Qué es
Es una librería oficial en el lenguaje de programación Go creada para conectarse a GitHub mediante su API. Permite que un programa interactúe con GitHub automáticamente (por ejemplo, crear repositorios, leer datos de usuarios, revisar eventos de seguridad o gestionar permisos).

## Qué cambió
- **Propiedades personalizadas en plantillas:** Ahora es posible enviar metadatos personalizados (`custom_properties`) cuando se crea un nuevo repositorio a partir de una plantilla.
- **Evita cierres inesperados por datos vacíos:** Se añadieron protecciones para que el programa no falle (evita errores tipo *panic* por valor nulo) al procesar entregas de webhooks incompletas o cuando una llamada de red falla sin devolver respuesta.
- **Peticiones corregidas para listar tokens:** Al consultar listas de tokens de acceso personal (PAT), se eliminó el envío accidental de contenido en el cuerpo (*body*) de peticiones GET.
- **Cambio incompatible en atestaciones:** Las funciones para listar atestaciones (`ListAttestations`) dejaron de paginar por número de página tradicional (`ListOptions`) y pasaron a usar cursores (`ListCursorOptions`).
- **Mejora en iteradores de paginación:** Se corrigió la lectura continua de grupos de identidad (IDP) y avisos de seguridad cuando la API responde con un identificador de página opaco (*token*).
- **Actualización de enlaces:** Se renovaron las referencias internas a la documentación de GitHub Enterprise a la versión 3.23.

## Cosas útiles
- **Código reutilizable en Go:** Proporciona funciones listas para usar que automatizan cualquier interacción con GitHub sin tener que escribir las llamadas HTTP a mano.
- **Manejo seguro de Webhooks:** El método `ParseRequestPayload` ahora valida si la entrega contiene datos antes de intentar procesarla, haciendo más estables las aplicaciones web receptoras de eventos de GitHub.

## Avisos
- **Requisito obligatorio:** Requiere desarrollar en lenguaje Go.
- **Riesgo de rotura (Breaking change):** Si ya usabas `ListAttestations`, el código existente no compilará hasta cambiar los parámetros de opciones a `ListCursorOptions`.
- **Límites:** Aunque la librería es gratuita, las llamadas están sujetas a los límites de velocidad y cuotas de peticiones que impone la API de GitHub.
- **Licencia:** BSD de 3 cláusulas (código abierto, gratuita y de uso comercial permitido).

## ¿Sirve para sus proyectos?
**Sí**, pero únicamente si programas en Go y necesitas crear automatizaciones o herramientas web que interactúen con cuentas o repositorios de GitHub (como desplegar proyectos desde plantillas o recibir webhooks). 

**No**, si tus proyectos están construidos en otros lenguajes (como Python o JavaScript) o si buscas herramientas directas de Inteligencia Artificial, ya que esta librería no procesa modelos de IA ni ofrece conectores para ellos.
