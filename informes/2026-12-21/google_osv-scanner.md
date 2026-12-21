# google/osv-scanner

_Se revisaron los cambios: 1 commits, 4 archivos._

EN UNA LÍNEA: OSV-Scanner es una herramienta gratuita de Google que busca vulnerabilidades en proyectos usando la base de datos pública de osv.dev.
UTILIDAD: media

## Qué es
Hechos:
- Es un escáner de vulnerabilidades escrito en el lenguaje de programación Go.
- Usa la información del sitio https://osv.dev para avisar sobre problemas de seguridad.
- Tiene 11 837 estrellas en GitHub.
- Se puede descargar como un programa ya compilado o compilar desde el código fuente.

Suposiciones:
- Ninguna confirmada en el material.

## Qué cambió
Hechos:
- Ahora, al compilar desde el código fuente, la opción cgo está desactivada por defecto, igual que en las versiones oficiales ya compiladas.
- Se necesita Go versión 1.26.2 o más reciente para instalar desde el código fuente.
- Se recomienda descargar un binario ya compilado en lugar de compilar uno mismo.
- Si se necesita cgo, por ejemplo para búsquedas de nombres de host personalizadas en Linux, se puede activar con `CGO_ENABLED=1`.
- Se actualizaron el script de compilación y los documentos de instalación.

Suposiciones:
- Que desactivar cgo por defecto evita la necesidad de tener un compilador C instalado (sin confirmar).

## Cosas útiles
- Herramienta gratuita: osv-scanner.
- API pública gratuita: https://osv.dev.
- Comando para instalar desde código fuente con cgo desactivado: `CGO_ENABLED=0 go install github.com/google/osv-scanner/v2/cmd/osv-scanner@latest`
- Comando para compilar con cgo activado: `CGO_ENABLED=1 ./scripts/build.sh`

## Avisos
- Requisito: se necesita Go 1.26.2 o posterior para compilar desde el código fuente.
- El material no menciona la licencia ni si hay costos (sin confirmar).
- Es un escáner de vulnerabilidades, no una herramienta de inteligencia artificial.
- Algunas funciones específicas podrían requerir cgo activado (sin confirmar cuáles).

## ¿Sirve para sus proyectos?
Sí. Sirve para revisar que las librerías y dependencias de apps web y automatizaciones no tengan vulnerabilidades conocidas. Para proyectos personales de IA con APIs y modelos propios, es útil si se usan librerías externas que quiera revisar.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
