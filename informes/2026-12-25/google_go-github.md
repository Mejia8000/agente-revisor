# google/go-github

_Se revisaron los cambios: 7 commits, 13 archivos._

EN UNA LÍNEA: Esta librería de Go permite usar la API de GitHub desde programas escritos en Go.
UTILIDAD: media

## Qué es
Es una librería del lenguaje Go para llamar a la API de GitHub versión 3. Tiene más de 11 mil estrellas. Sirve para leer y escribir datos de GitHub (repositorios, usuarios, despliegues, escaneo de código, migraciones, etc.) desde programas Go.

## Qué cambió
Hechos (lo que muestra el material):
- Se actualizaron dos librerías en el ejemplo: golang.org/x/crypto de la versión 0.61.0 a 0.62.0 y golang.org/x/net de la 0.64.0 a la 0.65.0.
- Se agregaron campos nuevos a la configuración de escaneo de código: tipo de corredor, etiqueta de corredor, modelo de amenazas y horario.
- Se agregó el campo "acción" a los eventos de despliegue.
- Se agregaron campos SHA y referencia (rama o etiqueta) a las reglas de protección de despliegue.
- Se agregaron datos de ejecución, flujo de trabajo y verificación a los eventos de estado de despliegue.
- Se agregó soporte para detectar cambios de nombre de organización e invitaciones de miembros en eventos de organización.
- Se corrigió cómo se obtiene la URL de archivo de migración de usuario; ahora maneja mejor las redirecciones y cierra las respuestas.
- En la función de inicio de sesión automático (paquete scrape), ahora se detecta cuando el login falla (el formulario vuelve a mostrarse), cuando se requiere autenticación de dos factores sin código, y cuando el código de un solo uso es rechazado.
- Se agregaron pruebas automáticas para los cambios anteriores.

Suposiciones (sin confirmar):
- Que GitHub realmente envía los nuevos campos en sus respuestas.
- Que la detección de login fallido funciona igual en el sitio real de GitHub que en las pruebas simuladas.

## Cosas útiles
- Librería gratuita y de código abierto para Go.
- Ejemplos de código para conectar a la API de GitHub.
- Funciones listas para leer eventos de despliegue, escaneo de código y organización.
- Ejemplo de cómo hacer login y autenticación de dos factores en GitHub (en el paquete scrape).
- Manejo de errores y redirecciones para descargar archivos de migración.

## Avisos
- Requisito: saber programar en Go.
- Es solo para la API de GitHub, no sirve para otras plataformas.
- El paquete scrape hace login simulando un navegador; esto puede ir en contra de los términos de uso de GitHub si se usa para automatizar cuentas personales (sin confirmar).
- No se muestra el costo ni la licencia en el material (sin confirmar).
- Usar la API de GitHub tiene límites de uso según el tipo de cuenta (sin confirmar límites exactos en este material).

## ¿Sirve para sus proyectos?
Sí, solo si usan Go. Es útil para conectores a APIs y automatizaciones con GitHub, porque permite leer y enviar datos de repositorios, despliegues y organizaciones. No sirve si sus proyectos están en otro lenguaje (por ejemplo, Python, JavaScript o PHP), porque esta librería es exclusiva de Go.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
