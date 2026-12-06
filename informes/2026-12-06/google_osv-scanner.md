# google/osv-scanner

_Se revisaron los cambios: 1 commits, 0 archivos._

EN UNA LÍNEA: Es una herramienta en Go que revisa las librerías de tus programas para avisarte si tienen fallos de seguridad conocidos.

UTILIDAD: Media

## Qué es
Es un escáner de seguridad creado por Google y escrito en el lenguaje de programación Go. Su función es revisar los archivos de dependencias de tus proyectos y contrastarlos con la base de datos pública de vulnerabilidades de osv.dev para avisarte si estás usando componentes inseguros.

## Qué cambió
Solo hubo un cambio técnico de mantenimiento interno: se actualizaron las versiones bloqueadas de las dependencias que usa el propio proyecto (mantenimiento del archivo *lock* en el cambio #3359). No se agregaron funciones nuevas para el usuario.

## Cosas útiles
- **Herramienta gratuita:** Permite auditar la seguridad del código y las librerías de terceros sin costo.
- **Acceso a datos abiertos:** Utiliza la información pública de vulnerabilidades provista por el servicio web osv.dev.

## Avisos
- **Requisitos:** Requiere ejecutar la herramienta mediante línea de comandos (generalmente necesitas tener Go instalado, descargar el archivo ejecutable o usar contenedores como Docker, *sin confirmar en este texto pero habitual en este tipo de herramientas*).
- **Límites:** Solo avisa sobre fallos ya conocidos y registrados en osv.dev; no detecta errores que tú mismo cometas al escribir tu propio código.
- **Costos y Licencia:** Es software libre gratuito respaldado por Google (tipo de licencia exacta no especificada en el texto, *sin confirmar*).

## ¿Sirve para sus proyectos?
Sí. Aunque no genera contenido con inteligencia artificial ni incluye modelos propios, es útil para tus aplicaciones web y automatizaciones, ya que te permite revisar de forma automática que las librerías externas que conectas a tus proyectos no tengan vulnerabilidades de seguridad conocidas.
