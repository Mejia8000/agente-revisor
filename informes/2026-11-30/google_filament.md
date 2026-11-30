# google/filament

_Se revisaron los cambios: 1 commits, 22 archivos._

EN UNA LÍNEA: Filament añade una herramienta para medir calidad y rendimiento de TAA (anti-aliasing temporal) en gráficos 3D, con visor web y soporte para Android.

UTILIDAD: baja

## Qué es
Filament es un motor de renderizado en tiempo real basado en física (PBR) de Google para Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. El cambio añade "taa_harness", una herramienta de línea de comandos para medir objetivamente la calidad visual y el costo de GPU del anti-aliasing temporal (TAA), junto con un visor web interactivo para comparar resultados.

## Qué cambió
Un commit añade bajo `tools/taa/`:
- Código C++ del harness (`taa_harness.cpp`, `taa_metrics.cpp`, `taa_metrics.h`) y sus pruebas unitarias.
- Guía de usuario (`benchmark.md`) y documentación para desarrolladores (`taa_harness.md`).
- Scripts Python: `run_android_benchmark.py` (ejecuta pruebas en Android con modo de rendimiento fijo y verificación Systrace), `taa_viewer.py` (servidor web local para inspeccionar frames), `taa_sim.py` (simulación 1D del acumulador TAA).
- Modelos de prueba `.glb` (SubpixelStar, SSRReflection, ParallaxPillar, entre otros).
- Archivos del visor web (`index.html`, `app.js`, `styles.css`).
- Un archivo de resultados de referencia (`taa_harness_baseline.json`).
- Cambios en `CMakeLists.txt` para compilar la nueva herramienta.

## Cosas útiles
- Código fuente C++ reutilizable para medir TAA en proyectos basados en Filament.
- Scripts Python gratuitos para ejecutar benchmarks en Android y ver resultados en un visor web local.
- Visor web interactivo en localhost para comparar frames, mapas de error y métricas temporales.
- Ejemplos de comandos de compilación y formato JSON de entrada/salida.
- Licencia Apache 2.0 (permisiva).

## Avisos
- Requisitos: hay que compilar Filament (CMake, Ninja); para Android se necesita SDK y NDK de Android y un dispositivo conectado con ADB.
- No es una herramienta de IA generativa ni un conector a APIs de IA.
- El visor web solo funciona en localhost (`127.0.0.1`) y es de solo lectura.
- Algunos archivos `.glb` aparecen solo por nombre en el material; su contenido binario no se muestra (sin confirmar si están completos o funcionan).
- La verificación Systrace requiere `trace_processor` de Perfetto (puede descargarse automáticamente, sin confirmar que funcione en todos los entornos).
- Licencia: Apache License 2.0.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. Esta herramienta es para medir anti-aliasing temporal en motores de renderizado 3D (Filament), no para IA, conectores a APIs de IA ni automatizaciones web generales. Solo sería útil si están desarrollando una app web o nativa con renderizado 3D propio basado en Filament y necesitan ajustar TAA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
