# google/guava

_Se revisaron los cambios: 2 commits, 6 archivos._

EN UNA LÍNEA: Google actualizó su librería Java Guava para rechazar ciertos identificadores de alcance en direcciones IP y actualizó una lista de dominios públicos.
UTILIDAD: baja

## Qué es
Hecho: Guava es una colección de librerías básicas para el lenguaje Java, creada por Google. Tiene 51,928 estrellas en GitHub.
Hecho: Existen versiones para Java estándar y para Android.
Suposición (sin confirmar): ninguna.

## Qué cambió
Hecho: Se actualizaron los datos de la "Public Suffix List" (lista de sufijos públicos de internet).
Hecho: En la clase InetAddresses, ahora se rechazan los identificadores de alcance (scope IDs) cuando la dirección es IPv6 con una IPv4 mapeada dentro, por ejemplo "::ffff:c000:201%1".
Hecho: Se agregó una prueba que confirma que esas direcciones no son válidas y que lanzan un error.
Hecho: Se reorganizó el código interno para detectar direcciones IPv4 mapeadas sin repetir lógica.
Suposición (sin confirmar): este cambio evita errores o problemas de seguridad al procesar direcciones de red.

## Cosas útiles
Hecho: Es una librería gratuita y de código abierto para Java.
Hecho: Incluye pruebas de código (como InetAddressesTest) que muestran cómo validar direcciones IP.
Suposición (sin confirmar): esos ejemplos de prueba se pueden copiar y reutilizar en otros proyectos Java.

## Avisos
Hecho: Se necesita saber programar en Java para usarla.
Hecho: El material no menciona la licencia, los costos ni los requisitos exactos de instalación.
Hecho: No es una herramienta de inteligencia artificial, ni un conector de API listo, ni una plataforma de automatización web.
Hecho: Si una aplicación ya aceptaba direcciones con identificadores de alcance, este cambio podría hacer que dejaran de funcionar.
Suposición (sin confirmar): ninguna.

## ¿Sirve para sus proyectos?
No. Sus proyectos se centran en IA gratis, conectores a APIs, apps web y automatizaciones. Este repositorio es una librería general de Java y el cambio mostrado solo corrige el manejo de direcciones IP. No ofrece modelos de IA, conectores listos ni herramientas de automatización web. Solo sería útil si están programando en Java y necesitan validar direcciones de red.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
