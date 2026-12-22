# google/osv-scanner

_Se revisaron los cambios: 12 commits, 30 archivos._

EN UNA LÍNEA: osv-scanner es una herramienta de Google que busca vulnerabilidades conocidas en paquetes de software usando la base de datos pública osv.dev.

UTILIDAD: alta

## Qué es
- Es un programa escrito en Go que busca fallos de seguridad (vulnerabilidades) en dependencias y paquetes del sistema.
- Repositorio: google/osv-scanner, con 11 851 estrellas en GitHub.
- Usa información de https://osv.dev, una base de datos pública de vulnerabilidades.
- Puede escanear paquetes de lenguajes de programación, paquetes de sistemas operativos (como Debian y Alpine) e imágenes de contenedores.
- Muestra la gravedad del problema (CVSS), la versión afectada y la versión que lo corrige.

## Qué cambió
Hechos del material:
- Se actualizó la librería osv-scalibr, que sirve para leer información de paquetes.
- Se corrigió un error que hacía que el programa se detuviera de repente (panic) al leer ciertos datos de programas escritos en Rust.
- Se corrigió la búsqueda de paquetes en archivos JSON propios cuando el ecosistema no tiene un tipo PURL.
- Se aislaron los patrones de exclusión (--x-exclude) para que varios filtros de archivos o carpetas no se mezclen entre sí.
- Se agregaron pruebas para escanear paquetes del sistema operativo (openssl en Debian y Alpine) y para ecosistemas que no se reconocen.
- Se actualizaron grabaciones de pruebas (cassettes) que imitan llamadas a api.osv.dev.
- Se actualizaron muchas librerías secundarias en los archivos go.mod y go.sum.
- Se cambió cómo se lee el ecosistema en archivos osv-scanner.json: ahora se valida si es un ecosistema conocido de OSV.
- Se agregó una prueba para evitar que el programa falle si un atributo de depuración (DWARF) no es texto.

Suposiciones (sin confirmar):
- Que los cambios no rompen funciones que ya existían.
- Que las nuevas versiones de las librerías funcionan en todos los sistemas operativos.

## Cosas útiles
- Código abierto en Go que se puede reutilizar en otros proyectos.
- Conexión a la API pública de osv.dev (https://api.osv.dev) para consultar vulnerabilidades.
- Ejemplos de prueba que muestran cómo escanear archivos package-lock.json, archivos osv-scanner.json e imágenes de contenedor.
- Ejemplos de código para manejar exclusiones con patrones glob y expresiones regulares.
- Soporta formatos de salida como tabla, JSON, SPDX y CycloneDX (se observa en los archivos de prueba).

## Avisos
- Requiere instalar Go si se quiere compilar desde el código fuente.
- Requiere conexión a internet para consultar la API de osv.dev (se ve en las pruebas).
- No se menciona la licencia en el material proporcionado.
- No se mencionan costos en el material proporcionado.
- Ignora paquetes con ecosistemas desconocidos y avisa con una advertencia.
- Puede encontrar muchas vulnerabilidades a la vez (por ejemplo, 74 en dos paquetes de openssl en una prueba).

Suposiciones (sin confirmar):
- Que la API de osv.dev seguirá siendo gratuita y pública.
- Que el programa funciona en Windows, Mac y Linux.

## ¿Sirve para sus proyectos?
Sí. Sirve para revisar vulnerabilidades en apps web, automatizaciones y proyectos personales con IA que usen conectores a APIs o modelos propios, porque analiza dependencias y paquetes del sistema usando datos públicos y no se mencionan costos en el material.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
