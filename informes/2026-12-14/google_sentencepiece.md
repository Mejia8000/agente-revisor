# google/sentencepiece

_Se revisaron los cambios: 2 commits, 21 archivos._

EN UNA LÍNEA: Actualización técnica del motor ligero en C++ que mejora la velocidad de división de texto, añade el algoritmo experimental MaxMatch y corrige la compilación con FlatBuffers.

UTILIDAD: Baja

## Qué es
Es una herramienta de Google que divide textos en pedacitos pequeños (llamados *tokens*) para que los modelos de inteligencia artificial puedan leerlos y procesarlos. Es la base que usan internamente muchos modelos de lenguaje para entender el texto antes de generar respuestas.

## Qué cambió
* **Mayor velocidad y precisión:** La versión compacta (`sentencepiece_lite`) ahora procesa fragmentos cortos de texto más rápido y utiliza números de doble precisión (`double`) para evitar errores de cálculo en textos largos.
* **Nuevo algoritmo experimental (MaxMatch):** Se agregó soporte de prueba para el método de división de palabras "MaxMatch" y una opción para omitir coincidencias al azar (*dropout*). Se añade la opción `--temporary_enable_maxmatch` a la herramienta de conversión.
* **Mejoras en el sistema de memoria caché:** Ahora asigna un identificador único numérico a cada modelo para evitar que compartan o mezclen datos incorrectamente en memoria si se reutilizan direcciones.
* **Control de versiones de FlatBuffers:** El sistema de construcción (CMake) ahora verifica automáticamente que la herramienta `flatc` y las librerías de FlatBuffers tengan exactamente la misma versión para evitar fallos al compilar, y permite elegir si se descargan o se usan las del sistema (`SPM_FLATBUFFERS_PROVIDER`).
* **Objetivo de compilación independiente:** Se agregó `sentencepiece_lite_standalone`, una versión de la librería para compilar directamente sin requerir librerías externas adicionales más allá de FlatBuffers y C++ estándar.

## Cosas útiles
* **Herramienta `spm_to_fb`:** Permite convertir modelos de SentencePiece clásicos (`.model`) al formato ligero y rápido de FlatBuffers (`.spm.fb`).
* **Código C++ ligero y aislado:** El código en la carpeta `lite` ofrece ejemplos funcionales de tokenización rápida sin dependencias pesadas, útil si necesitas integrar un tokenizador dentro de un programa en C++20.

## Avisos
* **Licencia:** Es software libre bajo licencia Apache 2.0 (gratuito para uso personal y comercial).
* **Requisitos técnicos:** El código actualizado requiere un compilador moderno compatible con C++20.
* **Estado experimental:** El algoritmo MaxMatch está marcado explícitamente en el código como provisional; el soporte definitivo está planeado para la versión 0.3.0.
* **Restricción de compilación:** Si compilas el proyecto tú mismo, fallará intencionalmente si la versión instalada de `flatc` no coincide con las cabeceras de FlatBuffers.

## ¿Sirve para sus proyectos?
**No.** 
Para crear aplicaciones web, conectores a servicios de IA mediante API (como los de OpenAI, Google o similares) o flujos de automatización, no necesitas manipular la división interna de texto a bajo nivel en C++, ya que las APIs reciben texto normal directamente. 

Solo te serviría (sin confirmar) si tienes pensado programar desde cero tu propio motor local de ejecución de modelos en C++ o si necesitas entrenar tu propio tokenizador personalizado para un modelo entrenado por ti.
