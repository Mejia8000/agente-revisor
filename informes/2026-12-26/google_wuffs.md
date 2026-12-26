# google/wuffs

_Se leyeron 15,000 de 126,758 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: Wuffs es un lenguaje y biblioteca de Google para decodificar y codificar formatos de archivo de forma segura y rápida, entregando código C listo para usar.
UTILIDAD: baja

## Qué es
Hechos:
- Wuffs es un lenguaje de programación seguro en memoria y una biblioteca estándar escrita en ese lenguaje.
- Sirve para leer, decodificar y codificar formatos de archivo no confiables, como imágenes, audio, video, fuentes y archivos comprimidos.
- Puede generar código C que otros proyectos pueden usar como cualquier biblioteca C, sin necesidad de instalar el lenguaje Wuffs.
- Las pruebas de seguridad se hacen al compilar, no mientras el programa corre. Si compila, no tiene desbordamientos de buffer, desbordamientos de enteros ni punteros nulos para esos casos.
- No puede leer archivos directamente ni asignar memoria por sí mismo; quien lo llama se encarga del ingreso y salida de datos.
- La versión estable más reciente es la 0.3 de abril de 2023.
- Su código está bajo licencias MIT y Apache 2.0.
- El README dice que no es un producto oficial de Google, aunque el código pertenece a Google.
- El decodificador GIF de Wuffs ya se usa en Google Chrome desde junio de 2021.

Suposiciones:
- Ninguna en esta sección.

## Qué hay nuevo
Hechos:
- El README menciona la versión 0.3 (abril 2023) como la última estable.
- No hay un registro de cambios detallado en el material proporcionado más allá de eso.

Suposiciones:
- Que la versión 0.3 trae mejoras respecto a versiones previas: sin confirmar.

## Cosas útiles
Hechos (gratis y reutilizables):
- Código C transpilado en la carpeta `release/c`, listo para incluir en proyectos C/C++.
- Ejemplos de código en las carpetas `example` y `hello-wuffs-c`, por ejemplo un programa que lee un archivo `.gz` con `gcc ./example/zcat/zcat.c`.
- Scripts de compilación: `build-all.sh`, `build-example.sh`, `build-fuzz.sh`.
- Snippets de C listos para copiar: `basic-handsum-decode.c`, `parse-color.c`, `uncompng.c`.
- Bindings para Python mencionados: `dev0x13/pywuffs` (enlace externo).
- Ejemplos de scripts en Go para convertir imágenes (PNG, GIF, NIE, etc.).

Suposiciones:
- Que los ejemplos de C se pueden compilar directamente con gcc sin configuración extra: sin confirmar.

## Avisos
Hechos:
- Es versión 0.x: no tendrá soporte a largo plazo y las versiones nuevas no prometen compatibilidad.
- El README advierte que el compilador tiene errores y que la verificación de seguridad necesita más trabajo.
- No es un lenguaje de propósito general: solo sirve para bibliotecas específicas, no para escribir programas completos.
- No puede hacer llamadas al sistema (syscalls), leer archivos ni reservar memoria; el programa que lo usa debe manejar el ingreso y salida de datos.
- Algunos ejemplos necesitan bibliotecas adicionales, por ejemplo lxcb o SDL2 para visores de imágenes.
- Licencia: MIT y Apache 2.0.
- No es un producto oficial de Google.

Suposiciones:
- Que usar Wuffs en un proyecto web o de IA requeriría escribir código en C o integrar bibliotecas C: sin confirmar.

## ¿Sirve para sus proyectos?
No.
Por qué: Sus proyectos son de IA gratis, conectores a APIs, apps web y automatizaciones. Wuffs está hecho para decodificar y codificar archivos de forma muy segura y rápida en C/C++, no para crear conectores a APIs, modelos de IA ni automatizaciones web. Solo le sería útil si esos proyectos necesitan procesar muchos archivos de imagen, video o comprimidos con bajo consumo de memoria y sin riesgos de desbordamiento, y si pueden usar código C.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
