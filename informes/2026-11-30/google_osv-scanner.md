# google/osv-scanner

_Se revisaron los cambios: 5 commits, 30 archivos._

EN UNA LÍNEA: osv-scanner es un escáner de vulnerabilidades de software que consulta la base de datos pública osv.dev.
UTILIDAD: media

## Qué es
Hechos:
- Programa escrito en el lenguaje Go.
- Busca fallos de seguridad conocidos en paquetes y dependencias de proyectos.
- Usa información de https://osv.dev, una base de datos pública de vulnerabilidades.
- El repositorio tiene 11.658 estrellas.
- Escanea imágenes de contenedores, archivos de bloqueo (lockfiles), SBOM y carpetas.
- Genera reportes en texto, tabla, JSON, HTML, SARIF, CycloneDX, SPDX y Markdown.
- Puede abrir el reporte HTML en una dirección local (localhost).

Suposiciones:
- Que es gratis para todos los usuarios: sin confirmar (el material no dice el costo ni la licencia).

## Qué cambió
Hechos:
- Se agregó el archivo helper/action.go para ejecutar escaneos y escribir resultados desde un solo lugar.
- Los comandos de escaneo de imágenes y de código fuente ahora usan esa función común, en lugar de repetir código.
- Se renombraron funciones internas (por ejemplo, ServeHTML pasó a llamarse serveHTML).
- Se agregaron datos de prueba con nuevas vulnerabilidades, como ALPINE-CVE-2026-107493 y RUSTSEC-2026-0592.
- Se corrigió un error: si dos paquetes diferentes tenían la misma vulnerabilidad, la versión corregida de uno se podía asignar mal al otro. Ahora se distingue por paquete.
- Se agregaron pruebas y registros de llamadas a la API (cassettes) para escaneo de imágenes.
- Se actualizaron librerías de documentación en el archivo Gemfile.lock.

Suposiciones:
- Que estos cambios ya están disponibles para descargar y usar: sin confirmar (el material solo muestra el código, no un anuncio de versión).

## Cosas útiles
Hechos:
- Código en Go que se puede reutilizar para integrar escaneos de vulnerabilidades en otras herramientas.
- Ejemplos de llamadas a la API de osv.dev (por ejemplo, https://api.osv.dev/v1/querybatch) en los archivos de prueba.
- Soporta formatos estándar como SARIF, CycloneDX y SPDX, útiles para automatizaciones y pipelines de seguridad.
- Se puede ejecutar desde la línea de comandos para revisar proyectos locales.

Suposiciones:
- Que se puede copiar el código y usarlo en proyectos propios sin restricciones: sin confirmar (el material no muestra la licencia).

## Avisos
Hechos:
- Está escrito en Go; se necesita instalar Go o compilar el programa para usarlo.
- Requiere conexión a internet para consultar api.osv.dev.
- El material no incluye instrucciones de instalación ni manual de usuario.
- El material no menciona la licencia del programa.
- El material no menciona costos ni límites de uso de la API.

Suposiciones:
- Que la API de osv.dev no requiere clave de acceso ni pago: sin confirmar.
- Que no hay límite de escaneos por día: sin confirmar.

## ¿Sirve para sus proyectos?
Sí, con límite. Sirve para apps web y automatizaciones porque revisa dependencias y genera reportes que se pueden integrar en procesos automáticos. No sirve como herramienta de IA: no crea conectores a APIs de IA, no entrena modelos ni trabaja con modelos propios.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
