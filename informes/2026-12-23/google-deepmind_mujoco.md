# google-deepmind/mujoco

_Se revisaron los cambios: 5 commits, 25 archivos._

EN UNA LÍNEA: Actualización del simulador de física MuJoCo que corrige errores en el cálculo de cuerpos flexibles y mejora la instalación y distribución de sus complementos (plugins).
UTILIDAD: Baja

## Qué es
MuJoCo es un motor de simulación de física avanzado y gratuito (desarrollado por Google DeepMind). Se utiliza principalmente en robótica, biomecánica y entrenamiento de inteligencia artificial aplicada a movimientos físicos (aprendizaje por refuerzo).

## Qué cambió
* **Instalación y empaquetado de complementos:** Se automatizó la instalación de plugins como `package_uri`, `actuator`, `sensor` y `sdf_plugin` dentro del sistema de compilación (CMake) y en los paquetes instalables de Python (*wheels*).
* **Manejo de rutas internas de librerías (RPATH):** En Linux y macOS, el empaquetado ahora ajusta automáticamente las rutas donde los plugins buscan las librerías principales para evitar fallos de carga. En Linux ahora se requiere la herramienta `patchelf` si se compila desde el código fuente.
* **Corrección de errores en cuerpos flexibles (*flex*):** Se solucionó un problema matemático donde ciertas restricciones elásticas sin movimiento o con valores en cero desalineaban los datos internos del motor (`efc_diagA` y `cfrc_ext`), lo que causaba errores de memoria o fallos al cargar modelos.
* **Documentación:** Se agregaron citas y referencias formales al proyecto y artículo de investigación *MuJoCable* en los documentos sobre fricción y dinámica de cables/tendones.
* **Ajustes de compilación:** Se corrigió la forma en que CMake comprueba las opciones del enlazador (*linker*).

## Cosas útiles
* **Plugin `package_uri` incluido:** Permite cargar archivos y modelos 3D usando el formato de rutas `package://` (común si usas modelos de robótica tipo ROS/URDF), sin tener que compilarlo aparte.
* **Ejemplos en código:** En `python/mujoco/bindings_test.py` se incluye un ejemplo reutilizable de cómo configurar y probar el uso de rutas `package://` mediante XML en Python.
* **Modelos de prueba:** Hay modelos de ejemplo en la carpeta `model/tendon` que muestran cómo simular poleas, cabrestantes y cables con fricción.

## Avisos
* **Licencia y costo:** Es software libre y gratuito bajo la licencia Apache 2.0.
* **Requisitos:** Si decides compilar el paquete de Python desde el código fuente en Linux, ahora es obligatorio tener instalado `patchelf` además de CMake y un compilador C++17.
* **Ámbito técnico:** No es una herramienta para procesar texto ni interactuar con modelos de lenguaje; es un simulador matemático intensivo en uso de procesador y tarjeta gráfica.

## ¿Sirve para sus proyectos?
No. Sus proyectos están orientados a aplicaciones web, automatizaciones y conectores con APIs de inteligencia artificial (como modelos de texto o visión). MuJoCo sirve específicamente para simular físicas mecánicas, gravedad y robótica en 3D, por lo que no aporta componentes útiles para el desarrollo de sitios web ni flujos de automatización estándar.
