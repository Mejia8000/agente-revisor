# google/guava

_Se revisaron los cambios: 3 commits, 17 archivos._

EN UNA LÍNEA:
Actualización de mantenimiento interno en la librería Java de Google que mejora el rendimiento de guardado en memoria y moderniza el cierre de archivos.

UTILIDAD:
Baja

## Qué es
Es una biblioteca muy conocida para el lenguaje de programación Java (creada por Google) que incluye utilidades comunes para manejar colecciones de datos, lectura/escritura de archivos, concurrencia y memoria.

## Qué cambió
- **Optimización de memoria en objetos únicos:** La herramienta para reutilizar objetos en memoria (`Interners.newStrongInterner()`) ahora usa por debajo una estructura estándar de Java (`ConcurrentHashMap`), eliminando código interno complejo que ya no era necesario.
- **Manejo de errores al comparar conjuntos:** En las utilidades de prueba (`MinimalSet`), si se compara un conjunto con otro incompatible y da error de tipo de dato o dato nulo, ahora devuelve simplemente `false` en lugar de romper el programa con una excepción.
- **Modernización en el manejo de archivos y datos:** Se eliminó el uso de una clase interna antigua (`Closer`) en clases de lectura y escritura (`ByteSource`, `CharSource`, `Files`), reemplazándola por la sintaxis moderna estándar de Java (`try-with-resources`) para cerrar archivos de forma automática y segura.

## Cosas útiles
- **Ejemplos de código reutilizables:** Muestra la forma recomendada en Java moderno para abrir y cerrar flujos de archivos o datos usando `try (InputStream in = openStream()) { ... }` para evitar fugas de memoria sin depender de librerías externas.
- No contiene modelos de inteligencia artificial, APIs gratuitas ni herramientas listas para conectar con IA.

## Avisos
- **Requisitos:** Solo sirve para proyectos desarrollados en el lenguaje Java (o Android).
- **Licencia:** Apache 2.0 (código abierto y de uso libre).
- **Riesgos:** Son cambios internos de mantenimiento; no deberían romper programas existentes (sin confirmar en entornos muy antiguos de Java).
- **Costos y límites:** Es completamente gratuita, pero no provee ningún servicio en la nube ni conexión externa.

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en aplicaciones web, automatizaciones y conectores de inteligencia artificial (que normalmente se desarrollan en lenguajes como Python o JavaScript). Esta actualización es solo una mejora de fontanería interna para software hecho en Java y no aporta nada para modelos de IA ni APIs.
