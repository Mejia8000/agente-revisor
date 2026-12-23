# google/brotli

_Se revisaron los cambios: 2 commits, 12 archivos._

EN UNA LÍNEA: Corrección de un fallo al descomprimir texto UTF-8 en varios lenguajes y ajustes técnicos menores en la integración con Java.

UTILIDAD: Baja

## Qué es
Brotli es una herramienta y formato de compresión de datos creada por Google. Sirve para reducir el tamaño de los archivos (especialmente en la web) para que se descarguen más rápido.

## Qué cambió
En esta actualización se realizaron dos ajustes principales:
1. **Corrección al leer caracteres UTF-8:** En los descompresores escritos en Go, Java, Kotlin, JavaScript y TypeScript, se arregló la forma en que se construye una tabla interna de búsqueda para textos UTF-8. Antes se leían los caracteres directamente y ahora se convierten primero a símbolos completos (runas/runes) para evitar errores con caracteres especiales. Se incluyeron pruebas automáticas para comprobarlo.
2. **Ajuste técnico en Java (JNI):** En los archivos que comunican Java con código C/C++ nativo, se corrigió el tipo de parámetro utilizado en las funciones estáticas, cambiando `jobject` por `jclass`, que es la forma adecuada según las normas técnicas de Java.

## Cosas útiles
* **Código de descompresión listo para usar:** Incluye implementaciones ligeras del descompresor en JavaScript (`js/decode.js`) y TypeScript (`js/decode.ts`) que no dependen de programas externos.
* **Ejemplo de prueba en Go:** El archivo `go/brotli/brotli_test.go` muestra un ejemplo de cómo codificar y decodificar texto en memoria usando calidad máxima (`Quality: 11`).
* Todo el código es gratuito.

## Avisos
* **Licencia:** Es de código abierto, pero la licencia exacta no se especifica en este texto (*sin confirmar*, habitualmente usa licencia MIT).
* **Nivel técnico:** Es código de muy bajo nivel (C++, Java, Go, JavaScript). Requiere conocimientos de estos lenguajes si se desea integrar manualmente.
* **Límites/Riesgos:** La mayoría de las aplicaciones no interactúan con este código directamente; modificarlo o llamarlo de forma incorrecta puede generar fallos de memoria o errores de descompresión.

## ¿Sirve para sus proyectos?
**No.** 
Para sus proyectos de inteligencia artificial (conectores de APIs, modelos propios), aplicaciones web y automatizaciones, este repositorio no es necesario. Las herramientas habituales (navegadores web, servidores y librerías estándar como `fetch` o `requests`) ya integran y gestionan la compresión Brotli de forma totalmente automática y transparente, por lo que no hace falta programar ni integrar este algoritmo a mano.
