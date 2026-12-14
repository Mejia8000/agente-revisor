# google/osv-scanner

_Se revisaron los cambios: 4 commits, 4 archivos._

EN UNA LÍNEA: Escáner de seguridad que detecta paquetes vulnerables en tu código y que se actualizó con nuevas versiones de librerías internas.

UTILIDAD: Media

## Qué es
Es un programa creado por Google (escrito en el lenguaje Go) que busca fallos de seguridad conocidos en las librerías, archivos de dependencias (como `requirements.txt` de Python) e imágenes de contenedores que utilizas en tus programas. Para saber qué fallos existen, consulta la base de datos abierta de vulnerabilidades de `https://osv.dev`.

## Qué cambió
En esta actualización no se agregaron funciones nuevas para el usuario final, sino tareas de mantenimiento:
- Se actualizaron varias librerías internas del proyecto (incluyendo una actualización de seguridad en `filippo.io/edwards25519` y mejoras en `osv-scalibr`).
- Se actualizaron las pruebas automáticas del sistema, reflejando que ahora detecta nuevas vulnerabilidades y arreglos en paquetes de prueba de Ubuntu y Python (por ejemplo, en `flask`).

## Cosas útiles
- **Herramienta gratuita:** Permite revisar si las dependencias de tus proyectos tienen fallos de seguridad conocidos sin pagar licencias.
- **Base de datos abierta:** Utiliza la información pública y gratuita del servicio `osv.dev`.

## Avisos
- **Requisitos:** Para usarlo desde el código fuente necesitas tener instalado el lenguaje Go; también existen ejecutables ya compilados (*sin confirmar* en este texto, pero habitual en este tipo de proyectos).
- **Licencia:** El repositorio no incluye el texto de su licencia en este fragmento (*sin confirmar*, habitualmente software libre de Google).
- **Costos:** La herramienta y las consultas a la base de datos son gratuitas.
- **Límites:** Solo detecta vulnerabilidades que ya han sido descubiertas y registradas públicamente en la base de datos; no detecta errores nuevos o código malicioso propio.

## ¿Sirve para sus proyectos?
**Sí.** 
Aunque no es una inteligencia artificial ni un conector de modelos, es muy útil como herramienta de apoyo. Te sirve para auditar automáticamente las librerías de tus aplicaciones web, conectores y scripts de automatización (por ejemplo, si programas en Python o JavaScript), asegurándote de que no estés usando paquetes desactualizados que tengan agujeros de seguridad graves.
