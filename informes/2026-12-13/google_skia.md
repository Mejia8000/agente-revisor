# google/skia

_Se revisaron los cambios: 149 commits, 300 archivos._

EN UNA LÍNEA: Skia actualiza sus motores de dibujo con identificadores de 64 bits para evitar desbordamientos, mejoras en el procesamiento de texto y mayor robustez ante fallos de GPU.

UTILIDAD: Baja

## Qué es
Es la biblioteca de gráficos en 2D escrita en C++ desarrollada por Google. Se encarga de dibujar texto, geometrías e imágenes en sistemas y aplicaciones como Google Chrome, Android y Flutter.

## Qué cambió
- **Identificadores ampliados a 64 bits:** Métodos clave como `SkImage::uniqueID()`, `SkBitmap::getGenerationID()` y `SkPixelRef::getGenerationID()` pasaron de devolver números de 32 bits a 64 bits para evitar que los identificadores se repitan tras un uso prolongado.
- **Límite de seguridad en el lienzo (`SkCanvas`):** Las llamadas a guardar el estado del dibujo (`save()` y `saveLayer()`) ahora interrumpen la ejecución si se supera el límite de un entero (`INT_MAX`), evitando desbordamientos de memoria con comandos no confiables.
- **Gestión de fallos en GPU (Ganesh y Graphite):** Cualquier fallo al enviar comandos a la tarjeta gráfica ahora se considera fatal; el contexto gráfico se descarta de forma segura y limpia en lugar de continuar con estados corruptos.
- **Manejo de texto y párrafos (`skparagraph` y `skunicode`):**
  - Se añadieron consultas de propiedades Unicode como `getScript` (sistema de escritura) e `isNonSpacingMark` (marcas sin espacio).
  - Corrección de carreras y bloqueos en operaciones concurrentes sobre párrafos compartidos entre varios hilos.
  - Mejoras en la aplicación de sombras y decoraciones (subrayados) cuando el texto usa degradados o colores personalizados.
- **Filtros de imagen (`SkImageFilters`):** Crear un filtro de imagen pasando una imagen nula ahora devuelve un filtro vacío (`Empty()`) en lugar de un puntero nulo (`nullptr`).
- **Actualización de dependencias:** Se actualizaron componentes externos como Dawn (WebGPU), ANGLE y dependencias de Vulkan.

## Cosas útiles
- **Ejemplos de código reutilizables:** En `example/external_client/` se incluyen configuraciones de compilación con Bazel y ejemplos en C++ para cargar tipografías, decodificar imágenes PNG y recortar figuras geométricas.
- **API `SkTypeface_Make_AndroidSystem`:** Permite asociar una tipografía existente al sistema de fuentes de Android reportando un nombre de familia específico.
- **No incluye modelos ni APIs de IA:** Es un motor gráfico tradicional en código abierto; no ofrece servicios web ni modelos de lenguaje gratuitos.

## Avisos
- **Requisitos técnicos:** Requiere compiladores de C++ modernos y herramientas como Bazel, GN o Ninja, además de dependencias del sistema operativo o tarjetas gráficas (OpenGL, Vulkan, Metal, Direct3D o WebGPU).
- **Riesgo de compatibilidad por cambio a 64 bits:** Si se usaban las funciones de obtención de identificadores (`uniqueID`, `getGenerationID`) almacenando el resultado en variables `uint32_t`, el código requerirá cambios de tipos para compilar sin advertencias ni pérdidas de datos.
- **Licencia:** Licencia de tipo BSD de software libre (permite uso comercial y privado con atribución).
- **Consumo de recursos:** Compilar la biblioteca completa desde el código fuente requiere mucho espacio en disco y tiempo de procesamiento.

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en aplicaciones web, automatizaciones y conectores o modelos de inteligencia artificial gratuita. Skia es una biblioteca de bajo nivel para renderizado en pantalla escrita en C++, por lo que integrarla directamente añadiría una complejidad innecesaria cuando las tecnologías estándar (como HTML5 Canvas, SVG o bibliotecas ligeras en Python/JavaScript) cubren plenamente esas necesidades sin compilar motores gráficos nativos.
