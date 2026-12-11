# google/styleguide

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Google actualizó su guía de C++ para aceptar el código formateado con la herramienta `clang-format`, aunque se desvíe un poco de sus reglas escritas.

UTILIDAD: baja

## Qué es
Es un repositorio de Google que contiene documentos con reglas y recomendaciones de formato de código (guías de estilo) para varios lenguajes de programación.

## Qué cambió
En el documento de estilo para C++ (`cppguide.md`), se agregaron dos notas:
1. Se aclara que el formato generado por la herramienta `clang-format` (usando la configuración de Google) es válido, incluso si tiene pequeñas diferencias con las reglas del documento.
2. Se permite que una línea supere el límite habitual de 80 caracteres si `clang-format` la formateó de esa manera.

## Cosas útiles
* **Herramientas:** Menciona `clang-format`, que es una herramienta gratuita y de código abierto para ordenar y dar formato automático al código de C++. 
* No incluye APIs, modelos de inteligencia artificial ni código reutilizable nuevo.

## Avisos
* Solo aplica a personas que escriban código en lenguaje C++ siguiendo las normas específicas de Google.
* Es únicamente documentación de lectura; no contiene software que se deba instalar ni costos asociados.

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en aplicaciones web, automatizaciones y uso de APIs o modelos de inteligencia artificial gratis. Este cambio es solo un ajuste de texto sobre reglas de formato visual para programadores de C++.
