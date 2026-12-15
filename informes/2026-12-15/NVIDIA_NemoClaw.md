# NVIDIA/NemoClaw

_Se revisaron los cambios: 3 commits, 23 archivos._

EN UNA LÍNEA: NVIDIA NemoClaw permite ejecutar agentes de IA como Hermes y OpenClaw dentro de NVIDIA OpenShell de forma más segura, y evita usar imágenes de contenedor vacías antes de pedir claves.
UTILIDAD: media

## Qué es
Hechos:
- Repositorio llamado NemoClaw, con 23 207 estrellas.
- Su descripción dice que ejecuta agentes como Hermes, LangChain Deep Agents y OpenClaw dentro de NVIDIA OpenShell con inferencia gestionada.
- Incluye código en Rust, ejemplos YAML y documentación.
Suposiciones:
- Que es un producto oficial de NVIDIA: sin confirmar.

## Qué cambió
Hechos:
- Se corrigieron ejemplos para que Hermes use su clave de Brave y se agregó documentación de búsqueda con Tavily.
- Se corrigió la incorporación para mostrar la imagen elegida y reportar digests de imagen de marcador de posición.
- Se corrigió la CLI para rechazar la imagen de marcador de posición antes de pedir credenciales.
- Se agregó detección de referencias de imagen con resumen "todo cerros" (@sha256 con 64 ceros), que no nombran imagen real.
- Se agregaron pruebas para que la CLI se detenga ante ese marcador sin pedir secretos ni cambiar nada.
- Se mejoró la interfaz de texto para que la imagen seleccionada siga visible en pantallas pequeñas y listas largas.
- Se actualizó un ejemplo de búsqueda web para usar la variable BRAVE_SEARCH_API_KEY en Hermes.
Suposiciones:
- Que estos cambios resuelven problemas comunes para los usuarios: sin confirmar.

## Cosas útiles
Hechos:
- Ejemplo YAML de búsqueda web compartida entre dos agentes (web-search.yaml).
- Código de ejemplo en Rust para detectar y rechazar imágenes placeholder.
- Documentación sobre variables de entorno: BRAVE_API_KEY, BRAVE_SEARCH_API_KEY, TAVILY_API_KEY.
- Documentación sobre uso con OpenTofu y Docker.
- Pruebas automatizadas que sirven como referencia de comportamiento.
Suposiciones:
- Que estos ejemplos se pueden copiar y usar sin cambios: sin confirmar (requieren reemplazar placeholders, claves propias y posiblemente infraestructura de NVIDIA).

## Avisos
Hechos:
- Un archivo de prueba menciona licencia Apache-2.0; no se confirma que toda el uso esté bajo esa licencia.
- Las imágenes de marcador de posición (todos ceros) son rechazadas; se necesita una referencia real de la versión o de una imagen construida por el usuario.
- Se requieren credenciales de inferencia (claves de API) para algunos proveedores.
- La documentación advierte que cada búsqueda puede generar cargos con el proveedor de búsqueda.
- Hermes no extrae contenido de Tavily en el sandbox por restricciones de direcciones privadas.
- El material no informa precios de NVIDIA OpenShell ni de la inferencia gestionada.
Suposiciones:
- Que el uso es gratuito para proyectos personales: sin confirmar.
- Que se puede usar sin cuenta de NVIDIA: sin confirmar.

## ¿Sirve para sus proyectos?
No.
Por qué: El material está enfocado en NVIDIA OpenShell y en sandboxes gestionados. No se confirma que sea gratuito, ni que funcione fuera de esa infraestructura. Para proyectos personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones, depende de claves externas y de imágenes que el usuario debe conseguir o construir, sin evidencia de que sea sencillo o sin costo.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
