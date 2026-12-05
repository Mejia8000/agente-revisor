# google/osv-scanner

_Se revisaron los cambios: 8 commits, 30 archivos._

EN UNA LÍNEA: Herramienta de Google para detectar fallos de seguridad en las dependencias de tus proyectos usando la base de datos abierta osv.dev.

UTILIDAD: Media

## Qué es
Es un programa de línea de comandos escrito en lenguaje Go que revisa los archivos de dependencias de tus aplicaciones (como `package-lock.json`, `requirements.txt` o `go.mod`) y te avisa si alguna librería que usas tiene vulnerabilidades conocidas registradas en la base de datos pública osv.dev.

## Qué cambió
En las últimas actualizaciones se realizaron los siguientes cambios:
* **Modo sin conexión más seguro:** Al usar la opción `--offline`, se desactiva el análisis de llamadas de código (en Go y Rust), evitando que herramientas del sistema intenten conectarse a internet por su cuenta para descargar paquetes.
* **Tiempo límite de espera en red:** El cliente web interno ahora espera un máximo de 75 segundos para recibir la respuesta del servidor antes de cancelar la petición, evitando que el programa se quede congelado si la red falla.
* **Mejor reporte de versiones por Git:** Si usas dos versiones de un mismo paquete asociadas a diferentes identificadores de commit de Git, el reporte ahora los muestra por separado en vez de juntarlos.
* **Documentación:** Se menciona formalmente el soporte para el estándar de gravedad CVSS v4 y se actualizaron las guías internas (`AGENTS.md`) para inteligencias artificiales que colaboran enviando código al repositorio.
* **Mantenimiento:** Se actualizaron dependencias base de Docker a Go 1.27.4 y se corrigieron detalles en las pruebas automáticas.

## Cosas útiles
* **Herramienta gratuita y abierta:** Puedes ejecutarla en tu ordenador o en pipelines automáticos para revisar vulnerabilidades sin pagar licencias.
* **Integración con formatos estándar:** Permite exportar resultados en formatos como JSON, Markdown, SARIF, CycloneDX y SPDX.
* **Acceso a datos de osv.dev:** Consulta una base de datos abierta y gratuita de vulnerabilidades mantenida por la comunidad y Google.

## Avisos
* **Licencia:** Apache 2.0 (software libre y gratuito, apto para uso personal y comercial).
* **Costos:** La herramienta y la consulta a la base de datos de osv.dev son gratuitas.
* **Límites en modo offline:** Si lo usas sin conexión a internet, ciertas funciones avanzadas de análisis profundo de código quedan deshabilitadas para prevenir tráfico no deseado.
* **Requisitos:** Requiere descargar el ejecutable oficial, usar Docker o tener instalado Go si deseas compilarlo tú mismo.
* **Aclaración sobre IA (sin confirmar):** El archivo modificado `AGENTS.md` no añade funciones de inteligencia artificial al escáner; únicamente contiene instrucciones para guiar a asistentes de IA externos cuando ayudan a programadores a enviar cambios a este proyecto.

## ¿Sirve para sus proyectos?
**Sí.** 
Aunque no es un modelo de IA ni un conector de lenguaje, te sirve como herramienta de apoyo para tus apps web y automatizaciones. Puedes incluir este escáner en tus proyectos para revisar automáticamente que las librerías gratuitas o componentes web que uses no tengan agujeros de seguridad conocidos.
