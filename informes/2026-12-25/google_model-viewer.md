# google/model-viewer

_Se revisaron los cambios: 6 commits, 13 archivos._

EN UNA LÍNEA: Actualización de mantenimiento del visor 3D web de Google que corrige fallos visuales en textos de derecha a izquierda, ajusta el zoom táctil y mejora la accesibilidad.

UTILIDAD: Media

## Qué es
Es un componente web creado por Google (`<model-viewer>`) que permite colocar y manipular objetos 3D y de Realidad Aumentada directamente en páginas web mediante HTML sencillo, sin tener que programar motores gráficos complejos desde cero.

## Qué cambió
* **Corrección en texturas de brillo:** Se solucionó un error donde la propiedad para el color especular (`specularColorTexture`) devolvía por equivocación la textura de brillo textil (*sheen*). Ahora entrega la textura correcta de brillo especular.
* **Arreglo para idiomas de derecha a izquierda (RTL):** Se fijó la posición de las sombras, el lienzo (*canvas*) y los puntos interactivos (*hotspots*) a la esquina superior izquierda (`top: 0; left: 0`). Esto evita que el modelo 3D se corte o quede fuera de lugar cuando la página web se muestra en idiomas que se leen de derecha a izquierda (como árabe o hebreo).
* **Control del zoom táctil:** Si se configura una sensibilidad de zoom negativa, la rueda del ratón y el teclado invertirán su dirección como se espera, pero el gesto táctil de pellizcar con dos dedos (*pinch-to-zoom*) mantendrá su dirección natural sin invertirse.
* **Mejora en accesibilidad:** El mensaje para lectores de pantalla ("Live announcements") ahora solo se activa si hay un texto o estado real que comunicar, evitando que los lectores para personas con discapacidad visual lean secciones vacías.
* **Seguridad de dependencias:** Se actualizaron versiones internas de la herramienta `cross-spawn` (a 7.1.2 y 6.0.10) para resolver una vulnerabilidad de seguridad en el entorno de desarrollo.

## Cosas útiles
* **Propiedad de zoom refinada:** Puedes usar el atributo `zoom-sensitivity="-1"` (o cualquier número negativo) si necesitas invertir la rueda de desplazamiento sin arruinar la experiencia en pantallas táctiles o paneles táctiles de portátiles.
* **Control de texturas por código:** Se puede asignar texturas de color especular directamente desde JavaScript usando `material.specularColorTexture.setTexture(miTextura)`.
* No incluye modelos de inteligencia artificial propios ni conectores a APIs externas.

## Avisos
* **Licencia y costos:** Es gratuito y de código abierto (en los archivos se observan componentes bajo licencia MIT; la librería principal de Google suele usar Apache 2.0 (*sin confirmar en este registro de cambios*)).
* **Requisitos:** Requiere navegadores web modernos con soporte para WebGL y componentes web estándar.
* **Riesgo de compatibilidad:** Si algún código anterior dependía del fallo donde `specularColorTexture` devolvía datos de otra capa de textura, dicho código recibirá ahora la textura real de color especular.

## ¿Sirve para sus proyectos?
**Sí, pero únicamente para sus aplicaciones web que requieran mostrar modelos 3D.** 
* **Por qué sí:** Si en sus proyectos web crea interfaces interactivas o planea mostrar objetos 3D (por ejemplo, modelos 3D generados a través de herramientas de IA), este componente es la forma más rápida y estándar de mostrarlos en el navegador.
* **Por qué no para el resto:** No sirve para tareas de automatización ni para crear conectores a APIs de lenguaje o entrenar modelos de IA propios, ya que es exclusivamente un visor gráfico para el navegador.
