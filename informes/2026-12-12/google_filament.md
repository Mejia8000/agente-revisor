# google/filament

_Se revisaron los cambios: 3 commits, 9 archivos._

EN UNA LÍNEA: Filament es un motor de renderizado 3D en tiempo real de Google que funciona en Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2.

UTILIDAD: baja

## Qué es
- Filament es un motor de renderizado en tiempo real basado en reglas físicas (PBR) creado por Google.
- Soporta varias plataformas: Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2.
- El repositorio tiene 20 866 estrellas en GitHub.

## Qué cambió
Hechos del material:
- En las pruebas de renderizado de Android, se ajustaron las tolerancias para comparar imágenes generadas con imágenes de referencia. Se eliminaron dos ajustes previos llamados `relaxed_tolerance` y `noisy_tolerance` de muchas pruebas.
- Se modificó la caché de tuberías de renderizado (pipeline cache) para WebGPU:
  - La clave que identifica cada tubería ahora ocupa menos espacio en memoria.
  - Ya no se usa el desplazamiento físico del buffer de vértices (`bufferOffset`) para crear la clave, porque ese dato se envía por separado al dibujar.
  - Se ignoran ajustes de renderizado que no se usan, como la configuración de profundidad cuando no se solicita un buffer de profundidad.
  - Se agregó un archivo de prueba nuevo: `test_WebGPUPipelineCache.cpp`.
- Se cambió un material de corrección de color (`colorGradingAsSubpass.mat`) para que funcione mejor en WebGPU, que no soporta subpasos de renderizado.
- Se actualizó el script de Python `recalculate.py`, usado para revisar y actualizar paquetes de pruebas visuales en formato ZIP.

## Cosas útiles
- Código fuente disponible gratuitamente en GitHub.
- Soporte para WebGPU y WebGL2, que permite renderizado 3D en navegadores web.
- Script de Python `recalculate.py` para automatizar comparaciones de imágenes renderizadas.
- Ejemplo de código C++ para manejar tuberías de renderizado en WebGPU (`WebGPUPipelineCache.cpp` y su prueba).
- Ejemplo de archivo JSON para configurar pruebas de renderizado en Android.

## Avisos
- Es un motor gráfico 3D complejo escrito principalmente en C++. No es una herramienta de inteligencia artificial.
- Se necesita conocimiento de C++ y de gráficos por computadora para usarlo.
- El material muestra que el archivo de prueba nuevo usa la licencia Apache 2.0. No se revisó la licencia completa del repositorio con este solo material (sin confirmar si aplica a todo el código).
- WebGPU no soporta subpasos de renderizado, según se indica en el código del material.
- Los cambios son internos de WebGPU y del sistema de pruebas; pueden no ser relevantes si no se usa ese backend.

## ¿Sirve para sus proyectos?
No.
- No está diseñado para inteligencia artificial, conectores a APIs de IA ni modelos propios de IA.
- Para apps web, soporta WebGPU y WebGL2, pero es un motor 3D pesado y complejo, no una herramienta sencilla para páginas web comunes.
- Para automatizaciones, solo incluye scripts muy específicos de pruebas visuales de renderizado, no automatización general.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
