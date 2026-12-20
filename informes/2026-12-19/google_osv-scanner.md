# google/osv-scanner

_Se revisaron los cambios: 10 commits, 49 archivos._

EN UNA LÍNEA: osv-scanner es una herramienta de Google que busca vulnerabilidades conocidas en las librerías y paquetes que usa un programa, usando la base de datos pública osv.dev.

UTILIDAD: media

## Qué es
Hechos:
- Es un escáner de vulnerabilidades escrito en el lenguaje Go.
- Está desarrollado por Google y su código es público (repositorio google/osv-scanner).
- Tiene 11,832 estrellas en su repositorio.
- La versión analizada es la 2.8.0.
- Usa la información de https://osv.dev para saber si una dependencia tiene fallos de seguridad reportados.
- Puede escanear archivos de bloqueo (lockfiles), imágenes de contenedores y carpetas de proyectos.
- Soporta muchos lenguajes y gestores de paquetes, como npm, Python, Go, Java, PHP, entre otros.

Suposiciones:
- Es una herramienta gratuita para cualquier persona o empresa: sin confirmar (el material no muestra la licencia ni los precios).

## Qué cambió
Hechos (de la versión 2.7.1 a la 2.8.0):
- Se agregó un nuevo formato de reporte llamado `cyclonedx-1`.
- Los formatos antiguos `cyclonedx-1-4`, `cyclonedx-1-5`, `cyclonedx-1-6` y `cyclonedx-1-7` dejaron de recomendarse y ahora muestran una advertencia.
- Los reportes en HTML ahora incluyen la versión del escáner.
- Se mejoró el consumo de memoria al escanear sin conexión (modo offline).
- Se agregaron detectores para más tipos de paquetes y secretos (por ejemplo, OpenSSH, ld.so.preload, claves de PayPal, SAP, IBM Cloud, etc.).
- Se corrigieron errores en reportes CycloneDX, SPDX, escaneo de imágenes de contenedores, manejo de versiones de Go y más.
- Se actualizó la documentación para usar CycloneDX versión 1.7.
- Se ajustaron los flujos de integración continua (CI) para no guardar credenciales al descargar el código.
- Se actualizaron librerías internas que usa el programa.

Suposiciones:
- Todos los cambios funcionan correctamente en todos los sistemas operativos: sin confirmar (el material menciona mejoras para Windows y Mac, pero no prueba general).

## Cosas útiles
Hechos:
- Es de código abierto y se puede descargar y usar desde su repositorio público.
- Genera reportes en varios formatos: tabla, HTML, texto vertical, JSON, Markdown, SARIF, anotaciones de GitHub, CycloneDX y SPDX.
- Tiene documentación para usarlo en GitHub Actions (archivo docs/github-action.md).
- Puede ejecutarse sin conexión a internet si se tiene una copia local de la base de datos.
- Puede mostrar un reporte HTML en el navegador local con la opción `--serve`.
- El código fuente incluye ejemplos y paquetes reutilizables en Go para integrar el escaneo en otros programas.

Suposiciones:
- Todas las funciones y APIs descritas están disponibles sin costo: sin confirmar.

## Avisos
Hechos:
- Está escrito en Go, así que para compilarlo desde el código se necesita tener Go instalado.
- Para funcionar normalmente necesita conexión a internet para consultar https://osv.dev, salvo que se use el modo offline con una base de datos local.
- Algunos formatos de reporte antiguos están deprecados y pueden dejar de funcionar en el futuro.
- El escaneo de imágenes de contenedores puede requerir archivos tarball o acceso a registros de contenedores.
- El material no incluye el archivo de licencia, por lo que no se puede confirmar bajo qué condiciones se puede usar.
- No se mencionan costos explícitos, pero al ser un proyecto público de Google es probable que sea gratuito.

Suposiciones:
- La API de osv.dev se puede usar sin límites y sin pagar: sin confirmar.
- No hay costos ocultos para uso comercial: sin confirmar.

## ¿Sirve para sus proyectos?
Sí.
Por qué:
- Para apps web: sirve para revisar si las librerías que usa el sitio web tienen vulnerabilidades conocidas antes de ponerlo en producción.
- Para automatizaciones: se puede integrar en procesos de integración continua (CI/CD), como GitHub Actions, y generar reportes automáticos en varios formatos.
- Para proyectos personales con IA gratis: no es una herramienta de inteligencia artificial ni se conecta a modelos de IA, pero puede revisar las dependencias externas de esos proyectos si usan librerías de programación comunes.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
