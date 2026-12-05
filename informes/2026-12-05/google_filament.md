# google/filament

_Se revisaron los cambios: 5 commits, 24 archivos._

EN UNA LÍNEA: Filament es un motor gratuito de gráficos 3D en tiempo real para móviles, escritorio y web.
UTILIDAD: baja
## Qué es
Hechos:
- Es un repositorio de Google llamado filament con 20,841 estrellas.
- Es un motor de renderizado en tiempo real basado en física (PBR).
- Soporta Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2.
- La versión actual en los archivos es 1.81.1.
- Tiene licencia Apache 2.0 (se menciona en los archivos de iOS y en el nuevo archivo de prueba).

Suposiciones:
- Que la versión 1.81.2 que aparece en las notas será la próxima versión pública: sin confirmar.

## Qué cambió
Hechos:
- Se lanzó la versión 1.81.1.
- Se actualizaron los números de versión en Android (Gradle), iOS (CocoaPods) y web (package.json).
- Se corrigió un error en filagui con Dear ImGui 1.92.9 donde no se dibujaba nada.
- Se agregó una sección `.note.GNU-stack` en ensamblador generado y trampolines de Linux para no marcar el ejecutable como needing stack ejecutable.
- Se corrigió `AssetLoader::destroyAsset()` para destruir directamente el componente de transformación de cada raíz de instancia.
- `HeadlessDisplayManager` ahora espera antes de reintentar un frame rechazado en modo sin pantalla.
- En Vulkan, `readPixels` ahora incluye una barrera de memoria para que el host pueda leer los datos copiados.
- Se agregaron pruebas para la fábrica de diseños de descriptores (`HwDescriptorSetLayoutFactory`) para que diseños con distintos índices de enlace no se confundan.
- Se actualizaron ejemplos de código en la documentación (GLSL y C++) con cambios de formato y pequeños ajustes de sintaxis.
- Se cambiaron configuraciones de pruebas de renderizado en Android (se agregó el modelo "damaged_helmet" a muchos presets, se ajustaron cámaras, anti-aliasing, sombras, bloom, etc.).
- En el código de validación de Android, los ajustes de renderizado ahora van dentro de un bloque `gltf_test` y se agregan valores predeterminados de luz solar del ModelViewer.

Suposiciones:
- Que estos cambios corrigen errores reales reportados por usuarios: sin confirmar (el material no menciona reportes de errores específicos).
- Que los cambios en la documentación modifican el comportamiento del motor: sin confirmar (la mayoría parecen ser solo cambios de formato de resaltado de código).

## Cosas útiles
- Código de ejemplo gratuito en GLSL y C++ para iluminación basada en física, materiales, sombras, iluminación ambiental y exposición (en `docs/main/filament.html`).
- Ejemplos de integración para Android (Gradle), iOS (CocoaPods) y web (JavaScript/WASM).
- Motor de código abierto bajo licencia Apache 2.0, sin costo de uso.
- Soporte para WebGPU y WebGL2, lo que permite ejecutar gráficos 3D en el navegador.

## Avisos
- Requisitos: se necesita saber programar en C++, entender shaders GLSL y desarrollo gráfico; no es una herramienta lista para usar sin código.
- Licencia: Apache 2.0 (permite uso gratuito, pero hay que incluir avisos de licencia).
- Costos: gratis (código abierto).
- Límites: es solo un motor de gráficos 3D; no incluye modelos de IA, no genera texto ni imágenes con IA, y no es un conector de APIs.
- Riesgos: cambiar de versión (por ejemplo, de 1.81.0 a 1.81.1) puede requerir ajustes en los proyectos que lo usen.

## ¿Sirve para sus proyectos?
No. Sus proyectos son de IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Filament es un motor de renderizado 3D, no una herramienta de IA ni de automatización. Aunque puede usarse en apps web mediante WebGL2 o WebGPU, no sirve para conectar APIs de IA ni ejecutar modelos propios de IA. Solo sería útil si sus apps web necesitan gráficos 3D en tiempo real.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
