# google/filament

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: Filament es un motor de gráficos 3D en tiempo real para varias plataformas, y ahora sus librerías para Android funcionan en más versiones de ese sistema.
UTILIDAD: baja

## Qué es
Filament es un motor de renderizado basado en física que funciona en tiempo real. Soporta Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. Tiene 20 888 estrellas en GitHub.

## Qué cambió
Hechos:
- Se modificó la publicación de los AAR de Filament para Android para que apps con compileSdk menor a 37 puedan usarlos.
- El minCompileSdk de esos AAR ahora es 21 en lugar de 37.
- Se agregó una configuración en el archivo de construcción de Android para establecer ese valor.
- Se actualizaron las notas de la próxima versión con este cambio.

Suposiciones:
- Que este cambio evita fallos en aplicaciones existentes que usan versiones antiguas de Android (sin confirmar).
- Que todos los AARs publicados ya incluyen este ajuste (sin confirmar).

## Cosas útiles
- Ejemplo de código para configurar `minCompileSdk` en proyectos de Android con Gradle, reutilizable en otras librerías.
- Motor de renderizado 3D disponible públicamente en GitHub.

## Avisos
- Requiere conocimientos de desarrollo nativo (C++, Gradle, Android NDK) para usarlo en Android.
- No es una herramienta de inteligencia artificial ni de conectores a APIs.
- El cambio reciente solo afecta a Android, no a las otras plataformas.
- No se especifica en el material revisado la licencia, costos exactos ni límites de uso (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos se centran en IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Filament es un motor de gráficos 3D, no está relacionado con IA ni con automatizaciones, salvo que necesite renderizar gráficos tridimensionales en una app o sitio web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
