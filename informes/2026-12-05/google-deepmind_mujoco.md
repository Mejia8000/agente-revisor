# google-deepmind/mujoco

_Se revisaron los cambios: 3 commits, 49 archivos._

EN UNA LÍNEA: MuJoCo actualiza su motor de simulación física con un método más rápido para calcular contactos con fricción y corrige varios fallos numéricos en tendones y colisiones.

UTILIDAD: Baja

## Qué es
MuJoCo es un simulador de física avanzada desarrollado por Google DeepMind, diseñado principalmente para robótica, biomecánica y entrenamiento de inteligencia artificial mediante aprendizaje por refuerzo.

## Qué cambió
* **Nuevo modo para resolver la fricción (`primalnoslip`):** Se agregó una opción (`<flag primalnoslip="enable"/>`) para los métodos de cálculo Newton y CG. En lugar de ajustar la fricción en un paso separado al final, ahora se calcula dentro del proceso principal. Esto hace que modelos con muchos contactos (como arcos de piedra o castillos de naipes) simulen entre 1.2 y 2.1 veces más rápido.
* **Corrección en contactos con fricción elíptica:** Se arregló un problema matemático (en el algoritmo QCQP) que hacía que el simulador se congelara o diera fuerzas incorrectas cuando las escalas de fricción de rodadura eran extremadamente pequeñas.
* **Correcciones en la inercia de tendones:**
  * Se corrigió el cálculo de fuerzas cuando un segmento de tendón tiene longitud cero.
  * Ahora el compilador muestra una advertencia si la inercia de un tendón cruza varias ramas independientes del cuerpo del robot.
  * Se bloquea con un mensaje de error claro el uso de inercia de motor en tendones que se enrollan alrededor de figuras geométricas (caso no soportado).

## Cosas útiles
* **Configuración en XML:** Si usas MuJoCo en Python o C++, puedes activar la nueva optimización de fricción en la definición de tu modelo así:
  ```xml
  <option integrator="discrete" solver="Newton" noslip_iterations="2">
    <flag primalnoslip="enable"/>
  </option>
  ```
* No incluye modelos de lenguaje, APIs externas ni conectores web listos para usar.

## Avisos
* **Límites de compatibilidad:** La nueva opción `primalnoslip` funciona en la versión estándar de C/Python y en MuJoCo Warp, pero no está implementada en MJX (la versión para aceleradores en JAX).
* **Comportamiento en fricción:** No retiene tan bien la fricción de torsión o rodadura fina como el método anterior; por eso viene desactivada de forma predeterminada.
* **Licencia y costo:** El código de MuJoCo es de código abierto y gratuito *(licencia Apache 2.0, sin confirmar en este texto pero estándar del repositorio)*.
* **Requisitos:** Requiere conocimientos de programación en C++, Python y física de articulaciones/robótica.

## ¿Sirve para sus proyectos?
**No.** Tus proyectos están enfocados en aplicaciones web, automatizaciones y conectores para APIs de inteligencia artificial (como modelos de lenguaje). MuJoCo es un software especializado en cálculo numérico y física para robótica o gráficos 3D; no ofrece funciones que te ayuden a crear páginas web, conectar APIs ni automatizar tareas de oficina.
