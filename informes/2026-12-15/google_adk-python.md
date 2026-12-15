# google/adk-python

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: Se actualizó el cliente de red del agente remoto para que no guarde cookies ni comparta sesiones entre llamadas.

UTILIDAD: Baja

## Qué es
Es el kit de desarrollo de agentes de Google para Python (ADK). Es una librería de código abierto diseñada para programar, probar y poner a funcionar agentes de inteligencia artificial con código.

## Qué cambió
* En el componente de agentes remotos (`RemoteA2aAgent`), el cliente de peticiones web (`httpx`) ahora viene configurado para rechazar y no almacenar cookies (`allowed_domains=[]`).
* Esto evita que el cliente guarde datos de sesión entre distintas llamadas de forma automática.
* Se aclaró en la documentación del código que, si tú proporcionas tu propio cliente web externo en lugar de usar el predeterminado, ese cliente propio sí podría compartir cookies entre llamadas.
* Se agregaron pruebas automáticas para verificar que las cookies de respuesta (`Set-Cookie`) sean ignoradas.

## Cosas útiles
* **Ejemplo reutilizable de código:** Muestra una forma limpia en Python para hacer que un cliente de `httpx` no guarde ninguna cookie entre peticiones:
  ```python
  import http.cookiejar
  import httpx

  no_cookies = http.cookiejar.CookieJar(
      policy=http.cookiejar.DefaultCookiePolicy(allowed_domains=[])
  )
  cliente = httpx.AsyncClient(cookies=no_cookies)
  ```
* En esta actualización no se añadieron modelos nuevos ni APIs gratuitas.

## Avisos
* **Requisitos:** Requiere Python y la librería `httpx`.
* **Licencia y costos:** El repositorio es de código abierto. El costo real dependerá de qué modelos de IA conectes (sin confirmar si todo el framework funciona fluidamente con modelos 100% locales o si requiere servicios en la nube de Google).
* **Riesgos:** Si tu automatización o API remota dependía de que el agente recordara la sesión a través de cookies de forma automática, ahora tendrás que enviar la cabecera `Cookie` manualmente o configurar un cliente propio.

## ¿Sirve para sus proyectos?
Sí. El proyecto en general sirve para tus desarrollos de automatizaciones y agentes que interactúen con APIs o aplicaciones web. Sin embargo, este cambio puntual es solo una corrección técnica de seguridad para evitar que se mezclen sesiones de red entre distintas tareas.
