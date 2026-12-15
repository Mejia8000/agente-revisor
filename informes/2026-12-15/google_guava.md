# google/guava

_Se revisaron los cambios: 7 commits, 46 archivos._

EN UNA LÍNEA: Biblioteca central de herramientas para Java de Google que optimiza el consumo de memoria y la velocidad en listas y mapas inmutables.

UTILIDAD: Baja

## Qué es
Es una biblioteca muy conocida para programadores en Java desarrollada por Google. Incluye estructuras de datos optimizadas (como listas y mapas de solo lectura), herramientas para manejo de concurrencia y funciones auxiliares para simplificar el código Java.

## Qué cambió
- **Ahorro de memoria en mapas inmutables (`ImmutableMap`):** Ahora guarda las parejas de datos (clave y valor) de forma directa en un único arreglo plano continuo en lugar de crear un objeto independiente para cada elemento. Además, implementa tablas de búsqueda interna más rápidas y compactas (técnicas SWAR para conjuntos grandes).
- **Mayor velocidad en listas (`ImmutableList.Builder`):** Se simplificó la forma de agregar elementos uno a uno para reducir revisiones innecesarias del procesador.
- **Protección documentada:** Se dejó por escrito que sus colecciones protegen contra ataques de sobrecarga maliciosa en tablas de búsqueda (*hash flooding*).
- **Cambio deshecho en operaciones asíncronas (`Futures`):** Se canceló una modificación anterior porque aumentaba de forma no deseada el tamaño de las aplicaciones web al traducirse a JavaScript (vía J2CL).
- **Mantenimiento interno:** Actualización de pruebas automatizadas al estándar moderno de JUnit y retiro del indicador de estado del README.

## Cosas útiles
- No incluye modelos de inteligencia artificial ni conectores listos para APIs.
- Ofrece código en Java de colecciones inmutables (`ImmutableMap`, `ImmutableList`) de muy alto rendimiento si desarrollas directamente en este lenguaje.

## Avisos
- **Requisitos:** Requiere programar en Java (versiones recientes para JRE o Android).
- **Licencia:** Apache 2.0 (código abierto, gratuita y de uso comercial permitido).
- **Costos:** Totalmente gratuita.
- **Riesgos:** Ninguno grave; son optimizaciones internas de bajo nivel orientadas a exprimir rendimiento en memoria.

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en automatizaciones, aplicaciones web y conexiones con modelos de IA gratuitos. Guava es únicamente una biblioteca de soporte para código Java; no incluye herramientas de IA, integraciones con LLMs ni motores de automatización. Solo tendría alguna utilidad (sin confirmar) si decide construir el servidor de sus aplicaciones web utilizando Java como lenguaje principal.
