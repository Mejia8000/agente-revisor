# google/guava

_Se revisaron los cambios: 1 commits, 7 archivos._

EN UNA LÍNEA: Google Guava deshizo un cambio interno que protegía su sistema de caché contra ataques de saturación por colisiones de claves (hash flooding).
UTILIDAD: Baja

## Qué es
Guava es una biblioteca de herramientas y utilidades de código abierto para el lenguaje de programación Java, creada y mantenida por Google. Sirve para facilitar tareas comunes de programación, como el manejo de listas, colecciones, concurrencia y memorias caché locales en aplicaciones Java.

## Qué cambió
El cambio es una reversión automática (*rollback*) de una función que se había agregado recientemente:
* **Hechos:**
  * Se eliminó el mecanismo de defensa contra "inundación de hash" (*hash flooding*). Este mecanismo cambiaba automáticamente la estructura interna de la caché a un mapa concurrente si detectaba más de 9 elementos con claves que colisionaban en la misma posición.
  * Se eliminaron miles de líneas de pruebas técnicas asociadas (`LocalCacheFloodingTest.java`).
  * El código de `LocalCache` volvió a su implementación tradicional de listas enlazadas simples sobre arreglos.
* **Suposiciones:**
  * El motivo exacto por el que Google canceló este cambio no se detalla en el registro; suele ocurrir cuando un cambio causa pérdidas de rendimiento imprevistas o rompe compatibilidad en sistemas existentes (sin confirmar).

## Cosas útiles
* No incluye modelos de inteligencia artificial, APIs externas ni herramientas gratuitas para automatización.
* Únicamente contiene el código fuente habitual de Guava para proyectos de software desarrollados en Java.

## Avisos
* **Riesgo:** Al quitarse esta protección, el componente `LocalCache` vuelve a ser susceptible a lentitud extrema si alguien envía maliciosamente muchas claves diseñadas para chocar entre sí en memoria.
* **Requisitos:** Exclusivo para proyectos que utilicen Java o Android.
* **Licencia:** Apache 2.0 (código abierto y gratuito).
* **Costos:** Totalmente gratis.

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en automatizaciones, aplicaciones web y conexiones con modelos o APIs de inteligencia artificial (generalmente implementados en lenguajes como Python o JavaScript). Guava es un componente de soporte interno para Java y esta actualización es solo un ajuste técnico interno que retira una función previa.
