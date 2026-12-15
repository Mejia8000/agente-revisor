# google/libphonenumber

_Se revisaron los cambios: 2 commits, 20 archivos._

EN UNA LÍNEA: Google actualizó su librería para leer, escribir y validar números de teléfono de muchos países en Java, C++ y JavaScript.
UTILIDAD: media

## Qué es
Hecho: Es una librería de Google para analizar, formatear y validar números de teléfono internacionales.
Hecho: Está disponible en Java, C++ y JavaScript.
Hecho: El repositorio tiene 18,406 estrellas.

## Qué cambió
Hecho: En C++, PhoneNumberMatcher ya no copia el resto del texto para cada candidato al buscar números (cambio #4120).
Hecho: En AsYouTypeFormatter (Java, C++ y JavaScript), el formato no se desactiva cuando la plantilla está vacía (cambio #4124).
Hecho: Se agregó metadata de prueba para Chile (código 56) en Java, JavaScript y XML.
Suposición sin confirmar: Que estos cambios hacen que la librería sea más rápida en textos largos con muchos números falsos.
Suposición sin confirmar: Que el cambio en AsYouTypeFormatter corrige un error donde la posición guardada se volvía incorrecta.

## Cosas útiles
- Pruebas de código en C++, Java y JavaScript que se pueden copiar y adaptar para dar formato dígito a dígito o buscar números en textos largos.
- La librería está en un repositorio público de Google.

## Avisos
- Se necesita saber programar en Java, C++ o JavaScript para usarla.
- El material no menciona la licencia, los costos ni los límites exactos de uso.
- No es una herramienta de inteligencia artificial.

## ¿Sirve para sus proyectos?
Sí, si sus apps web o automatizaciones necesitan validar, formatear o buscar números de teléfono de varios países.
No, si solo buscan conectores a APIs de IA o modelos propios, porque esta librería no tiene relación con IA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
