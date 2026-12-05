# google/sentencepiece

_Se revisaron los cambios: 10 commits, 7 archivos._

EN UNA LÍNEA: Biblioteca para dividir texto en piezas (tokens) para modelos de lenguaje, que ahora añade soporte para tuplas y más formatos de memoria en Python.

UTILIDAD: Media

## Qué es
Es una herramienta oficial de Google que se encarga de la "tokenización". Esto significa que toma frases escritas por humanos y las divide en trozos más pequeños (subpalabras o números) para que los modelos de inteligencia artificial puedan entenderlas, y también hace el proceso inverso (convertir números a texto legible).

## Qué cambió
- **Soporte para tuplas en Python:** Ahora las funciones para procesar texto (`Encode` y `Normalize`) aceptan tuplas además de listas convencionales para procesar varios textos en lote.
- **Mayor flexibilidad con datos en memoria:** La versión de Python ahora acepta otros formatos similares a bytes (`bytearray` y `memoryview`) al cargar modelos o configuraciones serializadas.
- **Mejoras en la documentación técnica:** Se aclaró en la guía de C++ cómo funciona la reconstrucción de texto, el manejo de los espacios en blanco y qué pasa con palabras que el modelo no conoce.
- **Mantenimiento interno:** Se actualizaron herramientas internas de construcción del proyecto (`pip`, `packaging` y acciones automatizadas de GitHub).

## Cosas útiles
- **Ejemplos de código en pruebas:** El archivo de pruebas (`sentencepiece_test.py`) muestra cómo pasar grupos de textos usando tuplas directamente: `sp.encode(('Texto uno', 'Texto dos'))`.
- **Herramienta gratuita:** Permite crear vocabularios propios y normalizar textos sin depender de servicios de pago.

## Avisos
- **Pérdida de formato original:** Como se aclara en la documentación, la limpieza del texto (normalización) modifica detalles como espacios repetidos; esa información no se puede recuperar al reconstruir el texto.
- **Requisitos técnicos:** Es una librería base que generalmente requiere conocimientos de programación en Python o C++ para integrarse.
- **Costo y licencia:** El uso del código de este repositorio es libre y gratuito (sin costo por uso). Licencia de código abierto (*sin confirmar en el texto del cambio, pero habitual en repositorios públicos de Google*).

## ¿Sirve para sus proyectos?
- **No** para tus conectores de APIs, automatizaciones o aplicaciones web comunes: cuando usas APIs externas de inteligencia artificial, la empresa proveedora ya se encarga de este proceso internamente en sus servidores.
- **Sí** únicamente si vas a entrenar o ejecutar "modelos propios" desde cero en tu propia máquina y necesitas controlar de forma manual cómo se procesa y divide el texto antes de entrar a la red neuronal.
