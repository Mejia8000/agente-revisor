# NVIDIA/NemoClaw

_Se revisaron los cambios: 5 commits, 19 archivos._

EN UNA LÍNEA: NVIDIA actualizó NemoClaw, su herramienta para ejecutar agentes de IA como Hermes y OpenClaw de forma más segura en OpenShell, con soporte para búsqueda web en OpenClaw y mejoras en compilación y pruebas.
UTILIDAD: baja

## Qué es
NemoClaw es un repositorio de NVIDIA con más de 23 000 estrellas. Sirve para ejecutar agentes de IA (Hermes, LangChain Deep Agents y OpenClaw) dentro de NVIDIA OpenShell, con inferencia gestionada y énfasis en seguridad. Incluye archivos de configuración YAML, Dockerfiles, documentación y ejemplos listos para usar.

## Qué cambió
Hechos del material:
- Se corrigió el uso de la caché de Cargo al compilar imágenes, para que pasos simultáneos no compitan por los mismos archivos.
- Se agregó documentación y un ejemplo para buscar en la web desde OpenClaw con los plugins de Brave y Tavily.
- Se mejoró una prueba continua (CI) que envía resultados a Slack: ahora reintenta hasta tres veces si falla al leer los trabajos de GitHub.
- Se activó el color de 24 bits en la imagen del agente Hermes.
- Se actualizaron guías de Nemotron Super para DGX Spark y DGX Station, marcando a Hermes y OpenClaw como casos en vivo.

Suposición (sin confirmar): que estos cambios hacen que el sistema sea más estable o seguro en el uso diario.

## Cosas útiles
- Ejemplo de configuración YAML: `web-search-openclaw.yaml`, para un agente OpenClaw que busca en la web con Brave.
- Comandos de Docker para crear un volumen con los plugins de búsqueda de OpenClaw (Brave y Tavily) y montarlo de solo lectura.
- Documentación paso a paso para configurar la búsqueda web con OpenClaw, incluida la variante de Tavily.
- Licencia Apache-2.0 (vista en el archivo de ejemplo).
- Otros ejemplos reutilizables: conexión a MCP, plugins compartidos, políticas de red y contenedores de aplicación junto al agente.

## Avisos
Hechos:
- Requiere hardware específico de NVIDIA (por ejemplo DGX Spark, DGX Station o GB10) para varios ejemplos y casos en vivo.
- Requiere claves de API externas para buscar: `BRAVE_API_KEY` o `TAVILY_API_KEY`.
- OpenClaw no permite elegir el proveedor de búsqueda desde la configuración de Fabric; usa el primero cuya clave encuentre, en este orden: Brave, Gemini, xAI, MiniMax y luego Tavily.
- El agente no arranca si un plugin activado no carga (por ejemplo, ruta mal escrita o versión incorrecta).
- Los plugins deben prepararse en un volumen separado y montarse de solo lectura; se necesita una política de red explícita que permita leer ese montaje.
- Un modelo pesa 74.8 GiB; en DGX Spark la descarga tardó unos 55 minutos y la carga unos 15.
- Las respuestas tienen un tiempo límite de ejecución de 300 segundos.
- No se menciona un costo explícito del software, pero se asume infraestructura de NVIDIA.

Suposición (sin confirmar): que el uso es gratuito para proyectos personales; no se confirma si hay costos ocultos de inferencia gestionada o de las APIs de búsqueda.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. NemoClaw requiere hardware NVIDIA específico (DGX, GB10 o similar), claves de API de búsqueda y está orientado a OpenShell de NVIDIA, no a desarrollo web o automatizaciones generales sin esa infraestructura.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
