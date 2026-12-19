# google/or-tools

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: Corrección en OR-Tools para que la creación de variables con series de Pandas funcione correctamente incluso si los índices tienen nombres repetidos.

UTILIDAD: Baja

## Qué es
OR-Tools es una biblioteca de Google enfocada en resolver problemas de optimización matemática y operaciones (por ejemplo: cálculo de rutas óptimas, asignación de turnos, empaquetado y resolución de restricciones).

## Qué cambió
En el submódulo `CP-SAT` para Python, se corrigió la forma en que se crean series de variables (`new_int_var_series`, `new_interval_var_series`, etc.) a partir de estructuras de la librería Pandas:
* **Antes:** Se buscaba cada elemento usando el índice (`starts[i]`). Si había etiquetas duplicadas en el índice (por ejemplo, dos filas identificadas como `"a"`), el comportamiento fallaba o era erróneo.
* **Ahora:** Se recorren las listas y series en paralelo por posición (`zip(...)`), garantizando que se procesen los valores en su orden correspondiente sin importar si las etiquetas del índice son repetidas.

## Cosas útiles
* **Ejemplo de código:** En el archivo de pruebas (`cp_model_test.py`) se incluye un ejemplo reutilizable de cómo crear un modelo de optimización (`cp_model.CpModel()`), añadir variables basadas en Pandas con índices repetidos y resolverlo con `cp_model.CpSolver()`.

## Avisos
* **Requisitos:** Requiere Python y la librería `pandas` instalada para utilizar estas funciones de series de variables.
* **Límites:** Es un arreglo interno puntual; no cambia la lógica principal del optimizador ni añade nuevas características a la biblioteca.
* **Licencia y costos:** El repositorio es de código abierto desarrollado por Google (su licencia habitual es Apache 2.0, *sin confirmar directamente en este fragmento*). No tiene coste de uso.

## ¿Sirve para sus proyectos?
No. Para proyectos centrados en desarrollo web general, automatizaciones habituales y conectores a APIs de IA o modelos de lenguaje, este cambio no aporta utilidad directa. Solo te serviría si construyes una app o automatización que requiera resolver problemas matemáticos complejos de logística o planificación de horarios usando OR-Tools junto a Pandas.
