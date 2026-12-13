# google/benchmark

_Se revisaron los cambios: 8 commits, 23 archivos._

EN UNA LÍNEA: Biblioteca de código abierto en C++ para medir la velocidad y el consumo de memoria de fragmentos pequeños de código.
UTILIDAD: Baja

## Qué es
Es una herramienta creada principalmente para programadores de C++ que necesitan hacer "microbenchmarks", es decir, pruebas muy precisas para saber cuántos microsegundos tarda en ejecutarse una función concreta y cuánta memoria consume.

## Qué cambió
- **Medición de memoria más limpia:** El medidor de memoria (`MemoryManager`) ahora solo toma datos dentro del ciclo de la prueba; deja fuera las partes de preparación inicial y limpieza final para no distorsionar los resultados.
- **Corrección en archivos JSON:** Los reportes en formato JSON ahora siempre escriben los decimales con punto (por ejemplo `1.25`) sin importar la configuración de idioma del sistema, evitando errores al interpretar los datos.
- **Detección de velocidad de CPU:** Si el procesador no permite leer los ciclos de reloj directamente, el sistema ahora muestra el valor como "desconocido" en lugar de hacer cálculos aproximados que podían fallar.
- **Ajustes en el script de Python (`compare.py`):** Se eliminó una función obsoleta (`argparse.FileType`) para evitar avisos de error y advertencias en versiones modernas de Python.
- **Seguridad en la publicación:** En sus procesos automatizados internos (CI), ahora verifican de forma estricta los paquetes de publicación (`twine`) mediante firmas digitales fijas antes de solicitar accesos a la nube.

## Cosas útiles
- **Gratis y libre:** Se puede usar sin coste bajo licencia Apache 2.0.
- **Herramienta `compare.py`:** Un script útil en Python ubicado en la carpeta `tools/` que permite tomar dos resultados de pruebas y comparar cuál fue más rápido.
- *(Nota: No incluye modelos de inteligencia artificial ni conectores a APIs).*

## Avisos
- **Requisitos técnicos:** Está diseñada principalmente para código en lenguaje C++ y compilación con CMake; no es una librería para desarrollo web habitual.
- **Cambio en datos de CPU:** En ciertas plataformas o procesadores donde no se puedan medir los ciclos de CPU, el reporte indicará que la velocidad es "desconocida" (unknown).
- **Costos:** No tiene costo.

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en aplicaciones web, automatizaciones y conectores para APIs de inteligencia artificial. Esta biblioteca es para medir el rendimiento de código de bajo nivel en C++. A menos que usted esté desarrollando su propio motor o biblioteca de cálculo de IA desde cero en C++ (suposición sin confirmar), esta herramienta no le aportará utilidad directa.
