# google/filament

_Se revisaron los cambios: 6 commits, 49 archivos._

EN UNA LÍNEA: Motor de gráficos 3D en tiempo real que se actualiza a la versión 1.81.2 con mejoras de memoria en Android, shaders más pequeños para Vulkan y modelos de prueba con licencias abiertas.

UTILIDAD: Baja

## Qué es
Filament es un motor de Google para dibujar gráficos en 3D de alta calidad (renderizado basado en física) en tiempo real. Se puede usar en teléfonos (Android, iOS), computadoras (Windows, Mac, Linux) y en páginas web (mediante WebGL2 o WebGPU).

## Qué cambió
- **Nueva versión 1.81.2:** Se actualizaron las librerías para Android, iOS y Web.
- **Correcciones en Android:** Se arregló la gestión de memoria y el cierre de recursos en el sistema de pruebas automáticas (`AutomationEngine` y `ModelViewer`), evitando fallos y fugas de memoria al destruir luces y objetos nativos.
- **Shaders de Vulkan más ligeros:** Al cambiar cómo se ordenan los datos internos (IDs en SPIR-V), los materiales para el sistema gráfico Vulkan ocupan cerca de un 15% menos de espacio.
- **Modelos de prueba reemplazados:** Se eliminaron modelos 3D que tenían licencias no comerciales y se reemplazaron por recursos totalmente libres (como el modelo *BoomBox* bajo dominio público CC0 y un modelo procedural bajo Apache 2.0).
- **Control de cuadros omitidos (`skipFrame`):** Se añadió documentación y soporte para indicar al motor por qué se deja de dibujar un cuadro (por ejemplo, si la pantalla no cambió o si se necesita liberar memoria de inmediato).

## Cosas útiles
- **Script para crear objetos 3D (`make_articulated_clockwork.py`):** Un código en Python que genera un modelo 3D animado completo en formato `.glb` desde cero, incluyendo texturas e iluminación, usando únicamente librerías estándar de matemáticas e imágenes (NumPy y Pillow).
- **Librería web lista para usar:** El paquete `filament` en npm permite cargar y renderizar escenas 3D en navegadores compatibles con WebGL2 o WebGPU.

## Avisos
- **Licencia:** El proyecto y sus nuevos modelos de prueba usan licencias libres y permisivas (Apache 2.0 y CC0).
- **Especialización técnica:** Exige conocimientos de programación de gráficos 3D (C++, Kotlin o JavaScript avanzado) y dispositivos con soporte gráfico moderno.
- **Recompilación necesaria:** Para aprovechar el ahorro de tamaño en los materiales de Vulkan, es obligatorio volver a compilar dichos materiales con la nueva versión de la herramienta `filamat`.

## ¿Sirve para sus proyectos?
**No.** Sus proyectos están enfocados en inteligencia artificial (conectores a APIs, modelos propios), aplicaciones web y automatizaciones de procesos. Filament es exclusivamente un motor visual para renderizar gráficos en 3D (como videojuegos o visores de productos). No ofrece herramientas de IA ni automatización de datos. Solo le sería útil si dentro de una aplicación web necesitara mostrar objetos en 3D interactivos con gráficos avanzados.
