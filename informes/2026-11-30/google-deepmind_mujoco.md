# google-deepmind/mujoco

_Se revisaron los cambios: 3 commits, 17 archivos._

EN UNA LÍNEA: MuJoco, un simulador de física de Google DeepMind, ahora permite contacto pasivo de objetos deformables con cuerpos móviles y mocap, y corrige la copia de modelos en Python.

UTILIDAD: media

## Qué es
MuJoco es un simulador de física de propósito general que calcula dinámica de cuerpos con múltiples articulaciones y contacto entre ellos. Es de código abierto, pertenece a Google DeepMind y tiene 18 589 estrellas en su repositorio público. Incluye código en C, bindings para Python, ejemplos en XML y documentación.

## Qué cambió
Hechos del material:
- Al copiar un objeto MjData en Python con copia profunda (deep copy), ahora se preserva el modelo compartido en lugar de duplicarlo.
- El contacto pasivo para objetos deformables (llamados "flex") ahora también funciona cuando chocan contra cuerpos rígidos que se mueven y contra cuerpos mocap (controlados por posición). Antes solo funcionaba entre objetos deformables, con ellos mismos o con geometría estática.
- La rigidez del contacto se calcula usando la masa efectiva mínima de los objetos involucrados, incluyendo cuerpos rígidos móviles.
- Los contactos con condim 4 o 6 siguen usando el camino pasivo como si fueran solo-deslizamiento (condim 3); ignoran fricción torsional y de rodadura.
- Se requiere integrador "discrete", solver "CG" o "Newton", y sin iteraciones noslip. Ahora se permite el modo sleep si están activadas las islas; antes se requería que sleep estuviera desactivado.
- Se agregó el ejemplo pinch.xml, que compara contacto estándar frente a contacto pasivo en una pinza de dos dedos que agarra tela.
- Se agregaron pruebas para contacto pasivo con socios móviles: esfera libre, brazo articulado, cuerpo mocap y despertar de cuerpos dormidos.
- El material advierte que esta función es experimental.

Suposiciones (sin confirmar):
- Que estos cambios ya están disponibles en una versión estable para descargar.
- Que la mejora de rendimiento se aplica a todos los casos de uso.

## Cosas útiles
- Ejemplo pinch.xml: modelo XML listo para reutilizar que compara contacto pasivo y estándar en tela.
- Bindings de Python para MjData y MjModel, con la corrección de copia profunda.
- Código fuente en C y Python del simulador, gratuito y de código abierto.
- Documentación actualizada en XMLreference.rst, modeling.rst y SKILL.md.
- Pruebas de ejemplo en engine_forward_test.cc y engine_metric_test.cc que muestran cómo usar contacto pasivo con cuerpos móviles.

## Avisos
- Requisitos: integrador "discrete", solver "CG" o "Newton", sin iteraciones noslip; sleep solo si islands está habilitado.
- No garantiza evitar la penetración: un objeto delgado que se mueva muy rápido puede atravesar otro en un solo paso.
- Puede haber "creep" lento: bajo carga tangencial sostenida, el objeto puede deslizarse alrededor de 1 mm/s por la aproximación de fricción.
- Es una característica experimental, puede cambiar o contener errores.
- Licencia: el archivo pinch.xml muestra licencia Apache 2.0 (sin confirmar si aplica a todo el repositorio).
- Costo: el material no menciona costos (sin confirmar si hay costos asociados).

## ¿Sirve para sus proyectos?
Sí, solo si su proyecto personal necesita simulación física realista, por ejemplo con tela, objetos blandos o contacto entre cuerpos, y puede usar Python o C. No es una herramienta de inteligencia artificial ni sirve directamente para apps web o automatizaciones sin física.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
