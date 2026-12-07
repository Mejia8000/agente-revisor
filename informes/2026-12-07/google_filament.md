# google/filament

_Se revisaron los cambios: 5 commits, 206 archivos._

EN UNA LÍNEA: Actualización del motor de gráficos 3D Filament que optimiza el manejo de sombras en materiales, ajusta formatos en OpenGL y repara pruebas automáticas.

UTILIDAD: Baja

## Qué es
Filament es un motor de renderizado de gráficos 3D en tiempo real enfocado en iluminación realista (PBR). Es de código abierto, creado por Google, y funciona en Android, iOS, Windows, Linux, macOS, WebGL2 y WebGPU.

## Qué cambió
* **Optimización de sombras:** La función para recibir sombras en los materiales (SRE) dejó de ser una variante independiente y pasó a ser una constante interna (`RUNTIME_CONFIG_HAS_SHADOWING`). 
* **Compatibilidad de materiales:** Los materiales configurados con `variantFilter: [vsm]` ahora siguen dibujándose sin sombras en vistas compatibles, en lugar de dar un error por variante faltante.
* **Versión de materiales actualizada:** Se incrementó el identificador de versión de materiales (`MATERIAL_VERSION`) de 81 a 82.
* **Ajuste en OpenGL:** Se cambió el formato para `DEPTH24_STENCIL8` a `GL_DEPTH_STENCIL`.
* **Limpieza y mantenimiento:** Se eliminaron archivos viejos de documentación de la librería externa Draco y se hicieron más tolerantes a fallos los scripts de caché de compilación (`ccache`) en Windows dentro de GitHub Actions.

## Cosas útiles
* Código matemático y ejemplos de sombreadores en GLSL/C++ para iluminación avanzada (cálculo de reflejos, luz difusa y armónicos esféricos) dentro de su documentación técnica.
* No incluye modelos ni APIs de inteligencia artificial.

## Avisos
* **Incompatibilidad / Acción requerida:** Requiere recompilar obligatoriamente todos los materiales binarios (`.filamat`), ya que la versión interna subió a 82.
* **Requisitos:** Requiere conocimientos de programación gráfica de bajo nivel (C++, Vulkan, Metal, OpenGL o WebGPU).
* **Licencia y costo:** Es gratuito y de código abierto (licencia Apache 2.0).

## ¿Sirve para sus proyectos?
No. Filament está pensado exclusivamente para gráficos y videojuegos 3D en tiempo real. No ofrece conectores para APIs de inteligencia artificial, no gestiona modelos de IA, ni incluye herramientas para automatizaciones o desarrollo de aplicaciones web tradicionales (salvo que la app requiera específicamente un lienzo 3D pesado con renderizado nativo; *sin confirmar*).
