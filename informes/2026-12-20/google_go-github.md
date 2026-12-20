# google/go-github

_Se revisaron los cambios: 3 commits, 10 archivos._

EN UNA LÍNEA: Actualización de la librería de Go para GitHub que añade gestión de colaboradores en Copilot Spaces, mejora la espera tras límites de uso y renombra estructuras de GitHub Pages.

UTILIDAD: Baja

## Qué es
Es una librería escrita en el lenguaje de programación Go (`google/go-github`) que permite conectar programas con la API de GitHub para automatizar tareas (gestionar repositorios, páginas, organizaciones y permisos).

## Qué cambió
- **Gestión de colaboradores en Copilot Spaces:** Se agregaron nuevas funciones para listar, invitar, modificar roles (lector, escritor, administrador) y eliminar colaboradores (usuarios o equipos) en los espacios de trabajo de Copilot dentro de una organización.
- **Soporte de fechas en reintentos (`Retry-After`):** El código ahora entiende si GitHub o un servidor intermedio responde con una fecha exacta para esperar cuando se alcanza el límite de peticiones, en lugar de aceptar únicamente una cantidad de segundos.
- **Cambio incompatible en GitHub Pages:** Se renombraron las estructuras de datos `PagesUpdate` a `UpdatePagesRequest` y `PagesUpdateWithoutCNAME` a `UpdatePagesGHESRequest`. Además, ahora se pasan por valor en lugar de puntero, lo que romperá el código antiguo de quien las estuviera usando.

## Cosas útiles
- **Código reutilizable en Go:** En el archivo `copilot.go` hay una técnica útil para leer y escribir JSON en Go cuando un objeto puede ser de dos tipos distintos (usuario o equipo) usando `UnmarshalJSON` y `MarshalJSON`.
- No incluye modelos de IA ni APIs gratuitas para descargar o consultar directamente.

## Avisos
- **Requisitos:** Requiere programar en el lenguaje Go.
- **Costos:** Aunque la librería de Go es de código abierto y gratuita, el uso de GitHub Copilot en organizaciones requiere una suscripción de pago en GitHub.
- **Riesgo de rotura (Breaking change):** Si actualizas la librería y ya utilizabas las funciones para modificar GitHub Pages, tendrás que renombrar las estructuras en tu código para que vuelva a compilar.
- **Límites:** El control de `Retry-After` recuerda que la API de GitHub bloquea temporalmente las peticiones si se excede la tasa de uso permitida.

## ¿Sirve para sus proyectos?
No. 
Por qué: Esta librería es solo un conector para controlar la plataforma GitHub desde código en Go. No te da acceso a modelos de inteligencia artificial propios ni gratuitos (Copilot en organizaciones es un servicio de pago), y si no estás programando tus proyectos o automatizaciones específicamente en Go para administrar cuentas de GitHub, no tiene utilidad directa para ti.
