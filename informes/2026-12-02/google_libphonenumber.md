# google/libphonenumber

_Se revisaron los cambios: 5 commits, 63 archivos._

EN UNA LÍNEA: Google actualizó su librería gratuita para validar y formatear números de teléfono de muchos países.
UTILIDAD: alta

## Qué es
Es una librería de Google escrita en Java, C++ y JavaScript. Sirve para leer, escribir, revisar y validar números de teléfono de casi cualquier país. Tiene más de 18 mil estrellas en GitHub, lo que indica que mucha gente la usa.

## Qué cambió
Hechos:
- Se preparó la versión 9.0.46 para desarrollo (los archivos de configuración pasan de 9.0.45 a 9.0.46).
- Se actualizó la información de teléfonos para los países: Argentina, Costa Rica, República Dominicana, Argelia, Georgia, Guyana, Honduras, Irlanda y Mauritania.
- Se actualizaron datos cortos de números para Costa Rica.
- Se actualizaron datos de ubicación para el código de país 504 (Honduras).
- Se actualizaron datos de compañías telefónicas para los códigos: 31 (Países Bajos), 222 (Mauritania), 592 (Guyana), 972 (Israel), 995 (Georgia) y 1809 (República Dominicana).
- Se corrigió en C++ cómo se muestra la extensión de un número en formato RFC3966, para que coincida con Java.
- Se cambiaron reglas de formato para Irlanda (números 70 y 81 ahora usan el mismo estilo).
- Se agregó la compañía "Rimatel" para Mauritania y se cambiaron nombres de compañías en Países Bajos (de T-Mobile a Odido).

Suposiciones:
- Que la versión 9.0.45 ya está lista para usar en todos los sistemas: sin confirmar (el archivo README dice que hubo problemas de despliegue y que la versión publicada sigue siendo la 8.12.57).
- Que los cambios corrigen errores reales en los números de teléfono: sin confirmar (el material solo muestra los cambios, no pruebas de que antes estuviera mal).

## Cosas útiles
- Librería lista para usar en Java, C++ y JavaScript.
- Código de ejemplo en la demostración web.
- Datos de teléfono de muchos países incluidos en el repositorio.
- Se puede reutilizar para validar si un número de teléfono es correcto antes de guardarlo o usarlo.

## Avisos
- Requisitos: hay que instalarla en el proyecto (Maven para Java, gestores de paquetes para C++ y JavaScript).
- Licencia: no se muestra la licencia en el material revisado.
- Costos: no se mencionan costos en el material.
- Límites: solo maneja números de teléfono, no otros tipos de datos.
- Riesgos: al actualizar, algunos números que antes se aceptaban pueden dejar de ser válidos o cambiar de formato.

## ¿Sirve para sus proyectos?
Sí. Es útil para proyectos personales con IA gratis, apps web y automatizaciones que necesiten revisar o formatear números de teléfono de varios países, porque es gratuita y funciona en lenguajes web comunes.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
