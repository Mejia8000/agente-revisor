# google-deepmind/mujoco

_Se revisaron los cambios: 4 commits, 76 archivos._

EN UNA LÍNEA: Actualización del simulador físico MuJoCo que elimina la propiedad `solmix`, añade fricción a contactos deformables y mejora el guardado de texturas en mallas 3D.
UTILIDAD: Baja

## Qué es
MuJoCo es un motor de simulación de física de uso general desarrollado por Google DeepMind. Se utiliza principalmente para investigar y entrenar robots, sistemas biomecánicos y entornos de aprendizaje por refuerzo.

## Qué cambió
* **Eliminación de `solmix` (cambio incompatible):** Se borró la propiedad `solmix` en archivos de configuración XML y en las bibliotecas de C, Python, JAX/MJX, Unity y WebAssembly. Ahora, cuando dos objetos chocan y tienen la misma prioridad, sus parámetros de contacto se calculan mediante un promedio simple directo en vez de un promedio ponderado.
* **Fricción en materiales deformables:** Los contactos pasivos y en modo IPC (para objetos flexibles como telas o mallas) antes eran completamente lisos (sin fricción). Ahora, si tienen configurada una dimensión de contacto de 3 o más (`condim >= 3`), se calcula fricción de deslizamiento automática.
* **Soporte de coordenadas de textura por cara (`facetexcoord`):** Se agregó el atributo `facetexcoord` a las etiquetas `<mesh>`. Esto soluciona un fallo previo al guardar archivos XML donde se perdían o mezclaban las coordenadas UV (texturas) en los vértices de las esquinas.
* **Limpieza de código:** Ajustes de formato visual en el código fuente (`user_objects.cc`).

## Cosas útiles
* **Ejemplo de definición de malla con texturas por cara en XML (MJCF):**
```xml
<asset>
  <mesh name="ejemplo_malla"
        vertex="0 0 0  1 0 0  0 1 0  0 0 1"
        face="0 2 1  0 1 3  2 0 3  1 2 3"
        texcoord="0 0  0.5 0  0.5 0.5  0 0.5"
        facetexcoord="0 1 2  0 2 3  0 1 3  1 2 3"/>
</asset>
```
* **Bibliotecas disponibles:** Ofrece integraciones para Python (`pip install mujoco`), WebAssembly (para navegadores web) y soporte para aceleración en GPU vía JAX/Warp.

## Avisos
* **Riesgo de rotura de código:** Cualquier archivo XML o programa existente que haga referencia a `solmix`, `geom_solmix` o `flex_solmix` generará un error de compilación o de lectura. Debe eliminarse esa propiedad.
* **Cambio en el comportamiento físico:** Simulaciones existentes con cuerpos deformables (como ropa o piezas flexibles) ahora tendrán fricción por defecto. Si se necesita que sigan resbalando sin fricción como antes, se debe forzar `condim="1"`.
* **Licencia y costo:** Es software libre y gratuito bajo licencia Apache 2.0.
* **Requisitos:** Requiere entornos de ejecución técnica (Python, C++ o navegadores compatibles con WebAssembly).

## ¿Sirve para sus proyectos?
No. Su enfoque son aplicaciones web, automatizaciones y conectores de inteligencia artificial (APIs de modelos de lenguaje o visión). MuJoCo está destinado exclusivamente a la simulación física matemática y robótica, por lo que no aporta herramientas ni ventajas para flujos de trabajo de automatización ni para desarrollo web estándar.
