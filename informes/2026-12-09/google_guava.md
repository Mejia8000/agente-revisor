# google/guava

_Se revisaron los cambios: 2 commits, 12 archivos._

EN UNA LÍNEA: Corrección de fallos de sincronización en la caché y una mejora en cómo se convierten los mapas en texto dentro de la biblioteca de Java Guava.

UTILIDAD: Baja

## Qué es
Es Guava, una biblioteca de utilidades de código abierto creada por Google para proyectos escritos en el lenguaje de programación Java (incluye manejo de colecciones, memoria caché, concurrencia y utilidades generales).

## Qué cambió
- **Corrección en la memoria caché (`LocalCache`):** Se solucionaron fallos que ocurrían cuando varios hilos del sistema leían y escribían datos al mismo tiempo con la opción de vencimiento por inactividad (`expireAfterAccess`). Ahora las marcas de tiempo no pueden retroceder por error, los elementos vencidos no "reviven" accidentalmente y la lista interna de accesos se mantiene ordenada de forma segura.
- **Mejora en conversión a texto (`Maps.toStringImpl`):** Se cambió la forma de recorrer los mapas para usar `forEach` y se añadió una protección para que no falle si un mapa se contiene a sí mismo.
- **Regla de empaquetado:** Se añadió un archivo de configuración para ProGuard (`proguard/cache.pro`) para evitar que se eliminen variables internas necesarias para el control de tiempo atómico.

## Cosas útiles
- No incluye APIs externas, modelos de inteligencia artificial ni servicios listos para usar.
- Si programas en Java, el código de `LocalCache.java` sirve como ejemplo técnico avanzado de cómo actualizar marcas de tiempo concurrentes sin bloqueos pesados usando `AtomicLongFieldUpdater`.

## Avisos
- **Requisitos:** Requiere trabajar con el lenguaje Java o la plataforma Android.
- **Licencia:** Apache 2.0 (gratuita, de código abierto y permite uso comercial).
- **Costos:** Completamente gratis.
- **Riesgos:** Ninguno grave. Si compilas aplicaciones Java u ofuscas código con ProGuard/R8, debes asegurarte de no borrar el campo interno `accessTime` (tal como indica la nueva regla añadida).

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en aplicaciones web, automatizaciones y conectores a modelos y APIs de inteligencia artificial (entornos donde habitualmente se usan lenguajes como Python o JavaScript). Guava es un componente de soporte interno exclusivo para Java, y esta actualización contiene arreglos muy técnicos de bajo nivel que no aportan funciones a proyectos de IA ni a la creación de conectores.
