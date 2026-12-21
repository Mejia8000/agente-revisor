# google/tsunami-security-scanner

_Se leyeron 15,000 de 44,630 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: Tsunami es un escáner de seguridad de red de código abierto que busca vulnerabilidades graves mediante complementos.
UTILIDAD: baja

## Qué es
Hechos:
- Es un escáner de red de propósito general con un sistema de complementos extensible.
- Según su descripción, detecta vulnerabilidades de alta severidad con alta confianza.
- El código está bajo licencia Apache 2.0.
- El repositorio dice explícitamente que no es un producto oficial de Google.
- Los complementos públicos están en un repositorio separado llamado google/tsunami-security-scanner-plugins.
- Incluye definiciones de datos en formato protobuf para objetivos, servicios de red, vulnerabilidades y reportes de detección.
- Tiene un servidor de complementos en Python que se comunica mediante gRPC.
- Incluye un cliente para un servidor de devolución de llamada (callback server) usado para validar algunas vulnerabilidades.

Suposiciones (sin confirmar):
- Que sea fácil de instalar y usar sin conocimientos avanzados de seguridad.

## Qué hay nuevo
- El material no incluye notas de versión ni una lista de cambios recientes. (sin confirmar si existen novedades)

## Cosas útiles
- Código fuente de complementos en Python que se pueden reutilizar como plantilla.
- Modelos de datos listos para reportar hallazgos de vulnerabilidades (incluyen severidad, título, descripción y puntuación CVSS).
- Generador de cargas útiles (payloads) para probar fallos como ejecución remota de código, SSRF y escritura arbitraria de archivos.
- Archivos de configuración YAML de ejemplo para timeouts de red y certificados SSL.
- Licencia Apache 2.0, que permite uso gratuito, modificación y distribución.

## Avisos
- Requiere compilar y ejecutar siguiendo la documentación externa; las instrucciones completas no están en el material.
- Los complementos de escaneo no vienen incluidos en este repositorio; están en otro repositorio separado.
- El repositorio advierte que no es un producto oficial de Google.
- Se distribuye "tal cual", sin garantías.
- La configuración de ejemplo tiene activada la opción de confiar en todos los certificados SSL, lo cual puede ser inseguro en entornos reales. (sin confirmar si se recomienda para producción)
- Escanear redes o sistemas sin permiso puede ser ilegal. (sin confirmar)

## ¿Sirve para sus proyectos?
No. Tsunami no es una herramienta de inteligencia artificial, no conecta a APIs de IA y no sirve para crear modelos propios. Solo podría ser útil si quiere escanear sus propias aplicaciones web en busca de vulnerabilidades, pero necesita tener permiso para hacerlo y conocimientos de seguridad.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
