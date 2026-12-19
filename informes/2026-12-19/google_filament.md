# google/filament

_Se revisaron los cambios: 1 commits, 4 archivos._

EN UNA LÍNEA: Google actualizó Filament, su motor de renderizado 3D, para aceptar más tipos de imágenes externas en Android con Vulkan.

UTILIDAD: baja

## Qué es
Filament es un motor de renderizado en tiempo real basado en física (PBR). Sirve para crear gráficos 3D realistas en Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. El repositorio tiene 20 904 estrellas.

## Qué cambió
Se modificó el código de Vulkan para Android (AHardwareBuffer), que es una forma de compartir memoria gráfica en ese sistema. Los cambios son:
- Ahora el programa lee los límites del dispositivo antes de validar una imagen externa.
- Se aceptan imágenes con varias capas (hasta 255) y cubemaps (imágenes de 6 caras para entornos 3D), siempre que sean cuadradas, tengan al menos 6 capas y el número de capas sea múltiplo de 6.
- Se permite que el tamaño de memoria asignada sea cero en algunos controladores, como el emulador de Android Goldfish/gfxstream, sin rechazar la imagen de inmediato (sin confirmar que esto evite errores en todos los casos).
- Se actualizaron las pruebas unitarias para probar estos nuevos casos.
- Antes se rechazaba cualquier imagen con cubemap o varias capas; ahora solo se rechazan las que no cumplen las reglas nuevas.

Suposición: que estos cambios hacen que Filament funcione en más dispositivos Android sin errores (sin confirmar).

## Cosas útiles
- Código en C++ para validar imágenes externas de Android en Vulkan (archivos VulkanPlatformAndroid.cpp, Image.cpp e Image.h).
- Pruebas de ejemplo en test_VulkanExternalImageFallback.cpp que se pueden reutilizar como referencia.
- Motor de renderizado gratuito y de código abierto de Google.

## Avisos
- Solo aplica a Android con Vulkan y AHardwareBuffer.
- El número de capas está limitado a 255 porque el sistema las guarda como un número de un solo byte.
- Los cubemaps requieren imágenes cuadradas y capas en múltiplos de 6.
- El material no menciona licencia, costos ni requisitos de instalación.
- No se sabe si este cambio ya está en una versión publicada o solo en el código fuente (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos se centran en IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Filament es un motor de gráficos 3D, no una herramienta de IA ni un conector de APIs. Solo sería útil si necesitan renderizado 3D en una app o juego, lo cual no parece ser el enfoque principal de sus proyectos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
