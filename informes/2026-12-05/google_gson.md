# google/gson

_Se revisaron los cambios: 3 commits, 14 archivos._

EN UNA LÍNEA: Gson es una biblioteca de Java que convierte objetos Java a texto JSON y viceversa.

UTILIDAD: media

## Qué es
Hechos:
- Es un proyecto de Google llamado gson.
- Tiene 24.234 estrellas en GitHub.
- Está escrito en Java.
- Su función es convertir objetos Java a JSON y leer JSON para crear objetos Java.
- Los archivos de construcción usan Java 17 y Java 21.

Suposiciones:
- Es gratis de usar. (sin confirmar)
- No tiene costo por descargarla. (sin confirmar)

## Qué cambió
Hechos:
- Se actualizaron versiones de herramientas automáticas de GitHub (GitHub Actions) para preparar Java y escanear código.
- Se mejoró cómo la biblioteca lee números grandes como BigDecimal y BigInteger desde JSON.
- Se agregaron pruebas para verificar que esas conversiones funcionan bien.
- Se corrigió un error al leer una máscara de bits (bit 31) en datos de protobuf.
- Se evitó convertir algunos números a texto y luego a número otra vez, para ahorrar trabajo.

Suposiciones:
- Estos cambios hacen la biblioteca más rápida. (sin confirmar)
- Los cambios no rompen programas que ya usan Gson. (sin confirmar)

## Cosas útiles
Hechos:
- El material incluye ejemplos de código de prueba para convertir BigDecimal y BigInteger.
- Muestra cómo leer números directamente desde JSON sin convertirlos a texto primero.
- Es una biblioteca lista para usar en proyectos Java.

Suposiciones:
- Se puede reutilizar ese código en otros proyectos Java. (sin confirmar)
- Sirve para conectar con APIs que devuelven JSON. (sin confirmar)

## Avisos
Hechos:
- Solo sirve si se programa en Java.
- Los archivos de construcción requieren Java 17 o Java 21.
- El material no menciona la licencia.

Suposiciones:
- La licencia permite uso gratuito en proyectos personales. (sin confirmar)
- No hay límites de uso ni costos ocultos. (sin confirmar)
- Es seguro usarlo en apps web. (sin confirmar)

## ¿Sirve para sus proyectos?
No, salvo que usen Java. El material solo muestra una biblioteca para Java y no menciona inteligencia artificial, conectores sin código ni automatizaciones que no requieran programación.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
