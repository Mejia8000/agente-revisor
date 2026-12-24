# google/adk-recipes

_Se revisaron los cambios: 6 commits, 300 archivos._

EN UNA LÍNEA: El repositorio google/adk-recipes publica recetas de agentes con ADK y añade scripts de telemetría, pruebas TypeScript y una nueva versión del agente de calidad ambiental.

UTILIDAD: media

## Qué es
Hechos: Es un repositorio de Google con recetas, patrones y plugins para crear agentes con Agent Development Kit (ADK). Tiene 10,821 estrellas. Incluye ejemplos para finanzas, retail, salud, soporte y pronóstico. Los cambios recientes muestran actualizaciones en quién revisa el código, pruebas automáticas de TypeScript, telemetría diaria y una nueva versión (v0.6.1) del agente de calidad ambiental (AQuA).

Suposición sin confirmar: que todas las recetas funcionan igual de bien fuera del entorno de Google.

## Qué cambió
Hechos:
- Se quitó a @tommywagz como revisor principal y se puso a @rohityan y @ymodak en los archivos de propiedad de código (CODEOWNERS), scripts de errores y flujos de trabajo.
- Se agregó un script de Python para subir métricas diarias (estrellas, errores, solicitudes de cambios, descargas) a una hoja de cálculo de Google, usando una cuenta de servicio de Google sin contraseñas personales.
- Se agregó un script para detectar qué pruebas de TypeScript ejecutar cuando cambian archivos, y se actualizó el flujo de pruebas automáticas.
- Se agregó un flujo de trabajo para ejecutar la telemetría cada día a las 08:00 UTC.
- Se endureció una revisión de seguridad para que solo se revisen cambios en carpetas de administración desde la rama principal.
- En el agente de calidad ambiental (AQuA) versión 0.6.1:
  - El modelo predeterminado cambió de gemini-4-hydrogen a gemini-helium.
  - Se agregaron opciones nuevas de configuración (por ejemplo, confiar en encabezados de IAP, mostrar documentación abierta, tiempo de espera de comandos).
  - Ahora soporta una base de datos Cloud SQL además de BigQuery y el modo sin conexión.
  - Se agregaron funciones para leer opiniones de usuarios (feedback), contar ideas no vistas, paginar listas de investigaciones y mostrar tendencias diarias con despliegues.

Suposición sin confirmar: que el cambio de modelo predeterminado no causa problemas a quien ya usa AQuA.

## Cosas útiles
Hechos:
- Recetas de agentes listas para adaptar (verticales como finanzas, retail, salud).
- Scripts de Python gratuitos y sin librerías externas para telemetría y detección de pruebas TypeScript.
- Ejemplos de código para usar APIs de GitHub, Google BigQuery, Google Sheets y Artifact Registry.
- Flujos de GitHub Actions para integración continua y telemetría.
- Menciona modelos como gemini-helium y gemini-4-hydrogen como referencia de configuración.

## Avisos
Hechos:
- Licencia Apache 2.0 en los archivos nuevos.
- Muchas funciones nuevas necesitan Google Cloud (BigQuery, Cloud SQL, Artifact Registry, almacenamiento, cuentas de servicio), lo que puede generar costos según el uso.
- El script de telemetría requiere configurar variables de entorno y secretos (ID de hoja, token de acceso, proyecto, etc.).
- Algunos cambios son específicos de la infraestructura de Google y no son directamente portables a otros servicios.

Suposición sin confirmar: que el uso de estos scripts no tiene costos ocultos más allá del consumo normal de Google Cloud.

## ¿Sirve para sus proyectos?
Sí, pero con límite. Sirve si quiere usar o aprender de recetas de agentes con ADK, ver ejemplos de conexión a APIs o crear apps web con IA. No sirve directamente si solo busca conectores gratuitos a APIs externas o automatizaciones sin Google Cloud, porque gran parte del material nuevo asume tener cuenta y servicios de Google Cloud.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
