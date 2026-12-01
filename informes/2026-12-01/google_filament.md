# google/filament

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: Google simplificó la validación de claves de materiales en Filament, su motor de gráficos 3D en tiempo real.
UTILIDAD: baja

## Qué es
Filament es un motor de renderizado gráfico en tiempo real basado en física. Funciona en Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. Tiene 20 828 estrellas en GitHub.

## Qué cambió
Se simplificó la validación de las claves de especificación dinámica (dynamic spec key validation).
- Antes: se revisaban varias condiciones por separado (iluminación dinámica, luces direccionales, niebla, etc.) y había una comprobación extra para la niebla en otro archivo.
- Ahora: se usa una función de filtrado que borra los bits que no sirven y luego se compara si el resultado es igual a la entrada original. Si no es igual, se rechaza.
- Se agregó una nota de que esa función solo debe borrar bits, nunca agregar nuevos.
- Se eliminó la comprobación separada de niebla en MaterialDefinition.cpp (sin confirmar si esto cambia el comportamiento para materiales con niebla).

## Cosas útiles
- Código fuente abierto de Google.
- Ejemplo de código reutilizable: funciones `filterProgramSpecKey` y `isValidProgramSpecKey` en `DynamicSpecConstKey.h`.
- Soporte para gráficos 3D en la web con WebGPU y WebGL2.

## Avisos
- Es un motor de gráficos 3D, no una herramienta de inteligencia artificial.
- Requiere conocimientos de C++ y gráficos por computadora.
- No se menciona la licencia en el material proporcionado (sin confirmar si es gratuita para todos los usos).
- No se describen costos ni límites de uso (sin confirmar).
- El impacto en el rendimiento no se menciona (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son de IA gratis, conectores a APIs, apps web y automatizaciones. Filament es un motor de renderizado 3D, así que no es útil para esos casos salvo que necesite gráficos 3D avanzados en una app web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
