# google/filament

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: Filament es un motor de gráficos 3D en tiempo real para varios sistemas, y este cambio evita copiar datos innecesariamente al guardar configuraciones de programas gráficos.

UTILIDAD: baja

## Qué es
Hechos:
- Filament es un motor de renderizado basado en física en tiempo real.
- Funciona en Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2.
- El repositorio tiene 20,929 estrellas.
- El cambio afecta al archivo filament/src/LocalProgramCache.cpp y a su prueba en filament/test/test_LocalProgramCache.cpp.
- Se modificó la función setConstants para no copiar datos si los valores no cambiaron.

Suposiciones:
- Ninguna.

## Qué cambió
Hechos:
- Un solo commit llamado "LocalProgramCache: skip copy when unchanged (#10952)".
- Ahora el código revisa cada valor antes de copiarlo. Si el valor es igual al que ya está guardado, no hace la copia ni actualiza el programa.
- Se agregaron pruebas automáticas que comprueban que: valores sin cambios, listas vacías y nombres desconocidos no modifican el programa guardado en caché.
- Las pruebas crean un material con constantes tipo verdadero/falso, número entero y número decimal.

Suposiciones:
- Que este cambio mejora el rendimiento o usa menos memoria: sin confirmar.

## Cosas útiles
Hechos:
- Ejemplo de código en C++ para crear un material con constantes y probar cambios en el caché de programas.
- Ejemplo de cómo iniciar un motor de prueba sin tarjeta gráfica real (backend NOOP).
- Soporte para WebGPU y WebGL2 (según la descripción del repositorio).

Suposiciones:
- Que este código se puede copiar y usar en otros proyectos: sin confirmar.

## Avisos
Hechos:
- El código está en C++.
- No se muestra la licencia, los costos ni los límites de uso en el material proporcionado.

Suposiciones:
- Que es gratuito para proyectos personales: sin confirmar.
- Que sirve para cualquier app web: sin confirmar (WebGL2 y WebGPU son para gráficos 3D avanzados, no para páginas web comunes).

## ¿Sirve para sus proyectos?
No. Sus proyectos son de inteligencia artificial gratis, conectores a APIs, apps web y automatizaciones. Filament es un motor para dibujar gráficos 3D complejos, no para IA ni automatizaciones. Aunque puede correr en la web con WebGL2 o WebGPU, no está hecho para conectores de APIs ni para automatizaciones sencillas, y requiere saber C++ y gráficos 3D.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
